# v0.4 — persistent preset storage (Q-SYS Designer / Core)

The six preset slots now use an **embedded Q-SYS Custom Controls component** named `PresetStorage` with 12 Text Edit fields. These retain values in the Q-SYS design state according to the Q-SYS developer documentation: https://help.qsys.com/DeveloperHelp/Content/Code_Examples/Storing_Secrets_in_Plugins.htm

- `PresetStorage["text.1"]` … `text.6`: slot names
- `PresetStorage["text.7"]` … `text.12`: stored JSON routing instructions for slots 1 … 6
- The slot UI and their recall/status control pin names remain unchanged.
- **Store/Update** copies working routes to the named persistent slot and **clears the working editor**, as in v0.3.
- **Reverse** builds unsubscribe routes in the editor; it does not change any live subscription until recalled.
- Editing a slot name writes directly to the persistent name field.

## Installation / essential migration note

1. **Back up your current .qsys design.** If previous presets are still visible during the current Emulate session, copy or record their routing instructions before stopping emulation. Data already lost on restart cannot be recovered by the new plugin.
2. Install the latest `DanteDirectorRouting.qplug` from the development branch.
3. **Delete the old plugin instance and drag in a fresh v0.4 instance** on the schematic. The new `GetComponents()` embedded storage is compiled when the instance is created; simply swapping the file may not add storage to an existing instance. Reconnect any external Q-SYS control pins.
4. Save the design (Ctrl+S) before testing. Enter the API key locally; keep the design private.
5. Connect, discover devices, add a couple of routes, then Store/Update into slot 1.
6. **Save the design again (Ctrl+S)**. Stop Emulate and start it again. The slot name and route count should be restored automatically. Recall should work after reconnecting and refreshing devices.
7. Save/close Q-SYS Designer, reopen the saved design and repeat. When using a physical Core, save/deploy the design and repeat after reboot.

Caution: This is a new development build without physical Q-SYS runtime testing. An embedded Text Edit control stores design state; changes made *during runtime* may require design-state synchronization / saving before they survive a full redeployment. Emulate and Core behavior should both be tested before using these presets in production. A future option is external JSON persistence to persistent storage managed by a companion service, if live changes must survive even a device power failure without any design save.

**Security:** A Director API key may remain in the design. Do not commit the design or a key to public GitHub.
