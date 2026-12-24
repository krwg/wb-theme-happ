**English** | [Русский](README.ru.md)

Black-and-white themes for the [Happ](https://www.happ.su) client. The repository contains two JSON files:

| File | Theme |
| --- | --- |
| [`dark.json`](dark.json) | dark: black background, white accents |
| [`light.json`](light.json) | light: white background, black accents |

**Platforms:** iOS. According to the [Happ documentation](https://www.happ.su/main/dev-docs/app-management), themes are supported there only. They have not been tested on iPadOS or macOS.

## Themes

Expand a block and click the copy icon in the top right corner of the code.

<details>
<summary><b>Dark theme</b> — <a href="dark.json">dark.json</a></summary>

```json
{
  "backgroundGradientRotationAngle": 0,
  "serverRowBackgroundColor": "#121212FF",
  "subsHeaderColor": "#1A1A1AFF",
  "profileWebPageIconColor": "#FFFFFFFF",
  "selectedServerRowColor": "#2E2E2EFF",
  "disclosureSubHeaderTextColor": "#999999FF",
  "buttonTextColor": "#000000FF",
  "buttonTimerColor": "#000000FF",
  "subscriptionInfoBackgroundColor": "#101010FF",
  "backgroundColors": [
    "#000000FF",
    "#000000FF",
    "#000000FF"
  ],
  "disclosureHeaderTextColor": "#FFFFFFFF",
  "backgroundGradientColorIntensity": 0,
  "additionalOptionsButtonColor": "#FFFFFFFF",
  "buttonImageType": "light",
  "serverRowSubTitleTextColor": "#999999FF",
  "supportIconColor": "#FFFFFFFF",
  "topBarButtonsColor": "#FFFFFFFF",
  "subscriptionTrafficBackgroundColor": "#222222FF",
  "subHeaderButtonColor": "#FFFFFFFF",
  "buttonColor": "#FFFFFFFF",
  "powerIconColor": "#000000FF",
  "subscriptionInfoTextColor": "#FFFFFFFF",
  "serverRowTitleTextColor": "#FFFFFFFF",
  "settingsControlsTintColor": "#7A7A7AFF",
  "backgroundImageType": "system",
  "elipseColors": [
    "#00000000",
    "#00000000",
    "#00000000"
  ],
  "serverRowChevronColor": "#A6A6A6FF"
}
```

</details>

<details>
<summary><b>Light theme</b> — <a href="light.json">light.json</a></summary>

```json
{
  "backgroundGradientRotationAngle": 0,
  "serverRowBackgroundColor": "#F2F2F2FF",
  "subsHeaderColor": "#EAEAEAFF",
  "profileWebPageIconColor": "#000000FF",
  "selectedServerRowColor": "#D9D9D9FF",
  "disclosureSubHeaderTextColor": "#5E5E5EFF",
  "buttonTextColor": "#FFFFFFFF",
  "buttonTimerColor": "#FFFFFFFF",
  "subscriptionInfoBackgroundColor": "#F5F5F5FF",
  "backgroundColors": [
    "#FFFFFFFF",
    "#FFFFFFFF",
    "#FFFFFFFF"
  ],
  "disclosureHeaderTextColor": "#000000FF",
  "backgroundGradientColorIntensity": 0,
  "additionalOptionsButtonColor": "#000000FF",
  "buttonImageType": "light",
  "serverRowSubTitleTextColor": "#5E5E5EFF",
  "supportIconColor": "#000000FF",
  "topBarButtonsColor": "#000000FF",
  "subscriptionTrafficBackgroundColor": "#E2E2E2FF",
  "subHeaderButtonColor": "#000000FF",
  "buttonColor": "#000000FF",
  "powerIconColor": "#FFFFFFFF",
  "subscriptionInfoTextColor": "#000000FF",
  "serverRowTitleTextColor": "#000000FF",
  "settingsControlsTintColor": "#1A1A1AFF",
  "backgroundImageType": "system",
  "elipseColors": [
    "#00000000",
    "#00000000",
    "#00000000"
  ],
  "serverRowChevronColor": "#6E6E6EFF"
}
```

</details>

## Installation

1. Copy the JSON of the theme you want.
2. In Happ, press and hold the "Appearance theme" label to open the menu.
3. Choose import from clipboard.

## For subscription providers

A theme can be delivered with the `color-profile` parameter (an HTTP header or a line in the subscription body, as single-line JSON or base64). A [Provider ID](https://www.happ.su/main/dev-docs/provider-id) is required.

```text
#color-profile: <single-line JSON or base64>
```

Reset the theme:

```text
#color-profile: resetcolors
```

