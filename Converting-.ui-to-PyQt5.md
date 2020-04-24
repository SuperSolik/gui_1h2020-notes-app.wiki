## Converting  
`pyuic5 <.ui input file> -o <name of .py output file>`

## Usage
For example, converted file name `design.py`  
Using this file when creating ui:
```
from PyQt5 import QtWidgets

from src.ui.design import Ui_MainWindow


class MainWindow(QtWidgets.QMainWindow):
    def __init__(self):
        super(MainWindow, self).__init__()
        self.ui = Ui_MainWindow()
        self.ui.setupUi(self)
```
