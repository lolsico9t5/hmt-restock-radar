# HMT Restock Radar

HMT Restock Radar checks the HMT Watches homepage and premium watches page for changes in availability. Keep the dashboard open and it sounds an alarm when a tracked watch comes back in stock or a newly discovered watch is already available. Click the watch image to open its listing on HMT. [HMT Watches](https://www.hmtwatches.in/) · [Premium watches](https://www.hmtwatches.in/hmt_premium_watches)

## Run locally

You'll need Python 3 with `pip` and `venv`, a browser, and an internet connection. Clone the repository, or download and extract the ZIP from GitHub.

```sh
git clone https://github.com/lolsico9t5/hmt-restock-radar.git
cd hmt-restock-radar
```

From the project folder, run the commands for your platform.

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

Keep the terminal open and visit [the local dashboard](http://localhost:8765). For later runs, use the last command in your platform's block. Press `Ctrl+C` in the terminal to shut down the server.

## Start tracking

1. Choose a scan interval of 1, 3, 5, 10, or 30 minutes. The default is 5 minutes.
2. Click **Start Tracking**. The first scan begins immediately and the **NEXT** countdown shows when the following scan is due. This click also enables audio for restock alerts.
3. Use **Refresh** for an immediate check. Search by model name or select **In Stock** or **Out of Stock** to narrow the list. These controls filter the display. Alerts still cover every watch the scanner finds.
4. When an alert appears, click a watch image to check availability on HMT. Select **Dismiss Alarm** to silence the repeating tone.

Keep the tab open while monitoring. To change how often the radar checks, click **Stop**, choose the new interval, then click **Start Tracking**.

## Understanding the results

The browser reads the product cards on the two listing pages, matches watches by image filename, and checks each card for the words “out of stock.” It compares the result with the watch's saved status. **Restocked** counts distinct watches that triggered an alert since the page was opened.

The dashboard starts with a bundled inventory and saves updates in the browser's local storage. A watch missing from a later scan keeps its last known status. The **Last** timestamp records the latest scan attempt, including failed attempts.

If you see **live refresh failed**, the dashboard is showing saved data. Check that the local server is running and that HMT opens in your browser, then select **Refresh**. The dashboard tries public proxy services if its local request fails. Changes to HMT's listing layout can also prevent it from reading the product cards.
