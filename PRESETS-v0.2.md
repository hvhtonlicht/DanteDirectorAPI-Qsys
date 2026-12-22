# Dante Director Routing Lab — v0.2 (experimental)

This is the standalone Q-SYS plugin in `DanteDirectorRouting.qplug` on the **development** branch. The original `DanteAPI.quc` and `main` branch have not been modified.

## Setup

1. Download the raw `DanteDirectorRouting.qplug` file from the development branch and install it in Q-SYS Designer. Close/restart Designer if it does not appear.
2. Run Emulate or deploy to a supported Core with HTTPS access to `https://api.director.dante.cloud/graphql`.
3. Enter a restricted Dante Director API key (do not upload a design containing credentials), click **Connect**, select your domain, and click **Refresh devices**.
4. Select TX/RX devices and channels. **Subscribe** or **Unsubscribe** applies a single change.
5. For a multi-route preset, choose each route and click **Add subscription** (or **Add unsubscribe**). Routes in the working list are **not applied** until recalled.

## Six slots

For each slot, enter a name and click **Store / Update**. This **replaces** the contents of that slot with a copy of the current working route list. Use **Recall N** to apply that slot's subscriptions. Recall does not clear unrelated receiver channels. Each slot contains an independent JSON list. Slots are limited to 512 instructions. Duplicate RX-channel assignments are rejected on recall. A named slot is not automatically re-stored after editing the working list: press **Store / Update** again.

**Persistence is not yet validated across Q-SYS Designer Emulate / Core restarts.** Slot name and JSON content are held in plugin Text controls. Save the design after storing and test a stop/restart before relying on them operationally. Keep backups. Presets should be re-verified after a deployment, device rename, or domain change.

## Integrating other Q-SYS modules

Open the plugin's **Control Pins** properties and expose any of:
- `Slot1Recall` … `Slot6Recall` — **input trigger pins** for a UCI button, logic component or Control Script. These call the same recall function as the GUI.
- `Slot1Store` … `Slot6Store` — **input trigger pins**. They overwrite preset contents with the current working list; do not expose them on end-user UCIs unless intentional.
- `Slot1Status` … `Slot6Status` — **output text pins** with a short result. Use these for UCI feedback/diagnostics.
- The legacy `Recall` input pin still applies the current working route list, not one of the six stored slots.

The status indicator reports request result and initial RX subscription-name matching after a two-second delay. It **does not certify established audio flow**. If the device is temporarily unreachable or a route is pending, refresh and check in Dante Controller.

## Test checklist

- Install plugin and ensure controls render correctly on Q-SYS Designer **9.13**.
- Recheck domain/device/channel discovery and single-route subscribe/unsubscribe.
- Add at least two routes, store in slot 1, change working list, store in slot 2.
- Recall slots 1 and 2 independently and verify in Dante Controller.
- Wire a Q-SYS trigger button into `Slot1Recall` and a Text control to `Slot1Status`.
- Save the Q-SYS design, stop Emulate, restart, and verify names and contents of all slots.
- Repeat on a physical Core before production use.

**Safety:** This is an unverified development build. Test with non-critical receivers only. The API key may be saved in design data; never commit/share it.
