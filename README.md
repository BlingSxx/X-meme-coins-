import requests
import time
from telegram import Bot
TOKEN = “7591618381:AAEYmiTCN-JyG_8yCqNpqjdihZqovLuhkmU”
CHAT_ID = “7178822461”
bot = Bot(token=TOKEN)
seen_pairs = set()
—————— CONFIG ——————
MIN_LIQ = 10000
MIN_VOL = 25000
MIN_SCORE = 6
—————— FETCH DATA ——————
def fetch_pairs():
url = “https://api.dexscreener.com/latest/dex/pairs”
try:
return requests.get(url).json().get(“pairs”, [])
except:
return []
—————— FILTERS ——————
def is_valid(pair):
try:
liq = pair[“liquidity”][“usd”]
vol = pair[“volume”][“h24”]
age = pair.get(“pairCreatedAt”, 0)

    if liq < MIN_LIQ:
        return False

    if vol < MIN_VOL:
        return False

    return True
except:
    return False


—————— ANTI RUG ——————
def rug_check(pair):
try:
txns = pair.get(“txns”, {})
buys = txns.get(“h24”, {}).get(“buys”, 0)
sells = txns.get(“h24”, {}).get(“sells”, 0)

    # Basic logic
    if buys < sells:
        return False

    return True
except:
    return False


—————— SCORING ——————
def score(pair):
score = 0

liq = pair["liquidity"]["usd"]
vol = pair["volume"]["h24"]

# Liquidity
if liq > 10000: score += 2
if liq > 20000: score += 1

# Volume
if vol > 25000: score += 2
if vol > 50000: score += 1

# Buy pressure
buys = pair.get("txns", {}).get("h24", {}).get("buys", 0)
sells = pair.get("txns", {}).get("h24", {}).get("sells", 0)

if buys > sells: score += 2

return score


—————— ALERT ——————
def send_alert(pair, score):
name = pair[“baseToken”][“name”]
chain = pair[“chainId”]
price = pair[“priceUsd”]
liq = pair[“liquidity”][“usd”]
vol = pair[“volume”][“h24”]
url = pair[“url”]

text = f"""


🚀 MEME COIN ALERT
Name: {name}
Chain: {chain}
💰 Price: ${price}
💧 Liquidity: ${liq:,.0f}
📊 Volume: ${vol:,.0f}
🔥 Score: {score}/10
🔗 Chart:
{url}
“””

bot.send_message(chat_id=CHAT_ID, text=text)


—————— MAIN LOOP ——————
def run():
while True:
pairs = fetch_pairs()

    for pair in pairs:
        addr = pair.get("pairAddress")

        if not addr or addr in seen_pairs:
            continue

        if not is_valid(pair):
            continue

        if not rug_check(pair):
            continue

        sc = score(pair)

        if sc >= MIN_SCORE:
            send_alert(pair, sc)
            seen_pairs.add(addr)

    time.sleep(30)


run()
