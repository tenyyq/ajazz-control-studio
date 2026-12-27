# AJAZZ Control Studio

Independent Windows keyboard configuration software for AJAZZ keyboards. The device center detects connected HID keyboards, displays their identifiers and exposes controls according to the available model support.

**Download** the latest Windows x64 installer or portable executable from [Releases](https://github.com/tenyyq/ajazz-control-studio/releases/latest).

![Device center](AJAZZ-Studio-1.6.1-Devices.png)

## What it does

- Detects connected keyboards and groups their HID interfaces.
- Shows device names, USB VID/PID and revision information.
- Provides a keyboard and Fn assignment editor for supported hardware.
- Supports multimedia keys, local profiles, macros and an RGB preview.
- Includes Carbon Orange and Midnight Violet themes.
- Creates a backup before supported Fn writes and verifies the result by reading it back.

## Compatibility

Version 1.6.1 provides hardware Fn editing for the AK680 V2 identified as 0C45:80BC. Other detected keyboards are available for diagnostics. Detection alone does not imply configuration support. Hardware RGB writing and firmware updates are unavailable. The AK680 80C1 entry is a candidate for future verification.

The RGB editor currently provides a software preview. Software remapping and macros require Studio to remain running. Supported physical Fn assignments are written to keyboard memory after confirmation.

## Installation

1. Download the Setup executable from the latest release and run it on Windows x64.
2. Alternatively, download the portable executable and run it directly.
3. Connect the keyboard and open the device center.
4. Select a supported device to edit its Fn assignments. Confirm the write when saving.

Close older Studio instances before installing an update. Keep a backup of your settings before changing hardware assignments.

## Русский

AJAZZ Control Studio — независимая программа для настройки клавиатур AJAZZ под Windows. В центре устройств отображаются подключённые клавиатуры, идентификаторы и доступные функции.

Для AK680 V2 с VID/PID 0C45:80BC доступен редактор физического Fn с резервной копией и проверкой записи. Остальные модели доступны для диагностики до добавления и проверки их протоколов. Подсветка RGB пока работает в режиме предпросмотра.

Скачайте установщик или portable-версию в разделе [Releases](https://github.com/tenyyq/ajazz-control-studio/releases/latest).

## Project status

This is an independent community project, unaffiliated with AJAZZ. Source code is maintained in a private repository. This public repository distributes releases and documentation.

## Search terms

AJAZZ keyboard driver, AJAZZ keyboard software, AJAZZ keyboard configurator, AJAZZ AK680 V2, Windows keyboard remapping, Fn key editor, multimedia keys, mechanical keyboard configuration, RGB keyboard preview.
