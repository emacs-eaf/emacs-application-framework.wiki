Packages that must be installed:
- Emacs (must be compiled with the `dbus` USE flag).
- Python 3 (must be compiled with the `sqlite` USE flag).
- PyQt5 (must be compiled with the USE flags):
  + `gui`
  + `network`
- qtwebengine (I would enable the `jumbo-build` USE flag as it should drastically decrease the compile time).

At the time of testing this, I have gotten both `eaf-open-browser` and `eaf-open` to work.

This will be updated whenever I find anything not working and something needs more tweaking.