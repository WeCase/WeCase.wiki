## 开发工具
1. Python 2.7
2. PyQt 4
3. 新浪微博 Python SDK
4. Git
5. 一款 PEP8 检查器
6. 一个顺手的编辑器，Vim 是官方支持的

## 目录规范
1. `doc` - 与项目有关的文档
2. `sdk` - 新浪微博 Python SDK 的一份拷贝
3. `src` - 主要的源代码所在地
4. `ui`  - Qt Designer 生成的 `.ui` 文件

值得注意的是，`ui` 文件夹仅仅用来收录 Qt Designer 生成的文件。至于 `pyuic` 生成的程序运行时需要的界面文件，要放置在 `src` 下。命名标准是：`LoginWindow.ui` -> `LoginWindow_ui.py`。由于自动生成的界面文件随时可能丢失，所以严禁对其进行修改。

使用 `pyrcc` 将 qrc 文件转换为程序时，同样遵循上述规则。命名标准是：`wecase.qrc` -> `wecase_rc.py`。

## 编码规范
本项目使用 [PEP8](http://www.python.org/dev/peps/pep-0008/) 作为编码规范。我们建议所有代码经过提交之前，要经过 PEP8 检查器的检查（`pyuic` 和 `pyrcc` 生成的代码除外），保证错误尽可能少。

然而，PyQt 的风格有时会与 PEP8 有冲突（如大小写规范），这时请以 PyQt 的惯用风格为准。
这样做的原因，参见 [PEP8 and PyQt, how to reconcile](http://stackoverflow.com/questions/3647518/pep8-and-pyqt-how-to-reconcile)。

## PEP8 检查器
我推荐使用 `pep8` 作为 PEP8 检查器，同时使用 `pyflakes` 作为程序正确性的参考。以上两款工具一般都包括在了发行版的软件仓库中，可以直接使用类似 `apt-get` 或 `emerge` 的软件包管理命令安装，若没有，请到 Python 站点上下载。

安装后，即可通过输入 `pep8 文件.py` 和 `pyflakes 文件.py` 进行检查。

* 避免过度检查 - PEP8 有些标准是没有必要的，PEP8 自己也说：
  > When applying the rule would make the code less readable, even for someone who is used to reading code that follows the rules.

  我推荐使用 `pep8 wecase.py | grep -v "E221\|E501"` 来忽略 PEP8 中过分且容易引起误判的 `E221` 和 `E501`。

### 细节
除了标准的 PEP8 之外，有两个我希望在本项目中强调的规范。

1. Shebang - 应为 `#!/usr/bin/env python2`，而不是 `#!/usr/bin/env python` 或 `#!/usr/bin/python`。这样可以减少多版本 Python 带来的问题。
2. 编码标识符 - 统一为 `# -*- coding: UTF-8 -*-`，这种风格比较醒目，也最常用。
3. Vim 的 Modeline - `# vim: tabstop=8 expandtab shiftwidth=4 softtabstop=4`，这样可以使缩进自动遵循 PEP8 的标准。
4. 避免莫名其妙的空格 - 比如说文件末尾来个空行，明明是空行，里面还有空格，Vim 使用者可以将 `autocmd BufWritePre *.py :%s/\s\+$//e` 加入 `~/.vimrc` 中，自动清除空格。
5. 注释守则
    1. 单行注释
        * X 错误：`#fetch image`
        * O 正确：`# fetch image`
    2. 内联注释
        * X 错误：`print("Hello, world!")#test print()`
        * X 错误：`print("Hello, world!")# test print()`
        * X 错误：`print("Hello, world!") # test print()`
        * O 正确：在代码与 `#` 之间添加两个空格，在 `#` 与注释之间添加一个空格：
```
print("Hello, world!")  # test print()
```

我希望本项目的头部应当是统一的，如下示范：
```
#!/usr/bin/env python2
# -*- coding: UTF-8 -*-
# vim: tabstop=8 expandtab shiftwidth=4 softtabstop=4

# WeCase -- Linux Sina Weibo Client
# Copyright (C) 2013 Tom Li
# License: GPL v3 or later.


class Main:
# your code...
```

`WeCase -- Linux Sina Weibo Client` 可以换成对特定某个模块的简介；`Tom Li` 应替换为你的真实姓名，就像 Linux 内核中的 _sign-off_ 那样。
## 关于 Python 版本的问题
在现阶段，本项目使用 Python 2.7 开发，这可能在未来会改变 —— 如果 Python SDK 被移植到 Python 3。Python 3 处理中文编码有巨大的优势，而 Python 2.7 则需要不断进行编码转换，甚至作者 Guido 也承认了这个设计缺陷。

PyQt 也有同样的问题。处理数据时，也要不断的在 Python 的 `string` 和 Qt 的 `QString`；Python 的 `list` 和 Qt 的 `StringList` 之间不停转换。而 Python 3 则会自动映射数据类型，无需转换。

不过，我希望在现阶段，不要使用任何 Python 3，以便降低之后开发的难度。