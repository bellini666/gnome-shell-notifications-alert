# Notifications Alert for Gnome Shell #

Changes the color of the time and date indicator in the top bar when there are
unread notifications. Colors and blinking are customizable.

## How to install

Install it from the gnome extensions page: https://extensions.gnome.org/extension/258/

## Removed option: "Only alert for chat notifications"

This option has been removed. GNOME Shell no longer has a concept of chat
notifications (it went away together with Telepathy/Empathy), so the option
silently stopped working: with it enabled, the extension never alerted at all.

To get alerts only for your chat apps, use the **Filter List** in the
preferences instead: set the filter type to *whitelist* and add your chat
applications.

## I have a question

First try to take a look at the
[FAQ](https://github.com/bellini666/gnome-shell-notifications-alert/wiki/FAQ).
If your issue/question is not solved there, feel free to open an issue in the
repository ;)

## License

This project is licensed under LGPL v2.1 (see `COPYING` for more info)

## Contributing

Feel free to fork the project and send me pull requests with new features,
corrections and translations. I'll gladly merge them and release new versions
ASAP.
