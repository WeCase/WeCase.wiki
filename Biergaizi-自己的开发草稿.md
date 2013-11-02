WeCase 代码架构已经到了崩溃的边缘。新的架构应该是：

* 前后端分离。微博相关的模型类不应该依赖于 Qt。因此，GUI 也将从一个 print 的界面或者 ncurse 开始。
* 可测试的，TDD 的。测试模型不应该需要渣浪的 OpenAPI。
* 可能需要尝试一些更好的 OOP 理念。
* 采用一些合理的设计模式。
* 不使用 Qt 的 linguist，使用 GNU gettext。因为 Qt 不是程序的全部。