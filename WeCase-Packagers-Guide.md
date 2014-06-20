# 依赖关系

* [Python 3.2+](http://www.python.org/download/releases/3.3.4/)
* [sinaweibopy3](https://github.com/WeCase/sinaweibopy)
* [Qt](http://qt-project.org/) 4 / [PyQt](http://www.riverbankcomputing.co.uk/software/pyqt/intro) 4
* [notify2](https://pypi.python.org/pypi/notify2)

## sinaweibopy3
[sinaweibopy3](https://github.com/WeCase/sinaweibopy) 是 WeCase Project 独立维护的 [sinaweibopy](https://github.com/michaelliao/sinaweibopy) 分支，而不是它的 v3 版本，请不要将其混淆。本项目名称和原项目不同，导入时的名称也不同，是 `import weibo3` 而不是 `import weibo`；它可且只可在 Python 3.2 及更高版本运行。

它采用 Python 标准的 [Distutils](http://docs.python.org/3/library/distutils.html) 进行分发，而 WeCase 使用 Autotools，如果在打包时混用两种构建系统会出现困难；它采用 Apache 2 许可证，兼容但不同于 WeCase 的 GPLv3+，捆绑可能会出现一些争议。

介于以上原因，不宜和 WeCase 捆绑安装，即使只有 WeCase 采用此包，也建议单独打包。同时，为了防止不必要的纠纷，我们也向作者申请了一个[例外豁免](https://github.com/michaelliao/sinaweibopy/issues/20)，允许与 WeCase 主程序进行捆绑，虽然我们不鼓励。

虽然这仅仅是 WeCase 的运行时依赖，但缺少此依赖会导致 WeCase 在配置时出现错误，无法继续。这也是我们更加鼓励独立打包的理由。

## notify2
[notify2](https://pypi.python.org/pypi/notify2) 是一个 DBus 通知的 Python 接口。它采用纯 Python 实现，同时兼容 Python 2/3，而且几乎百分之百兼容传统的 [notify-python](http://www.galago-project.org/news/index.php)。

它采用 Python 标准的 [Distutils](http://docs.python.org/3/library/distutils.html) 进行分发；采用 BSD 许可证。建议单独打包，许多其它的软件也可能从中受益。

这是 WeCase 的运行时依赖，缺少此依赖虽然会导致警告，并且导致程序的通知功能被禁用，但不会破坏程序的配置和运行。这也方便了 WeCase 的 Windows 和其它平台的移植。

## Qt 4 / PyQt 4
[Qt](http://qt-project.org/) 项目不需更多的介绍，[PyQt](http://www.riverbankcomputing.co.uk/software/pyqt/intro) 则是 Qt 的 Python 绑定。WeCase 使用它们的 Qt 4 版本，短期内不会使用 Qt 5。

值得打包者注意的是，虽然它们仅仅是 WeCase 的运行时依赖，但是 WeCase 使用了来自 Qt 的开发工具来生成资源文件，包括但不限于 `pyrcc4` 和 `pyuic4`，因此，它们也是 WeCase 的编译时依赖。另外，有些发行版将 Qt 和 PyQt 的实用工具单独打包发行，需要进行安装。

WeCase 目前没有使用 [Phonon](http://phonon.kde.org/), [QML](http://qt-project.org/doc/qt-5.0/qtqml/qtqml-index.html) (Qt Declarative / Qt Quick), [QWebkit](http://qt-project.org/wiki/QtWebKit)，因此，对于软件包拆分更细的发行版打包者，不需要让 WeCase 依赖以上组件。

另外，已知在 [ArchLinux](https://www.archlinux.org/) 上，Qt 4 / PyQt 4 的实用工具按照 ArchLinux 的 [Qt 4 / Qt 5 并行原则](https://wiki.archlinux.org/index.php/Qt#Installation)，都被增加了 `qt4` 的后缀，导致 WeCase 0.06 Beta 4 无法正常编译。该问题应该已经在 WeCase 0.06 Beta 5 中解决。


# 主程序

WeCase 是一个纯 Python 程序，没有包括任何的 C 代码或其它静态代码，但由于 WeCase 需要一定的灵活性和便利性，因此采用了预处理技术和 Autotools。它使用标准的 Autotools 程序，可以按照常规的构建方法构建，但有几点需要注意。

* 请在独立目录下构建
* 请注意 Autotools 的版本
* 请留意附加配置选项，设置 `pkgprovider`
* 参考

## 请在独立目录下构建

同 [GCC](http://gcc.gnu.org/) 一样，我们也不支持在源代码根目录进行 `./configure; make; make install` 的操作，这除了导致代码树混乱外，在 WeCase Project 中是不被支持和无人测试的行为，我们不保证这样做不会出现预期外的错误，或可以正确的配置程序。

我们建议建立一个 `build` 目录，进入此目录后，使用 `../configure` 调用上层目录的脚本进行配置。

## 请注意 Autotools 的版本

由于平台采用的 Autotools 版本参差不齐，我们后退取舍，使用 Autotools 1.11 (aclocal 1.11 / automake 1.11)，如果此版本对于你的发行版来说太旧，可以对其进行 `autoreconf` 的处理，以便生成新的 Autotools 文件和脚本，代码树内已经备有一个 `./bootstrap.sh` 专门用来做这个。

## 请留意附加配置选项，设置 `pkgprovider`

配置程序时，所有 Autotools 提供的 `./configure` 标准附加选项都可以使用。WeCase 还提供了几个额外的选项，供发行版开发者使用。

`--with-pkgprovider=ORGANIZATION` 可指定包的提供者 —— 我们时常会在软件的“关于”处看到“此版本由 Fedora Linux 供应”，比如 LibreOffice —— 这个选项就是为了起到这样的效果。我们建议打包者们都应该设置此选项，将其设置为发行版的名称或发行组织的名称，与其它的软件保持一致。

而 `--with-bugurl=URL` 可指定 Bug Tracker 的地址 —— 正如我们时常看到，如 GCC *For bug reporting instructions, please see: <https://bugs.gentoo.org/>* 中的 Bug Tracker 并非上游而是发行版自己的一样 —— 但我们不建议打包者对其进行设置，WeCase 处于初期开发阶段，我们希望所有的 Bug 都会直接反馈到上游。此选项为有特殊需求的发行版或打包者，以及未来的开发预留。

## 参考

打包者可以参考 *gentoo-zh* 源对于 WeCase 的 ebuild 稳定版构建脚本。

* [net-misc/WeCase](https://github.com/microcai/gentoo-zh/blob/master/net-misc/WeCase/WeCase-0.06_beta7.ebuild)
* [dev-python/sinaweibopy3](https://github.com/microcai/gentoo-zh/blob/master/dev-python/sinaweibopy3/sinaweibopy3-1.1.3.ebuild)
* [dev-python/notify2](https://github.com/microcai/gentoo-zh/blob/master/dev-python/notify2/notify2-0.3-r1.ebuild)