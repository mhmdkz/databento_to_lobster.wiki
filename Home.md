# How the conversion works

Databento's NASDAQ TotalView-ITCH market-by-order (MBO) data is converted into LOBSTER-format files. The converter re-expresses events in a different layout, and it does not alter the underlying market events.

**Contents**

1. [Overview](#1-overview)
2. [Source data: how Databento normalizes ITCH](#2-source-data-how-databento-normalizes-itch)
3. [Target format: LOBSTER](#3-target-format-lobster)
4. [Conversion pipeline](#4-conversion-pipeline)
5. [Event mapping reference](#5-event-mapping-reference)
6. [Special cases](#6-special-cases and Warnings)
7. [Output](#7-output)

---

## 1. Overview

```
Databento MBO (.dbn.zst)
        |
        v
1. Build the full limit order book (all price levels)
        |
        v
2. Convert timestamps to exchange time (nanosecond resolution kept)
        |
        v
3. Track every order in an order pool (size and price per order ID)
        |
        v
4. Rewrite normalized events into LOBSTER events
        |
        v
5. Keep only events inside the requested number of levels
        |
        v
LOBSTER message file + order book file
```

---

## 2. Source data: how Databento normalizes ITCH

NASDAQ TotalView-ITCH uses seven message types that change the state of the order book. Databento normalizes them into MBO records (Add **A**, Cancel **C**, Trade **T**, Fill **F**):

| ITCH message | MBO records |
|---|---|
| Add Order, no MPID attribution | Add |
| Add Order with MPID attribution | Add (the attribution field is not included) |
| Order Executed | Trade, Fill, then Cancel |
| Order Executed with Price | Trade, Fill, then Cancel; the initial Trade is omitted if the message is marked non-printable |
| Order Cancel | Cancel; `quantity` is the number of shares removed from the display size |
| Order Delete | Cancel; `quantity` is the total current display size of the order |
| Order Replace | Cancel with the previous order ID, then Add with the new order ID |

Two further messages report matches against non-displayed orders and cross events: *Trade (Non-Cross)* and *Cross Trade*. Both become a single Trade record with side **None**.

Two properties of the feed matter for the conversion:

- All Trade records have `order_id = 0`, because NASDAQ does not provide the aggressor's order.
- Records that come from the same ITCH message share the same `sequence` number. This is what lets the converter recognize multi-record executions.

---

## 3. Target format: LOBSTER

LOBSTER output consists of a **message file** (one row per event) and an **order book file** (one row per event, holding the book state right after that event).

| Message field | Meaning |
|---|---|
| Time | Seconds after midnight, down to nanosecond precision |
| Type | 1 new limit order, 2 partial cancellation, 3 deletion, 4 execution of a visible order, 5 execution of a hidden order, 6 cross trade, 7 trading halt |
| Order ID | Unique order reference |
| Size | Number of shares |
| Price | Dollar price multiplied by 10,000 |
| Direction | 1 buy order, -1 sell order |

The order book file holds the ask price, ask size, bid price and bid size for each level.

---

## 4. Conversion pipeline

### Step 1: Full book reconstruction
The complete limit order book is first built following Databento's official order book example, so that events from all price levels are available. Truncation to a smaller number of levels happens only at the end (step 5) in order to avoid missing any event.

### Step 2: Timestamps
Each event timestamp is shifted from UTC to NASDAQ exchange time (US Eastern). Nanosecond resolution is kept.

### Step 3: Order pool
An order pool tracks every order ID along with its current size and price, so that later events (cancels, executions, replacements) can be resolved against the order they refer to.

### Step 4: Rewriting events
Using the order pool and the `sequence` numbers, the normalized ITCH events are rewritten into LOBSTER events and duplicates are eliminated. See [Section 5](#5-event-mapping-reference).

### Step 5: Level selection
Depending on how many book levels are requested, events that fall outside the level boundary prices are removed together with their paired order book snapshot.

---

## 5. Event mapping reference

| Databento MBO pattern | LOBSTER event | Handling |
|---|---|---|
| Add | Type 1: new limit order | Passed through unchanged. |
| Cancel | Type 3: deletion, or Type 2: partial cancellation | The order pool compares the cancelled quantity with the order's tracked size: a full removal is a deletion, a smaller removal is a partial cancellation. |
| Trade, Fill, Cancel (same `sequence`) | Type 4: execution of a visible order | The three records are detected through their shared sequence number and aggregated into **one** execution message. |
| Fill, Cancel (same `sequence`; no initial Trade) | Type 4: execution of a visible order | Same aggregation, for the non-printable *Order Executed with Price* and the no-attribution case. |
| Trade with side None (non-cross) | Type 5: execution of a hidden order | Trades without a side are labeled as hidden executions and their side is set to buy, following NASDAQ's documentation. |
| Cross trade | Type 6: cross trade | as this converter uses the mbo data, cross events should be identified from each instrument's statistics schema.  |

---

## 6. Special cases

- **Hidden executions.** NASDAQ reports matches against non-displayed orders without revealing the passive order, which is why these appear as Trade records with side None. After 2018, all these messages are assigned to buy-messages regardless of their execution side. They map to LOBSTER type 5.
- **Cross trades.** If no shares are matched during a cross event, Databento omits the Trade message (non-printable *Order Executed with Price*) and records as a bulk only in its statistics schema. Right now they are labeled as the hidden order (event 5) category and users should manually assign it's side or exclude it from output data using the statistics.
- **Trading halts.** None of the instruments used in this project had a trading halt, so no halt processing (LOBSTER type 7) is implemented.
---

## Warnings

**Memory usage.** To keep the converter fast, all events and order book snapshots are held in RAM during conversion. Memory use therefore grows with the instrument's activity and with the number of levels extracted, and it can become very high for liquid instruments or deep books. Check your available memory before running large files.

**Input requirements.** The converter works on a single-instrument local file. The file must contain the instrument's entire session, starting from its first Book Clear message, because the order book is rebuilt from that point. If the file starts later or contains more than one instrument, the reconstructed book will be wrong and the results will be invalid.
---

## 7. Output

The result is nanosecond-precision, exchange-time, post-event order book data. Each message row is paired with an order book snapshot taken immediately after that event, and the number of levels in each snapshot follows the level count you request.



---
