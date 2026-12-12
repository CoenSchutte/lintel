# Lintel

Lintel shows a black shape around the MacBook notch that grows to show what is going on (music, volume, charging, a timer, a notification) and shrinks back to the notch when nothing is.

Needs a Mac with a notch, Apple silicon and macOS 15 or later.

## Install

Download the zip from the [latest release](https://github.com/CoenSchutte/lintel-releases/releases/latest), open it, and move Lintel to your Applications folder. On its first launch it asks for your license key. It lives in the menu bar and updates itself.

The volume and brightness bars and other apps' notifications need Accessibility, which the welcome window asks for. Everything else works without it.

## Uninstall

Quit Lintel from its menu bar icon and move it from Applications to the Trash. To remove its settings and logs too, delete `~/Library/Preferences/app.lintel.Lintel.plist` and `~/Library/Logs/Lintel`.

## Report a problem

Choose Report a Problem… from Lintel's menu bar icon. It puts a zip of its log and recent recordings on your Desktop, with song titles, artists and notification text replaced by placeholders, and opens a new GitHub issue for you to describe what happened and attach the zip.

