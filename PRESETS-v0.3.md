# Dante Director Routing Lab v0.3.1 — manual editor clearing and reverse presets

Experimental plugin: [DanteDirectorRouting.qplug](./DanteDirectorRouting.qplug) on the **development** branch. The `main` branch and original `.quc` are unchanged. v0.3.1 has not yet been runtime-tested in Q-SYS Designer.

## Editing presets

1. Connect to Dante Director, select the domain and refresh devices.
2. Select TX/RX devices/channels. **Add subscription** appends or replaces the assignment for that RX channel in the working list. **Add unsubscribe** adds an explicit clear instruction.
3. **Remove #** removes a selected working route. Choose the entry in the dropdown and check the number field, or enter its index manually. The number field was added because selection-to-removal was unreliable in v0.2.
4. **Clear editor** clears the complete working list without changing stored slots or live Dante routing.
5. Give a slot a name and click its **Store / Update** button. It overwrites that slot's content but **keeps the working list intact**, allowing it to be stored in another slot or used as a basis for a reverse preset. Click **Clear editor** explicitly when starting a new unrelated preset.
6. **Recall** submits the corresponding stored routes. Only listed receiver channels are affected. Save the Q-SYS design after storing or editing names; persistence through emulation restarts still needs testing.

## Reverse preset workflow

Suppose slot 1 contains:
- Device 1 channel 1 -> Device 2 RX channel 1
- Device 1 channel 2 -> Device 2 RX channel 2

Click **Reverse** next to slot 1. This **does not route anything immediately**: it replaces the working editor contents with two clear-subscription instructions targeting **Device 2 RX channels 1 and 2**. Enter a name such as *Disconnect Device 2*, and click **Store / Update** in **slot 2**. You can now recall slot 1 to subscribe or slot 2 to unsubscribe.

**Important:** Reverse means *unsubscribe the receiver channels that the original preset subscribed*. It is not a true rollback and cannot restore prior assignments automatically; if the source preset also includes CLEAR instructions, those are ignored because the original transmitter is unknown. Pressing Reverse discards any unsaved working-editor contents. Already-stored slots are not modified.

## External Q-SYS integration

`Slot1Recall` through `Slot6Recall` are trigger input pins; `Slot1Store` through `Slot6Store` are trigger input pins; `Slot1Status` through `Slot6Status` are output text feedback pins. Enable them in the plugin Control Pins properties and connect to other Q-SYS controls. **Store pins overwrite slots**; restrict to authorized integrators.

## Test sequence

1. Confirm v0.3 plugin loads and still connects.
2. Build two routes and store to slot 1. Verify the working list remains unchanged.
3. Click **Clear editor**, then build a different route and store to slot 2. Verify it contains *only* its own route.
4. Build two routes; remove one via dropdown or numeric index; verify remaining route.
5. Click Reverse next to slot 1. Verify two CLEAR instructions appear in the editor; store to slot 3.
6. Recall slots 1 and 3 using non-critical Dante channels and verify in Dante Controller.
7. Save, stop and restart Emulate. Verify names and stored routes persist before depending on them.

The API's accepted mutation and immediate subscription-name feedback do not prove audio is flowing. Check actual device and subscription status. Do not share design files containing a Director API key.
