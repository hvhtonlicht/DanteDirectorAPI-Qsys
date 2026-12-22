# Project handoff — Dante Director Routing Lab for Q-SYS

**Last reviewed:** 2026-12-22  
**Owner's fork:** https://github.com/hvhtonlicht/DanteDirectorAPI-Qsys  
**Upstream:** https://github.com/patrickgilsf/DanteDirectorAPI-Qsys  
**Active development branch:** `development`  
**Stable/upstream snapshot branch:** `main` (original Patrick Gilligan files; not the new plugin)  
**Current development plugin:** **v0.5.0.0**, `DanteDirectorRouting.qplug`  
**Project stage:** experimental prototype, **not production-qualified**  
**Target used in testing:** Q-SYS Designer **9.13**, Emulate mode; physical Q-SYS Core testing remains outstanding.

> **Critical status distinction:** The user reported that the earlier plugin connected, read devices, changed subscriptions, and that six-slot presets and Reverse worked in Emulate. Presets were subsequently found to survive an Emulate restart after reconnecting, selecting the domain, and refreshing devices. **v0.5 automatic reconnect has been committed but has not been reported tested by the user.** Do not label v0.5 as validated.

## 1. Objective and scope

Build a standalone Q-SYS plugin to manage **Dante Director** remotely through its HTTPS GraphQL API. Provide individual Dante subscription changes and operator-recallable selective routing presets, with external Q-SYS control pins for integration into UCIs, room logic, and other control modules. Long-term scope may include channel-range routing, capture/edit of live routing, stronger monitoring, and a production-hardened plugin.

**Management versus media:** The plugin sends cloud management/control requests. Dante audio remains between Dante network endpoints; Q-SYS is not a media proxy merely because it controls a subscription.

**Current intentional behavior:** No automatic preset recall at startup. Restoring connection/device discovery never itself changes subscriptions. Presets operate only on receiver channels explicitly listed (selective presets).

## 2. Source-of-truth files

| Path | Purpose | Status |
| --- | --- | --- |
| [DanteDirectorRouting.qplug](./DanteDirectorRouting.qplug) | **The integrated standalone Q-SYS plugin**: UI, GraphQL client, subscription mutations, six preset slots, storage, v0.5 reconnect | **Primary active code** |
| [lua/DanteRouting.lua](./lua/DanteRouting.lua) | Earlier experimental Lua routing module; useful reference, **not automatically included in the .qplug** | Not the source for current running plugin |
| [lua/Dante.lua](./lua/Dante.lua) | Original upstream API explorer Lua script | Historical |
| [DanteAPI.quc](./DanteAPI.quc) | Original upstream Q-SYS User Component (binary) | Historical / reference, **not updated by new plugin work** |
| [readme.md](./readme.md) | Upstream readme for original .quc and optional Node.js deployment script | Does **not** document the current plugin |
| [PRESETS-v0.2.md](./PRESETS-v0.2.md) | Early six-slot presets and control pins | Historical |
| [PRESETS-v0.3.md](./PRESETS-v0.3.md) | Clear-on-store, numbered removal, Reverse | Current behavior, but historical version |
| [PERSISTENCE-v0.4.md](./PERSISTENCE-v0.4.md) | Embedded Custom Controls for names/preset JSON | Current storage foundations |
| [AUTORECONNECT-v0.5.md](./AUTORECONNECT-v0.5.md) | Auto-connect, remembered domain, device refresh, migration cautions | Current design intent |
| [LICENSE](./LICENSE) | MIT license, copyright 2024 Patrick Gilligan | Retain attribution and notice |
| `src/`, `ide-importer-module/`, `app.js` | Optional upstream Node.js -> Q-SYS deployment tooling | Not needed to install/run .qplug |

The .qplug is a Lua-text plugin file (not a compiled binary and not a `.quc`). Use GitHub's file history or commit SHA to pin exact versions. There are currently **no version tags or GitHub Releases** for the developed plugin.

## 3. Architecture and data flow

```text
Q-SYS UCI / external logic / input control pins
          |
          v
DanteDirectorRouting.qplug (Q-SYS Designer or physical Core)
  - plugin UI + single subscription controls
  - working route editor + six named slots
  - embedded Custom Controls state ("PresetStorage")
  - HttpClient.Upload -> GraphQL
  - reconnect and periodic-refresh timers (v0.5)
          |
          | HTTPS POST; Authorization: <Director API key>
          v
https://api.director.dante.cloud/graphql
          |
          v
Dante Director domain -> device discovery / subscription configuration
          |
          v
Dante RX/TX endpoints exchange media on their Dante network
```

**Read flow:** API key -> GraphQL `domains {id name}` -> select domain -> `domain(id) {devices {...txChannels {...} rxChannels {...}}}` -> render dropdowns/status. v0.5 attempts this sequence automatically at startup with the last saved domain.

**Write flow:** Select TX device/channel and RX device/channel -> `DeviceRxChannelsSubscriptionSet` mutation -> device-grouped updates -> fetch receiver data after a short delay -> report matching subscription names / request outcome. There is **no claim of guaranteed instant audio establishment**.

GraphQL mutation in the plugin:

```graphql
mutation DeviceRxChannelsSubscriptionSet(
  $input: DeviceRxChannelsSubscriptionSetInput!
) {
  DeviceRxChannelsSubscriptionSet(input: $input) { ok }
}
```

Each RX device is addressed using `deviceId`; receiver channels use `rxChannelIndex`. Transmitter association uses `subscribedDevice` and `subscribedChannel` strings. An empty string for **both** transmitter fields is used to clear a subscription. These calls were tested successfully in the user's test environment on an earlier version; revalidate after any API schema changes.

**Example route object** (placeholder identities):

```json
{
  "domainId": "DOMAIN_ID",
  "deviceId": "RX_DEVICE_ID",
  "receiver": "Receiver Device Name",
  "rxChannelIndex": 1,
  "subscribedDevice": "Transmitter Device Name",
  "subscribedChannel": "TX Channel 1"
}
```

An unsubscribe route has `subscribedDevice: ""` and `subscribedChannel: ""`. No real credentials or device identifiers should be committed to this public repository.

## 4. UI / operator behavior

**Discovery:** `APIKey`, `Connect`, `Domain`, `Discover` (Refresh devices), `ConnectionStatus` (v0.5), `Feedback`, TX/RX device and channel dropdowns, and `Current` subscription display.

**Single channel:** `Subscribe` assigns the selected TX channel to RX channel; `Unsubscribe` clears the selected RX channel.

**Working editor (not a saved slot):**
- `AddRoute`: append a subscription; for an already-listed RX channel in this working list, replace its previous instruction.
- `AddClear`: add an unsubscribe instruction for the selected RX channel.
- `RouteList`: list current working instructions.
- `RouteToRemove` + `RemoveRoute`: remove a numbered instruction; v0.3 added manual index entry because dropdown-selection removal was unreliable.
- `ClearWorking`: explicitly discard working instructions; does not change stored slots or live Dante routing.
- Legacy `Recall`: **apply the working list**, not one of the stored six slots.

**Six independent slots:** Each `Slot1`–`Slot6` has Name, Store/Update, Recall, Reverse and Status. A slot may store a selective list of multiple routes, up to 512 instructions. On **Store/Update**, the slot is overwritten and the **working editor is automatically cleared** (the user explicitly chose to restore this behavior after trying the manual-clear variant). A stored slot is not rewritten merely by changing the working list. To update a slot, build the full desired working list and Store/Update it.

**Reverse** reads an **already saved slot** and puts corresponding **unsubscribe/clear** instructions for its subscribed RX channels into the working editor. It **does not execute routing** or overwrite another slot until the operator explicitly stores or recalls. This is a disconnect preset generator, **not full rollback**: it cannot restore whatever subscriptions preceded the original preset and ignores already-clear instructions.

### Example workflow

1. Add TX 1 -> RX 1 and TX 2 -> RX 2 in the working editor.
2. Store in Slot 1, e.g. "Connect"; the editor clears.
3. Click **Reverse** on Slot 1; the editor now contains two unsubscribe instructions.
4. Store those in Slot 2, e.g. "Disconnect"; the editor clears.
5. Recall Slot 1 to connect, Slot 2 to disconnect, using the GUI or external control pins.

## 5. Q-SYS external controls

The plugin declares:
- `Slot1Recall` … `Slot6Recall`: **input trigger pins**; recall stored slots.
- `Slot1Store` … `Slot6Store`: **input trigger pins**; overwrite stored slots with current working list. Do not expose to ordinary end users unintentionally.
- `Slot1Status` … `Slot6Status`: **output text pins** with reported result / stored route count.
- `Recall`: existing **input trigger** applying the current working editor only.

Enable pins in the plugin's **Control Pins** properties, and connect external logic, UCIs or control scripts. Slot names, stored JSON and domain controls are not all externally exposed. There are not yet dedicated Boolean **Ready/Busy/Successful** pins; status is mostly textual. Do not interpret text reporting "Verified" as proof of end-to-end audio transmission.

## 6. Persistence mechanism and upgrade compatibility

v0.4 introduced `GetComponents()` with an embedded Q-SYS `custom_controls` component named `PresetStorage`. v0.5 extends it to **14 text fields**:

| Embedded field | Stored value |
| --- | --- |
| `text.1` – `text.6` | Six slot names |
| `text.7` – `text.12` | JSON arrays for corresponding six slot route lists |
| `text.13` | Last-selected **domain ID** (v0.5) |
| `text.14` | Director API key (v0.5) |

Runtime tables (`routes`, `slots`, `devices`, etc.) are rebuilt. Embedded controls provide the storage mechanism; the state of a running Core after loss of power and re-deployment has **not** been verified. In an earlier Emulate test the user discovered the presets could be recalled after reconnecting and refreshing devices; the initial apparent loss was the lack of refreshed device/domain context.

**Upgrade warning:** Existing plugin instances may not receive the new embedded component schema when the `.qplug` file is replaced. v0.5 expects `text.13` and `text.14`; do **not** delete a working old instance containing presets until the data have been captured or migrated. Prefer backing up the design, adding a separate new instance for tests, then reconnecting pins and recreating/migrating slot data as necessary.

## 7. v0.5 startup and reconnection behavior — implemented, not yet validated

v0.5 adds an automatic startup sequence:
1. Read stored API key and preferred domain ID.
2. After startup, request the available domains.
3. If saved domain is returned, select it; if no domain saved and exactly one exists, select it.
4. Automatically discover devices/channels.
5. Mark text status `Ready` after discovery; enable existing routing validation to pass.
6. On request/discovery failure, schedule reconnect with a 5-second initial delay, doubling to a 60-second ceiling.
7. Refresh device list every 60 seconds while Ready.
8. Never auto-recall a preset.

**If several domains exist and none is saved**, manually select one once. A missing former domain is not replaced silently with another. Manual `Connect` and `Refresh devices` remain available.

**Code-review points to address:** The v0.5 key is masked in `APIKey` UI, but **stored unencrypted** in the embedded design data; masking does not protect the data. Verify Q-SYS 9.13 availability and runtime semantics of `Timer.New`, `Timer.CallAfter`, embedded controls on upgraded instances, `ComboBox` handlers and `Control Pins`. Verify pending callbacks after changing a key or domain, and ensure the `busy` flag cannot remain stuck after a dropped callback. Timed reconnect does not necessarily mean every API/GraphQL error is transient; improve error classification for invalid keys.

## 8. Version history (from GitHub commits)

| Version | Commit(s) | Change and status |
| --- | --- | --- |
| Upstream baseline | `47f6cf70` | Patrick Gilligan's original .quc API explorer on `main` |
| Pre-plugin routing module | `23e34fdf` | `lua/DanteRouting.lua` experimental reusable GraphQL/routing client |
| **v0.1** | `6dcdecda` | First standalone `.qplug`, device/channel discovery, individual subscription changes, working-list preset; user reported routing worked |
| **v0.2** | `a0f9547d`; `0f3fd30` docs | Six named Store/Recall slots, per-slot pins and status |
| **v0.3** | `f19e33e0`; `9f8b0c9b` docs | Clear editor after storing, Remove #, Reverse unsubscribe-generation; user tested and liked Reverse |
| v0.3.1 (reverted) | `3399e61e`; `48eeb41b` docs | Brief experiment with keeping editor after Store; explicitly **reverted** |
| v0.3 restored | `99a1ae0e`; `0583b304` docs | Returned clear-after-Store and original Reverse |
| **v0.4** | `dc7363fe`; `f7816080` docs | 12-field embedded Custom Controls preset persistence; user established presets survived Emulate restart after manually rediscovering devices |
| **v0.5** | `1b88ab91`; `e709955d` docs | 14-field storage, remembered domain and API key, automatic connect/refresh/retry; **not yet user-tested** |

No `v0.3.1` behavior remains in current v0.5. Keep version metadata aligned with the file content whenever changing functionality.

## 9. Setup / testing on Windows

1. Install **Q-SYS Designer 9.13** (the tested environment; other versions are not certified).
2. Download `DanteDirectorRouting.qplug` from the exact `development` branch / commit. The user prefers a **downloadable .qplug file** over a GitHub raw-text page. If a browser displays text, use **Save as** with the correct `.qplug` extension or supply a ZIP attachment. Do not claim a browser URL forces a download unless verified.
3. Install plugin into Q-SYS Designer's user-plugin location; close/reopen Designer if necessary; insert it from **Plugins**. For v0.5 testing, use a **new plugin instance in a copied design** to avoid risking stored v0.4 slots.
4. Start **Emulate** or deploy to a Core; ensure HTTPS access to `api.director.dante.cloud` TCP 443.
5. Configure a restricted Director API key; select a domain once if needed.
6. Confirm `ConnectionStatus` progresses `Connecting -> Discovering -> Ready` with no manual refresh on subsequent starts.
7. Check discovery; on a **non-critical** RX channel create and remove one subscription; check Dante Controller/Director actual state.
8. Create Slot 1 connect preset, Reverse to Slot 2 disconnect, recall both, check results.
9. Connect a Q-SYS external trigger to `Slot1Recall` and text feedback to `Slot1Status`.
10. Test **Stop Emulate -> Emulate**, save/close/reopen Q-SYS design, and then **physical Core restart** if available. Test each independently: these are different durability scenarios.
11. Confirm an offline/reconnect cycle preserves the selected domain and does **not** apply any preset automatically.

**Test evidence needed:** designer version/build; Q-SYS runtime/firmware, test date, plugin version/commit SHA; whether a new or migrated plugin instance; API error codes, log screenshots with secrets redacted; verified subscription results. Record these in GitHub issues/PRs.

## 10. Known limitations / risks (prioritized)

1. **Production readiness unknown:** No confirmed physical Core/reboot durability test, no automated tests or continuous integration, no validated GitHub Release.
2. **API key in design state:** Masked UI is not cryptographic protection. Use least privilege, restrict access to designs and Core management, rotate/revoke compromised keys, never commit keys.
3. **Runtime durability:** Embedded controls may behave differently for Emulate restarts, saving a design, deployment and power recovery. Explicitly test these before relying on presets in a venue.
4. **Preset can overwrite routing:** A selective preset only changes listed RX channels, but may replace subscriptions manually modified since the preset was captured. Reverse clears targeted RX channels even if another user re-routed them in the meantime. No conflict detection or rollback.
5. **Status != established audio:** Follow-up query matches reported subscription names but does not prove a valid clock, connectivity, or audio flow.
6. **No load-to-editor for saved slots:** Updating a slot requires rebuilding a full working list; no convenient per-slot editing/copying UI yet.
7. **No import/export, multi-instance coordination, audit history, undo**, and no full Dante Controller-style matrix.
8. **SDK/UI limitations:** Verify plugin control pin behavior and persistence across Q-SYS versions, especially after updating embedded component schemas.
9. **Retry/error handling:** Distinguish authentication failures from transient outages, check stale asynchronous callbacks, use bounded retries/jitter if needed.
10. **Accidental Store:** External `SlotNStore` can overwrite presets; restrict access.

## 11. Recommended next development actions

**P0 — Validate v0.5** with the test matrix above. Fix startup errors, confirm remembered domain and stored slot survival without manual discovery, verify physical Core behavior.

**P1 — Improve integration feedback:** expose `Ready`, `Busy`, `LastError` and per-slot result signals as appropriate for other Q-SYS components; keep a clear distinction between "request accepted", "subscription matches", and "audio established".

**P1 — Persistence and secrets:** decide the correct production storage for runtime-created presets and secure key management, informed by real Core tests; avoid hand-waving that control values always survive abrupt power loss.

**P2 — Preset UX:** Load-to-editor (without overwriting until Store), name/duplicate/delete slot, capture current routing for selected receivers, bulk sequential channels, import/export with schema validation.

**P2 — Quality:** separate GraphQL/state engine from plugin UI only when tests and packaging support it; add mocked-HTTP tests and versioned release artifacts; consider tags/releases and changelog.

## 12. Workflow for continuing work with ChatGPT / GitHub

- The linked GitHub repository is `hvhtonlicht/DanteDirectorAPI-Qsys`. Work on **`development`**, not `main`, unless explicitly requested.
- Read the current `DanteDirectorRouting.qplug` **from GitHub**, not from this handoff, before editing; capture its **blob SHA** for update operations.
- Preserve the behavior that the user validated: six slots; **auto-clear editor after Store**; Reverse generates clear instructions; explicit Recall only; external control pins.
- Make incremental, reviewed changes; update `PluginInfo.Version` and UI version string; add/change docs; record commit hashes and test status.
- When a change needs new embedded `GetComponents` fields, warn about **instance migration** and protect existing presets.
- Provide the user a **real downloadable file** or an appropriately packaged attachment, not only a raw GitHub page, when they ask to download it.
- Never ask for, print or commit actual Director API keys, Q-SYS credentials or private device inventory.
- Upstream is MIT-licensed; retain the copyright and license notice.

## 13. External references

- [Audinate Dante Managed API Postman workspace](https://www.postman.com/audinate/dante-managed-api/overview)
- [Q-SYS Developer Help: embedded controls / storing secrets in plugins](https://help.qsys.com/DeveloperHelp/Content/Code_Examples/Storing_Secrets_in_Plugins.htm)
- [Current v0.5 behavior notes](./AUTORECONNECT-v0.5.md)
- [Persistence migration notes](./PERSISTENCE-v0.4.md)
- [Preset editor / Reverse documentation](./PRESETS-v0.3.md)

---

**Handoff summary:** The user has a working early Dante Director routing/preset prototype in Q-SYS Designer Emulate. v0.5 automatic reconnection is the latest committed change. The immediate next task is **test v0.5 and resolve any migration or reconnect problems**, without changing the user-approved preset/Reverse behavior.
