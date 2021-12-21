# Functions to save an image after rotating via the `convert` binary from [ImageMagick](https://imagemagick.org/index.php)

```emacs-lisp
(defun eaf-image-viewer-rotate-by-convert (file-name degrees-string)
  "Rotate FILE-NAME with the passed DEGREES-STRING.

Note that the file is changed on the file-system."
  ;; redisplay to show the \"Rotating...\" message
  (redisplay)
  (shell-command
   (format "convert '%s' -quality 100 -rotate %s '%s'"
           file-name
           degrees-string
           file-name)))

(defun eaf-image-viewer-rotate-right ()
  (interactive)
  (message "Rotating...")
  (eaf-execute-app-cmd #'eaf-js-proxy-js_rotate_right)
  (let ((degrees "+90"))
    (image-by-convert (eaf-get-path-or-url) degrees)
    (message "Rotated %s and saved to file system" degrees)))

(defun eaf-image-viewer-rotate-left ()
  (interactive)
  (message "Rotating...")
  (eaf-execute-app-cmd #'eaf-js-proxy-js_rotate_left)
  (let ((degrees "-90"))
    (image-by-convert (eaf-get-path-or-url) degrees)
    (message "Rotated %s and saved to file system" degrees)))

(defun eaf-image-viewer-rotate-180 ()
  (interactive)
  (message "Rotating...")
  (eaf-execute-app-cmd #'eaf-js-proxy-js_rotate_right)
  (eaf-execute-app-cmd #'eaf-js-proxy-js_rotate_right)
  (let ((degrees "-180"))
    (image-by-convert (eaf-get-path-or-url) degrees)
    (message "Rotated %s and saved to file system" degrees)))
```

## This can be used together with [transient](https://github.com/magit/transient)

```emacs-lisp
(transient-define-prefix transient-eaf-image-viewer ()
  [["Actions"
    ("r" eaf-image-viewer-rotate-right
     :description "Rotate right and save")
    ("g" eaf-image-viewer-rotate-left
     :description "Rotate left and save")
    ("f" eaf-image-viewer-rotate-180
     :description "Rotate 180 degrees and save")]])
```