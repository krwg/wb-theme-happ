
Чёрно-белые темы для клиента [Happ](https://www.happ.su). В репозитории два JSON-файла:

| Файл | Тема |
| --- | --- |
| [`dark.json`](dark.json) | тёмная: чёрный фон, белые акценты |
| [`light.json`](light.json) | светлая: белый фон, чёрные акценты |

**Платформы:** iOS. По [документации Happ](https://www.happ.su/main/dev-docs/app-management) темы поддерживаются только там. Работа на iPadOS и macOS не проверена.

## Темы

Раскройте блок и нажмите значок копирования в правом верхнем углу кода.

<details>
<summary><b>Тёмная тема</b> — <a href="dark.json">dark.json</a></summary>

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
<summary><b>Светлая тема</b> — <a href="light.json">light.json</a></summary>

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

## Установка

1. Скопируйте JSON нужной темы.
2. В Happ зажмите надпись оформления темы («Appearance theme»), чтобы открыть меню.
3. Выберите импорт из буфера обмена.

## Для провайдеров подписок

Тему можно передать параметром `color-profile` (HTTP-заголовок или строка в теле подписки, JSON в одну строку или base64). Нужен [Provider ID](https://www.happ.su/main/dev-docs/provider-id).

```text
#color-profile: <JSON в одну строку или base64>
```

Сброс темы:

```text
#color-profile: resetcolors
```
