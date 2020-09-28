## EAF Architecture

![img](https://github.com/manateelazycat/emacs-application-framework/blob/master/screenshot/framework.png)

The easiest way to think about the design of the EAF: start a GUI application in the background, then attach the frame to the appropriate location in the Emacs window.

Some of the important architecture design ideas:

* QGraphicsView/QGraphicsScene (Python) is used to simulate Emacs window/buffer design.
  * QGraphicsScene is similar to buffers in Emacs, it controls the state and the content detatils of an application.
  * QGraphicsView is similar to windows in Emacs, it populates the QGraphicsScene (buffer) to the foreground at the appropriate position.
  * The QGraphicsView instance is destroyed when the eaf-mode's window is hidden, a new QGraphicsView instance is created when the eaf-mode is shown on the foreground; while the QGraphicsScene instance stays alive in the backgrround until the user kills the eaf-mode buffer.
  * Every change in QGraphicsScene is synchronized to QGraphicsView in real-time by GPU compositing.
  * One application GraphicsScene can be used by multiple windows and hence populate at different positions on the Emacs frame.
  * By using QWindow::setParent technology, the QGraphicsView is sticked to the appropriate location on the Emacs frame, so that different instances of GUI applications looks like they're part of Emacs.
* Keyboard and Mouse Event Listeners
  * When the user types using a keyboard, it is received by the Emacs eaf-mode buffer (Elisp), Emacs then sends the key event to QGraphicsScene through DBus.
  * When the user clicks using a mouse on the window, it is received by QGraphicsView, QGraphicsView then translates and sends the mouse event coordinate to QGraphicsScene to process.
* Elisp, Python, JavaScript
  * Elisp can call Python functions through DBus method.
  * Python can call Elisp functions through DBus signal.
  * Python can call JavaScript functions through QtWebEngine.

This design ensures that the Emacs keyboard-oriented design and its ecosystem are respected. It enables the ability to extend EAF using all of Elisp, Python, and JavaScript languages, so that the utmost extensibility which any Emacs hacker loves, is preserved.

## Why choose Qt?
Mostly for convenience's sake. Qt's QGraphicsView and QGraphicsScene is awesome, it's easier to implement window compositing than other GUI libraries (such as GTK+).

If Gtk+ or any other popular GUI library is used instead, I need write many Widget/XComposite code to implement widget like QGraphicsView/QGraphicsScene.

## Why choose Python?
Also for convenience's sake. C/C++ has a very long compile time for every change, this will interrupt my attention and enthusiasm of development.

Python is the perfect language to develop Qt program, with its rich ecosystem, it has pretty much any library you need.

## Hello World
```
M-x eaf-open-demo
```

    This will pop hello world window in emacs like below:

| Demo                                                  |
| :--------:                                            |
| <img src="./screenshot/hello_world.png" width="600"> |

    It's a big hello button, try to click it, haha.

## Develop new plugin
It's very easy if you know how to write PyQt5 code.

Here have awesome tutorial help you learn PyQt5: http://zetcode.com/gui/pyqt5/

Trust me, PyQt5 is pretty easy to learn.

After you know how to write PyQt5 code, developing new plugin just needs 3 steps:

1. Open file [buffer.py](app/demo/buffer.py):
```Python
from PyQt5.QtGui import QColor
from PyQt5.QtWidgets import QPushButton
from core.buffer import Buffer

class AppBuffer(Buffer):
    def __init__(self, buffer_id, url, config_dir, arguments, emacs_var_dict, module_path):
        Buffer.__init__(self, buffer_id, url, arguments, emacs_var_dict, module_path, True)

        self.add_widget(QPushButton("Hello, EAF hacker, it's working!!!"))
        self.buffer_widget.setStyleSheet("font-size: 100px")
```

    Replace QPushButton with your PyQt5 widget.

* ```buffer_id``` and ```url``` are need by framework, you just need pass those paramaters to Buffer class

* ```config_dir``` tell your Emacs's config dir, usually is ~/.emacs.d

* ```arguments``` use to pass additional parameters from Elisp to Python when you start app

* ```emacs_var_dict``` is Emacs config that you can read at Python side, such as option ```eaf-browser-dark-mode```

* ```module_path``` EAF module path, such as ```app.browser.buffer``` or ```app.terminal.buffer```

2. Open file [eaf.el](core/eaf.el):
```Elisp
...

(defun eaf-open (url &optional app-name)
  (interactive "FOpen with EAF: ")
  (unless app-name
    (cond ((string-equal url "eaf-demo")
           (setq app-name "demo"))
...
```

    Replace "eaf-demo" to something like "eaf rocks!"

3. Test
```
Execute command `eaf-stop-process' to kill old python process.

Execute command `eaf-start-process' to start new python process.

Execute command `eaf-open' and type "eaf rocks!".
```



See? It's so easy!

Happy hacking!

## Other APIs

### Show message in emacs' minibuffer.

If you want show message in emacs' minibuffer, you can emit AppBuffer's signal "message_to_emacs" like below:

```Python
self.message_to_emacs.emit("hello from eaf")
```

### Set emacs variable on python side

You can use below code to set emacs variable on python side:

```Python
self.set_emacs_var.emit("var-name", "var-value")
```

### Eval elisp code on python side.

Of course, eval any elisp code can implement by below method:

```Python
self.eval_in_emacs.emit('''(message "hello")''')
```

### Call Python method and store function result to temp Elisp variable

In EAF buffer have interface ```get_url```

```Python
def get_url(self):
    return ""
```

At Elisp side, we can use below code call Python method and store function result to Elisp variable:

```Elisp
(setq temp-var (eaf-call "call_function" eaf--buffer-id "get_url"))
```

Once you understand principle, you can define your own interface function in core/buffer.py , then use ```call_function``` method on Elisp side to fetch Python function result, don't need define temp elisp variable everywhere.

### Read user's input
Below is code example from pdfviewer:

```Python
...

class AppBuffer(Buffer):
    def __init__(self, buffer_id, url, arguments):
        Buffer.__init__(self, buffer_id, url, arguments, False)

        self.add_widget(PdfViewerWidget(url, QColor(0, 0, 0, 255)))
        self.buffer_widget.send_jump_page_message.connect(self.send_jump_page_message)

    def send_jump_page_message(self):
        self.send_input_message("Jump to: ", "jump_page")

    def handle_input_message(self, result_type, result_content):
        if result_type == "jump_page":
            self.buffer_widget.jump_to_page(int(result_content))

    def cacel_input_message(self, result_type):
        if result_type == "jump_page":
            ...

...
```
If you want read input from emacs minibuffer then call back to python.

You can emit buffer signal ```send_input_message```, first argument is prompt string to user, second argument is callback_type for interface ```handle_input_message```.

After emacs read user input, framework will call interface ```handle_input_message```, result_type is callback_type you use in signal ```send_input_message```, result_content is input string from emacs.

Simple logic is send ```send_input_message``` signal to emacs, then handle user input with buffer interface ```handle_input_message```

If user cancel input, such as press Ctrl + g, you can define your own ```cancel_input_message``` interface, write cancel callback for type.

### Scroll by other window
In emacs, we usually call command ```scroll-other-window``` to scroll other window's buffer.

If you want eaf application buffer respond scroll event to command "scroll-other-window".

You need implement ```scroll``` interface in AppBuffer, such as like PDF Viewer does:

```Python
def scroll(self, scroll_direction, scroll_type):
    if scroll_type == "page":
        if scroll_direction == "up":
            self.buffer_widget.scroll_up_page()
        else:
            self.buffer_widget.scroll_down_page()
    else:
        if scroll_direction == "up":
            self.buffer_widget.scroll_up()
        else:
            self.buffer_widget.scroll_down()
```

Argument "scroll_direction" is string, "up" mean scroll buffer up, "down" mean scroll buffer down.

Argument "scroll_type" is string, "page" mean scroll buffer by page, "line" mean scroll buffer by line.

### Save/Restore session
We always need save and restore session for an application, such as, save play position of the video player.

You need implement interfaces ```save_session_data``` and ```restore_session_data```, below is an example of Vide Player does:


```Python
def save_session_data(self):
    return str(self.buffer_widget.media_player.position())

def restore_session_data(self, session_data):
    position = int(session_data)
    self.buffer_widget.media_player.setPosition(position)
```

Argument "session_data" is string, you can put anything in it

All session data save at ~/.emacs.d/eaf/session.json file.

### Update buffer
If you need to update buffer sometimes, such as update org-file previewer after saving org-file.

You need to implement the interface ```update_with_data```. Below is an example of what Org Previewer does:

```Python
def update_with_data(self, update_data):
    self.load_org_html_file()
    self.buffer_widget.reload()
```

Argument "update_data" is passed from elisp side.

### Update progress.

If your application will do some long-time operation, you can use below use below interfaces of buffer:

```Python
def start_progress(self):
def stop_progress(self):
def update_progress(self, progress):
```

### Customize variable at Elisp side.
You can use below code set the save patch of camera photo:

```Elisp
(eaf-setq eaf-camera-save-path "~/Downloads")
```

On the python side, you can use below code pick up the value of ```eaf-camera-save-path```

```Python
self.emacs_var_dict["eaf-camera-save-path"]
```

Above is an example of ```eaf-camera-save-path```, you can customize any variable on elisp side actually, don't need modify python code to customize EAF application!

## Todolist
[Some things you can start hacking now ;)](Todo-List)
