# OB100
Calculates if Order Book of an exchange is working properly in accordance with volume and calculates the direction of market with the help of volume.
import socket
import time
import requests
from datetime import datetime, timedelta
from urllib.parse import urljoin


# ---------------------------------------------------------
# CLASS 1: TIME CHECKER
# ---------------------------------------------------------
class TimeChecker:
    def __init__(self):
        self.hours = ['{:02d}'.format(i) for i in range(24)]
        self.minutes = ['{:02d}'.format(i) for i in range(60)]
        self.seconds = ['{:02d}'.format(i) for i in range(60)]
    def should_run(self):
        now = datetime.now()
        h = now.strftime("%H")
        m = now.strftime("%M")
        s = now.strftime("%S")
        return h in self.hours and m in self.minutes and s in self.seconds


# ---------------------------------------------------------
# CLASS 2: SOCKET SERVER
# ---------------------------------------------------------
class DepthSocketServer:
    def __init__(self, host="192.168.1.4", port=34344):
        self.server = socket.socket()
        self.server.bind((host, port))
        self.server.listen(6)
    def send(self, message):
        conn, addr = self.server.accept()
        conn.send(str(message).encode("utf8"))
        time.sleep(0.0000001)


# ---------------------------------------------------------
# CLASS 3: BINANCE FETCHER
# ---------------------------------------------------------
class BinanceDepthFetcher:
    BASE_URL = "https://api.binance.com"
    def __init__(self, symbol="BTCUSDT"):
        self.symbol = symbol
    def fetch_depth(self):
        path = "/api/v1/depth"
        params = {"symbol": self.symbol, "limit": 100}
        url = urljoin(self.BASE_URL, path)
        response = requests.get(url, params=params)
        return response.json()


# ---------------------------------------------------------
# CLASS 4: ANALYZER
# ---------------------------------------------------------
class DepthAnalyzer:
    def analyze(self, depth_data):
        bids = depth_data['bids']
        asks = depth_data['asks']
        bid_prices = [float(entry[0]) for entry in bids]
        ask_prices = [float(entry[0]) for entry in asks]
        bid_qty = [float(entry[1]) for entry in bids]
        ask_qty = [float(entry[1]) for entry in asks]
        sum_bids = sum(bid_qty)
        sum_asks = sum(ask_qty)
        top_bid_price = bid_prices[0]
        bottom_bid_price = bid_prices[98]
        bottom_ask_price = ask_prices[98]
        t1 = sum_bids
        t2 = sum_asks
        t3 = t1 - t2
        t4 = t1 + t2
        t5 = t3 / t4  # main logic
        return {
            "top_price": top_bid_price,
            "t5": t5
        }


# ---------------------------------------------------------
# CLASS 5: MAIN CONTROLLER
# ---------------------------------------------------------
class DepthMonitor:
    def __init__(self):
        self.time_checker = TimeChecker()
        self.socket_server = DepthSocketServer()
        self.fetcher = BinanceDepthFetcher()
        self.analyzer = DepthAnalyzer()
    def run(self):
        while True:
            if self.time_checker.should_run():
                depth_data = self.fetcher.fetch_depth()
                result = self.analyzer.analyze(depth_data)
                price = result["top_price"]
                t5 = result["t5"]
                if t5 > 0.05:
                    direction = "increase"
                    print(price, "increase", "t5:", t5)
                    print("depth 100 socket is listening")
                    self.socket_server.send(price)
                    self.socket_server.send(t5)
                    self.socket_server.send(direction)
                elif t5 < -0.05:
                    direction = "decrease"
                    print(price, "decrease", "t5:", t5)
                    print("depth 100 socket is listening")
                    self.socket_server.send(price)
                    self.socket_server.send(t5)
                    self.socket_server.send(direction)
                else:
                    print(price, "tie")
            else:
                print("Fuck Off")
            time.sleep(0.2)


# ---------------------------------------------------------
# START PROGRAM
# ---------------------------------------------------------
if __name__ == "__main__":
    monitor = DepthMonitor()
    monitor.run()
