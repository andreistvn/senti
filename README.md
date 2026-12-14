# SentiNet — Agent Machine Setup

How to run SentiNet on an **agent machine** (the laptops being protected).

Setting up the **Relay Node** instead? See [`WINDOWS_RELAY_SETUP.md`](WINDOWS_RELAY_SETUP.md).
Running the full demo? See [`POC_DEMO_GUIDE.md`](POC_DEMO_GUIDE.md).

---

## Demo & User Guide

### 1. Tray App

A shield icon in your system tray (menu bar on macOS) that turns protection on or off,
opens the dashboard, and quits SentiNet. While it runs it also serves the local API on
`127.0.0.1:8770` that the Agent Dashboard reads.

<!-- TRAY APP VIDEO: paste GitHub video link here -->

### 2. SentiNet Agent

![SentiNet Agent dashboard walkthrough](docs/demo/02-agent-dashboard.gif)

<!-- AGENT VIDEO: paste GitHub-uploaded video link here -->

▶ Full-quality video: [`docs/demo/02-agent-dashboard.mp4`](docs/demo/02-agent-dashboard.mp4)

#### User guide

**What SentiNet does**

When you use shared Wi-Fi, someone on the same network can try to trick your laptop
into sending its traffic through their device. This is called ARP spoofing, or a
"man-in-the-middle" attack. SentiNet watches for this and blocks the attacker. It
works in three layers:

1. **Tier 1, the blacklist.** Devices already known to be attackers are blocked instantly.
2. **Tier 2, machine learning.** A trained model spots new attacks that aren't on the blacklist yet.
3. **Tier 3, Bayanihan sharing.** When one SentiNet computer catches an attacker, the
   relay warns every other SentiNet computer, so they block it too, even if they
   never saw the attack themselves.

**Starting and stopping SentiNet**

1. Ask whoever runs the relay for its IP address. The relay's start script prints the exact command.
2. Start SentiNet from the repo folder:
   - Windows: `launch_scripts\start_agent_node.bat <RELAY_IP>`. Windows asks for
     administrator permission, which SentiNet needs to watch network traffic. Click **Yes**.
   - macOS / Linux: `./launch_scripts/start_agent_node.sh <RELAY_IP>`. It asks for your password, for the same reason.
3. Wait for the summary. The dashboard opens at <http://localhost:5173>.
4. To stop everything, run `launch_scripts\stop_all.bat` (Windows) or `./launch_scripts/stop_all.sh` (macOS / Linux).
   Don't just close the windows.

**Turning protection on and off**

SentiNet doesn't watch the network until you turn protection on.

- Right-click the shield icon in the tray and click **Protection Active**. A check mark means it's on.
- To turn it off, click **Protection Active** again. You can also use the **Turn Off Protection** button on the dashboard.
- **Open Dashboard** in the same menu opens the dashboard in your browser.
- **Quit SentiNet** closes the tray icon.

**What each part of the dashboard means**

| Part | What it tells you |
|---|---|
| **Top bar** | This computer's IP address and MAC address (its hardware address). **User Guide** opens a built-in help page. If you see **SERVICE NOT RUNNING**, the tray app isn't running and the dashboard has no data to show. |
| **Protection Status** | **PROTECTED** means SentiNet is watching and blocking. **UNPROTECTED** means it's switched off. |
| **Relay Connection** | **RELAY: ONLINE** means you're linked to the relay and will receive warnings from other SentiNet computers. **OFFLINE** means you're only protected by your own computer. It also shows the Wi-Fi network name. |
| **Last Detected Threat** | The most recent attack that was blocked. It reads **NONE DETECTED** until one happens. |
| **CPU Load** | How much processor time SentiNet uses. **LOW IMPACT** means it isn't slowing your computer down. |
| **System RAM Usage** | How much of your computer's memory is in use, with the amount SentiNet itself uses underneath. |
| **Traffic Throughput** | Network address messages (ARP packets) SentiNet has checked. **Inspected** is everything it looked at, **Dropped** is what it blocked, and **Passed** is normal traffic that was let through. |
| **Detection Log** | A live list of detected attacks: the time, the attacker's MAC address, the attack type, the tier that caught it and the action taken. |
| **Tier-1 Blacklist** | Devices blocked on this computer. *Blocked* counts devices this computer caught. *Shared* counts reports this computer sent to the relay. |
| **ⓘ buttons** | Each panel has one. Click it for a short explanation of that panel. |

**What happens when an attack is detected**

1. SentiNet notices the suspicious messages and identifies the device sending them.
2. That device is blocked on your computer straight away. The **Dropped** count starts going up.
3. The attack appears in **Last Detected Threat** and the **Detection Log**, and the device is added to the **Tier-1 Blacklist**.
4. Your computer reports it to the relay. The relay records it and warns every other SentiNet computer, which blocks the same device.

You don't need to do anything. Just keep protection on.

**Troubleshooting**

| Problem | What to do |
|---|---|
| `ERROR: no relay address given.` | Add the relay's IP address after the command, for example `start_agent_node.bat 192.168.1.4`. |
| `ERROR: no tray-app virtualenv found` | Install the tray app's dependencies first. See *First-time install* below. |
| `ERROR: agent-dashboard\node_modules is missing.` | Run `npm install` inside `agent-dashboard`. |
| `ERROR: the agent daemon is not running.` | Administrator permission was refused, or packet capture failed. Run the script again and click **Yes**. The lines printed underneath show the exact reason. |
| `ERROR: the daemon is using the wrong relay address.` | An old copy is still running. Run `stop_all` and start again. |
| Dashboard says **SERVICE NOT RUNNING** | The tray app has stopped. Restart with `start_agent_node`. |
| **RELAY: OFFLINE** | Check that the relay IP is correct, that both machines are on the same network, and that port 8771 is open on the relay machine. |
| Traffic numbers stay at 0 | Make sure protection is on. A quiet network sends very few ARP messages, so low numbers are normal. |

### 3. SentiNet Admin

![SentiNet Admin dashboard walkthrough](docs/demo/03-admin-dashboard.gif)

<!-- ADMIN VIDEO: paste GitHub-uploaded video link here -->

▶ Full-quality video: [`docs/demo/03-admin-dashboard.mp4`](docs/demo/03-admin-dashboard.mp4)

The Admin Dashboard runs on the relay machine at <http://localhost:5175>. Start it with
`launch_scripts\start_relay_node.bat` (or `.sh`), then sign in with the demo administrator ID
shown in [`SETUP.md`](SETUP.md#credentials).

| Panel / tab | What it shows |
|---|---|
| **Agent Status Overview** | Every connected agent: its ID, name, IP, MAC, live CPU / RAM and protection state (for example **PROTECTED**). |
| **Live Intelligence Stream (Socket.io)** | Real-time messages from the relay as agents report attacks. |
| **Relay Telemetry** | The relay machine's own CPU and RAM use. |
| **Network Blacklist (Bayanihan)** | Attacker MACs shared with all agents, and how many agents received them. |
| **Blockchain Ledger (MultiChain)** | Block height, chain status, last sync and total incidents, plus one row per incident recorded on the MultiChain ledger. **Export CSV** downloads it. |
| **Analytics** | ARP traffic across all agents: current, normal, blocked, peak and average rates, a live chart, and per-agent totals. |
| **Detection Logs** | Every incident reported by agents, with a date-range filter and confidence. |
| **SOP** | Thesis measurements: system efficiency (CPU / RAM per scenario), detection performance (accuracy, detection rate, false-positive rate) and time-to-block. |
| **Reports** | Summary reports over a chosen date range. |
| **Logout** | Ends the admin session. |

---

## The short version

Everything below is automated. From the repo root:

**Windows** (Command Prompt, run as Administrator — Scapy needs it):

```bat
launch_scripts\start_agent_node.bat <RELAY_IP>
```

**macOS / Linux:**

```bash
./launch_scripts/start_agent_node.sh <RELAY_IP>
```

Replace `<RELAY_IP>` with the relay machine's LAN IP — its start script prints the
exact command to use. This starts the capture daemon, the tray app and the agent
dashboard together, then tells you if anything failed.

Stop everything with `launch_scripts\stop_all.bat` (or `./launch_scripts/stop_all.sh`).

> Running the whole system on one machine for testing? Use
> `launch_scripts\start_all.bat` / `./launch_scripts/start_all.sh` instead — it starts
> the relay and one agent locally.

---

## First-time install

The launch scripts expect dependencies to already be installed. Once per machine:

**Windows:**

```bat
cd senti\agent-dashboard
npm install

cd ..\tray-app
python -m venv venv
call venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

**macOS / Linux:**

```bash
cd senti/agent-dashboard
npm install

cd ../tray-app
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

> **The folder must be named `venv`, not `.venv`.** The launch scripts look for
> `tray-app/venv`; if they don't find it they fall back to your system Python, which
> won't have Scapy installed, and the daemon fails with a confusing import error.

---

## Running the pieces by hand

Only needed for debugging — `start_agent_node` does all of this for you.

| Component | Command | Notes |
|---|---|---|
| Capture daemon | `sudo venv/bin/python sentinet_daemon.py` (Windows: run `python sentinet_daemon.py` as Administrator) | Needs root/admin for raw packet capture |
| Tray app | `python sentinet_tray.py` | Serves the dashboard's local API on port 8770 |
| Agent dashboard | `npm run dev` in `agent-dashboard/` | Opens on port 5173 |

Point the daemon at a relay on another machine with an environment variable:

```bash
export SENTINET_RELAY_URL=http://192.168.1.50:8771   # Windows: set SENTINET_RELAY_URL=...
```

---

## After starting

Click the tray icon and **toggle protection ON** — the daemon doesn't capture until
you do. Then confirm this machine shows up in the relay's Admin Dashboard agent list.

The agent dashboard is at <http://localhost:5173>.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Traffic counters stuck at 0 | The daemon only sniffs ARP. A quiet network produces nothing — run the attack generator from `traffic-gen/`. |
| Agent missing from the Admin Dashboard | Wrong relay IP, port 8771 blocked by a firewall, or protection not toggled ON. Check `/tmp/sentinet_daemon.log` (macOS/Linux) or the daemon window (Windows). |
| `ModuleNotFoundError: scapy` | The venv is named `.venv` instead of `venv`, or wasn't activated. See the note above. |
| Dashboard loads but shows nothing | The tray app isn't running — it serves the API the dashboard reads. |
