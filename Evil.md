English | [简体中文](Evil_CN)

## Evil integration
Enable with
```elisp
(require 'eaf-evil)

(setq eaf-evil-leader-keymap  spacemacs-cmds) 

(setq eaf-evil-leader-key "SPC")
```
`eaf-evil` will dynamically rebind eaf keybindings so that `evil-mode` works nicely in `normal` state.
