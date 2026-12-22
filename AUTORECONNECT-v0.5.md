# v0.5 — automatic Director reconnection and domain restoration

**Experimental** standalone Q-SYS plugin on the development branch: [DanteDirectorRouting.qplug](./DanteDirectorRouting.qplug).

## What happens at startup

- The six preset slots, including the names and routing instructions, are read from embedded Custom Controls as before.
- The plugin reads the saved **domain ID** and **API key** from two additional embedded storage controls, then tries to connect on startup.
- If the saved domain is returned by Director, it is selected automatically and the device/channel list is refreshed.
- If there is exactly **one** available domain and none was saved, it is selected automatically.
- If there are multiple domains and none was saved (or the previously saved one is no longer available), select a domain once. Selection automatically refreshes devices; the selected domain is saved for future starts.
- Temporary connection/discovery errors cause a bounded backoff reconnect, beginning at five seconds and capped at 60 seconds. A successful discovery resets the backoff.
- A 60-second periodic device refresh keeps the state current while connected.
- The **ConnectionStatus** text field shows Connecting, Discovering, Ready, Offline / retry, and missing-credential states.
- **No preset is recalled automatically.** Stored routing remains untouched until an operator or external Q-SYS control invokes Recall.

## Installing / preserving your six presets

**Back up your current .qsys design and record/export existing preset route lists.**

v0.5 increases the embedded Custom Controls group from 12 to 14 storage fields. Q-SYS may not rebuild this embedded component within an existing plugin instance simply because a newer file was installed. If you reuse the existing instance and it errors on `text.13` or `text.14`, use a fresh v0.5 instance; **this does not automatically transfer the original instance's stored presets or credentials**.

For safest testing, keep the old v0.4 instance and add a separate v0.5 instance in a copied test design. Recreate one test preset, then validate. Do not delete the old instance until you have migrated the needed presets.

### Initial setup

1. Install the new plugin, add a fresh v0.5 instance, and enter a restricted API key.
2. Select your domain. Device discovery begins automatically.
3. Save the private Q-SYS design so embedded storage values are captured in design state. Test an Emulate stop/start and a full design reopen.
4. Trigger your preset through its existing Recall button or `SlotNRecall` control pin. The plugin will not automatically change subscriptions during startup.

### Security note

The key is stored in a hidden embedded control in the Q-SYS design state and masked in the text entry display. **This is obfuscation, not encryption or a secure credential vault.** Limit permissions to the design, use a dedicated restricted API key, and never publish a design or logs containing credentials.

### Troubleshooting

- **API key needed:** Enter the key once; the plugin should then attempt connection automatically.
- **Connected / select domain:** The account has more than one domain and no valid saved selection.
- **Offline / retry:** Check HTTPS, API key permissions and Director availability; the plugin retries automatically.
- **Ready:** The correct domain and current device list have been retrieved; recall pins are enabled by the existing routing validation logic.
- **Presets visible but cannot recall:** Wait for Ready or press Refresh devices to force discovery.

**Status:** Source update committed, but Q-SYS Designer 9.13 and Core runtime testing are still needed.
