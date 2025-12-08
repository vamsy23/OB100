# OB100 - Depth-Imbalance Signal Engine

Calculates if Order Book of an exchange is working properly in accordance with volume and calculates the direction of market with the help of volume.

1. Purpose: DISE computes real-time order-book imbalance from Binance depth-100 snapshots and emits directional signals over TCP for downstream trading systems.

2. System Pipeline
TimeChecker → DepthFetcher → DepthAnalyzer → Classifier → SocketServer → Consumers

3. Data Specification
3.1 Source: GET /api/v1/depth?symbol=BTCUSDT&limit=100

3.2 Structure:
  1. 100 bids: [price, qty].
  2. 100 asks: [price, qty]
  3. Polling: 200 ms

4. Computation Model
Given bid quantities B_i and ask quantities A_i:
  t1 = Σ B_i
  t2 = Σ A_i
  t3 = t1 - t2
  t4 = t1 + t2
  t5 = t3 / t4        # Imbalance
  price = best_bid
Classification:
  t5 > +0.05 → increase
  t5 < -0.05 → decrease
  else → tie

6. Output Protocol:
  Transport: TCP
  Encoding: UTF-8 strings
  Packets (sent in order):
  Top bid price
  Imbalance t5
  Direction (increase | decrease | tie)

Example:

42957.20
0.08134
increase

7. Runtime Behavior:
  Loop executes every 0.2s
  No retries; failures skip cycle
  Independent TCP write per message
  Single-threaded, low CPU load

8. Requirements:
  Python 3.9+
  Stable REST latency
  Open TCP port (default 34344)

9. Compliance

DISE does not place orders; produces analytics only.
Downstream consumers must apply risk controls and throttles.
