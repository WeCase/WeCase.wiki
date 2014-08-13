# 依赖关系

* [Python 3.2+](http://www.python.org/download/releases/3.3.4/)
* [pycurl](https://github.com/pycurl/pycurl)
* [Qt](http://qt-project.org/) 4 / [PyQt](http://www.riverbankcomputing.co.uk/software/pyqt/intro) 4
* [rpweibo](https://github.com/WeCase/rpweibo)
* [notify2](https://pypi.python.org/pypi/notify2)

## rpweibo
[rpweibo](https://github.com/WeCase/rpweibo) 是 WeCase Project 开发的微博 API 简易封装层。它采用 Python 标准的 [Distutils](http://docs.python.org/3/library/distutils.html) 进行分发，而 WeCase 使用 Autotools，如果在打包时混用两种构建系统会出现困难。

而且虽然这仅仅是 WeCase 的运行时依赖，但缺少此依赖会导致 WeCase 在配置时出现错误，无法继续。因此鼓励独立打包。

## notify2
[notify2](https://pypi.python.org/pypi/notify2) 是一个 DBus 通知的 Python 接口。它采用纯 Python 实现，同时兼容 Python 2/3，而且几乎百分之百兼容传统的 [notify-python](http://www.galago-project.org/news/index.php)。

它采用 Python 标准的 [Distutils](http://docs.python.org/3/library/distutils.html) 进行分发；采用 BSD 许可证。建议单独打包，许多其它的软件也可能从中受益。

这是 WeCase 的运行时依赖，缺少此依赖虽然会导致警告，并且导致程序的通知功能被禁用，但不会破坏程序的配置和运行。这也方便了 WeCase 的 Windows 和其它平台的移植。

## Qt 4 / PyQt 4
[Qt](http://qt-project.org/) 项目不需更多的介绍，[PyQt](http://www.riverbankcomputing.co.uk/software/pyqt/intro) 则是 Qt 的 Python 绑定。WeCase 使用它们的 Qt 4 版本，短期内不会使用 Qt 5。

值得打包者注意的是，虽然它们仅仅是 WeCase 的运行时依赖，但是 WeCase 使用了来自 Qt 的开发工具来生成资源文件，包括但不限于 `pyrcc4` 和 `pyuic4`，因此，它们也是 WeCase 的编译时依赖。另外，有些发行版将 Qt 和 PyQt 的实用工具单独打包发行，需要进行安装。

WeCase 目前没有使用 [Phonon](http://phonon.kde.org/), [QML](http://qt-project.org/doc/qt-5.0/qtqml/qtqml-index.html) (Qt Declarative / Qt Quick), [QWebkit](http://qt-project.org/wiki/QtWebKit)，因此，对于软件包拆分更细的发行版打包者，不需要让 WeCase 依赖以上组件。

另外，已知在 [ArchLinux](https://www.archlinux.org/) 上，Qt 4 / PyQt 4 的实用工具按照 ArchLinux 的 [Qt 4 / Qt 5 并行原则](https://wiki.archlinux.org/index.php/Qt#Installation)，都被增加了 `qt4` 的后缀，导致 WeCase 0.06 Beta 4 无法正常编译。该问题应该已经在 WeCase 0.06 Beta 5 中解决；而 openSUSE 的 uic 工具叫做 `py3uic4`，程序无法正确检测，这也在 WeCase 0.06 Beta8 中解决。

如果你的 lrelease, pyuic 或 pyrcc 工具名称不同，参见下文进行特别指定。

# 主程序

WeCase 是一个纯 Python 程序，没有包括任何的 C 代码或其它静态代码，但由于 WeCase 需要一定的灵活性和便利性，因此采用了预处理技术和 Autotools。它使用标准的 Autotools 程序，可以按照常规的构建方法构建，但有几点需要注意。

* 请在独立目录下构建
* 请注意 Autotools 的版本
* 特别指定程序路径
* 请留意附加配置选项，设置 `pkgprovider`
* 参考

## 请在独立目录下构建

同 [GCC](http://gcc.gnu.org/) 一样，我们也不支持在源代码根目录进行 `./configure; make; make install` 的操作，这除了导致代码树混乱外，在 WeCase Project 中是不被支持和无人测试的行为，我们不保证这样做不会出现预期外的错误，或可以正确的配置程序。

我们建议建立一个 `build` 目录，进入此目录后，使用 `../configure` 调用上层目录的脚本进行配置。

## 请注意 Autotools 的版本

由于平台采用的 Autotools 版本参差不齐，我们后退取舍，使用 Autotools 1.11 (aclocal 1.11 / automake 1.11)，如果此版本对于你的发行版来说太旧，可以对其进行 `autoreconf` 的处理，以便生成新的 Autotools 文件和脚本，代码树内已经备有一个 `./bootstrap.sh` 专门用来做这个。

## 特别指定程序路径

`./confiruge` 允许用四个 Shell 环境变量指定某些程序路径

    Some influential environment variables:
      PYTHON      the Python interpreter
      LRELEASE    the Qt4 Linguist compiler
      PYUIC4      the PyQt4 UI compiler
      PYRCC4      the PyQt4 resource compiler

如果你的系统中，以上程序的路径或名称不能被自动识别或识别错误，可手工指定。路径**应为程序的绝对路径**。

一般情况下请不要进行指定。

## 请留意附加配置选项，设置 `pkgprovider`

配置程序时，所有 Autotools 提供的 `./configure` 标准附加选项都可以使用。WeCase 还提供了几个额外的选项，供发行版开发者使用。

`--with-pkgprovider=ORGANIZATION` 可指定包的提供者 —— 我们时常会在软件的“关于”处看到“此版本由 Fedora Linux 供应”，比如 LibreOffice —— 这个选项就是为了起到这样的效果。我们建议打包者们都应该设置此选项，将其设置为发行版的名称或发行组织的名称，与其它的软件保持一致。

而 `--with-bugurl=URL` 可指定 Bug Tracker 的地址 —— 正如我们时常看到，如 GCC *For bug reporting instructions, please see: <https://bugs.gentoo.org/>* 中的 Bug Tracker 并非上游而是发行版自己的一样 —— 但我们不建议打包者对其进行设置，WeCase 处于初期开发阶段，我们希望所有的 Bug 都会直接反馈到上游。此选项为有特殊需求的发行版或打包者，以及未来的开发预留。

## 参考

打包者可以参考 *gentoo-zh* 源对于 WeCase 的 ebuild 稳定版构建脚本。

* [net-misc/WeCase](https://github.com/microcai/gentoo-zh/blob/master/net-misc/WeCase/WeCase-0.06_beta8.ebuild)
* [dev-python/sinaweibopy3](https://github.com/microcai/gentoo-zh/blob/master/dev-python/rpweibo/rpweibo-0.0.1.ebuild)
* [dev-python/notify2](https://github.com/microcai/gentoo-zh/blob/master/dev-python/notify2/notify2-0.3-r1.ebuild)