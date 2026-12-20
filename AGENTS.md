# PhoneNumberInput

HarmonyOS library (HAR) with a phone number input component: a country button (flag emoji and dial prefix) opens a searchable country sheet with localized country names, and the text field formats the number as you type and validates it for the selected country with the system `i18n.PhoneNumberFormat`. The result is written to a bound `PhoneNumber` object. Published on OHPM as `@explore-in-hmos/phone_number_input`. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Type | HAR module `phone_number_input` (`type: "har"`); the repo root is the module, not a full app project |
| Package | `@explore-in-hmos/phone_number_input` 1.0.0 (`oh-package.json5`, `main: Index.ets`) |
| Install | `ohpm install @explore-in-hmos/phone_number_input` |
| Platform | `deviceTypes: ["default", "tablet", "2in1"]` |
| Language | ArkTS with ArkUI, Stage model |
| SDK | Not set in the module; it follows the host project's `build-profile.json5` |
| Kits | Localization Kit (`i18n.PhoneNumberFormat`, `i18n.System.getDisplayCountry`), ArkTS (`util.TextDecoder`), ArkUI (`bindSheet`, `LengthMetrics`) |
| Permissions | None |
| Dependencies | None |

## Public API (`Index.ets`)

| Export | Members |
|---|---|
| `PhoneNumberInput` (component) | `@Link phoneNumber: PhoneNumber`; optional `initialCountryCode?: string` (ISO 3166-1 alpha-2, default country `TR` / `+90`) |
| `PhoneNumber` (interface) | `countryCode`, `prefix` (for example `+90`), `body` (formatted digits), `isValid` |

## Layout

| Path | Role |
|---|---|
| `Index.ets` | Package entry |
| `src/main/ets/components/PhoneNumberInput.ets` | Country button, `TextInput` with format-as-you-type and caret handling, validation, red border when invalid |
| `src/main/ets/view/SelectCountrySheet.ets` | Searchable country list in a center sheet |
| `src/main/ets/model/PhoneNumber.ets`, `Country.ets` | Public result type and `{ code, prefix, emoji }` |
| `src/main/resources/rawfile/codes.json` | 241 countries with dial prefix and flag emoji |
| `media/output.gif` | Demo GIF for the README |

## How the input works

- `onWillChange` accepts only digits, spaces, `(`, `)` and `-`; `onChange` strips non-digits and reformats with `PhoneNumberFormat(type: 'TYPING')`, then restores the caret by counting digits.
- Any change to the country or the text runs `setPhoneNumber`, which replaces the whole bound object.
- `codes.json` is read with the host app's `resourceManager`, so the HAR's rawfile must ship with the app; keep the file name.

## Build and publish

1. Add the folder as a module of a host DevEco Studio project (or depend on it with a local `file:` path) and build with `hvigorw assembleHar --mode module -p module=phone_number_input@default`.
2. Bump `version` in `oh-package.json5` and add a `CHANGELOG.md` entry before `ohpm publish <har>`; OHPM publisher is `wearable-advocate`.
3. Test in a host app on a phone, tablet or HarmonyOS PC, or their emulators.

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Keep the README install line and import path in step with the package name.
- Never commit signing material or OHPM publish credentials.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
