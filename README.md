# HMT Restock Radar

## HMT collectors: keep an eye on restocks

Watching for your next HMT? **HMT Restock Radar** checks HMT Watches listings for stock changes and alerts you with a sound while the dashboard is open. Use it to spot a possible restock, then open the listing on HMT and confirm availability there.

**Open source · Free to run locally · No account required**

[HMT Watches](https://www.hmtwatches.in/) · [Premium watches](https://www.hmtwatches.in/hmt_premium_watches) · [Get the app](https://github.com/lolsico9t5/hmt-restock-radar)

> This is an independent community project, not an official HMT service. It does not reserve or buy watches. Stock can change quickly, so always confirm on HMT.

### Share with your watch group

Copy this message into WhatsApp:

```text
HMT watch collectors ⌚

Want to catch a restock? HMT Restock Radar checks HMT's watch listings and plays an alert when a watch appears to come back in stock.

It's free and open source. You'll need a computer to run it locally; setup takes a few minutes:
https://github.com/lolsico9t5/hmt-restock-radar

Please confirm stock on HMT before ordering. This is a community tool, not an official HMT service.
```

## What it does

- Checks the HMT Watches homepage and Premium Watches listing.
- Scans immediately when you start, then repeats at your chosen interval.
- Plays a repeating sound when a watch changes from out of stock to in stock, or when a newly found watch appears in stock.
- Lets you search and filter the list, and open a watch listing on HMT.
- Saves the latest inventory in your browser, so it can show saved results if a live check fails.

## Run it on your computer

You need Python 3, a web browser, and an internet connection. The first run installs the small `requests` dependency.

Clone the repository:

```sh
git clone https://github.com/lolsico9t5/hmt-restock-radar.git
cd hmt-restock-radar
```

Start the local server:

**Windows (PowerShell)**

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python -m pip install requests
.\.venv\Scripts\python hmt_proxy.py
```

**macOS or Linux**

```sh
python3 -m venv .venv
.venv/bin/python -m pip install requests
.venv/bin/python hmt_proxy.py
```

Keep the terminal window open and visit **[http://localhost:8765](http://localhost:8765)** in your browser. To stop the server, press `Ctrl+C`. On later runs, open the project folder and run the final command for your platform again.

## Start watching

1. Choose a check interval: 1, 3, 5, 10, or 30 minutes. The default is 5 minutes.
2. Click **Start Tracking**. The first scan starts immediately. Starting also enables sound alerts in the browser.
3. Keep the dashboard tab open. Use **Refresh** for an immediate scan, or search and filter the list. Filters only change what is displayed; alerts still cover all watches the scanner finds.
4. When you hear an alert, click the watch image to open its HMT listing and check whether it is still available. Click **Dismiss Alarm** to silence the repeating sound.
5. To change the interval, click **Stop**, select another interval, then click **Start Tracking**.

## What to know

- The radar checks the two HMT listing pages above. It reads each product card's “out of stock” text and identifies watches by image filename. If HMT changes its page layout, scanning may stop working until the app is updated.
- **Restocked** counts distinct watches that triggered an alert since you opened the dashboard.
- Inventory updates are stored in this browser's local storage. A watch missing from a scan keeps its previous saved status. **Last** shows the latest scan attempt, including failed attempts.
- If you see **live refresh failed**, the dashboard is showing saved data. Make sure the local server is running and HMT opens in your browser, then try **Refresh**. The app tries public proxy services if its local request fails.
- The dashboard runs on your computer. It does not send WhatsApp, email, or background notifications; keep the browser tab open to hear alerts.

## Project

[View the source and report an issue](https://github.com/lolsico9t5/hmt-restock-radar)
