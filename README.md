# AJAZZ Control Studio

An independent Windows keyboard configurator for AJAZZ mechanical keyboards. Designed to extend the everyday configuration workflow beyond the standard driver with flexible profiles, multimedia assignments, macros, device diagnostics and model-aware RGB controls.

**[Download the latest Windows release](https://github.com/tenyyq/ajazz-control-studio/releases/latest)** — installer and portable x64 builds.

![Device center](AJAZZ-Studio-1.6.1-Devices.png)

## Why Control Studio?

Explore more ways to use your keyboard, including functions that may be absent from the standard driver interface on a particular model.

- **Physical Fn editor** — assign volume, playback and other supported keys to the firmware Fn layer.
- **Hardware profiles** — create, copy, import and export profiles. Write supported base and Fn assignments to keyboard memory with a backup and readback verification.
- **Software customization** — macros, application-linked profiles, shortcuts and additional layers while Studio is running.
- **Model-aware RGB editor** — discover available effects and adjust supported parameters. Per-key colors appear when a valid LED table is available.
- **Device center** — identify connected keyboards, inspect USB identifiers and export diagnostics.
- **Two interface themes** — Carbon Orange and Midnight Violet.

## Exploring hidden capabilities

Keyboard firmware may expose settings that the manufacturer's interface does not show for every model. Control Studio investigates supported device protocols and exposes capabilities only where the device and firmware checks allow them. Additional effects or assignments depend on the hardware. Unsupported keyboards remain available for identification and diagnostics. There is no firmware flashing feature.

![Lighting editor preview](AJAZZ-Studio-1.7-Lighting.png)

## Compatibility and testing

Version 1.8.0 supports the AK680 V2 with USB ID `0C45:80BC` and firmware 1.12 for hardware configuration. Physical Fn writing and readback were verified on a connected device. Full-profile writing and RGB writing remain experimental and require physical verification. RGB reading was verified. Device detection alone does not imply write support. The AK680 `80C1` is a candidate for future verification.

## Getting started

1. Download the Setup or Portable executable from [Releases](https://github.com/tenyyq/ajazz-control-studio/releases/latest).
2. Connect your keyboard and select it in the device center.
3. Create a profile, edit the base or Fn assignments, then choose **Write to keyboard** in Profiles.
4. Configure lighting separately in the lighting editor. Keep the backup created before each write.

Selecting a profile changes the local selection. Hardware assignments can work without Studio if the firmware retains them after power loss. Software macros and application launches require Studio to run.

## По-русски

**AJAZZ Control Studio** — независимый конфигуратор клавиатур AJAZZ для Windows. Он расширяет возможности настройки по сравнению с типичным интерфейсом штатного драйвера за счёт профилей, редактора Fn, мультимедийных назначений, макросов и диагностики.

Некоторые функции прошивки могут быть скрыты в штатном интерфейсе. Studio изучает доступные протоколы и показывает аппаратные настройки с учётом модели и версии прошивки. Поддержка зависит от устройства. Для AK680 V2 с прошивкой 1.12 доступна запись Fn, а запись полного профиля и RGB пока требует физической проверки.

Создайте профиль в разделе «Профили» и нажмите «Записать в клавиатуру». Подсветка записывается отдельно. Программные макросы требуют работающей Studio.

**[Скачать установщик или portable-версию](https://github.com/tenyyq/ajazz-control-studio/releases/latest)**

## Project status

This is an independent community project, unaffiliated with AJAZZ. Source code is maintained in a private repository. This public repository distributes releases and documentation.

## Search terms

AJAZZ keyboard driver, AJAZZ keyboard software, AJAZZ keyboard configurator, AJAZZ AK680 V2, Fn layer editor, multimedia keys, RGB keyboard lighting, mechanical keyboard profiles, Windows keyboard remapping.
