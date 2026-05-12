# 4. 面向对象编程

> *十分奇怪的是，当矮牵牛花盆坠落时，它脑海中唯一闪过的念头是“噢，不，又来了”。许多人猜测，如果我们确切知道为什么矮牵牛花盆会那样想，我们对宇宙本质的了解将比现在多得多。*
> 
> ——道格拉斯·亚当斯，《银河系漫游指南》

本章将深入探讨面向对象编程的细节，这是 Vala 的核心编程范式，包括类、接口、多态性以及用于组件松散绑定的信号机制。

## 概念

面向对象编程是一种起源于 20 世纪 60 年代的软件架构方法。当人们意识到软件系统日益增长的复杂性需要比以前更高的抽象级别时，这种方法便被发明了出来。

这并不打算作为面向对象编程（OOP）的介绍——OOP 本身就是一个可以写一整本书的主题——而是快速回顾一下核心概念，以便你熟悉相关术语：

**对象**：基本思想是将程序视为一组结合了状态和行为的对象。对象通过相互通信来解决算法问题。

**类**：类模拟了“现实世界”中的实体，有时也称为问题域。对象的类通过成员变量（封装状态）和方法（封装行为）来定义其具体特征。

**实例**：实例是对象的运行时表示。一个类的两个不同实例共享相同的行为（因为它们属于同一个类），但可能具有不同的状态（由其成员变量的值表示）。创建实例的过程称为实例化。术语“实例”和“对象”经常互换使用。

**成员变量**：成员变量封装了对象的状态，即其属性。为了便于实现数据隐藏的概念，成员变量通常应该是私有的。所有的修改都应该通过类本身的行为来完成。

**方法**：对象通信基于方法调用。方法非常类似于一个函数，它存在于类的范围内，并能访问当前实例的成员变量。

**继承**：一个类可以从另一个类（称为超类）继承行为。类层次结构可用于建模问题域中适用的关系。

**多态性**：当方法调用的解析不依赖于对象的静态类型，而是依赖于其动态类型时——从而将解析过程从编译时推迟到运行时——我们说这门语言支持多态性。

**抽象类**：在类中添加一个没有定义（即缺少代码块）的方法，会使该类成为抽象类。在类层次结构中，抽象类可用于指定一个公共接口，并由子类定义实际的实现。抽象类的对象不能被实例化。

**接口**：接口是方法声明的集合，它为继承此接口的类定义了一个 API 契约。

让我们看看这些概念在 Vala 中是如何实现的。

## 类



### 可见性

上一章已经介绍了访问修饰符 `public` 和 `private`。在面向对象编程的语境下，Vala 允许通过四个访问修饰符 `private`、`internal`、`protected` 和 `public` 对可见性进行更精细的限制：

- **私有**：访问仅限于当前作用域所定义的 `class` 或 `struct`。
- **内部**：访问仅限于当前 *包*（*package*）——这在创建库时非常有用。
- **受保护**：访问仅限于当前 `class` 及其所有子类。
- **公有:** 不施加任何访问限制。

### 继承

Vala 支持单继承：一个 `class` 可以继承自零个或一个超类，并加上任意数量的 `interface`。

**GLib.Object** 如前所述，在定义新类时，Vala 不要求继承自某个超类。它也不会隐式地为新定义的类添加任何超类。不过，某些特性只有在你的类派生自 `GLib.Object` 时才可用。

一个没有（直接地或通过某个超类）派生自 `GLib.Object` 的类被称为*纯类*、*普通类*或*轻量级类*。在本书中，我们将使用“普通类”这一术语。

### 构造

构造函数是使用操作符 `new` 创建新实例时首先运行的代码。虽然构造函数是可选的，但建议用于初始化成员变量或获取资源。Vala 中有四种构造函数：*默认*构造函数、*命名*构造函数、*构造块*和*静态构造块*：

- **默认构造函数**：默认构造函数与其类同名。它不返回任何值（指定 `void` 是被禁止的，因为它已经“返回”了实例），但可以接受参数列表。它可以 `throw` 错误。允许指定前置条件和后置条件（特殊参数 `result` 在构造函数上下文中没有意义，因此被禁止）。

- **命名构造函数**：由于 Vala 不支持方法重载，除了唯一的默认构造函数外，还允许存在多个命名构造函数。除了命名方式外，命名构造函数必须遵循与默认构造函数相同的规则。

- **构造块**：仅适用于派生自 `GLib.Object` 的类。构造块在类向底层 `glib` 类型系统注册后立即运行。它们可以作为其他构造函数的替代或补充使用。构造块不接受任何参数，也不支持前置条件或后置条件。

- **静态构造块**：有时需要在首次创建类的实例时执行额外的初始化。普通类也支持静态构造块。

以下代码清单展示了所有有效类型的构造函数：

```
1   class Class : Object
2   {
3       static construct
4       {
5           stdout.printf( "static construction block\n" );
6       }

8       public Class()
9       {
10           stdout.printf( "default constructor\n" );
11       }

13       public Class.with_param( int x )
14       {
15           stdout.printf( "named constructor\n" );
16       }

18       construct
19       {
20           stdout.printf( "construct block\n" );
21       }
22   }

24   void main()
25   {
26       var c = new Class();
27       var d = new Class();
28       var e = new Class.with_param( 10 );
29   }
```

运行此代码会产生以下消息序列：

```
1   static construction block
2   construct block
3   default constructor
4   construct block
5   default constructor
6   construct block
7   named constructor
```

我们可以观察到，静态构造块首先运行（但仅运行一次），然后是按实例运行的构造块，之后是默认构造函数。如果使用了*链式调用*（参见下文），命名构造函数和默认构造函数的顺序可能会改变。

**链式调用**：有两种链式调用构造函数的方式：*向上链式调用*到超类，以及*交叉链式调用*到同一类中另一个更通用的构造函数：

- **向上链式调用**：不带任何参数的默认构造函数会自动向上链式调用到超类。如果你的默认构造函数至少有一个参数（该参数不包含默认参数值），那么这个自动机制将不再有效。在这种情况下，你需要使用 `base` 关键字显式地进行向上链式调用：

```
1   class Base
2   {
3       public Base( int x )
4       {
5           stdout.printf( "base constructor\n" );
6       }
7   }

9   class Class : Base
10   {
11       public Class()
12       {
13           stdout.printf( "default constructor\n" );
14           base( 10 ); // 如果这行缺失，你将得到：
15           // "error: unable to chain up to base constructor requiring arguments"
16       }
17   }

19   void main()
20   {
21       var c = new Class();
22   }
```

- **交叉链式调用**：当实例可以通过不同的输入参数集合创建时，多个命名构造函数通常很有帮助。通常，你会定义一个通用构造函数，然后从更具体的构造函数中调用它。交叉链式调用可以使用 `this` 关键字完成：

```
1   public class Point : Object
2   {
3       public double x;
4       public double y;

6       public Point( double x, double y )
7       {
8           this.x = x;
9           this.y = y;
10       }

12       public Point.rectangular( double x, double y )
13       {
14           this( x, y );
15       }

17       public Point.polar( double radius, double angle )
18       {
19           this.rectangular( radius * Math.cos(angle), radius * Math.sin(angle) );
20       }
21   }

23   void main()
24   {
25       var p1 = new Point.rectangular( 5.7, 1.2 );
26       var p2 = new Point.polar( 5.7, 1.2 );
27   }
```

### 析构

如果你想在实例被释放之前（作为最后一个引用被移除的结果）执行一段代码，你可以定义一个遵循以下规则的析构函数：

- 它必须与类同名，并在前面加上波浪号（`~`）。
- 不能指定访问修饰符，因为它不能被显式调用（运行时隐式调用它）。
- 不允许返回值或接受任何参数。
- 不能抛出错误或支持前置/后置条件。

```
1   public class Destructor
2   {
3       ~Destructor()
4       {
5           stdout.printf( "destructor" );
6       }
7   }
```

不允许有多个析构函数。



### 成员变量

类中的成员变量用于定义状态。一个对象可以包含任意数量的成员变量。成员变量可以具有可选的访问修饰符和可选的初始值。如果未指定初始值，成员变量将被初始化为 `0`（或者 `null`）。默认情况下，成员变量是*实例成员*，即它们的值与类的实际实例相关联：

```
1   public class MyClass
2   {
3       private int x;
4       protected int y = 10;
5       public int z;
6   }

8   void main()
9   {
10       var c = new MyClass();
11       c.x = 10; // 错误：拒绝访问私有成员 `MyClass.x'。
12       c.z = 20; // 正确
13   }
```

也可以声明*类级别*的成员变量。为此，你需要使用 `static` 修饰符以及完全限定的引用（以类名作为前缀）：

```
1   public class MyClass
2   {
3       public static int x;
4   }

6   void main()
7   {
8       MyClass.x = 10; // 正确
9   }
```

你也可以通过实例来引用静态成员变量。将前面代码中的 `main()` 函数修改为：

```
1   void main()
2   {
3       MyClass.x = 10; // 正确

5       var obj1 = new MyClass();
6       print( "obj1.x = %d\n", obj1.x ); // => "obj1.x = 10"
7       var obj2 = new MyClass();
8       print( "obj2.x = %d\n", obj2.x ); // => "obj2.x = 10"
9   }
```

不过，这种形式并不推荐，因为它可能导致混淆：你无法再清晰地知道你引用的是一个类级别的成员变量。

### 类常量

如果你需要在类的作用域内使用一个常量值，可以将其定义为 `const`。这看起来与在命名空间中定义的常量非常相似：

```
1   public class MyClass
2   {
3       public const int y = 42;
4   }
```

与命名空间中的常量相比，类常量支持访问修饰符。

### 枚举

包含在类作用域中的枚举，其行为与命名空间中的枚举完全相同。

#### 注意

当前版本的 Vala 编译器（撰写本文时为 0.46 版本）会忽略类作用域中枚举的访问修饰符——它总是被视为 `public`。

### 方法

类中的方法用于定义行为。一个对象可以包含任意数量的方法。如前一章所示，方法可以具有复杂的定义，包括访问修饰符、参数列表、错误和契约规范。方法还需要一个代码块作为主体。

```
1   public class MyClass
2   {
3       public int callme()
4       {
5           return 42;
6       }
7   }

9   void main()
10   {
11       var c = new MyClass();
12       var x = c.callme();
13   }
```

与成员变量类似，有一种使用 `static` 修饰符定义类级别方法的方式，也称为*类方法*：

```
1   public class MyClass
2   {
3       public static int callme()
4       {
5           return 42;
6       }
7   }

9   void main()
10   {
11       var x = MyClass.callme();
12   }
```

与前面的代码相同，虽然你*可以*在实例上调用静态的类级别方法，但注意——为了避免混淆——不推荐这样做。以下代码会触发编译器警告 "Access to static member `MyClass.callme` with an instance reference"：

```
1   void main()
2   {
3       var obj = new MyClass();
4       var x = obj.callme(); // 触发编译器警告
5   }
```

#### 注意

调用类方法*不会*创建类的新实例；因此它也不会触发静态构造块。

### 抽象类

Vala 支持*抽象类*的概念，即不能被实例化的类。只有抽象类可以包含*抽象方法*（没有代码块作为主体的方法）。要声明一个抽象类，请使用修饰符 `abstract`：

```
1   public abstract class AbstractBaseClass
2   {
3       public abstract void doit();
4   }
```

对于任何继承自抽象类的非抽象类，你必须实现所有抽象方法。否则，你将会得到一个编译器错误：

```
1   错误：`ConcreteClass' 没有实现抽象方法 ` AbstractBaseClass.doit'
```

为了表明你在实现一个抽象方法，请使用修饰符 `override`：

```
1   public abstract class AbstractBaseClass
2   {
3       public abstract void doit();
4   }

6   public class ConcreteClass : AbstractBaseClass
7   {
8       public override void doit()
9       {
10           // ...
11       }
12   }

14   void main()
15   {
16       var c = new ConcreteClass();
17   }
```

### 多态性

Vala 通过*虚*方法支持多态性。考虑以下示例，其中调用的方法取决于变量的静态类型：

```
1   class One
2   {
3       public void doit()
4       {
5           stdout.printf( "One does it!\n" );
6       }
7   }

9   class Two : One
10   {
11       public void doit()
12       {
13           stdout.printf( "Two does it!\n" );
14       }
15   }

17   void main()
18   {
19       One one = new One(); // 静态类型 == 动态类型
20       one.doit();

22       Two two = new Two(); // 静态类型 == 动态类型
23       two.doit();

25       One what = new Two(); // 静态类型 != 动态类型
26       what.doit();
27   }
```

运行此代码将产生以下输出：

```
1   One does it!
2   Two does it!
3   One does it!
```

尽管 `what` 变量的实际（动态）类型是 `Two`，但编译器调用了超类中的方法；因此它的行为就像它是 `One` 类型一样。

编译器在编译时解析要调用的实际方法。在处理类层次结构时，这种行为通常是不希望的（在这个简单的例子中，其价值可能不能完全体现，但考虑*工厂方法*或*类簇*的情况，你并不知道一个方法实际返回的是什么（子）类型）。

让我们修改前一个示例中的类定义，像下面这样使用修饰符 `virtual` 和 `override`：

```
1   class One
2   {
3        public virtual void doit()
4       {
5           stdout.printf( "One does it!\n" );
6       }
7   }

9   class Two : One
10   {
11       public override void doit()
12       {
13           stdout.printf( "Two does it!\n" );
14       }
15   }

17   void main()
18   {
19       One one = new One(); // 静态类型 == 动态类型
20       one.doit();

22       Two two = new Two(); // 静态类型 == 动态类型
23       two.doit();

25       One what = new Two(); // 静态类型 != 动态类型
26       what.doit();
27   }
```

如果我们现在运行它，我们会得到预期的行为：

```
1   One does it!
2   Two does it!
3   Two does it!
```

**链式向上调用**：有时你想要*扩展*一个（虚）方法的实现，而不是完全替换它；因此你需要一种方式向上调用到超类。这可以通过关键字 `base` 来实现，在任何一个有超类的类的方法中，`base` 都指向当前实例的超类部分：

```
public void doit()
{
    stdout.printf( "Two does it!\n" );
    base.doit();
}
```



### 信号

`Signals`是用于实现单向方法调用松耦合的一种机制。一个`signal`代表一个事件，代码的其他部分可以订阅该事件，并在事件被触发（即*发射*，这是常见的技术术语）时收到通知。请参考以下示例程序：

```
1   public class Test : Object
2   {
3       int counter;

5       public signal void ring( int a );

7       public void trigger()
8       {
9           ring( counter++ );
10       }
11   }

13   public void ringHandler( Test source, int a )
14   {
15       stdout.printf( "ringHandler called: %d\n", a );
16   }

18   void main()
19   {
20       var t = new Test();

22       t.ring.connect( ringHandler );

24       t.ring.connect( ( source, a ) => {
25           stdout.printf( "%d\n", a );
26       });

28       t.trigger();
29   }
```

`Signals`属于类的接口。其声明类似于没有方法体的方法：

```
1   public signal void ring( int a );
```

要为某个`signal`添加信号处理程序（有时也称为*监听器*），需调用该`signal`的`connect`方法，传入一个`delegate`或一个具有匹配签名的匿名方法：

```
1   t.ring.connect( ( source, a ) => {
2       stdout.printf( "%d\n", a );
3   });
```

`Signals`通过像调用方法一样的方式被发射：

```
1   ring( counter++ );
```

监听器必须具有兼容的签名 ²²，例如，参数列表需与信号声明的参数一致，同时将*源对象*（即信号所属类的实例）作为第一个参数插入：

```
1   public void ringHandler( Test source, int a ) { ... }
```

#### 注意

当前版本的编译器未提供对信号的访问控制。它们必须是**public**的，并且任何人都可以`connect`到信号以及触发其发射。

**断开连接** 从信号中断开事件处理程序有两种方式：

*   要么以传递给`connect`方法的相同参数调用信号上的`disconnect`方法；
*   要么保存`connect`返回的`ulong`返回值（即*信号处理程序 ID*），并在调用`disconnect`时使用。

### 属性

直接访问成员变量通常是不理想的（数据隐藏是面向对象编程的核心目标之一）。为了访问私有成员变量的值，会创建特殊的*getter*和*setter*方法（也称为*访问器*）。

Vala 为这类访问器提供了一种特殊语法，称为*属性*。属性是成员变量及其关联的读写访问器方法的组合。关键字`get`引入 getter；子句`set`定义 setter：

```
1   public class Person
2   {
3       private string _name = "No Name";

5       public string name {
6           get { return _name; }
7           set { _name = value; }
8       }
9   }

11   void main()
12   {
13       var p = new Person();
14       p.name = "Dr. med. Wurst"; // 调用 setter
15       stdout.printf( "The person's name is: %s\n", p.name ); // 调用 getter
16   }
```

Getter 方法必须返回属性指定类型的值。对于 setter 方法，关键字`value`是输入参数的占位符。由于这些访问器方法包含标准代码块，它们具有与其他方法相同的可能性——包括访问变量以及调用任何其他方法。

如果如下例所示，访问器方法仅代理对**private**成员变量的访问，则可以进一步简化属性的定义：

```
1   public class Person
2   {
3       public string name {
4           get;
5           set;
6           default = "No Name";
7       }
8   }
```

这会自动创建一个对应的私有成员变量来*支持*该属性，并实现必要的访问器方法。可选的**default**子句在需要为属性提供初始值时非常有用。

**通知** 属性的另一个便利功能是对*通知*的内置支持：每个继承自`GLib.Object`的类都有一个名为`notify`的`signal`。每当任何属性发生变化时，都会发射此信号。您可以`connect`一个监听器并按如下方式处理通知：

```
1   obj.notify.connect( (source, property) => {
2       stdout.printf( "Property '%s' has changed!\n", property.name );
3   });
```

如果您只对某个特定属性感兴趣，可以使用订阅运算符`[]`将处理程序仅连接到该属性：

```
1   obj.notify["name"].connect( source, property ) => {
2       stdout.printf( "Name property has changed!\n" );
3   };
```

#### 注意

由于底层`glib`实现的限制，在引用特定属性时，需要使用属性名的字符串表示形式，其中下划线（`_`）会被替换为破折号（`-`）。例如，属性`this_is_a_property`将变为`"this-is-a-property"`。

### 接口

Vala 中的接口类似于抽象类。虽然一个类只能有一个超类，但它可以将多个接口作为前置条件。一个接口也可以有一个或多个其他接口作为前置条件。因此，接口不支持成员变量。

接口可以包含抽象方法或带有实现的方法（后者被视为虚拟方法）。接口也支持信号和属性。

## 面向对象编程与类型系统

如前所述，在 Vala 的类型系统上下文中，类（和接口）是引用类型。它们在运行时*注册*到类型系统，这允许一些特殊功能：

### 运行时类型信息

虽然良好的面向对象编程实践不依赖于对象的实际类型（即最好使用多态而非类型检查），但有时可能需要这样做。`is`运算符允许您检查对象是否为某个特定类型的实例：

```
1   public interface SomeInterface {}
2   public abstract class AbstractBaseClass {}
3   public class ConcreteClass : AbstractBaseClass, SomeInterface {}
4   public class SomeClass {}

6   void main()
7   {
8       var x = new ConcreteClass();
9       bool b = x is SomeInterface;     // => true
10       bool c = x is ConcreteClass;     // => true
11       bool d = x is AbstractBaseClass; // => true
12       bool e = x is SomeClass;         // => false
13   }
```

除此之外，每个继承自`GLib.Object`的类实例都可以访问`get_type()`方法，该方法返回一个表示该实例类型的对象：

```
1   public class Cat : Object {}

3   void main()
4   {
5       var cat = new Cat();
6       Type aType = cat.get_type();
7       string aName = aType.name(); => "Cat"
8   }
```

虽然打印类型名并非特别有用，但运行时类型信息的魅力在于能够基于该类型创建新实例。使用类方法`Object.`**new**`()`：

```
1   public class Cat : Object {}

3   void main()
4   {
5       var cat = new Cat(); // Cat
6       Type aType = cat.get_type();
7       var cat2 = Object.new( aType ); // Another cat
8       var cat3 = Object.new( typeof( Cat ) ); // Triplets!
9   }
```

请注意，您也可以将`typeof()`运算符应用于类名：这将返回一个类或接口的类型对象。



### 动态类型转换

使用 `as` 运算符进行*动态类型转换*，是使用 `is` 运算符的另一种方案。该运算符会在运行时检查右侧操作数的动态类型，如果类型匹配则返回参数本身，否则返回 `null`：

```
1   public class Animal {}
2   public class Cat : Animal {}
3   public class Dog : Animal {}

5   void main()
6   {
7       var cat = new Cat();
8       var dog = new Dog();

10       Animal catAnimal = cat; // => 无需操作，向上转换
11       Cat stillACat = catAnimal as Cat; // => 成功，有效的向下转换
12       Dog dogAnimal = cat as Dog; // => null，无效的向下转换
13       Dog d2 = (Dog) cat; // => 未定义，运行时警告
14   }
```

#### 警告

如果你使用静态类型转换一节中介绍的静态类型转换语法，Vala 会插入一个*受检查的*动态转换，该转换**不会**产生 `null`，但会在运行时发出 `glib` 警告。^(²³)

## 泛型

*泛型编程*是一种编写算法的编程思想，这些算法操作的值与其实际类型无关。Vala 支持*泛型类*、*泛型结构体*和*泛型接口*。泛型类型规范附加在 `class`/`struct`/`interface` 名称后的尖括号（`<` 和 `>`）中。在其作用域内，可以通过名称引用泛型类型。下面是一个托管数组列表的示例，该列表操作类型为 `T` 的元素：

```
1   interface List<G>
2   {
3       public abstract void add( G element ); // 在末尾添加一个元素
4       public abstract G peek(); // 返回最后一个元素
5       public abstract void remove(); // 移除最后一个元素
6   }
```

接下来创建一个具体类，该类使用 Vala 数组实现此接口：

```
1   class MyList<G> : List<G>
2   {
3       G[] array;

5       public void add( G element )
6       {
7           array += element;
8       }

10       public G peek()
11       {
12           return array[array.length - 1];
13       }

15       public void remove()
16       {
17           array[array.length - 1] = null; // 省略此步骤会导致内存泄漏
18           array.resize( array.length - 1 );
19       }
20   }
```

现在，我们用一个 `string` 类型的 `List<string>` 来测试一下：

```
1   void main()
2   {
3       var q = new MyList<string>();
4       q.add( "第一个字符串\n" );
5       q.add( "第二个字符串\n" );
6       stdout.printf( "%s", q.peek() );
7       q.remove();
8       stdout.printf( "%s", q.peek() );
9   }
```

运行这段代码会得到预期的输出：

```
1   第二个字符串
2   第一个字符串
```

## 类 vs 结构体

由于 Vala 结构体可以包含方法，因此有时可能不需要使用类，例如，当你只想提供一些对一组分组数据进行操作的辅助方法时。不过要注意，结构体是在栈上分配的（因此在赋值时会被复制），而类是在堆上分配的。

实际上，决定何时使用类或结构体甚至更为复杂：除了普通类和从 `GLib.Object` 派生的类之外，还有第三种尚未提及的类类型：*紧凑类*。

紧凑类不会在底层 glib 类型系统中注册，也不支持引用计数或私有字段。不过，你可以使用非托管属性，因为这些属性只是标准方法的语法糖。从 Vala 0.40 开始，紧凑类甚至可以支持虚方法和抽象方法。紧凑类所需内存更少，实例化速度也比普通类快得多。由于它们也是基于引用的，因此可能是使用结构体的一种替代方案。

你可以通过使用代码属性 `Compact` 来声明一个紧凑类：

```
1   [Compact]
2   public class Example
3   {
4       public void foo()
5       {
6           stdout.printf( "我是一个紧凑类！\n" );
7       }
8   }

10   void main()
11   {
12       var example = new Example();
13       example.foo(); // => "我是一个紧凑类"
14   }
```

## 总结

我们已经介绍了面向对象编程的核心概念及其在 Vala 中的实现。信号机制是一种松散耦合组件的方式。使用接口来提取公共行为。泛型有助于制定适用于所有类型对象的算法。

脚注 1   2   3   4

