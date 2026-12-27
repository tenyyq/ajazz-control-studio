# AJAZZ Control Studio

Independent Windows keyboard configuration software for AJAZZ keyboards. The device center detects connected HID keyboards, displays their identifiers and exposes controls according to the available model support.

**Download** the latest Windows x64 installer or portable executable from [Releases](https://github.com/tenyyq/ajazz-control-studio/releases/latest).

![Device center](AJAZZ-Studio-1.6.1-Devices.png)

## What it does

- Detects connected keyboards and groups their HID interfaces.
- Shows device names, USB VID/PID and revision information.
- Provides a keyboard and Fn assignment editor for supported hardware.
- Supports multimedia keys, local profiles, macros and a model-aware RGB editor.
- Includes Carbon Orange and Midnight Violet themes.
- Creates a backup before supported Fn writes and verifies the result by reading it back.

## Compatibility

Version 1.8.0 provides hardware Fn editing and an experimental RGB editor for the AK680 V2 identified as 0C45:80BC. RGB access requires firmware 1.12. Other detected keyboards are available for diagnostics. Detection alone does not imply configuration support. Firmware updates are unavailable. The AK680 80C1 entry is a candidate for future verification.

The RGB editor reads the device state and shows controls for supported effects. Per-key colors require a valid LED table. RGB reading was verified on the connected device; physical RGB writing still needs testing. Software remapping and macros require Studio to remain running. Use Save to keyboard in the Fn editor to write physical assignments.

## Installation

1. Download the Setup executable from the latest release and run it on Windows x64.
2. Alternatively, download the portable executable and run it directly.
3. Connect the keyboard and open the device center.
4. Select a supported device to edit its Fn assignments. Use Save to keyboard to write the Fn layer.

Close older Studio instances before installing an update. Keep a backup of your settings before changing hardware assignments.

## Русский

AJAZZ Control Studio — независимая программа для настройки клавиатур AJAZZ под Windows. В центре устройств отображаются подключённые клавиатуры, идентификаторы и доступные функции.

Для AK680 V2 с VID/PID 0C45:80BC доступен редактор физического Fn с резервной копией и проверкой записи. Остальные модели доступны для диагностики до добавления и проверки их протоколов. Редактор RGB доступен для AK680 V2 с прошивкой 1.12. Чтение проверено, аппаратная запись RGB требует проверки на устройстве.

Скачайте установщик или portable-версию в разделе [Releases](https://github.com/tenyyq/ajazz-control-studio/releases/latest).

## Project status

This is an independent community project, unaffiliated with AJAZZ. Source code is maintained in a private repository. This public repository distributes releases and documentation.

## Search terms

AJAZZ keyboard driver, AJAZZ keyboard software, AJAZZ keyboard configurator, AJAZZ AK680 V2, Windows keyboard remapping, Fn key editor, multimedia keys, mechanical keyboard configuration, RGB keyboard lighting.

![Lighting editor preview](AJAZZ-Studio-1.7-Lighting.png)

## Hardware profiles in 1.8.0

Create, copy, import and export profiles in Profiles. Use Write to keyboard on a profile to store its base and Fn assignments on supported AK680 V2 firmware 1.12. The app backs up and reads back the configuration. The first profile write captures the current device state as a baseline for unspecified keys. Profile selection alone is local. Hardware profile writing has not yet been verified on a physical device. Software macros and app launches require Studio to run.

Создавайте и копируйте профили в разделе «Профили». Для автономной работы нажмите «Записать в клавиатуру» у нужного профиля. Подсветка записывается отдельно.
