# How To Build Context Menu Editor

HarmonyOS smart watch codelab for ArkUI context menus: tapping the message box opens a `bindMenu` menu with grouped items (`MenuItemGroup`) and two sub-menus built with `@Builder` (an emoji picker and text utilities: cut, copy, paste, uppercase, lowercase). Below it, a list of smart reply templates appends text, and an analytics card counts characters, pastes, clears and emojis and shows the last event. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page, MVVM with V1 state (`@Observed` view model held in `@State`) |
| SDK | HarmonyOS 6.1.0(23), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`Menu`, `MenuItem`, `MenuItemGroup`, `bindMenu`), Ability Kit, Performance Analysis Kit (`hilog` in the ability) |
| Permissions | None |
| Bundle name | `com.hmosdemos.wearable.how_to_build_context_menu_editor` |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Header, editor box with `.bindMenu(this.QuickReplyMenuSystem)`, smart replies, analytics card; builders `EmojiSubMenu`, `TextSelectionBar`, `QuickReplyMenuSystem` |
| `entry/src/main/ets/viewmodel/MessageEditorViewModel.ets` | Editor text, placeholder handling, template/emoji insertion, text actions, analytics counters |
| `entry/src/main/ets/model/MessageModel.ets` | `MOCK_TEMPLATES` (6 replies) and `EMOJI_OPTIONS` (7 emojis) |
| `entry/src/main/resources/base/element/string.json` | Menu labels, headers, tips |

## How the editor works

- There is no text input field: the editor is a `Text` that only changes through menu items and reply templates.
- The placeholder `Select a quick reply or type here...` is a literal in the view model; the first tap clears it (`clearPlaceholderOnly`), and `applyTemplate` replaces it instead of appending.
- Cut, copy and paste are simulated: no pasteboard API is used. Cut clears the text, copy only records the event, paste appends ` [Pasted]`.
- Sub-menus are attached with `MenuItem({ builder: ... })`; menu item height is 16 vp for the round screen.

## Build and run

1. Open the repository root in DevEco Studio 6.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Put new UI labels in `string.json` and colors in `color.json` (base and dark).
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
