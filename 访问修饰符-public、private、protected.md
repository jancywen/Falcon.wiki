一个类可以有多个 public、protected 或 private 标记区域。每个标记区域在下一个标记区域开始之前或者在遇到类主体结束右括号之前都是有效的。成员和类的默认访问修饰符是 private。
* **公有**(**public**)成员在程序中类的外部是可访问的。
* **私有成员**(**private**)变量或函数在类的外部是不可访问的，甚至是不可查看的。只有类和友元函数可以访问私有成员。

实际操作中，我们一般会在私有区域定义数据，在公有区域定义相关的函数，以便在类的外部也可以调用这些函数
* **保护成员**(**protected**)变量或函数与私有成员十分相似，但有一点不同，保护成员在派生类（即子类）中是可访问的。

### 继承中的特点
有public, protected, private三种继承方式，它们相应地改变了基类成员的访问属性。

* 1.**public 继承**：基类 public 成员，protected 成员，private 成员的访问属性在派生类中分别变成：public, protected, private

* 2.**protected 继承**：基类 public 成员，protected 成员，private 成员的访问属性在派生类中分别变成：protected, protected, private

* 3.**private 继承**：基类 public 成员，protected 成员，private 成员的访问属性在派生类中分别变成：private, private, private

但无论哪种继承方式，上面两点都没有改变：

* 1.private 成员只能被本类成员（类内）和友元访问，不能被派生类访问；

* 2.protected 成员可以被派生类访问。