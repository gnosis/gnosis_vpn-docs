---
sidebar_position: 1
title: Common issues
hide_table_of_contents: true
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import {Issues, Issue} from '@site/src/components/Issues';

# Common issues

Find the problem that matches your symptoms and open it for the fix.

<Issues>

<Issue id="connected-but-no-internet" title="Connected, but no internet (or unstable)">

The VPN reports a connected state, but internet access is missing or drops in and out.

**Symptoms**

- The client status shows "Connected", but web browsers display timeout errors.
- Internet routing functions intermittently or drops completely every few minutes.
- IP verification websites (e.g. `ifconfig.me`, `icanhazip.com`) fail to load.

**Resolution steps: macOS and Linux with GUI**

1. **Switch exit nodes:** click the location dropdown and select an alternative node with the lowest available latency (ms).
2. **Verify your balance:** open **Settings → Usage**. Ensure your balance is sufficient; top up if it is depleted, as described in [Funding your account](../get-started/funding.md#topping-up-your-account).
3. **Hard restart:** completely terminate the application. Right-click the Gnosis VPN tray icon, select **Quit**, and relaunch the application.

**Resolution steps: Linux without GUI**

1. Check your node and wallet status by verifying your Safe and channel balances with your active exit node:
   ```
   gnosis_vpn-ctl balance
   ```
2. If your balance is sufficient, restart the background service to flush stuck routing tables:

   ```
   # Linux
   sudo systemctl restart gnosisvpn.service

   # macOS
   sudo launchctl kickstart -k system/com.gnosisvpn.gnosisvpnclient
   ```

</Issue>

<Issue id="blocked-while-disconnected" title="No internet while disconnected, or blocked">

The killswitch blocks all traffic outside the tunnel. After Connect it stays on until you click Disconnect, also through crashes, restarts and reboots, so a failed reconnect leaves you without internet instead of sending traffic outside the VPN.

**Symptoms**

- No internet, and the app shows **Blocked** or a banner that says internet is blocked.
- `gnosis_vpn-ctl status` prints a `Killswitch: blocked` line with a reason.

**What the reason means**

| `gnosis_vpn-ctl status`                                                | Meaning                                                                                                                                |
| ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `Killswitch: blocked by lockdown`                                      | Lockdown is on, so internet is blocked whenever you are not connected. The app shows **Lockdown-Mode is active**.                      |
| `Killswitch: blocked until the worker reconnects`                      | The client restarted while connected, for example after a crash, upgrade or reboot, and is reconnecting to your exit.                  |
| `Killswitch: blocked, <reason>`                                        | The client cannot start for your account, for example while your home folder is locked. It retries on its own once the cause is fixed. |
| `Killswitch: blocked, persisted state unreadable; disconnect lifts it` | The service cannot read or trust its saved killswitch state, so it blocks to be safe.                                                  |

**Resolution steps**

1. Disconnect, in the app or with:
   ```bash
   gnosis_vpn-ctl disconnect
   ```
   This lifts the block, unless lockdown is on.
2. If lockdown is on, internet stays blocked after Disconnect. Connect again, or switch off **Lockdown-Mode** in **Settings → General**, or run:
   ```bash
   gnosis_vpn-ctl killswitch --lockdown off
   ```
3. If the state is unreadable, the settings can't change until you disconnect. `gnosis_vpn-ctl killswitch` then prints `Killswitch settings unchanged: the service cannot trust its persisted state - disconnect to reset it`. Stopping or restarting the service keeps the block; Disconnect lifts it.

</Issue>

<Issue id="slow-handshake" title="Connecting takes over a minute or never completes">

The client hangs indefinitely in a "Connecting" state when attempting to establish a tunnel with an exit node.

**Symptoms**

- The interface or terminal status stays frozen in the connecting phase for over 1–2 minutes.
- Specific geographic locations fail to hand over traffic, while others connect instantly.
- Connection eventually succeeds, but only after an unacceptable delay.

**Resolution steps: macOS and Linux with GUI**

1. Open **Settings → Usage** to verify your balance.
2. Pick an alternate exit node with lower latency.
3. Restart the app via the tray icon menu if it remains frozen.

**Resolution steps: Linux without GUI**

1. Inspect the handshake state:
   ```
   gnosis_vpn-ctl status
   ```
2. Force a reconnection to a different node endpoint:
   ```
   gnosis_vpn-ctl connect --node <alternative_node_id>
   ```

</Issue>

<Issue id="app-scaling-linux" title="The app looks blurry or the wrong size when display scaling is enabled (Linux)">

The Gnosis VPN app is built on GTK3, which runs through the legacy X11 compatibility layer on Wayland. This can cause incorrect scaling when display scaling is set manually.

**Resolution steps**

Find the scaling option for legacy (X11) apps in your desktop environment's display settings and set it to **"Scaled by the system"**.

On KDE, this is typically found under **Display Configuration**:

![KDE legacy X11 app scaling setting](https://github.com/user-attachments/assets/1fa3e541-dbb8-45aa-bad8-7877d57a9a93)

</Issue>

<Issue id="titlebar-hairline-linux" title="A thin transparent line appears below the title bar on Linux">

On some Linux desktops, a 1-pixel fully transparent line can appear just below the window's title bar. It's easiest to notice when another window is directly behind Gnosis VPN, since whatever is behind shows through that single pixel row.

This happens because the app window doesn't set a custom title bar, so it uses your desktop's native GTK client-side decorations (CSD). GTK CSD windows get rounded corners and a drop shadow drawn by the compositor as an alpha-blended mask around the window. That mask's edge sits right at the boundary between the GTK-drawn title bar and the embedded WebKitGTK content area, and its antialiasing doesn't line up exactly with where the webview starts painting, leaving a single device pixel row with no opaque paint, so the compositor blends in whatever is behind the window.

This is a known class of rendering artifact with GTK CSD + WebKitGTK (and shows up in other Linux apps built the same way, including Electron/Chromium apps with rounded CSD corners). It's purely cosmetic and does not affect the VPN connection or app functionality.

**Resolution steps**

No action required. This is a cosmetic rendering artifact only. It doesn't affect the VPN connection or app functionality, and can be safely ignored.

</Issue>

<Issue id="critical-error-during-initialization" title="Gnosis VPN doesn't start after an update">

The client fails to start after an update and shows **Critical error during initialization**. This happens when you have used an earlier release of Gnosis VPN: the latest release runs on a different network, but your machine still holds the identity created on the old one. The safe belonging to that identity does not exist on the new network, so startup fails and retries in a loop.

**Symptoms**

- The app shows **Critical error during initialization**, with a construction or chain error mentioning the network endpoint.
- Syncing appears to resume on its own, then the same error returns shortly after.
- The service log repeats the same failure every 10 seconds:
  ```
  INFO  hopr_lib::builder: registering safe with this node safe_addr=<safe_address>
  ERROR hopr_lib::builder: safe registration failed safe_addr=<safe_address> error=safe registration error: safe <safe_address> does not exist
  WARN  hopr_chain_connector::connector: chain subscription stream ended, marking chain health as degraded
  ERROR gnosis_vpn_lib::hopr::api: error=Construction error: chain error: safe registration error: safe <safe_address> does not exist
  ERROR gnosis_vpn_lib::core: hopr runner failed to start - trying again in 10 seconds
  ```

**Resolution steps**

Resetting the client means moving your identity aside, which keeps it as a backup, and letting the client generate a new one on the current network. `<name>` is your account name on this computer and `<network>` is the network folder the client created.

:::warning

These steps set aside the identity the client is currently using. The renamed `<network>.reset-<timestamp>` folder is your backup: confirm it exists before starting the service again. The backup is what lets support restore your previous identity if it is ever needed.

:::

<Tabs groupId="operating-systems" queryString="os">
<TabItem value="macos" label="macOS">

1. Stop the service:
   ```bash
   sudo launchctl bootout system/com.gnosisvpn.gnosisvpnclient
   ```
2. Move your identity aside. This renames `networks/<network>` to `networks/<network>.reset-<timestamp>` in both your identity and safe folders, and moves any identity left over from a previous release aside as well:
   ```bash
   sudo gnosis_vpn-migrate start-clean --user <name>
   ```
3. Confirm the backup exists before continuing. The list should show `<network>.reset-<timestamp>` and no `<network>` folder:
   ```bash
   ls -la ~/Library/Application\ Support/GnosisVPN/networks/
   ```
   If `<network>` is still listed, rename it yourself, in both folders:
   ```bash
   mv ~/Library/Application\ Support/GnosisVPN/networks/<network> ~/Library/Application\ Support/GnosisVPN/networks/<network>.reset-<timestamp>
   ```
   ```bash
   mv ~/Library/Caches/GnosisVPN/networks/<network> ~/Library/Caches/GnosisVPN/networks/<network>.reset-<timestamp>
   ```
4. Start the service again:
   ```bash
   sudo launchctl bootstrap system /Library/LaunchDaemons/com.gnosisvpn.gnosisvpnclient.plist
   ```

</TabItem>
<TabItem value="debian" label="Debian / Ubuntu">

1. Stop the service:
   ```bash
   sudo systemctl stop gnosisvpn.service
   ```
2. Move your identity aside. This renames `networks/<network>` to `networks/<network>.reset-<timestamp>` in both your identity and safe folders, and moves any identity left over from a previous release aside as well:
   ```bash
   sudo gnosis_vpn-migrate start-clean --user <name>
   ```
3. Confirm the backup exists before continuing. The list should show `<network>.reset-<timestamp>` and no `<network>` folder:
   ```bash
   ls -la ~/.local/share/gnosisvpn/networks/
   ```
   If `<network>` is still listed, rename it yourself, in both folders:
   ```bash
   mv ~/.local/share/gnosisvpn/networks/<network> ~/.local/share/gnosisvpn/networks/<network>.reset-<timestamp>
   ```
   ```bash
   mv ~/.cache/gnosisvpn/networks/<network> ~/.cache/gnosisvpn/networks/<network>.reset-<timestamp>
   ```
4. Start the service again:
   ```bash
   sudo systemctl start gnosisvpn.service
   ```

</TabItem>
</Tabs>

The client generates a new identity on the current network at the next start. This is a fresh account, so you need to fund it before you can connect. See [Funding your account](../get-started/funding.md).

</Issue>

<Issue id="identity-not-migrated" title="My account is missing after upgrading from an earlier release">

Earlier releases kept one identity for the whole computer. On upgrade, the installer moves it to the user logged in at the screen (on Linux the desktop session, on macOS the console user). If nobody was logged in, the move is deferred: the previous identity stays in its old location, locked to root.

**Symptoms**

- After the upgrade, the client shows a new, unfunded account instead of your previous one.
- The app shows **Gnosis VPN service is not running** and lists `gnosis_vpn-migrate` commands instead of a Start button.
- The installer output says `Migrate it later with: sudo gnosis_vpn-migrate identity --user <name> --replace`.

**Resolution steps**

`<name>` is the account on this computer that should own the previous identity. `--replace` moves any identity that account already has to `networks/<network>.replaced-<timestamp>`, so nothing is deleted. Without it, the command stops with exit code 75 when the account already has a different identity.

<Tabs groupId="operating-systems" queryString="os">
<TabItem value="macos" label="macOS">

1. Stop the service:
   ```bash
   sudo launchctl bootout system/com.gnosisvpn.gnosisvpnclient
   ```
2. Move the previous identity to your account:
   ```bash
   sudo gnosis_vpn-migrate identity --user <name> --replace
   ```
3. Start the service again. The first command re-enables it in case the installer left it disabled:
   ```bash
   sudo launchctl enable system/com.gnosisvpn.gnosisvpnclient
   ```
   ```bash
   sudo launchctl bootstrap system /Library/LaunchDaemons/com.gnosisvpn.gnosisvpnclient.plist
   ```

The migration log is `/Library/Logs/GnosisVPN/installer/migrate.log`.

</TabItem>
<TabItem value="debian" label="Debian / Ubuntu">

1. Stop the service:
   ```bash
   sudo systemctl stop gnosisvpn.service
   ```
2. Move the previous identity to your account:
   ```bash
   sudo gnosis_vpn-migrate identity --user <name> --replace
   ```
3. Enable and start the service again, in case the installer left it disabled:
   ```bash
   sudo systemctl enable --now gnosisvpn
   ```

The migration log is `/var/log/gnosisvpn/migrate.log`.

</TabItem>
</Tabs>

</Issue>

<Issue id="in-use-by-another-user" title="The VPN is in use by another user">

Only one user at a time can run the VPN on a computer. While another user has the client running, you can't start or control it.

**Symptoms**

- The app shows **The VPN is in use by another user on this computer**.
- `gnosis_vpn-ctl` prints `Worker client is in use by another user of this machine - wait until they stop it`.
- `gnosis_vpn-ctl ping` and `gnosis_vpn-ctl info` still work.

**Resolution steps**

Wait until the other user stops the client, then start it from your own account. Start it as yourself, not with `sudo`: the client always runs as the user who starts it, and root can't own it.

To start it from a terminal, `<keep-alive>` is how long the client keeps running without receiving a command:

```bash
gnosis_vpn-ctl start-client <keep-alive>
```

</Issue>

<Issue id="dns-not-diverted" title="Connecting fails with “refusing to connect without DNS diversion”">

The client could not point your system's DNS at the tunnel. It refuses to connect instead of sending your DNS queries outside the VPN.

**Symptoms**

- Connecting fails right after the tunnel is set up, for every exit node.
- The service log has an error line `refusing to connect without DNS diversion`, followed by `DNS not diverted:` and the reason each method failed.

**Resolution steps: Linux**

1. Find the reason in the service log. The error line only summarizes each failure; the warnings just before it carry the system error:
   ```bash
   sudo grep -B 10 "refusing to connect without DNS diversion" /var/log/gnosisvpn/gnosisvpn.log | tail -n 11
   ```
2. If those warnings mention `Read-only file system`, a drop-in may have narrowed the service's writable paths. The service needs `/etc` and `/run/resolvconf` writable. Check with:
   ```bash
   systemctl show gnosisvpn -p ReadWritePaths
   ```
   If either is missing, find the drop-in that sets `ReadWritePaths`, `ReadOnlyPaths` or `ProtectSystem` with `systemctl cat gnosisvpn`, remove that setting or the whole drop-in, then reload and restart:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart gnosisvpn
   ```
3. If `/etc/resolv.conf` is managed by a tool other than systemd-resolved, resolvconf or NetworkManager, report it as described below, with the log attached.

</Issue>
</Issues>

## Still not working?

If the steps above don't resolve it, attach your client logs to your support ticket. See [Finding your logs](./logs.md) and [Reporting issues](../reporting/reporting-issues.md).
