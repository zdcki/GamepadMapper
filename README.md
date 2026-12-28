# Gamepad Mapper

**Язык:** [Русский](#russian) | [English](#english)

---

<a id="russian"></a>

# Русский

**Gamepad Mapper** — приложение для Windows, позволяющее использовать геймпад в качестве клавиатуры и мыши.

Переназначайте кнопки контроллера на клавиши клавиатуры, комбинации клавиш и действия мыши. Используйте аналоговые стики для управления клавиатурным вводом и перемещения курсора.

Приложение имеет современный тёмный интерфейс с интерактивной визуализацией геймпада.

## Возможности

- **Переназначение кнопок** — назначение клавиш клавиатуры и комбинаций на кнопки геймпада.
- **Поддержка мыши** — левый, правый и средний клики, прокрутка колеса.
- **Режимы нажатия** — однократное нажатие и автоматическое повторение с настраиваемым интервалом.
- **Управление стиками** — левый стик может имитировать клавиши движения, правый управляет курсором мыши.
- **Настройка курсора** — скорость, мёртвая зона, плавность разгона и выбор осей.
- **Система профилей** — создание, переименование, удаление и переключение между профилями.
- **Автоматическое переключение профилей** — профиль активируется при запуске указанной игры.
- **Определение геймпада** — автоматический поиск или ручной выбор устройства.
- **Цветовые темы** — фиолетовая, синяя и красная.
- **Два языка интерфейса** — русский и английский с переключением непосредственно в приложении.

## Интерфейс

Главное окно разделено на две части:

- Слева находится интерактивная схема геймпада с отображением назначенных действий и нажатий.
- Справа расположены настройки назначений кнопок и параметры аналоговых стиков.

Язык интерфейса переключается непосредственно в верхней панели приложения.

## Горячие клавиши

| Действие | Сочетание |
|---|---|
| Пауза / продолжить | Ctrl + Alt + P |
| Пауза / продолжить | PS + Options |
| Следующий профиль | PS + Share |

Приложение также управляется через системный трей.

## Установка

1. Скачайте архив из раздела **Releases**.
2. Распакуйте его в любую папку.
3. Убедитесь, что установлен Microsoft Edge WebView2 Runtime.
4. Запустите `gamepad_mapper.exe`.
5. Подключите геймпад и настройте назначения.

Если WebView2 Runtime отсутствует, скачайте его с официального сайта Microsoft:

https://developer.microsoft.com/microsoft-edge/webview2/

## Системные требования

- Windows 10 / Windows 11 (64-bit).
- Microsoft Edge WebView2 Runtime.
- Совместимый геймпад.

Для запуска готового EXE устанавливать AutoHotkey не требуется.

## Настройки

Настройки, назначения кнопок, профили и выбранный язык сохраняются в `config.json`, расположенном рядом с EXE.

Для полного сброса настроек закройте приложение и удалите `config.json`. При следующем запуске будут созданы настройки по умолчанию.

## Используемые технологии

- AutoHotkey v2
- HTML
- CSS
- JavaScript
- Microsoft Edge WebView2

---

<a id="english"></a>

# English

**Gamepad Mapper** is a Windows application that allows you to use a gamepad as a keyboard and mouse.

Remap controller buttons to keyboard keys, key combinations, and mouse actions. Use analog sticks to control keyboard input and mouse movement.

The application features a modern dark interface with an interactive gamepad visualization.

## Features

- **Button remapping** — assign keyboard keys and key combinations to gamepad buttons.
- **Mouse support** — left, right, and middle clicks, as well as mouse wheel scrolling.
- **Input modes** — single press and automatic repeat with a configurable interval.
- **Analog stick controls** — use the left stick for keyboard movement and the right stick to control the mouse cursor.
- **Cursor customization** — adjust cursor speed, deadzone, acceleration curve, and axis mapping.
- **Profile system** — create, rename, delete, and switch between profiles.
- **Automatic profile switching** — profiles activate automatically when their assigned game is running.
- **Gamepad detection** — automatically detect a connected controller or select one manually.
- **Color themes** — violet, blue, and red.
- **Bilingual interface** — switch between Russian and English directly inside the application.

## Interface

The main window is divided into two sections:

- The left side contains an interactive gamepad visualization showing assigned actions and button inputs.
- The right side contains button remapping controls and analog stick settings.

The interface language can be switched directly from the application header.

## Hotkeys

| Action | Shortcut |
|---|---|
| Pause / Resume | Ctrl + Alt + P |
| Pause / Resume | PS + Options |
| Next profile | PS + Share |

The application can also be controlled through the system tray.

## Installation

1. Download the archive from the **Releases** section.
2. Extract it to any folder.
3. Make sure Microsoft Edge WebView2 Runtime is installed.
4. Run `gamepad_mapper.exe`.
5. Connect your gamepad and configure your button mappings.

If WebView2 Runtime is missing, download it from Microsoft's official website:

https://developer.microsoft.com/microsoft-edge/webview2/

## System Requirements

- Windows 10 / Windows 11 (64-bit).
- Microsoft Edge WebView2 Runtime.
- A compatible gamepad.

AutoHotkey does not need to be installed to run the compiled EXE.

## Configuration

Settings, button mappings, profiles, and the selected interface language are stored in `config.json`, located next to the executable.

To completely reset the application, close it and delete `config.json`. Default settings will be generated the next time the application starts.

## Built With

- AutoHotkey v2
- HTML
- CSS
- JavaScript
- Microsoft Edge WebView2

---

**Created by [zdcki](https://github.com/zdcki)**
