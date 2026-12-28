![Babelfish Config Studio for Model 42 by Optimized Media Group](assets/babelfish.svg)

**Configure your Babelfish Model 42 and its connected devices.** Link a mic tally to an on-air light or route a satellite receiver’s cue to station automation.

[![Download Babelfish Config Studio for Windows (EXE)](assets/download.svg)](https://raw.githubusercontent.com/optimized-media-group/babelfish-configurator-ui/main/BabelfishConfigStudio.exe) [![Download the Babelfish Manual (PDF)](assets/manual.svg)](https://raw.githubusercontent.com/optimized-media-group/babelfish-configurator-ui/main/Babelfish-Config-Studio-Manual.pdf)

[Windows app](https://raw.githubusercontent.com/optimized-media-group/babelfish-configurator-ui/main/BabelfishConfigStudio.exe) · [PDF manual](https://raw.githubusercontent.com/optimized-media-group/babelfish-configurator-ui/main/Babelfish-Config-Studio-Manual.pdf) · [Online guide](GUIDE.md)

Open **BabelfishConfigStudio.exe** to start the configurator. If your Model 42 is already on the same network as your computer, select **Discover** and choose your unit.

## Connect a new Model 42

1. **Connect by Ethernet.** Plug the Model 42 into your computer’s Ethernet port or connect both to the same switch. A new Model 42 uses `192.168.42.42`.
2. **Set a temporary address on your computer.** Note your current Ethernet settings so you can restore them later. Use an unused address such as `192.168.42.44`, set the subnet mask to `255.255.255.0` and leave the gateway blank.
3. **Open Config Studio.** Select **New unit?** to fill in `192.168.42.42`, then **Connect & Load**. On firmware 1.22 or later, set a web password when prompted and keep it somewhere safe.
4. **Choose the station network settings.** In **Network & Global**, give the Model 42 a static address on your network or clear the Ethernet fields for DHCP. If you use DHCP, reserve an address for the unit so it stays easy to find.
5. **Save and reconnect.** Select **Save to unit**, then **Restart unit**. Restore your computer’s Ethernet settings, connect both devices to the station network and use **Discover** to find the Model 42 at its new address.

**Using Wi-Fi?** Enter the network name and password in **Network & Global** before saving. The Model 42 supports **2.4 GHz Wi-Fi** only.

## Backups and password recovery

Use **Download backup** before changing an existing configuration. A factory reset erases the configuration.

- **Firmware 1.27 and later.** A factory reset also clears the web password.
- **Firmware 1.22–1.24.** Only the USB serial console can clear a lost password. We recommend updating these units to 1.27 or later while you still have the password.

See [backup, restart and factory reset instructions](GUIDE.md#9--discover-backup-restart--factory-reset) in the full guide, also available in Config Studio.

---

For help with Babelfish, email Optimized Media Group at [info@optimizedmedia.net](mailto:info@optimizedmedia.net).
