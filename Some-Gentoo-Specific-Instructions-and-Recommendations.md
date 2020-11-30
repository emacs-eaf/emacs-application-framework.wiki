Python must be compiled with the `sqlite` USE flag.

Emacs must be compiled with the `dbus` USE flag.

When installing PyQt5 you will need to have the following USE flags enabled:
- `gui`
- `network`

When installing qtwebengine, I would enable the `jumbo-build` USE flag as it should drastically decrease the compile time.

At the time of testing this, I have gotten both `eaf-open-browser` and `eaf-open` to work.

This will be updated whenever I find anything not working and something needs more tweaking.