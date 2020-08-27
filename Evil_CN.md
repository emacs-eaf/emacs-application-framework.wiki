[English](Evil) | 简体中文

### evil-mode 集成
开启办法：
```elisp
(require 'eaf-evil)

(setq eaf-evil-leader-keymap  spacemacs-cmds)

(setq eaf-evil-leader-key "SPC")
```

`eaf-evil` 会动态查询 eaf 应用的按键绑定, 使得 `evil-mode` 在 `normal` 模式下也能够很好的支持 eaf 应用。
