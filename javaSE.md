# Java跨平台原理

高级语言，编写程序不能被计算机直接识别，因此不能直接运行Java程序。于是提供一个Java编译器，将Java源程序编译为class文件，再提供一个虚拟机来执行class文件。Java命令可以启动Java虚拟机，并告诉虚拟机应该加载的类，当虚拟机将类加载进来后，然后将该类翻译为计算机能够识别的指令，从而使编写的程序运行起来。

要想运行Java程序，就必须提供Java的运行环境，环境中包含java虚拟机，将class文件翻译为对应平台能识别的指令，从而让程序在相应的平台下执行起来。

# Java内存区域

## JVM规范层面的运行时数据区

程序计数器PC、虚拟机栈、本地方法栈、堆、方法区。可以记成“三私有、两共享”。

| 区域                   | 是否线程共享 | 作用                                       |
| :--------------------- | :----------- | :----------------------------------------- |
| 程序计数器 PC          | 线程私有     | 记录当前线程执行到哪条字节码               |
| 虚拟机栈               | 线程私有     | 存 Java 方法调用栈帧：局部变量、操作数栈等 |
| 本地方法栈             | 线程私有     | 为 native 方法服务                         |
| **堆 Heap**            | **线程共享** | 存放对象实例，GC 主战场                    |
| **方法区 Method Area** | **线程共享** | 存类元数据、常量、静态变量等概念性内容     |

**直接内存Direct Memory**：不属于JVM运行时数据区，NIO会用，受本机内存限制

```mermaid
flowchart TD
    A["JVM 运行时数据区"] --> B["线程私有"]
    A --> C["线程共享"]

    B --> B1["程序计数器"]
    B --> B2["虚拟机栈"]
    B --> B3["本地方法栈"]

    C --> D["堆 Heap"]
    C --> E["方法区（概念）"]

    D --> D1["新生代"]
    D --> D2["老年代"]

    D1 --> D1a["Eden"]
    D1 --> D1b["Survivor 0"]
    D1 --> D1c["Survivor 1"]

    E --> E1["HotSpot JDK8 实现：元空间 Metaspace"]
```



### 程序计数器（线程私有）

Program Counter Register简称PC寄存器，是JVM运行时数据区中一块非常小的内存空间，用来记录当前线程正在执行的字节码指令的地址（可以理解为”当前执行到哪一行字节码了“）。它是JVM规范中唯一一个不会抛出`OutOfMemoryError`（空间分配失败）的区域，也是理解”线程私有“设计的关键入口。

线程私有：CPU在多线程间切换执行，每个线程都必须独立记住自己执行到哪里。JVM给每个线程分配一个独立的程序计数器，线程切换时格子保留自己的PC值，恢复时接着走。

两个特殊点：

- 执行native方法时，PC值时undefined。PC寄存器记录的是Java字节码的地址，当线程执行native方法（本地方法，由C/C++等实现）时，JVM规范规定此时PC值时未定义的
- 唯一没有OOM的区域。它的大小在JVM启动时就固定了，通常就是一个字长，32位或64位，不岁程序运行增长，也不需要动态分配

### 虚拟机栈和本地方法栈（线程私有）

每个线程创建时，JVM会为它分配一块私有的虚拟机栈。线程每调用一个方法，就会创建一个栈帧（Stack Frame）压入栈中。方法返回时，栈帧弹出。当前正在执行的方法对应的栈帧位于栈顶。

栈帧主要包含四部分：

| 组成部分         | 作用                                                         |
| :--------------- | :----------------------------------------------------------- |
| **局部变量表**   | 存放方法参数和方法内定义的局部变量，以“槽（Slot）”为单位，32 位占一个槽，`long`/`double` 占两个槽 |
| **操作数栈**     | 字节码指令执行时的临时操作数存放区，比如 `iadd` 会从栈顶弹出两个数相加再压回 |
| **动态链接**     | 指向运行时常量池中当前栈帧所属方法的引用，支持方法调用时的符号引用解析 |
| **方法返回地址** | 记录方法正常返回或异常返回后，调用者应该继续执行的位置       |

本地方法栈与虚拟机栈功能非常相似，不过服务的是native方法。**HotSpot 把虚拟机栈和本地方法栈合并成了同一个栈来管理。** 也就是说，在 HotSpot 里你调用 Java 方法和调用 native 方法，用的其实是同一块线程栈空间。这也是为什么很多资料说“HotSpot 中两者是一回事”。

| 对比维度         | **虚拟机栈**                                               | **本地方法栈**                           |
| :--------------- | :--------------------------------------------------------- | :--------------------------------------- |
| **服务对象**     | Java 方法（字节码方法）                                    | native 方法（C/C++ 等实现）              |
| **栈帧结构**     | 规范有明确定义（局部变量表、操作数栈、动态链接、返回地址） | 规范**没有严格规定**，由实现决定         |
| **是否线程私有** | 是                                                         | 是                                       |
| **生命周期**     | 与线程相同                                                 | 与线程相同                               |
| **可能异常**     | `StackOverflowError`、`OutOfMemoryError`                   | `StackOverflowError`、`OutOfMemoryError` |
| **HotSpot 实现** | **合并为同一个栈**                                         | **合并为同一个栈**                       |
| **大小控制**     | `-Xss`（每线程栈大小）                                     | HotSpot 中同样受 `-Xss` 影响             |

### 堆区（线程共享）

Java语境中的堆区域可以形象理解成“一堆东西”，强调无序和动态性。“heap”一词，很早之前指代的是一块可以动态分配和释放内存的区域。Java沿用这一习惯用法，将**存放对象实例的区域**命名为堆区。

HotSpot（JVM的一个具体实现）为了垃圾回收，把堆做分代，如图所示，常见比例是`Eden : S0 : S1 = 8 : 1 : 1`。一个常见的过程如下：

- 新对象绝大多数分配到Eden
- Eden满触发Minor GC（新生代GC）回收
- 存活对象被复制到某个survivor区
- 每熬过一次GC，年龄+1
- 年龄到阈值，默认15，晋升老年代
- 大对象可能直接进老年代（小对象往往生命周期很短）

### 方法区（线程共享）

方法区是JVM规范里的**抽象概念**，不是具体实现。这是一块线程共享的内存区域，用于存放已被虚拟机加载的类信息、常量、静态变量、即时编译器编译后的代码等数据。具体怎么实现由虚拟机自己决定。HotSpot 的实现变化如下：

- JDK 7 及以前：方法区常用 **永久代 PermGen** 实现；
- JDK 8 以后：永久代移除，改用 **元空间 Metaspace**；
- 元空间使用**本地内存**，不再占 Java 堆。



# 类与对象

Java以类为组织单元，定义类为Java的数据类型，该数据类型属于引用数据类型

```java
public class 类名{
    
}
```

Java中，使用方法来描述行为，定义如下：

```java
//[]表示内容可有可无
访问修饰符 返回值类型 方法名([参数列表]){
    
}
```

类和对象的关系：类是描述多个事务共有特征和行为的抽象体。而对象是具体的事物。

```java
类名 对象名=new  类名();
对象名.属性名=属性值;
```

----------------------

## java创建类与对象的内存分配规则：

遵循**“栈管引用，堆管实例“**，方法区管类信息”的核心原则。

**三个关键区域：**

- 堆（Heap）：所有对象实例（new出来的东西）和数组都放在这里
- 栈（Stack）：每个线程私有。存放局部变量、方法调用的栈帧，以及对象的引用（地址指针）
- 方法区（Method Area/Metaspace）：存放类的结构信息（字段、方法字节码）、静态变量（static）、常量池等。

**类加载的内存分配：**当首次使用某个类时，JVM会进行类加载：

- 分配位置：方法区
- 分配内容：类的元数据（方法表、字段表）、静态变量、常量池
- 规则：静态变量不存放在堆中的对象里，而是存放在方法区的class对象中，无论创建多少个该类的实例，静态变量只有一份，全局共享。

**实例化时的内存分配：**

- JVM根据类元数据计算对象所需内存大小。优先在堆的TLAB（Thread Local Allocation Buffer，线程本地分配缓冲区）中分配，避免多线程锁竞争。如果TLAB空间不足，则在Eden（伊甸园区）公共区域分配。
- 初始化零值，对象已存在，但不是你赋的值
- 设置对象头：
  - 运行时元数据
  - 类型指针

- 执行构造方法：将堆内存中实例变量赋值为指定初始值。

## this关键字

`this` 存储在栈帧中**，但它存储的值（地址）**指向堆中的当前对象实例。

静态方法（`static`）没有 `this`，因为它属于类而非对象，所以 JVM 不会给它传对象地址。

## 构造方法

一种特殊的方法，主要用于创建对象以及完成对象的属性初始化操作，**不能被对象调用！**

```java
访问修饰符 类名([参数列表]){
    this.属性名=属性值;
}
```

## 对象数组

用于储存多个对象。

在JVM看来，数组（基本类型数组还是对象数组）本质上都是对象

```java
public class Test{
    public static void main(String [] args){
        Student[] students=new Student[2];//在堆中创建容器，栈中创建引用
        Student[0]=new Student([...]);
        Student[1]=new Student([...]);//创建实例
    }
}
```

# 方法重载

在同一个类中，**方法名相同，参数列表不同**的多个方法构成方法重载。

```java
public class aaa{
    public int sum(int a){}
    public int sum(int a,int b){}
}
```

构造方法也是方法，因此构造方法也可以重载。

this调用构造方法：必须是这条构造方法中的第一条语句

```java
public c(){
    this(1,2,3);
}
```

# 封装

封装就是将类的部分属性和方法隐藏起来，不允许外部程序直接访问，只能通过该类提供的公开方法来访问类中定义的属性和方法。封装是面向对象的三大特征之一（封装、继承、多态）。

```java
public class Person{
    int age;
    int who;
    public void changeAge(int a){
        this.age=a;
    }
}
public class test{
    public static void main(String args[]){
        Person p1=new Person(1,2);
        p1.age=3;//这个属性收到保护，只能通过类公开方法来从外部访问
        p1.changeAge(3);
    }
}
```

## 包

包是Java中的专业词汇，包的本质就是一个文件夹。

包可以对我们编写的类作分类，可以防止命名冲突和访问权限控制。

```java
package 包名;
```

包名一般都是由小写字母和数字组成，每个包之间使用.隔开，换言之，每出现一个”.“就是一个包

包名一般都含有前缀，比如个人/组织就是org.姓名.分类/com.公司名称

为了使用不在同一包中的类，需要使用import关键字引入这个类：

```java
import 包名.类名;//类的全限定名
```

## 访问修饰符

就是控制访问权限的修饰符号

类的访问修饰符只有两种：public，修饰符和默认修饰符。public表示类可以公开访问（import后访问），默认修饰符表示该类只能在同一个包中访问

访问修饰符作用范围速查表：

| 修饰符           | 同类（Class） | 同包（Package） | 子类（不同包） | 全局（任意位置） |
| :--------------- | :------------ | :-------------- | :------------- | :--------------- |
| **`private`**    | ✅ 是          | ❌ 否            | ❌ 否           | ❌ 否             |
| **（默认）不写** | ✅ 是          | ✅ 是            | ❌ 否           | ❌ 否             |
| **`protected`**  | ✅ 是          | ✅ 是            | ✅ 是（继承）   | ❌ 否             |
| **`public`**     | ✅ 是          | ✅ 是            | ✅ 是           | ✅ 是             |

## static修饰符

只能用来修饰内部类（一个类中再定义一个类）中定义的成员变量、成员方法、代码块以及内部类。

不依赖堆中的对象实例，依附于类的元数据实现。

使用static修饰的成员变量被称为类变量，不会随着成员变化而变化，给所有成员共享

如果类是公开的且没有final修饰，只能使用类名访问。

```java
public class ChinesePeople{
    //使用static修饰的成员变量称为类变量，不会随着成员变化而变化，属于所有成员共享
    private static String country;
    //static修饰的代码块称为静态代码块，在JVM第一次加载该类的时候执行，只执行一次
    static{
        country="中国";
    }
}
```

# 继承

继承的概念很简单但是很强大：当你要创建一个新类并且已经有一个包含所需代码的类时，可以从现有类中派生新类，这样，你可以重用现有类的字段和方法，而不用自己编写和调试它们。

子类从其父类继承所有成员（字段、方法和嵌套类），构造方法不是成员，因此它们不会被子类继承，但是可以从子类中调用父类构造方法。

```java
public class 子类名 extends 父类名{
    
}
```

满足条件：

- 父类不能被final修饰
- Java只支持单继承
- 构造方法不能被继承，父类的构造器（同名方法）子类拿不到，必须用`super()`调用
- 父类private成员无法直接访问，虽然子类堆内存中确实分配了父类的private属性空间，但子类代码里不能直接用`super.私有属性`访问，必须通过父类的public/protected的getter/setter操作

## 类型强转

如果一个对象被赋以它的父类，此时想调用该对象特有方法，必须要进行强转

```java
Person p=new Programmer();
p.eat();
((Programmer)p).programming();
```

强转必须是父子类（或者接口实现类），绝对禁止把`String`强转为`Integer`（没有继承关系）。编译器可能会允许（针对父子链的向下转型），但运行时会直接抛出`ClassCastTxception`（类转换异常）

强转只改变“引用变量的视角（类型）”，不改变“堆内存中的真实对象实体”：

- 如果强转为子类类型，能获得子类的所有属性和方法。因为实际对象本身就是子类对象，子类独有的属性和方法一直存在内存里，只是之前被父类引用屏蔽了——我们默认实际对象只能是子类对象，因为这是多态最核心的安全红线。**绝对不能把纯父类向下转型成子类**，否则运行时会直接崩溃（`ClassCastException`）：JVM在堆中分配内存时，是按照实际创建对象时用的构造方法来分配空间的，纯父类对象堆里只分配了父类的属性空间，而子类对象堆里既有父类也有本身。**《阿里巴巴 Java 开发手册》强制规定**：向下转型前必须使用 **`instanceof`** 判断，否则 IDE 也会发出警告。
- 如果强转为父类类型，不能获得子类所有属性和方法。只能看见子类定义的属性和方法，子类独有的被屏蔽，但对象本身依然保留这些数据。

## 方法重写

子类中的一个成员方法与父类中的成员方法有相同的签名（方法名+参数数量+参数类型）和返回值类型的实例方法重写了父类方法。这句话严格来说存在缺陷，因为Java5以后允许返回协变子类型。所以这句话可以改成：

子类中的一个实例方法，与父类中的某个可被重写的实例方法具有相同的方法签名（方法名+参数类型列表），并且返回类型相同或是父类方法返回类型的子类型（仅限引用类型，Java5起支持协变返回），同时满足访问权限不更严格、不抛出更宽的检查异常等条件时，才构成方法重写。

子类重写方法的能力使类可以从行为足够接近父类继承，然后根据需要修改行为。重写方法与被重写方法具有相同的名称，数量和参数类型，并且返回类型相同。重写方法还可以返回**重写方法返回类型的子类型**，此子类型被称为**协变返回类型**

重写方法时，可能需要`@Override`注释，该注释指示编译器中打算重写父类的方法，如果出于某种原因，编译器检测到该方法在父类中不存在，则它将生成错误。

------------

一些注意事项：

- Java允许返回协变返回类型，子类重写父类方法时，返回类型可以是父类方法返回类型的子类型。

  - 这个特性的好处是避免**强制类型转换：**

    - ```java
      没有协变返回类型：
      class Parent{
          public Parent clone(){...}//return Parent
      }
      class Child extends Parent{
          public Parent clone(){//返回类型没法直接写Child
              return new Child();
          }
      }
      Child c=new Child();
      Child cloned=(Child)c.clone();//没有协变返回类型的强转是因为子类调用重写方法，但是返回的类型是父类方法返回类型，因此要强转成子类的返回类型。
      ```

    - ```java
      class Parent{
          public Parent clone(){...}
      }
      class Child extends Parent{
          @Override
          public Child clone(){//返回值类型可以直接写Child
              return new Child();
          }
      }
      Child c=new Child();
      Child cloned=c.clone();//无需强转，编译器能直接识别
      ```

- 访问修饰符（权限规则）：重写时，子类的访问权限不能比父类更严格（可以更宽松），而重载对此没有限制。

- 异常抛出：重写时，子类方法不能抛出比父类更宽泛的已异常检查（可以抛出更具体的，或者干脆不抛）。重载没有此限制。
- **本质区别——静态方法**：静态方法属于类，不存在动态分配，也**不存在重写一说**。如果子类定义了和父类同名的静态方法，这叫方法隐藏，调用时取决于引用类型，而不是实际对象。
  
  - 为什么：重写依赖动态绑定（运行时根据实际对象类型决定调用哪个方法）。而静态方法的调用发生在编译器（静态绑定），编译器只看引用类型，不看实际对象。

| 比较维度       | **重载**                                               | **重写**                                 |
| :------------- | :----------------------------------------------------- | :--------------------------------------- |
| **发生范围**   | 同一个类中（或子类继承父类后，在子类中定义同名不同参） | 父类与子类之间                           |
| **参数列表**   | **必须不同**（个数、顺序或类型不同）                   | **必须相同**                             |
| **返回类型**   | 无关（可以相同，也可以不同）                           | 必须**相同**或**协变**（返回子类）       |
| **访问修饰符** | 无关                                                   | 子类权限 **≥** 父类（不能更严格）        |
| **异常抛出**   | 无关                                                   | 子类异常范围 **≤** 父类（不能更宽泛）    |
| **绑定时机**   | **编译期**（静态多态/早绑定）                          | **运行期**（动态多态/晚绑定）            |
| **注解标识**   | 无强制要求                                             | 强烈建议加 `@Override`（帮助编译器校验） |

## super关键字

如果子类的构造方法没有明确调用父类的构造方法，Java编译器会自动插入一个父类无参构造的调用。如果**父类没有无参构造，你将得到一个编译时错误**。Object类有一个无参构造，因此，如果Object类是该类的唯一父类，这就没有问题。

```java
public class Child extends Father{
    //如果一个类中没有定义构造方法，那么编译器会给该类插入一个无参构造方法
	public Child(){
        super();//如果子类没有显式调用父类的构造方法，那么编译器会自动插入一个父类无参构造的调用
    }
}
```

父类没有无参构造的含义：

```java
public class Parent{
    ...
    public Parent(String name,String age){
        this.name=name;
        this.age=age;
    }
}
```

编译器什么时候插入`super()`：子类构造方法中没有显式调用`super()`（即没有指定调用父类的哪个构造方法），也没有`this()`（没有调用本类的其它构造方法）

隐藏的底层执行顺序（与之前的内存分配呼应）：

- **第一步（分配内存）**：`new Child()` 时，JVM 在堆里分配的内存大小，**以 `Child` 类为准**（包含所有父类字段和子类字段的总和）。空间是一次性划好的。
- **第二步（填充父类）**：执行 `super(...)` 调用，进入父类构造方法，初始化父类的成员变量，给父类的属性赋值。
- **第三步（填充子类）**：返回子类构造方法，继续初始化子类自己的成员变量，执行后续代码块。

**口诀记忆**：构造方法执行是“从父到子”（自上而下），但内存分配是“按子类总体大小”（自下而上规划）。

-------------------

如果你的方法重写了父类的方法之一，则可以通过关键字`super`来调用父类中被重写的方法。也可以用`super`来隐藏字段（尽管不建议）

```java
隐藏字段：
public class Person{
    protected String name;
    public String getName(){
        return name;
    }
    public void setName(String name){
        this.name=name;
    }
}
public class Student extends Person{
    private String name;
    public Student(String name){
        this.name=name;
    }
    @Override
    public String getName(){//想要得到子类的name必须要重写
        return name;
    }
}
public class PersonTest{
    public static void main(String[] args){
        Student s=new Student("张三");
        System.out.println(s.getName());
    }
}
```

为什么输出是“张三”？：

因为 `Student` 重写了 `getName()`，方法里 `return name` 遵循 **就近原则**，优先返回子类自己私有的 `name`。构造方法 `Student("张三")` 给子类自己的 `name` 赋了值，所以输出“张三”。这符合你的预期。

--------------------------

隐藏字段的本质（内存图解）：

虽然在代码里看起来都是 `name`，但在堆内存中，**父类和子类各自拥有独立的内存空间来存储各自的 `name`**。

- **父类 `Person` 的空间**：存储了 `protected String name`。
- **子类 `Student` 的空间**：额外存储了 `private String name`。

**关键点**：子类的 `name` 把父类的 `name` **“藏起来了”**（遮挡住了），但父类的 `name` 依然存在于对象中，只是通过子类普通的 `this.name` 访问不到了。

-----------------

这个隐藏字段的“巨大陷阱”（你代码里的隐患）

由于 `Student` **只重写了 `getName()` 和构造方法，但没有重写 `setName()`**，所以：

- 调用 `s.setName("李四")` 时，执行的是父类 `Person` 的 `setName` 方法：`this.name = name`。
- 这里的 `this` 虽然是 `Student` 对象，但 `setName` 是在父类中定义的，它操作的 `name` 是**父类自己的 `name`**，而不是子类的。
- 结果：父类的 `name` 变成了“李四”，子类的 `name` 依然是“张三”。
- 此时你再调用 `s.getName()`（子类重写的），返回的依然是子类的“张三”。

**这就导致：对象里有两个名字，一个给父类方法改，一个给子类方法读，数据彻底不一致了！**



如果子类的静态方法和父类的静态方法具有相同的签名，那是不是算方法重写？——不属于，因为静态方法称为类方法，跟对象无关，调用时只看对象的引用类型

## 万物皆对象的理解

除了没有父类的Object之外，每个类都有一个且只有一个直接父类（单继承）。在没有其它任何显式超类的情况下，每个类都隐式为Object的子类。

类可以派生自另一个类，另一个类又可以派生自另一个类，以此类推，并最终生成最顶层的类Object。据说这样的类式继承链中所有类的后代，并延伸到Object。

所有类都是Object的子类，因此，创建对象时都需要调用Object类中的无参构造方法，而Object本身就表示对象，因此创建出来的都是对象。

## final修饰符

final修饰符使用在类、变量以及方法上。

如果一个类被final修饰，表示这个类是**最终的，不能被子类化**，因此这个类不能被再继承，因为继承就是对类进行扩展。例如，当创建不可变类（如String类）时，这特别有用。

```java
public final class FnClass{
    ...
}
public class CldClass extends FnClass{
    
}
//这里编译报错，因为final不能被继承
```

你将一些或所有类的方法声明为final。在方法声明中使用final关键字表示方法不能被子类覆盖。Object类就是这样的，它的许多方法都是最终的。

```java
public class FnMtd{
    public final void show(){
        ...
    }
}
public class CldMtd extends FnMtd{
    public void show(){
        //这里会报错，因为父类中的final方法是最终的，不可被重写
    }
}
```

final修饰变量的时候，变量必须再对象构建完成初始化时完成初始化。final修饰的变量称为常量。**不可以再更改！**

```java
public class FnV{
    //private final int number;//这样会报错，这个变量此时还没有初始化
    private final int number=10;
}//必须要在对象创建时完成赋值操作。
```

```java
public static final int number=10;//静态常量
```

-------------------

一段代码：

```java
public class Father{
    //静态代码块在类第一次加载时执行，且只会执行一次
    static{
        System.out.println("父类静态代码块执行");
    }
    public Father(){
        super();
        System.out.println("父类构造方法执行");
    }
}

public class child extends Father{
    static{
        System.out.println("子类静态代码块执行");
    }
    public Child(){
        super();//有没有都会调用父类的构造方法
        System.out.println("子类构造方法执行");
    }
}
public class Test{
    public static void main(String[] args){
        new Child();
    }
}
```

主函数中，需要new一个Child对象，首先加载父类，父类的静态代码块执行，接着加载继承父类的子类，子类的静态代码块执行。由于创建了子类对象，首先调用父类的构造方法，"父类构造方法执行"，然后打印"子类构造方法执行"。

# 抽象类与接口

## 抽象类

抽象类时被声明为抽象的类，它可能包含也可能不包含抽象方法。抽象类不可以被实例化，但是可以被子类化（也就是说可以被继承）

```java
public abstract class 类名{//定义为抽象类
    
}

访问修饰符 abstract 返回值类型 方法名{//定义为抽象方法
    //知道要做一件事，但不知道如何去做
}
```

---------------

一般来说，描述抽象的事物就需要使用抽象类。比如动物、设备、几何图形等。

```java
public abstract class Animal{
    public abstract void eat();//动物吃东西但不知道怎么吃
}
public class Panda extends Animal{
    @Override
    public void eat(){
        System.out.println("熊猫吃竹叶");
    }
}
```

如果一个类继承于一个抽象类，那么该类必须实现这个抽象类的所有抽象方法。

**抽象类不一定有抽象方法，但有抽象方法的一定是抽象类。**

## 接口

在软件工程中，软件与软件的交互很重要，这就需要一个约定。每个程序员都应该能够编写实现这样的约定。接口就是对约定的描述。

在Java编程语言中，接口是**类似于类的引用类型**，它只能包含常量、方法签名、默认方法、静态方法和嵌套类型。方法主体仅适用于默认方法和静态方法。接口无法实例化，它们只能由类实现或由其它接口扩展（继承）。

接口声明可以包含方法签名、默认方法、静态方法和常量定义。只有实现的方法是默认方法和静态方法。

从上面的描述可以得出：**接口中没有构造方法！**

另外接口只可以公有或者包私有

-----------

语法：

```java
[public] interface 接口名{//public只能写或不写
    [public static final] 数据类型 变量名=变量的值;//接口中定义变量属于静态常量，必须要初始化
    [public abstract] 返回值类型 方法名([参数列表]);//定义接口方法，属于抽象方法
    [public] default 返回值类型 方法名([参数列表]){//接口中定义的默认方法，必须在JDK8及以上的版本使用。接口里的默认方法default都是公开的
        [return 返回值];
    }
    [public] static 返回值类型 方法名([参数列表]){//接口中定义的静态方法，必须在JDK8及以上版本使用
        [return 返回值];
    }
    private 返回值类型 方法名([参数列表]){//接口中定义的私有方法，必须在JDK9及以上版本使用
        [return 返回值];
    }
}
```

------------------

接口和类在 JVM 中的派发机制不同：

- **类的方法调用**：通过 **`vtable`（虚方法表）**。
- **接口的方法调用（默认方法）**：通过 **`itable`（接口方法表）**。

这两张表都存放在方法区，`itable` 的查询速度比 `vtable` 慢，因为 Java 允许多继承接口，查找具体实现方法的开销更大。这也从侧面说明，**接口在 JVM 内部是被特殊对待的底层结构**，绝对不是“普通的类”。

------------

### 接口继承

语法

```java
[public] interface 接口名 extends 接口名1,接口名2,...接口名n{
    //Java接口继承是多继承。遇到多继承的场景就用接口
}
```

注意：接口**可以多继承**，这是Java中唯一可以使用多继承的地方。接口包含的变量都是静态常量，接口中包含的方法签名都是公开的抽象方法，接口中的默认方法和静态方法在JDK8及以上的版本才能定义，接口的私有方法必须在JDK9及以上版本才能定义。接口编译完成后也会生成相应的class文件。

Java8之前，接口只能有无实现的抽象方法和属于接口本身的常量`public static final`，没有实例，根本不会产生”需要合并实体“的菱形继承问题。

Java8之后，接口允许有`default`方法实现，就会产生菱形继承的二义性。我们在编译器就强制要求消歧，和类继承一样。

### 接口实现

```java
访问修饰符 class 类名 implements 接口1,接口2,...接口n{
    
}
```

实现接口的类必须实现接口中声明的所有（抽象）方法。除了default、static、private。包括所有通过接口继承过来的方法。implement——填满，实现。

### 抽象类和接口的区别

- 抽象类拥有构造方法，而接口没有构造方法
- 抽象类可以定义成员变量、静态变量、静态常量，而接口中只能定义静态常量
- 抽象类中的方法可以有受保护，默认的方法，而接口中的方法都是公开的（JDK9中可以定义的私有方法除外）
- 抽象类主要应用在对于抽象事物的描述，而接口主要应用在对于约定、规则的描述

------------

## Java接口多继承相较于C++的区别：设计菱形继承，但Java会将其扼杀在编译器：

如果接口里全是抽象方法：

```java
interface A { void foo(); }
interface B { void foo(); } // 签名完全一样
interface C extends A, B { } // 多继承（接口允许）
```

完全合法，毫无歧义。因为 A 和 B 的 `foo()` 都是空的，没有逻辑，C 继承它们俩，相当于只继承了一个“方法名”。最终由实现类（`class D implements C`）去写唯一的方法体，所以不会形成冲突的菱形路径。

常量字段（静态变量）：不存在菱形问题：接口里的字段默认是 `public static final`，属于**类级别**，通过 `接口名.字段名` 访问。即使 A 和 B 都有 `int x = 1;` 和 `int x = 2;`，C 继承了它们，但 C 自己**不会继承**这两个字段（因为静态字段属于接口本身，不属于继承链的实例属性）。如果你在 C 里写 `System.out.println(x);`，编译器直接报错“模糊引用”，强制你写成 `A.x` 或 `B.x`。所以也没有运行时菱形冲突。

默认方法（Default Method）：**真正的菱形继承登场！**

```java
interface A {
    default void print() { System.out.println("A"); }
}

interface B extends A {
    default void print() { System.out.println("B"); } // 重写了 A
}

interface C extends A {
    default void print() { System.out.println("C"); } // 重写了 A
}

// 关键来了：D 同时继承了 B 和 C
class D implements B, C {
    // 此时编译器强制报错！你必须重写 print()！
}
```

-------------

c++如何解决的——虚继承

要解决菱形问题，需要在可能引发冲突的中间层的继承声明中加入virtual关键字

```c++
class A { public: int value = 100; };

// 关键：B 和 C 在继承 A 时，都使用 virtual 关键字
class B : virtual public A { /* ... */ };
class C : virtual public A { /* ... */ };

// D 最终继承 B 和 C，此时 A 在 D 中仅有一份共享实例
class D : public B, public C { /* ... */ };
```

使用虚继承后，最终派生类D的对象中，公共基类A的成员只会存在一份实例“

- 消除二意性：只有一份数据
- 解决数据冗余：避免A的成员在D对象中储存两份，节省内存

```tex
底层原理：实现机制
虚继承在底层引入了间接性来实现“共享一份”。当使用虚继承时，C++ 编译器会在对象的内存布局中安插一个特殊的指针，通常称为 vbptr（虚基类指针，Virtual Base Class Pointer）。

这个指针指向一张表，称为 vbtable（虚基类表）。表中记录了当前对象的各个部分到那份“共享的虚基类”成员之间的偏移量。通过这个机制，无论从哪个继承路径访问，最终都能正确定位到那唯一一份共享的基类数据。

代价与最佳实践
虚继承虽然强大，但也引入了一些复杂性，因此需要权衡使用。

性能开销：由于多了一层间接寻址（通过指针和偏移量表），成员访问速度会比普通继承略慢。

构造规则复杂：在虚继承中，最终派生类 D 需要直接负责初始化那个共享的虚基类 A，而不是由中间的 B 和 C 来初始化。

设计复杂性：对象的内存布局变得更加复杂，理解和调试难度增加。

因此，C++ 社区的最佳实践是：仅在确实需要解决菱形继承问题时，才使用虚继承。在设计类层次结构时，应优先考虑使用组合而非继承，或仅继承只包含纯虚函数的接口类，以避免过度复杂的继承体系。

总而言之，C++ 通过虚继承为开发者提供了解决菱形问题的强大工具，但也将这种复杂性带来的管理责任交给了开发者。


```

-------------

# 多态（Polymorphism）

多态性的字典定义是指在生物学原理，其中的生物体或物质可具有许多不同的形式或阶段，该原理也可以应用于面向对象的编程和Java语言之类的语言，一个类的子类可以定义自己的独特行为，但可以共享父类的某些相同功能。

从上面的描述中我们可以得出：继承、接口就是多态的具体体现方式。多态主要体现在类别、做事的方式上面。多态是面向对象三大特征之一，多态分为编译时多态和运行时多态两大类。



**编译时多态：**在编译的时候就已经确定如何调用，因此**方法重载**属于编译时多态。

```java
public class Calculator{
    public double calculate(double a,double b){
        return a+b;
    }
    public int calculate(long a,long b){
        return a+b;
    }
}//同样都是做运算，方法重载也是一种多态，而在编译时就已经确定
```

------------------------

**运行时多态：**Java虚拟机（JVM）为每个变量中引用的对象调用适当的方法，它**不会调用由变量类型定义的方法**。这种行为称为虚拟方法调用，它说明了Java语言中重要的多态特性的一个方面。

这句话精准概括了Java运行时多态（动态绑定）的核心机制。即**“编译看左边（类型），运行看右边（对象）”**

如何理解：

- 变量类型（编译时类型）：即声明变量时写的类型，比如`Animal animal;`。这个类型在编译代码时就固定了，编译器只认类型里有没有这个方法。
- 引用对象类型（运行时类型）：即实际用new创建出来的对象，比如`new Dog()`。这个类型是在程序运行到这里才确定的。

```java
Animal myPet=new Dog();//Animal是变量类型，Dog是实际对象类型
myPet.eat();//假设Animal子类Dog重写了eat()方法
```

编译阶段，编译器检查变量类型，看里面的方法是否存在。运行阶段，JVM运行到这里时发现`myPet`手里拿的实际上是一个`Dog`对象。因此JVM会忽略变量类型`Animal`的定义，而去调用重写后的`eat()`方法。

为什么叫**”虚拟方法调用“**？在Java中，除了static、final和private方法外，所有的普通方法都默认是虚拟的。这意味着JVM在运行时需要借助**方法表（vtable）**去动态查找并决定调用哪个版本的方法，而不是在编译器就硬编码死调用地址。

```tex
⚠️ 特别提醒：两种“假”运行时多态（面试高频坑）

当你在复习时，务必注意以下情况不属于运行时多态，而是编译时确定好的：

静态方法（static）：Animal a = new Dog(); a.staticEat(); 调用的是 Animal 的静态方法，而不是 Dog 的。因为静态方法属于类，不属于对象，JVM不会动态绑定。

成员变量（属性）：Animal a = new Dog(); a.name; 访问的是 Animal 里的 name，而不是子类 Dog 的 name。多态只针对普通实例方法，不针对成员变量。
```

```tex
一个高阶扩展知识：
严格来说，Java的运行时多态默认是“单分派”（只根据调用者的实际类型来决定）。如果你想要实现“根据调用者和参数的实际类型”双重多态（即访问者模式），那就需要借助 instanceof 或方法重载的巧妙组合，但这已经超出了JVM默认的虚拟方法调用机制。
```

-------------

## `instanceof`运算符

`instanceof`本身表示一个...的实例。主要应用在强制类型转换上面。在使用强制类型转换时，如果使用不正确，在运行时会报错。而`instanceof`运算符对转换目标类型进行检测，如果是，则进行强制类型转换，这样可以保证程序的正常运行。

语法

```java
对象名 instanceof 类名;//表示检测对象是否是指定类型的一个实例。返回值类型为boolean类型
```

-----------

`instanceof`就是强制类型转换前的安检门。强转前，先扫描手里拿的是不是这个类的东西，是就转，不是就拦住，避免程序崩溃。

为什么必须要有？需要回到运行时多态。写代码时，变量类型是父类，运行时，里面装的可能是子类，也可能是其它的子类。麻烦在于：如果想调用子类独有的方法，就必须把父类强制转换成子类。

```java
Animal myPet = getAnimalFromSomewhere(); // 假设实际上返回的是 Cat 对象
Dog dog = (Dog) myPet;  // 强行转换！
dog.watchHouse();       // 运行到这行，JVM直接抛出 ClassCastException（类型转换异常），程序崩溃！
```

因为Cat根本就没有watchHouse这个方法，硬转就会报错。

加上`instanceof`后，JVM会在运行时做一次类型匹配检测。

```java
Animal myPet = getAnimalFromSomewhere(); // 假设实际是 Cat

if (myPet instanceof Dog) {      // 1. 运行时检测：myPet 是不是 Dog 的实例？
    // 检测结果为 false，这里不执行，直接跳过
    Dog dog = (Dog) myPet;       // 2. 只有检测通过（true），才会执行这行转型
    dog.watchHouse();
} else {
    System.out.println("这不是狗，不能看门，但程序没崩！"); // 3. 程序优雅地处理了这种情况
}
```

即使类型不匹配，程序也不会报错崩溃，而会走进else分支，从而保证了程序的健壮性（鲁棒性）

----------

### 非常重要的现代补充：

在Java 14/16后，引入了`instanceof`模式匹配，可以把检测和转型合为一体

```java
if(myPet instanceof Dog){
    dog.watchHouse();
}
```

### 关于模式匹配

可以理解成一种增强版的类型识别于数据拆箱，代码更简洁更安全更易读。

```tex
实现原理主要分为编译时和运行时两个阶段：

编译阶段Java编译器（javac）会将模式匹配这种简洁的语法，翻译成JVM能理解的更传统的字节码指令，这个过程包括：

- 模式翻译：在逻辑上将`if (obj instanceof String s)`拆解为传统的三步，模式变量s被严格限制在条件成立的代码块内。
- 类型推断：对于switch这样的结构还能利用类型推断，根据上下文自动判断新变量类型，进一步简化代码

运行时：JVM的“模式”执行

在运行时，JVM负责执行由编译器生成的字节码，其核心就是执行模式中的**谓词（Predicate）**。

- **模式即“谓词+变量”**：官方设计文档将模式定义为“一个可以应用于目标的谓词，以及一组在该谓词成立时生成的绑定变量”。简单说，**谓词**就是那个“是/否”的判断逻辑（比如 `obj instanceof String`），而**绑定变量**就是判断成功后生成的变量（比如 `s`）。
- **高效的执行策略**：为了追求极致的性能，官方的设计文档探讨了多种翻译策略。
  - **朴素方法**：像Scala等语言那样，将模式匹配翻译为返回 `Option` 类型的方法调用。但这种方式会产生大量堆内存对象（`Option`、元组等），性能开销大。
  - **Java的优化方法**：Java的设计目标是在大多数情况下**避免这种堆内存分配（Boxing）**，实现无盒装的模式匹配。它计划利用 `invokedynamic` 等更先进的字节码指令，将模式匹配的调用引导至由JVM高效执行的方法上，从而在保证性能的同时，也为其他JVM语言（如Kotlin、Scala）提供了便利。

不断扩展的“模式”家族

目前，Java中的模式匹配主要应用于 `instanceof` 和 `switch` 语句。但“模式”的类型正在不断丰富：

类型模式（Type Patterns）：如 `String s`，是当前应用最广的模式。
常量模式（Constant Patterns）：如 `case 0:`，直接匹配具体的值。
- 记录模式（Record Patterns）：未来可以像 `Point(int x, int y)` 这样，直接匹配并解构一个记录类的内部状态。
- **`var` 模式**：匹配任意类型，类似于“通配符”。


```

---------------

## Object类常用用法

Object类中定义的方法大多属于native方法，即本地方法，实现方式在c++中。

### `getClass()`

```java
public final class getClass()
//getClass()方法返回一个class对象，该对象具有可用于获取有关该类的信息的方法，例如其名称（getSimpleName()），其超类（getSuperclass()）及其实现的接口（getInterfaces()）
```

示例：

```java
public class ObjectTset{
    public static void main(String[] args){
        TV tv= new TV();
        Class cls=tv.getClass();
        String name=cls.getSimpleName();//获取类名
        String className=cls.getName();//获取类的全限定名 包名+类名
        
        Class superClass=cls.getSuperclass();//获取父类的定义信息
        String superName=superClass.getSimpleName();//获取父类的名称
        String superClassName=superClass.getName();//获取父类的全限定名
        
        String s="admin";
        Class stringClass=s.getClass();
        Class[] interfaceClasses=stringClass.getInterfaces();//获取接口，由于可能实现多个接口，用数组存储
        for(int i=0;i<interfaceClasses.length;i++){
            Class interfaceClass=interfaceClasses[i];
            String interfaceName=interfaceClass.getSimpleName;//获取接口类名
            String interfaceClassName=interfaceClass.getName();//获取接口全限定名
        }
    }
}
```

### `hashCode()`

```java
public int hashCode()
//hashCode()返回值是对象的哈希码，即对象的内存地址（十六进制）
//根据定义，如果两个对象相等，则它们的哈希码必须相等。如果重写equals()方法，则会更改两个对象的相等方式，并且Object的hashCode()不再有效。因此，如果重写equals()方法，则还必须重写hashCode()方法
```

**如果两个对象相等，则它们的哈希码必须相等**！

```java
public class Student{
    private String name;
    private int age;
    public Student(String name,int age){
        this.name=name;
        int .age=age;
    }
    @Override
    public int hashCode(){
        return 1;
    }
}

public class StudentTest{
    public static void main(String[] args){
        Student stu1=new Student("张三",1);
        Student stu2=new Student("张三",1);
    }
}
//我们可以发现在这段代码中，两个不同的对象返回的哈希code都是1。但很显然由于它们是不同的对象，所以内存地址必然不一样。hashCode()被重写后，返回的值就不是对象的内存地址了
```

为什么会有重写`hashCode()`的情况出现：重写`hashCode()`是为了配合`equals()`方法，保证对象在基于哈希的集合（如`HashMap`、`HashSet`）中能正常工作。

### `equals(Object obj)`

```java
public boolean equals(Object obj)
//equals()方法比较两个对象是否相等，如果相等则返回true。Object类中提供的equals()方法使用身份运算符（==）来确定两个对象是否相等。对于原始数据类型，这将给出正确的结果。但是对于对象，则不是。Object提供的equals()方法测试对象引用是否相等，即所比较的对象是否完全相同
//要测试两个对象在等效性上是否相等（包含相同的信息），必须重写equals()方法
//如果重写了equals方法，那么一定要重写hashCode方法。因为不重写就会调用Object的hashCode方法，得到的是内存地址。不同对象的内存地址是不一致的。但是equals方法重写后比较的不是内存地址，而是对象内部信息，这样就会造成多个不同的对象相等但却拥有不同的哈希码
```

接着回答上面的问题

```java
public class Student{
    private String name;
    private int age;
    public Student(String name,int age){
        String name=name;
        int .age=age;
    }
    
    @Override
    public boolean equals(Object o){
        if(this==o)return true;
        //比较类的定义是否一致
        if(this.getClass()!=o.getClass()) return false;
        //类的定义一致，那么对象o就可以被强制转换为Student
        Student other=(Student) o;
        return this.name.equals(other.name)&&this.age==other.age;
    }
    
    @Override
    public int hashCode(){
        return 1;
    }
}

public class StudentTest{
    public static void main(String[] args){
        Student stu1=new Student("张三",1);
        Student stu2=new Student("张三",1);
        boolean result=s1.equals(s2);
    }
}
```

Java官方规定：**如果两个对象根据 `equals()` 方法是相等的，那么它们必须具有相同的 `hashCode()` 值。**

相反，hashcode相等，equals不一定相等，这是hash冲突

反过来说，如果两个对象 `equals` 相等但 `hashCode` 不同，它们在 `HashMap` / `HashSet` 中就会被视为两个不同的对象，彻底破坏集合类的“去重”和“查找”逻辑。

面试题：请描述==和equals方法的区别

基本数据类型使用==比较的就是两个数据字面量是否相等。引用数据类型使用==比较的是内存地址。equals方法来自Object类，本身实现使用的就是==，此时它们之间没有区别。但是Object类中的equals方法可能被重写，此时比较就要看重写逻辑来进行。

---------

```tex
当你刚学完这些规则时，确实会觉得：“我明明只想存个数据，凭什么还要多写一个 hashCode() 方法？这不是给自己添堵吗？”

别急，我们来换个视角看这个问题。真相是：这真不是找麻烦，而是 Java 在“替你背锅”和“给你放权”之间做出的无奈妥协。

我把这个问题拆成 3 层，你看完就会觉得“其实也没那么麻烦，甚至还有点爽”：

1. 核心真相：不是“非要重写”，而是“有舍有得”
你完全可以不重写 hashCode()！如果你不重写，程序照样能跑，不会报错。

不重写（用默认的）：意味着你放弃了“逻辑相等”的概念。两个 new 出来的对象，哪怕内容一模一样，在你的程序里就是两个完全不同的个体。

什么时候可以偷懒？ 如果你的对象只在 ArrayList 里存着，或者只是作为临时数据传递，且永远不需要做 contains() 或 remove() 去重判断——那确实可以直接不写，毫无问题。

但是，一旦你要把对象放进 HashMap 的键（Key）里，或者放进 HashSet 里，你不重写就是在给自己挖一个更大的坑。比起写那几行代码，花一整天调试“明明存进去了却查不到”的 BUG 才是真正的“找麻烦”。

2. 为什么 Java 不帮我们自动重写呢？（这才是关键）
你可能会想：“既然规则是死的，JVM 为什么不默认把所有字段自动算进去，省得我动手？”

因为 Java 不知道你到底想拿“哪个字段”当唯一标识！

对于 Person 类，你觉得 id（身份证号）相同就算同一个人。

但对于 Order 类，可能 orderId + userId 组合相同才算同一个订单。

对于 User 类，也许你允许重名，只认 uuid。

Java 没读心术，它宁可把定义“相等”的权力交给你，也不愿自作聪明地猜错你的业务逻辑。 所以它把这个“麻烦”留给了开发者，让你亲手定义规则。

3. 这个“麻烦”早就在现代开发中被“消灭”了
如果你觉得手动写 equals 和 hashCode 太啰嗦，恭喜你，现在的程序员早就不手写了！如果你还在手动敲，说明你用的工具太原始了。现代开发中有三种方式彻底消除这个“麻烦”：

方式一（最偷懒）：Lombok 插件
你只需要在类头上加一个 @Data 或 @EqualsAndHashCode 注解，编译时自动帮你生成完美重写，一行多余代码都不用写。

方式二（官方终极方案）：Java 14+ 的 record 类
这是 Java 官方的“杀手锏”。如果你只是想存数据，直接把 class Person 改成 record Person(String id, String name) {}。
官方在底层自动帮你重写了 equals()、hashCode() 和 toString()，且完全符合契约。你不需要写任何方法，代码量减少 90%！

方式三（传统方案）：IDE 一键生成
按 Alt + Insert（Windows）或 Cmd + N（Mac），选择 equals() and hashCode()，IDE 秒帮你生成，不用你背规则。
```

#### 结论

- `Object.equals` 默认实现是 `this == obj`，**不依赖 `hashCode`**。
- `hashCode` 是配合哈希容器使用的，不是 `equals` 的判断依据。
- 重写 `equals` 时通常必须重写 `hashCode`，是为了满足契约，保证在 `HashMap`、`HashSet` 中正常工作。
- 所以：**`equals` 不依赖 `hashCode`，但 `equals` 和 `hashCode` 必须保持一致。**

---------

### `toString()`

返回一个对象的字符串表示，它的默认实现如下

```java
public String toString(){
    return getClass().getName() + "@" + Integer.toHexString(hashCode());
}
//你应该始终考虑在类中重写toString()方法
//Object的toString()方法返回该对象的String表示形式，这对于调试非常有用。对象的String表示形式完全取决于对象，这就是为什么你需要在类中重写toString()的原因
```

输出形如`com.example.Point@1b6d3586`即`全限定名@hashCode的十六进制`

```java
@Override
public String toString(){
    return name+"\t"+age;
}
```

`toString()` 与 `print()` 核心机制：

- **自动调用机制**：`System.out.println(obj)` 和字符串拼接（`"" + obj`）底层均调用 `String.valueOf(obj)`，该方法内部执行 `obj == null ? "null" : obj.toString()`。**传入对象引用时，虚拟机会自动调用其 `toString()` 方法。**
- **默认实现（Object 类）**：返回 `类名@十六进制哈希码`（如 `Person@2a139a55`），**无阅读价值，必须重写**。
- **重写最佳实践（重要）**：
  - **工具生成**：务必使用 IDE（如 IDEA）一键生成，避免手动拼接出错。
  - **关注字段**：选取核心业务字段（通常与 `equals` 一致）。
  - **轻量无副作用**：**严禁**在 `toString()` 内执行数据库查询、复杂循环或网络请求（因为调试工具、日志框架调用时机不可控，会造成严重性能隐患）。
  - **集合截断**：若包含大集合，只打印 `size()` 或部分元素，防止日志刷屏或内存溢出。
- **`null` 安全陷阱（高频错误）**：
  - **安全**：`System.out.println(obj);` → 安全，打印字符串 `"null"`。
  - **危险**：`System.out.println(obj.toString());` → 若 `obj == null`，抛出 **`NullPointerException`**。日常开发中直接传入对象引用即可，**禁止**手动调用 `toString()` 拼接。

----------------

### `finalize()`

```java
protected void finalize() throws Throwable
//Object类提供了一个回调方法finalize()，当该对象变为垃圾时可以在该对象上调用该方法。Object类的finalize()实现不执行任何操作——你可以覆盖finalize()进行清理，例如释放资源
```

它的设计意图是：当垃圾收集器（GC）确定某个对象已经不可达、即将被回收时，给他一次临终遗言的机会。

例子

```java
public static void main(String[] args){
    show();
    //garbage collector
    System.gc();//调用系统的垃圾回收器进行垃圾回收
    System.out.println("这是最后一行代码")
}
public static void show(){
    //s对象的作用范围只是在show()方法中，一旦方法执行完毕，那么对象s就应该消亡，释放内存
    Student s=new Student("111",1);
    System.out.println(s);
}
```

```java
@Override
protected void finalize() throws Throwable{
    this.name=null;
    System.out.println("所有资源已经释放完毕，可以进行清理了");
}
```

---------------

对垃圾的定义：只有堆上才可能产生垃圾。栈上的指针运行完回收后，留下堆上没有指针的垃圾。堆上的垃圾清理时间不确定，通过garbage collector，调用finalisize()实现

# 异常

异常是在程序执行期间发生的事件，该事件中断了程序指令正常流程。

当方法内发生错误时，该方法创建一个对象并将其交给运行时系统。该对象称为异常对象，包含有关错误的信息，包括错误的类型和发生错误时程序的状态。创建异常对象并将其交给运行时系统称为抛出异常。

**异常是由方法抛出的！**

```java
public class Example1 {
    public static void main(String[] args){
        int result=1/0;//语法正确但是运行到这程序会出错，导致后面的代码无法运行，即中断程序
        System.out.println(result);
    }
}
```

**异常不是被“静态的方法”抛出的，而是被“运行中的具体某一行代码”抛出的。**

异常分为运行时异常和检查异常，`float f=1.0`算是一种检查异常

------------------------

Throwable:

是所有异常的父类，常用方法如下：

```java
public String getMessage();//获取异常发生的原因
public void printStackTrace();//打印异常在栈中的轨迹信息
```

-----------

Error：

是一种非常严重的错误，程序员不能通过编写解决。

-----------

Exception：

表示异常的意思，主要是程序员在编写代码时考虑不周导致的问题。异常分为运行时异常和检查异常两大类，一旦程序出现这些异常，程序员应该处理这些异常。

---------------

RuntimeException：

表示运行时异常，所有在程序运行时抛出的异常类型都是属于`RuntimeException`的子类。运行时异常一般来说程序可以自动恢复，可以处理。

---------

Checked Exception（不是类！）：

检查异常，只编译器在编译代码的过程中发现不正确代码产生的异常

## 异常处理

在Java中，异常的种类很多，如果每一种异常类型都需要记住无疑很困难。如果能够有一套机制来处理异常，那么将减少程序员在开发时的耗时。Java就提供了一套异常处理机制。Java处理异常使用五个关键字：throw、throws、try、catch、finally

### throw抛出异常

throw关键字只能在方法内部使用，throw关键字抛出异常表示自身**并未对异常进行处理**

```java
throw 异常对象;//通常于if选择结构配合使用
```

例子

```java
int number1=sc.nexInt();
int number2=sc.nexInt();
if(number2==0){
    throw new ArithmeticException("在除法运算中除数不能为零");//现在抛出的异常信息就是自己的了
}
int result=number1/number2;
```

### throws声明可能抛出的异常类型

throws关键字只能应用在方法或者构造方法的定义上对可能抛出的异常类型进行声明，自身**不会对异常做出处理**，由方法的调用者来处理。如果方法的调用者未处理，则异常将持续向上一级调用者抛出，直到main()方法为止，如果main()方法也未处理，那么程序可能因此终止

语法

```java
访问修饰符 返回值类型 方法名(参数列表) throws 异常类型1,异常类型2,...异常类型n{
    
}//一次最多只能抛一个异常
```

--------

```java
private static Scanner sc=new Scanner(System.in);
public static void main(String[] args){
    int number=getNumber();
    System.out.println(number);
    
    int result=devided();
    System.out.println(result);
}
public static int divided throws InputMismatchException,ArithmeticException(){
    int number1=getNumber();
    int number2=getNumber();
    return number1/number2;
}
/**
 * @return
 * @throws InputMismatchException 执行该方法可能会抛出InputMismatchException
 *
 */
public static int getNumber() throws InputMismatchException{
    System.out.println("请输入一个数字");
    int number=sc.nexInt();
    return number;
}
```

throws可以声明方法执行时可能抛出的异常类型，但要注意的是：方法执行的过程中，只能抛出一个异常。

------

### try-catch捕获异常

throw和throws关键字均没有对异常进行处理，这可能会导致程序终止。在这种情况下，可以使用try-catch结构来**对异常进行捕获处理**，从而保证程序能够正常运行

语法

```java
try{
    //代码块
}catch(异常类型 异常对象名){
    
}
```

其中try表示尝试的意思，尝试执行try结构中的代码块，如果执行过程中抛出了异常，则交给catch语句块进行捕获操作

------

对异常进行处理的例子

```java
public static void main(String[] args){
    try{
        int number=getNumber();
        System.out.println(number);
    }catch(InputMismatchException e){
        e.printStackTrace();//打印异常轨迹
        System.out.println(e.getClass().getName());
        System.out.println("异常信息："+e.getMessage());
        System.out.println("请不要瞎搞，只能输入数字");
    }
    System.out.println("发生异常也会执行");
}
```

如果一个方法可能抛出多个异常，该如何捕获？

可以在try后面添加多个catch子句来分别对每一种异常进行处理。

注意：在方法中try-catch，如果发生异常而没执行try内的return，需要在catch或外面return方法对应返回的类型

-----

### finally语句

finally语句不能单独使用，必须与try语句或者try-catch结构配合使用，表示无论程序是否发生异常都会执行，主要用于释放资源。但如果在try语句或者catch语句中存在系统退出的代码，则finally语句将得不到执行。

语法

```java
try{
    
}finally{
    
}

//或者

try{
    
}catch(异常类型 异常对象名){
    
}finally{
    
}
```

--------

例子

```java
private static int[] numbers={1,2,3,4,5};
public static void main(String[] args){
    try{
        //System.exit(0);//系统退出，非0状态码表示非正常退出
        int number=getNumberFromArray(5);
        System.out.println(number);
    }finally{
        System.out.println("需要执行的代码");
    }
}
public static int getNumberFromArray(int index){
    return numbers[index];
}
//除非系统退出，finally中的代码一定会执行
```



```java
private static int[] numbers={1,2,3,4,5};
public static void main(String[] args){
    try{
        //System.exit(0);//系统退出，非0状态码表示非正常退出
        int number=getNumberFromArray(5);
        System.out.println(number);
    }catch(ArrayIndexOutOfBoundsException e){
        System.out.println("数组下标越界了");
        System.exit(0);
    }finally{
        System.out.println("需要执行的代码");
    }
}
public static int getNumberFromArray(int index){
    return numbers[index];
}
//除非系统退出，finally中的代码一定会执行
```

-----

面试题：分析如下代码的运行结果

```java
public static void main(String[] args){
    int result=getResult();
    System.out.println(result);
}
public static int getResult(){
    int number=10;
    try{//尝试执行
        return number;//返回值，尝试返回一个结果，但发现后面还有finally模块，而finally模块一定会得到执行。于是在这里只能将返回值使用一个临时变量存储起来。然后再执行finally模块，finally模块执行完后，再将这个临时变量储存的值返回。
    }catch(Exception e){
        return 1;
    }finally{
        number++;//finally确实被执行了，但是它作用的是number本身，而非储存原先number的临时变量
    }
}
```

运行结果是10

## 自定义异常

在Java中，异常的类型非常多，要使用这些异常，首先必须要熟悉它们。这无疑是巨大的工作量，很耗费时间。如果可以自定义异常，则只需要熟悉`RuntimeException`、`Exception`和`Throwable`即可。这大大缩小了熟悉范围。自定义异常还可以帮助我们快速定位问题。

```java
/**
 * 用户名不存在异常
 *
 * 异常命名规范：场景描述+Exception
 */
public class UsernameNotFoundException extends Exception{
    public UsernameNotFoundException(){}
    public UsernameNotFoundException(String msg){
        super(msg);
    }
}

/**
 * 账号或密码错误异常
 *
 */
public class BadCredentialsException extends Exception{
    public BadCredentialsException(){
        
    }
    public BadCredentialsException(String msg){
        super(msg);
    }
}

public class Login{
    private static Scanner sc=new Scanner(System.in);
    
    public static void main(String[] args){
        System.out.println("请输入账号");
        String username=sc.next();
        System.out.println("请输入密码");
        String password=sc.next();
        
        //login(username,password);//直接这样写会出错，抛出的异常必须要处理
        try{
            login(username,password);
        }catch(UsernameNotFoundException e){
            e.printStackTrace();//处理就是打印异常轨迹
        }catch(BadCredentialsException e){
            e.printStackTrace();
        }
    }
    
    public static void login(String username,String password) throws UsernameNotFoundException,BadCredentialsException{
        if("admin".equals(username)){
            if("123456".equals(password){
                System.out.println("登录成功");
            }
            else{
                throw new BadCredentialsException("账号密码错误");
            }
        }
        else{
            throw new UsernameNotFoundException("账号不存在");
        }
    }
}
```

异常使用注意事项：

- 运行时异常可以不处理，属于**非受检异常**，编译器不强制捕获或者声明。如果运行时异常没有被捕获，当前线程会终止。只有显示`try-catch`并写了恢复逻辑，程序才可能继续执行

- 子类重写方法不能抛出比父类更宽的**受检异常**。父类声明多个受检异常时，子类只能抛出这些异常本身、它们的子类，或者更少

- 父类中的方法没有声明抛出异常，子类中方法可以声明抛出**运行时异常**。运行时异常时非受检异常，不受重写异常规则限制

- 父类方法没有声明**受检异常**，子类覆盖父类方法时也不可声明新的抛出受检异常。此时子类产生受检异常异常，必须捕获处理，或者包装成运行时异常抛出

  - ```java
    class Child extends Parent {
        @Override
        void m() {
            try {
                throw new IOException();
            } catch (IOException e) {
                // 处理
            }
        }
    }
    ```

  - ```java
    class Child extends Parent {
        @Override
        void m() {
            try {
                throw new IOException();
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        }
    }
    ```

------------------

## 受检异常和非受检异常的区别

它们的区别不在于什么时候发生，而在于编译器是否强制你处理。

它们都是在程序运行时才可能抛出的。所谓“编译时异常”，不是说编译阶段就发生异常，而是说编译器会检查你有没有处理它。

-----

继承关系：

```tex
Throwable
├── Error
│   ├── OutOfMemoryError
│   └── StackOverflowError
└── Exception
    ├── RuntimeException
    │   ├── NullPointerException
    │   ├── IllegalArgumentException
    │   └── IndexOutOfBoundsException
    └── 其他 Exception
        ├── IOException
        ├── SQLException
        └── ClassNotFoundException
```

```mermaid
graph TD
    Throwable["Throwable"]
    Throwable --> Error["Error"]
    Throwable --> Exception["Exception"]

    Error --> OutOfMemoryError["OutOfMemoryError"]
    Error --> StackOverflowError["StackOverflowError"]

    Exception --> RuntimeException["RuntimeException"]
    Exception --> OtherException["其他 Exception"]

    RuntimeException --> NullPointerException["NullPointerException"]
    RuntimeException --> IllegalArgumentException["IllegalArgumentException"]
    RuntimeException --> IndexOutOfBoundsException["IndexOutOfBoundsException"]

    OtherException --> IOException["IOException"]
    OtherException --> SQLException["SQLException"]
    OtherException --> ClassNotFoundException["ClassNotFoundException"]
```



判断规则很简单：

- `RuntimeException`及其子类：非受检异常
- `Error`及其子类：非受检异常
- 其它`Exception`及其子类：受检异常

受检异常：可预期的外部问题，比如读文件，文件可能不存在，网络可能断，数据库可能连不上。这不是代码错，而是外部环境可能出问题，所以编译器强制要求程序员处理。

非受检异常：程序bug。比如数组越界，代码逻辑错误，正确的做法是修改代码，而不是到处捕获掩盖问题。

# 字符串

特性：

String类位于java.lang包中，无需引入，直接使用即可。

String类是由final修饰的，表示String类是一个**最终类，不能够被继承**。

String类构建的对象不可再被更改。

----------

先回顾方法区里有什么：

- 类型信息：每个被加载的类都会在方法区中保存
- 字段信息：类中声明的字段，比如字段名、字段类型、修饰符、在类中的顺序
- 方法信息：类中声明的方法
- 运行时常量池：每个类或者接口都有一份运行时常量池，位于方法区。它来自Class文件中的常量池，位于方法区，里面包括：字面量（文本字符串、final常量池）、符号引用（类和接口的全限定名、字段名、方法名）。运行时常量池是动态的，运行时也可以解析、添加常量
- 字符串常量池：字符串常量池容易和运行时常量池混淆。运行时常量池每个类一份，在方法区。字符串常量池JVM全局一份，用于`String.intern()`。JDK7开始，字符串常量池移到Java堆
- 静态变量：类变量

-------------

```java
//当使用一个字面量给字符串赋值时，String.intern()首先会去字符串常量池StringTable中检测是否存在这个字面量。如果存在，则直接使用这个字面量的地址赋值即可，即返回池中那个对象的引用。如果不存在，则需要在字符串常量池中创建这个字面量，然后再将地址赋值过去即可
String s="111";
s+="222";//里面内容也属于字面量，但常量池中没有，所以会在常量池中创建新的字面量，再赋值地址

//另外，Java常量池只自动服务与编译器常量
String a="aaa";
String b="bbb";
String s1=a+b;//编译过程包含非final修饰的变量，编译器在编译时无法预知x和y的值，只能将拼接动作保留到运行时执行
String s2="aaa"+"bbb";//从规范层面，只有常量表达式的拼接结构才会放到字符串池中
```

----------

为什么不自动去常量池查重：

- 内存成本：字符串常量池被JVM全局持有，池中对象无法被常规GC回收，极易导致内存耗尽（OOM）
- 性能成本：避免无意义的哈希计算



## 常用的构造方法

```java
public String(String original);

public String(char value[]);

public String(char value[],int offset,int count);

public String(byte bytes[]);

public String(byte bytes[],Charset charset);//字符集，通过指定某种编码来实现
```

------------------

```java
//String s="111";

String s1=new String("111");
//这种赋值在软件中前面会被渲染成灰色
//首先栈帧上有个s1指针，在堆中创建一块内存，常量池中没有这个字面量，新创建字面量。构建需要使用字面量，对上value[]存入常量池中的字面量
//常量池内部存的是String对象的引用，而不是char[]本身。真实数据实际存在堆上
//因此这里会创建两个对象：一个是字面量在常量池中创建的，另一个是new String("")构造方法创建的对象。但若第一行代码存在，那么第二步就只创建一个对象，就是new出来的，因为常量池已存在字面量
```

```java
char[] values={'a','b','c','d','e'};
String s2=new String(values);
String s3=new String(values,1,3);//偏移量为1，数量为3，结果为bcd
```

```java
//字节可以存储整数，字符也可以使用整数表示，这个整数就是ASCII码对应的整数值
byte[] bytes={97,98,99,100,101,102};
String s4=new String(bytes);//s4的值是abcdef
String s5=new String(bytes,2,3);//偏移量+长度
```

```java
Charset charset=Charset.forName("GB2312");
String s6=new String(bytes,charset);
```

## 字符串常用方法

获取长度

```java
public int length();//获取字符串长度
```

字符串比较

```java
public boolean equals(Object anObject);//比较两个字符串是否相同，String重写了equals，只作内容比较而非hashcode(==)
public boolean equalsIgnoreCase(String anotherString);//忽略大小比较两个字符串是否相同
//==比较的是引用，也就是两个变量指向的是否是同一个对象（同一块内存地址）
//equals比较的是字符串内容，也就是字符序列是否一样
```

字符串大小写转换

```java
public String toLowerCase();//转换为小写
public String toUpperCase();//转换为大写
```

获取字符在字符串中的下标

```java
public int indexOf(int ch);//获取指定字符在字符串中第一次出现的下标
public int lastIndexOf(int ch);//获取指定字符在字符串中最后一次出现的下标
```

获取字符串在字符串中的下标

```java
public int indexOf(String str);//获取指定字符串在字符串中第一次出现的下标
public int lastIndexOf(String str);//获取指定字符串在最后一次出现的下标
```

获取字符串中指定下标的字符

```java
public char charAt(int index);
```

字符串截取

```java
public String substring(int beginIndex);//从指定开始位置截取字符串，直到字符串末尾
public String substring(int beginIndex,int endIndex);//从指定开始位置到指定结束位置截取字符串，左闭右开
```

字符串替换

```java
public String replace(char oldChar,char newChar);//使用新的字符替换字符串中存在的旧字符
public String replace(CharSequence target,CharSequence replacement);//使用替换的字符串来替换字符串中旧的字符串。
//CharSequence是一个接口，String来实现，所以参数列表里填子类String也是一样的
public String replaceAll(String regex,String replacement);//使用替换的字符串来替换字符中满足正则表达式的字符串——
//regex：regular expression正则表达式
```

常用字符类

| 正则              | 含义                              | Java 字符串写法       |
| :---------------- | :-------------------------------- | :-------------------- |
| `.`               | 任意一个字符（默认不含换行）      | `"."`                 |
| `\d`              | 数字 `[0-9]`                      | `"\\d"`               |
| `\D`              | 非数字                            | `"\\D"`               |
| `\w`              | 字母、数字、下划线 `[a-zA-Z0-9_]` | `"\\w"`               |
| `\W`              | 非 `\w`                           | `"\\W"`               |
| `\s`              | 空白字符：空格、制表、换行等      | `"\\s"`               |
| `\S`              | 非空白字符                        | `"\\S"`               |
| `[abc]`           | `a`、`b`、`c` 中任意一个          | `"[abc]"`             |
| `[^abc]`          | 不是 `a`、`b`、`c` 的任意字符     | `"[^abc]"`            |
| `[a-z]`           | 小写字母                          | `"[a-z]"`             |
| `[A-Z]`           | 大写字母                          | `"[A-Z]"`             |
| `[0-9]`           | 数字                              | `"[0-9]"`             |
| `[a-zA-Z0-9_]`    | 字母数字下划线                    | `"[a-zA-Z0-9_]"`      |
| `[\u4e00-\u9fa5]` | 常用汉字                          | `"[\\u4e00-\\u9fa5]"` |

获取字符数组

```java
public char[] toCharArray();
```

获取字节数组

```java
public byte[] getBytes();//获取字节数组
public byte[] getBytes(Charset charset);//获取指定编码下的字节数组
```

字符串拼接

```java
public String concat(String str);//将字符串追加到末尾
//如果参数列表字符串为空，直接返回当前对象this；否则创建一个新的字符数组，把原字符串和参数字符串的内容一次复制进去，最后用这个新数组构造一个新的String对象返回
//也就是说，concat不会修改原字符串（因为String不可变），而是返回一个新的String对象
```

去除字符串两端的空白字符

```java
public String trim();
```

字符串分割

```java
public String[] split(string regex);//将字符串按照匹配的正则表达式分割，分割后返回的是字符数组。只有一个分割字符时直接写，不用中括号
```

字符串匹配正则表达式

```java
public boolean matches(String regex);//检测字符串是否匹配给定的正则表达式
```

不得不提的intern()方法：intern()就是将一个字符串放入字符串常量池，放入时会先检测常量池是否存在该字符串，如果存在，直接使用。如果不存在，则在常量池中创建字符串

```java
public native String intern();
```

## `StringBuild`和`StringBuffer`

String是不可变的，在需要大量追加的场景要不断创建新的对象，效率非常低下。因此遇到这种情景，必须用`StringBuilder`。`StringBuilder`内部维护一个可变的`char[]/byte[]`，append可以直接往缓冲区里面写，容量不够才扩容（通常翻倍），均摊O(1)

`StringBuild`类位于`java.lang`包中，无需引用，直接使用即可。

`StringBuilder`类是由final修饰的，表示`StringBuilder`是一个**最终类**，不可能被继承

`StringBuilder`类构建的对象，**可以实现字符序列的追加**，但不会产生新的对象，只是将这个字符序列保存在字符数组中

构造方法

```java
public StringBuilder();//构建一个StringBuilder对象，默认容量为16

public StringBuilder(int capacity);//构建一个StringBuilder对象并指定初始化容量

public StringBuilder(String str);//构建一个StringBuilder对象，并将指定字符串储存在其中
//StringBuilder()内部通常是char[]，本身不是String，也没有intern()方法，因此不会把里面的内容放入字符串常量池
```

-------------

```java
StringBuilder sb1=new StringBuilder();
StringBuilder sb2=new StringBuilder(1024);
StringBuilder sb2=new StringBuilder("111");
```

-------------------------------

常用方法

```java
public StringBuilder append(String str);//将一个字符串添加到StringBuilder储存区

public StringBuilder append(StringBuffer sb);//将StringBuffer储存的内容添加到StringBuilder储存区
```

删除指定区间储存的内容

```java
public StringBuilder delete(int start,int end);//将StringBuilder储存区指定的开始位置到指定的结束位置之间的内容删除掉
```

删除储存区指定下标位置储存的字符

```java
public StringBuilder deleteCharAt(int index);
```

在StringBuilder储存区指定偏移位置处插入指定字符串

```java
public StringBuilder insert(int offset,String str);
```

将储存区内容倒序 

```java
public StringBuilder reverse();
```

获取指定字符串在储存区中的位置

```java
public int indexOf(String str);//获取指定字符串在储存区中第一次出现的位置
public int lastIndexOf(String str);//获取指定字符串在储存区中最后一次出现的位置
```

-----------------

练习：统计字符串`"abababababaabababababa"`中子字符串`"aba"`出现的次数

```java
public class Exercise{
    public static void main(String[] args){
        String s="abababababaabababababa";
        String target="aba";
        int times=0;
        int length=s.length();
        int targetLength=target.length();
        int maxIndex=length-targetLength;
        for(int i=0;i<maxIndex-3;i++){
            String s1=s.substring(i,i+targetLength);
            if(s1.equals(target)){
                times++;
            }
        }
        System.out.println(times);
    }
}
```

--------------

练习：将控制台输入的数字转换为财务数字

```java
public class Exercise{
    public static void main(String[] args){
        Scanner sc=new Scanner(System.in);
        System.out.println("请输入一个数字：");
        double money=sc.nextDouble();
        StringBuilder builder=new StringBuilder();
        builder.append(money);
        int index=builder.indexOf(".");
        if(index>3){
            for(int i=index-3;i>0;i-=3){
                builder.insert(i,",");
            }
        }
		System.out.println(builder.toString());
    }
}
```



--------------

## `String`、`StringBuffer`、`StringBuilder`的区别

它们都是用来使用字符串的。在处理少量字符串的时候，它们之间的处理效率几乎没有任何区别。但在处理大量字符串的时候，由于String类的对象不可再更改，因此在处理字符串时会产生新的对象，对于内存消耗来说较大，效率低下。而`StringBuffer`和`StringBuilder`使用的是对字符串的字符数组内容进行拷贝，不会产生新的对象，因此效率较高。而`StringBuffer`为了保证在多线程情况下字符数组中内容的正确使用，在每一个成员方法上面加了锁，有锁就会增加消耗，因此`StringBuffer`在处理效率上要略低于`StringBuilder`。

------------------

我们可以把`StringBuffer`理解成一个字符串容器：

- 可以不断 `append()` 追加内容；
- 可以 `insert()`、`delete()`、`reverse()`；
- 最后用 `toString()` 变成一个普通 `String`；
- 它是线程安全的，方法大多带 `synchronized`。（同步）

如果不用`StringBuffer`，循环拼接字符串会不断创建新的`String`对象。

从字面上理解，它也有缓冲的含义，它内部维护一个字符数组，用来暂存字符序列，数组不够就自动扩容。它把多个字符串片段先暂存在一个可变容器中，最后再统一转成`String`

----------------

# I/O流

## File类

`java.io.File`类是对储存在磁盘上的文件信息的一个抽象表示。主要用于文件的创建、查找和删除。

需要注意的是，File类的本质是抽象路径名，核心数据是一个路径字符串，而不是文件本身。所以接下来的很多操作均不涉及到具体的操作系统调用

**常用构造方法**

```java
public File(String pathname);//通过将给定的字符串路径名转换为抽象路径名来创建File实例

public File(String parent,String child);//通过给定的字符父级串路径和字符串子级路径来创建File实例

public File(File parent,String child);//通过父级抽象路径名和字符串子路径创建File实例
```

```java
//示例
import java.io.File;
public class Example {
    public static void main(String[] args){
        File file1=new File("E:\\a\\b\\c.txt");//两条反斜杠是转义字符，实际上打印出来只有一条

        File file2=new File("E:\\a\\b","c.txt");

        File parent=new File("E:\\a\\b");
        File file3=new File(parent,"c.txt");
    }
}
```

-----------

**常用方法**

```java
//绝对路径：带有盘符的路径称之为绝对路径
//相对路径：不带盘符的路径称之为相对路径，相对路径相对于当前工程来定位
public String getAbsolutePath();//获取文件的绝对路径

public String getName();//获取文件名字

public String getPath();//获取文件路径

public File getParentFile();//获取文件的父文件，纯字符串操作，不仅限任何系统调用。只是处理path字符串

public String getParent();//获取父文件路径

public long length();//获取文件大小

public long lastModified();//获取文件最后修改时间
```

-----

**文件相关的判断**

```java
public boolean canRead();//是否可读

public boolean canWrite();//是否可写

public boolean exists();//是否存在

public boolean isDirectory();//是否是目录

public boolean isFile();//是否是一个正常文件

public boolean isHidden();//是否隐藏

public boolean canExecute();//是否可执行

public boolean createNewFile() throws IOException;//创建新的文件

public boolean delete();//删除文件，删除文件夹必须保证文件夹为空

public boolean mkdir();//创建目录，一级

public boolean mkdirs();//创建目录，多级

public boolean renameTo(File dest);//文件重命名
```

```java
//对于文件创建抛出异常
File newFile=new File("G\\a\\b.txt");
if(!newFile.exists()){
    File parentFile=newFile.getParentFile();
    if(!parentFile.exists()){
        //parentFile.mkdir();//创建父级目录，但只能创建一级
        parentFile.mkdirs();//创建多级父级目录
    }
    try{
        //创建文件时，必须保证改文件的父级目录存在，否则将报IO异常
        boolean success=newFile.createNewFile();
        System.out.println("文件创建是否成功："+success);
    }catch(IOException e){
        e.printStackTrace();
    }
}
```

-----------

**文件列表相关**

```java
public File[] listFiles();//列出文件夹下所有文件

public File[] listFiles(FileFilter filter);//列出文件夹下所有满足条件的文件
```

```java
//例子
File directory=new File("E:\\a\\b");
//匿名内部类，相当于跳过创建实现接口的类的过程，直接实现接口，将类的名字隐藏起来
//FilFilter是一个接口，必须实现accept()方法，返回true接收，false不接受
FileFilter filter=new FileFilter(){
    //表示接收文件的条件
    @Override
    public boolean accept(File file){
        String name=file.getName();//获取文件名，也包含后缀在内
        return name.endsWith(".exe");//返回文件名是否以.exe结尾
    }
}
File[] files=directory.listFiles(filter);//调用过滤器
//需要做非空判断，因为目录可能是非法的，也就是可能不存在
if(files!=null){
    //for(int i=0;i<files.length;i++){File file=files[i]''}
    for(File file: files){//增强for循环
        System.out.println(file.getPath());
    }
}
    
```

### 递归

在方法内部再调用自己就是递归，递归分为直接递归和间接递归。

直接递归就是方法自己调用自己。

间接递归就是多个方法之间相互调用，形成一个闭环，从而构成递归。

使用递归时必须要有出口，也就是使递归停下来。否则，将导致栈内存溢出。

----------

使用递归打印文件夹所有文件信息

```java
public static void main(String[] args){
    File folder=new File("E:\\aaa");
}
public static void recursiveFolder(File folder){
    if(fold.isDirectory){//检测是否是文件夹
        File[] files=folder.listFiles();
        for(File file:files){
            if(file.isDirectory()){
                recursiveFolder(file);
            }
            else{
                System.out.println(file.getPath);
            }
        }
    }
}
```

------------

如何删除一个文件夹

```java
public static void deleteFolder(File folder){
    if(folder.isDirecyory()){//是文件夹
        File[] files=folder.listFiles();
        if(files!=null){
            for(File file:files){
                if(file.isDirectory()){
                    deleteFolder(file);
                }
                else{
                    file.delete();
                }
            }
            folder.delete();//文件夹中文件删除完毕后，文件也要删除掉
        }
    }
    else{//不是文件夹直接删除
        folder.delete();
    }
}
```

## I/O流

**什么是I/O流：**

在用计  算机时可能碰到如下场景：在编写一个文档时，突然断电或者蓝屏了，而文档没有保存。重启计算机后，文档修改的那部分内容丢失了，但保存过的内容依然还在。

这是因为编写文档时，编写的内容是储存在计算机的内存中，这些内容属于临时数据，当我们保存文档后，这些临时数据就写进了磁盘，得以保存。

编写文档内容储存在内存，换言之就是向内存写数据

保存文档内容至磁盘，换言之，就是将内存中的数据取出来存储到磁盘

I/O就表示输入输出。其参照物就是内存，写入内存就是输入，从内存中读取数据出来，就是输出

Java中的I/O流：磁盘和内存是两个不同的设备，它们之间要实现数据的交互，就必须要建立一条通道。在Java中实现建立这样的通道的是I/O流。Java中的I/O流是按照数据类型来划分的。分别是**字节流**（缓冲流、二进制数据流和对象流）、**字符流**

```tex
IO流
├─ 字节流：InputStream / OutputStream
│  ├─ 节点流：FileInputStream / FileOutputStream
│  └─ 处理流：Buffered... / Data... / Object...
└─ 字符流：Reader / Writer
   ├─ 节点流：FileReader / FileWriter
   └─ 处理流：
   	    ├─缓冲流：BufferedReader / BufferedWriter / InputStreamReader / OutputStreamWriter
   		└─数据流：DataInputStream / DataOutputStream
```

```mermaid
flowchart TD
    IO["IO流"]

    IO --> Byte["字节流：InputStream / OutputStream"]
    IO --> Char["字符流：Reader / Writer"]

    Byte --> ByteNode["节点流：FileInputStream / FileOutputStream"]
    Byte --> ByteProc["处理流：Buffered... / Data... / Object..."]

    Char --> CharNode["节点流：FileReader / FileWriter"]
    Char --> CharProc["处理流"]

    CharProc --> Buffer["缓冲流：BufferedReader / BufferedWriter / InputStreamReader / OutputStreamWriter"]
    CharProc --> Data["数据流：DataInputStream / DataOutputStream"]
```



## 字节流（Byte streams）

程序使用字节流执行**8位字节**的输入和输出。所有字节流均来自`InputStream`和`OutputStream`

Java的输入输出是站在Java程序（内存）的角度说的，不是站在磁盘角度说的。如果站在磁盘角度，就会产生这样的疑问：

```tex
JavaIO流中InputStream和OutputStream分别是什么意思。我理解的OutputStream是输出流，将磁盘中的内容输出出来，但为什么它的常用方法有write()，将东西写入文件存储，这在我看来是将内存中的东西写入磁盘，应该是Input吧
```

站在Java程序（内存）的角度：

- 磁盘内容读到程序里，这是输入，用`InputStream.read()`
- 程序内容写道磁盘里，这是输出，用`OutputStream.write()`

------

输入输出流中，read()和write()方法内部用的写法是byte b[]，这只是老风格的写法，不是必须，实际更推荐用byte[] b

--------------------

### `InputStream`/`OutPutStream`是什么

它们是抽象基类，只规定“字节输入流应该能读”、”字节输出流应该能写“。

- `InputStream`：定义 `read()`、`read(byte[])`、`close()` 等。
- `OutputStream`：定义 `write(int)`、`write(byte[])`、`flush()`、`close()` 等。

但它们不关心数据来源和目的地：数据从文件来？从网络来？从内存字节数组中来？从键盘来？

这些由具体子类决定。所以：

```java
InputStream in=new FileInputStream("a.txt");
```

左边是父类类型，右边是具体子类对象。这叫父类引用指向子类对象。另外，`InputStream`本身是抽象类，不能直接new

-------------------

**`InputStream`常用方法**

```java
public abstract int read() throws IOException;//读取一个字节

public int read(byte b[]) throws IOException;//读取多个字节存储至给定的字节数组中

public int read(byte b[],int off,int len) throws IOException;//读取多个字节按照给定的偏移量及长度储存在给定的字节数组中

public void close() throws IOException();//关闭流，也就是关闭磁盘和内存之间的通道

public int available() throws IOException;//在不阻塞的情况下，还能从该输入流读取的字节数，返回值不是流剩余总字节数，而是一个估计。现在立刻调用read()大概能拿到多少字节而不会被阻塞
```

为什么read()返回的是int：因为要用-1来表示EOF（End Of File），一个字节的范围是0~255，如果返回byte（8位有符号整数，用二进制补码表示，范围是-128~127），那么255会变成-1，就没法和EOF区分了。所以read()返回0~255，表示读到的那个字节。返回-1，表示文件结束。

-----------

**`OutputStream`常用方法**

这是一个抽象类，实现了`Flushable()`和`Closeable`接口

```java
public abstract void write(int b) throws IOException;//写一个字节

public void write(byte b[]) throws IOException;//将给定的字节数组全部写入文件中

public void write(byte b[],int off,int len) throws IOException;//将给定的字节数组中指定的偏移量和长度之间的内容写入文件中。从b[off]开始，一共写len个字节

public void flush() throws IOException;//强制将通道中数据全部写出。对FileOutputStream这种直接写文件的流，影响不大。但对BufferedOutputStream、BufferedWriter这种带缓冲的流，不flush或不close，数据可能没真正写出去

public void close() throws IOException;//关闭通道
```

-------------

#### `FileInputStream`和`FileOutputStream`

相比于`In/OutputStream`，`FileIn/OutputStream`在API表面确实没有增加多少新的读写方法，但它们的存在不是多余的。**它们用统一的流接口，提供“本地文件”这种具体的数据源/目的地的实现**：

- 继承的目的不是加方法，而是实现抽象方法：`InputStream`是抽象类，定义”字节输入流应该做什么“。`read()`是抽象的`InputStream`自己并不知道数据从哪来，所以不能直接new。

- `FileInputStream`继承它，并重写。它的构造器做了父类没有的事——检查文件是否存在、是否可读，打开文件，获取操作系统文件描述符`fd`，记录当前文件偏移量，失败时抛出`FileNotFoundException`

- `FileOutputStream`类似，而且还能决定覆盖还是追加：

  - ```java
    new FileOutputStream("a.txt",true);
    ```

- 这些行为不是靠新增`readFile()`、`writeFile()`方法实现的，而是靠构造器和重写父类方法实现的

**文件输入流`FileInputStream`构造方法**

```java
public FileInputStream(String name) throws FileNotFoundException;//根据提供的文件路径构建一条文件输入通道

public FileInputStream(File file) throws FileNotFoundException;//根据提供的文件信息构建一条文件输入通道
```

```java
//例子
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.IOException;
import java.io.InputStream;

public class ex2 {
    public static void main(String[] args) {
        try{
            InputStream is=new FileInputStream("E:\\aa\\io.txt");
            int length=is.available();//获取通道中的数据长度，其实不可靠
            byte[] buffer=new byte[length];
            int index=0;
            //读取通道中的数据，一次读取一个字节。如果读取到末尾，则返回-1
            int b=null;
            while((b=is.read())!=-1){
                buffer[index++]=b;
            }
            //is.read(buffer);//将通道中的所有数据读取到buffer中
            int readCount=in.read(buffer);
            System.out.println("读取了"+readCount+"个字节");
            System.out.println(new String(buffer));
            is.close();
        }catch(FileNotFoundException e){
            e.printStackTrace();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}

```

如果通道中数据长度过长，那么根据通道中数据的长度来构建字节数组，可能导致内存不够，比如使用流读取一个大小为10G的文件，那么通道中就应该存在10G长的数据，很可能内存不够，此时应该怎么办？

文件输入输出流，其中通道是如何构建的，里面的内容又是如何存在的。比如我new了一个FileInputStream实例，通道被创建。然后我可以调用这个对象的read方法，从通道中读取数据，存入到对应的存储结构中。我的问题是：通道中到底可以存放多少数据呢，Input的时候是从磁盘读取数据到java内存中，内存会不会不够，通道对象调用read方法后内部具体怎么运作，是向滑动窗口一样接着向后滑还是直接删除掉读取过的数据还是向循环队列一样前面的东西删掉继续读取磁盘中的内容填充到其余空间？

回答：首先`FileInoutStream`不是`Channel`，它只是普通的输入流。严格来说，它new出来的是堆中`FileInputStream`对象、`FileDescriptor`，里面包含着操作系统文件描述符`fd`、内核里打开文件表的一项，记录当前文件偏移量、打开模式等。**它本身不存放文件数据，也不是一个管道。**可以理解成文件句柄+读取游标的包装

```tex
磁盘文件
  ↓ 缺页/预读
操作系统页缓存 page cache
  ↓ read 系统调用复制
你的 Java 缓冲区 byte[] / ByteBuffer
  ↓
你的程序
```

read运作方式：进入native方法，发起类似`read(fd,buf,len)`的系统调用，内核根据`fd`找到打开文件，去除当前文件偏移量`offset`。接着内核检查页缓存，如果数据已经存在页缓存，直接从页缓存复制到Java数组，如果不在，从磁盘读入页缓存，在到数组。内核吧文件偏移量增加实际读取的字节数n。Java方法返回n，数据在read调用我们使用的缓冲区数组b[]。如果文件已经到末尾，返回-1.

注意：`FileInputStream`通常没有自己的用户动态缓存区。每次`read`往往就是一次系统调用。所以频繁一个一个字节读会很慢，通常配`BufferedInputStream`。

我们构造`byte[]`来交给`read/write`暂存数据，这就是所谓的用户态缓冲区。这是一种角色而不是一种固定类型。`byte[]`、`ByteBuffer`、`BufferedInputStream`内部数组、内核页缓存、Socket接收缓冲区都可以叫做缓冲区。

在read方法中，read不保证一定填满。也有可能会超过缓冲区容量。当缓冲区已满时，下一次read会覆盖前面的内容，所以需要我们自己处理已读数据。

另外，对于缓冲区设置的字节数组`byte[]`，我们常设置其长度为1024的整数倍：

- 符合二进制习惯，方便用位运算表示
- 贴近底层块、页、缓存大小。更容易和底层单位对齐，减少跨块、拆包、额外复制等情况。严格说，4KB的整数倍通常比任意1024的整数倍更贴近页对齐
- 减少系统调用次数：如果每次read只读一字节，读1MB就要上百万次系统调用，开销巨大。

------------------

**文件输出流`FileOutputStream`构造方法**

```java
public FileOutputStream(String name) throws FileNotFoundException;//根据提供的文件路径构建一条

public FileOutputStream(String name,boolean append) throws FileNotFoundException;//根据提供的文件路径构建一条文件输出通道，并根据append的值决定是将内容追加到末尾还是直接覆盖

public FileOutputStream(File file) throws FileNotFoundException;//根据提供的文件信息构建一条文件输出通道

public FileOutputStream(File file,boolean append) throws FileNotFoundException;//根据提供的文件信息构建一条文件输出通道，并根据append的值决定是将内容追加到末尾还是直接覆盖。为true增添，为false覆盖
```

```java
//例子
import java.io.*;

public class exampleio {
    public static void main(String[] args){
        try{
            File dir=new File("E:\\aa");
            if(!dir.exists())dir.mkdirs();
            File file=new File(dir,"io.txt");
            //构建磁盘文件与内存之间的通道
            OutputStream os=new FileOutputStream("E:\\aa\\io.txt",true);//true将写的内容追加到文件末尾，没有的话直接覆盖
            String text="55";
            byte[] bytes=text.getBytes();
            /*
            for(byte b:bytes){
                os.write(b);//一次写一个字节至文件中
            }
             */
            //os.write(bytes);//一次写所有
            //使用偏移量和长度的时候需要考虑数组下标越界
            os.write(bytes,2,bytes.length-2);//写入的内容，偏移量，长度
            os.close();//关闭通道
        }
        catch (FileNotFoundException e) {
            e.printStackTrace();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}

```

----------

### 使用字节流实现磁盘文件的拷贝

```java
import java.io.*;

public class ex4 {
    public static void main(String[] args) {
        String sourceFile="E:\\aa\\a.txt";
        String destFile="E:\\bb\\b.txt";
        copyFile(sourceFile,destFile);
    }
    public static void copyFile(String sourceFile,String destFile) throws IOException {
        File file=new File(destFile);
        File parent=file.getParentFile();
        if(!parent.exists())parent.mkdirs();
        InputStream is=null;
        OutputStream os=null;
        try {
            is = new FileInputStream(sourceFile);
            os=new FileOutputStream(destFile);
            byte[] buffer=new byte[4096];
            while(true){
                int len=is.read(buffer);
                if(len==-1)break;
                os.write(buffer,0,len);
            }
            os.flush();
        } catch (FileNotFoundException e) {
            e.printStackTrace();
        }catch (IOException e){
            e.printStackTrace();
        }finally{
            close(is,os);
        }
    }
    //不定长自变量，本质是一个数组。在使用不定长自变量作为方法的参数时，必须为该方法的最后一个参数
    public static void close(Closeable... closeables){
        if(closeables==null)return;
        for(Closeable c:closeables){
            if(c!=null){
                try{
                    c.close();
                }catch(IOException e) {
                    e.printStackTrace();
                }
            }
        }
    }
}

```

```java
//try(){}catch(){}一个小技巧,这样就可以不用close了
//写在括号中的代码只能够是能够是实现了AutoCloseable接口的类
public static void copyFile(String sourceFile,String destFile) throws IOException {
        File file=new File(destFile);
        File parent=file.getParentFile();
        if(!parent.exists())parent.mkdirs();
        InputStream is=null;
        OutputStream os=null;
        try(is = new FileInputStream(sourceFile);os=new FileOutputStream(destFile);) {
            byte[] buffer=new byte[4096];
            while(true){
                int len=is.read(buffer);
                if(len==-1)break;
                os.write(buffer,0,len);
            }
            os.flush();
        } catch (FileNotFoundException e) {
            e.printStackTrace();
        }catch (IOException e){
            e.printStackTrace();
        }
    }
```

## 字符流（Charactor streams）

字节流仅仅适用于读取原始数据（基本数据类型），是一种比较低级的流。我们使用字节流时，会发现会存在乱码的情况，字符流可以解决这种情况。

Java平台使用Unicode约定存储字符串。字符流I/O会自动将此内部格式于本地字符集转换。在西方语言环境中，本地字符集通常是ASCII的8位超集。

所有的字符流均来自reader和writer。与字节流一样，也有专门用于文件I/O的字符流类：`FileReader`和`FileWriter`.

### Writer和Reader

**writer常用方法**

```java
public void write(int c) throws IOException;//写一个字符

public void write(char cbuf[]) throws IOException;//将给定的字符数组内容写入到文件中

abstract public void write(char cbuf[],int off,int len) throws IOException;//将给定的字符数组中给定偏移量和长度的内容写入到文件中

public void write(String str) throws IOException;//将字符串写入到文件中

abstract public void flush() throw IOException;//强制将通道中的数据全部写出

abstract public void close() throws IOException;//关闭通道
```

-------------

**Reader常用方法**

```java
public int read() throws IOException;//读取一个字符

public int read(char cbuf[]) throws IOException;//读取字符到给定的字符数组中

abstract public int read(char cbuf,int off,int len) throws IOException;//将读取的字符按照给定的偏移量和长度储存在字符数组中

abstract public void close() throws IOException;//关闭通道
```



#### `FileWriter`和`FileReader`

**`FileWriter`构造方法**

```java
public FileWriter(String fileName) throws IOException;//根据提供的文件路径构建一条文件输出通道，默认是覆盖

public FileWriter(String fileName,boolean append) throws IOException;//根据提供的文件信息构建一条文件输出通道，并根据append的值决定是将内容追加到末尾还是直接覆盖

public FileWriter(File file) throws IOException;//根据提供的文件信息构建一条文件输出通道

public FileWriter(File file,boolean append) throws IOException;//根据提供的文件信息构建一条文件输出通道，并根据append的值决定是将内容追加到末尾还是直接覆盖


```

**例子**

```java
import java.io.File;
import java.io.FileWriter;
import java.io.IOException;
import java.io.Writer;

public class ex5 {
    static void main(String[] args) {
        File file=new File("E:\\aa\\a.txt");
        File parent=file.getParentFile();
        if(!parent.exists())parent.mkdirs();
        try(Writer writer=new FileWriter("E:\\aa\\a.txt");){
            //字符流可以直接写字符串，非常高级！
            String text="111";
            //char[] values=text.toCharArray();
            //for(char c:values){
            //    writer.write(c);
            //}
            writer.write(text);
            writer.flush();//强制将通道中的数据写入文件
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }
}

```

-------------

**`FileReader`构造方法**

```java
public FileReader(String fileName) throws FileNotFoundException;//根据提供的文件路径构建一条文件输入通道

public FileReader(File file) throws FileNotFoundException;//根据提供的文件信息构建一条文件输入通道
```

例子

```java
import java.io.FileInputStream;
import java.io.FileReader;
import java.io.IOException;
import java.io.Reader;

public class ex6 {
    static void main(String[] args) {
        try(Reader reader=new FileReader("E:\\aa\\a.txt")){
            //StringBuilder builder=new StringBuilder();
            //while(true){
                //int c=reader.read();
                //if(c==-1)break;
                //builder.append((char)c);
            //}
            //System.out.println(builder);
            //===================================================
            /*char[] buffer=new char[4096];
            int offset=0;
            while(true){
                int len=reader.read(buffer);
                if(len==-1)break;
                offset+=len;
            }
            System.out.println(new String(buffer,0,offset));*/
            char[] buffer=new char[4096];
            int offset=0;
            while(true){
                int len=reader.read(buffer,offset,30);
                if(len==-1)break;
                offset+=len;
            }
            System.out.println(new String(buffer,0,offset));
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }
}
```

----------

**使用字符流实现文件拷贝**

```java
import java.io.*;

public class ex7 {
    static void main(String[] args){
        String sourceFile="E:\\aa\\a.txt";
        String destFile="E:\\aa\\b.txt";
    }
    static void copyFile(String[] args) throws IOException {
        try(Reader reader=new FileReader(""); Writer writer=new FileWriter("");){
            char[] buffer=new char[4096];
            while(true){
                int len=reader.read(buffer);
                if(len==-1)break;
                writer.write(buffer,0,len);
            }
            writer.flush();
        }
    }
}

```

## 缓冲流

到目前为止，我们看到的大多数示例都使用无缓冲的I/O（Java文档原话，我们先前的例子均有手写缓冲区）。这意味着每个读取或写入请求均由基础操作系统直接处理。由于每个这样的请求通常会触发磁盘访问，网络活动或某些其他相对昂贵的操作，因此这可能会使程序的效率大大降低。

为了减少这种开销，Java平台实现了缓冲的I/O流。缓冲的输入流从称为缓冲区的存储区中读取数据；仅当缓冲区位空时才调用本机输入API。同样，缓冲的输出流将数据写入缓冲区，并且**仅在缓冲区已满时才调用本机输出API**。

有四种用于包装非缓冲的缓冲流类：`BufferedInputStream `和`BufferedOutputStream`创建缓冲的字节流，而`BufferedReader`和`BufferedWriter`创建缓冲的字符流。

----

**缓冲流和我们之前创建的字节数组`byte[]`的区别在哪：**它们不是一个层次的东西，`byte[]`是内存里的字节数组，是数据容器/缓冲区；缓冲流是IO流的包装器，内部通常也用数组做缓冲，但对外提供的是流式API。

```java
//我们手动这样写，本质上就是自己在应用层实现缓冲。而BufferedInputStream是把这套逻辑封装进流对象里
byte[] buf = new byte[8192];
int n;
while ((n = in.read(buf)) != -1) {
    out.write(buf, 0, n);
}
```

字符缓冲流又不一样：`BufferedReader`内部缓冲的是`char[]`底层通常还是字节流，只是中间通过`InputStreamReader`把字节按编码解码成字符。所以它能提供`readLine()`，而`byte[]`不能直接知道一行是什么。

-----------------

问题：缓冲区已满时才调用本机输出的API是什么意思。Java文档中说，**使用无缓冲的I/O会调用大量的操作系统调用，造成效率降低**。那么我**手动写缓冲会不会造成效率降低**。缓冲流中，仅在缓冲区已满时调用本机输出API，那么是不是意味着**对象内部缓冲区已经满时，所有操作都是无缓冲的纯操作系统调用**，如果是这样，需不需要配合着手写缓冲使用？

回答：

- 为什么无缓冲I/O慢：每次`write`都需要一次系统调用，系统调用需要：
  - 用户态切换到内核态
  - 内核处理文件/网络
  - 再切回用户

- 正确的手动写缓冲不会降低效率，它本质上就是自己实现`BufferOutputStream`做的事——把很多次系统调用的小`write`合并成少量大`write`，所以效率是高的

- 缓冲区已满时才调用本机输出API的意思：

  - ```java
    //以BufferedOutputStream为例，它内部大概是这样
    protected byte[] buf;
    protected int count;
    
    public synchronized void write(int b) throws IOException {
        if (count >= buf.length) {
            flushBuffer(); // 缓冲区满了，先刷到底层
        }
        buf[count++] = (byte) b;
    }
    
    private void flushBuffer() throws IOException {
        if (count > 0) {
            out.write(buf, 0, count); // 调用底层流的 write
            count = 0;
        }
    }
    ```

  - 只有在缓冲区满的时候，才会调用底层，这个`write(byte[])`最终会进入native方法，再调用操作系统的`write`调用

- 另外的发现：当缓冲区没满时，数据只待在Java进程内存里的`byte[] buf`中，不会写到文件。所以会有`flush()`这个方法，用来强制把当前缓冲区里已有的数据立刻写道底层输出流。
  - 我们必须得承认`flush()`的产生是一种权衡。

-----------------

### `BufferedInputStream`和`BufferedOutputString`字节缓冲流

**`BufferedInputStream`构造方法**

```java
public BufferdInputStream(InputStream in);//根据给定的字节输入流创建一个缓冲输入流，缓冲区大小使用默认大小

public BufferedInputStream(InputStream in,int size);//根据给定的字节输入流创建一个缓冲输入流，并指定缓冲区大小
```

**`BufferedOutputStream`构造方法**

```java
public BufferOutputStream(OutputStream out);//根据给定的字节输出流创建一个缓冲输出流，缓冲区大小使用默认大小

public BufferedOutputStream(OutputStream out,int size);//根据给定的字节输出流创建一个缓冲输出流，并指定缓冲区大小
```

例子

```java
import java.io.*;

public class ex8 {
    static void main(String[] args) {
        try(InputStream is=new FileInputStream("");
            BufferedInputStream bis=new BufferedInputStream(is);
            OutputStream os=new FileOutputStream("");
            BufferedOutputStream bos=new BufferedOutputStream(os)){
            byte[] buffer=new byte[4096];
            while(true){
                int len=bis.read(buffer);//从输入缓冲流读取数据存到buffer
                if(len==-1)break;
                bos.write(buffer,0,len);//将buffer中的数据写到输出缓冲流中，此调用非native调用
            }
        } catch (FileNotFoundException e) {
            throw new RuntimeException(e);
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }
}
```

我刚开始看到这段代码的时候非常疑惑，缓冲流中明明已经内置了缓冲区，为什么我们还要手写一个buffer，为什么还要write。我仔细想了下，buffer只是一个中间体，它并不表示缓冲区的意思，只是方便我们把磁盘中的数据存储到程序中，在把程序中的数据存到磁盘中。事实上我觉得这里使用buffer误导性非常强，叫 `chunk`/`tmp` 更准确。为什么还要write：我认为这是一个方法重写，它并不涉及底层的系统调用，只是包装出一个写的动作

-----------

### `BufferedWriter`和`BufferedReader`字符缓冲流

**`BufferedWriter`构造方法**

```java
public BufferedWriter(Writer out);//根据给定的字符输出流创建一个缓冲字符输出流，缓冲区大小使用默认大小

public BufferedWriter(Writer out,int sz);//根据给定的字符输出流创建一个缓冲字符输出流，并指定缓冲区大小
```

--------------------

**`BufferedReader`构造方法**

```java
public BufferedReader(Reader in);//根据给定的字符输入流创建一个缓冲字符输入流，缓冲区大小使用默认大小

public BufferedReader(Reader in,int sz);//根据给定的字符输入流创建一个缓冲字符输入流，并指定缓冲区大小
```

-------------------

例子

```java
import java.io.*;

public class ex9 {
    static void main(String[] args) throws IOException {
        try(Reader reader=new FileReader("");
            BufferedReader br=new BufferedReader(reader);
            Writer writer=new FileWriter("");
            BufferedWriter bw=new BufferedWriter(writer)){
            char[] buffer=new char[4096];
            while(true){
                int len=br.read(buffer);
                if(len==-1)break;
                bw.write(buffer,0,len);
            }
            bw.flush();
        }
    }
}
```

--------------

## 数据流

数据流支持原始数据类型值（布尔值，char，字节，short，int，long，float和double）以及String值的二进制I/O。所有数据流都实现`DataInput`接口或`DataOutput`接口。本节重点介绍这些接口的最广泛使用的实现，即`DataInputStream`和`DataOutputStream`。

它的核心作用是：在字节流的基础上，提供按Java基本数据类型和`String`读写二进制数据的能力，让字节流变得类型化。普通字节流只能读写 `byte`，而数据流可以直接读写 `int`、`double`、`boolean`、`char`、`long`、`float`、`String` 等。

数据流（`DataInputStream` / `DataOutputStream`）和字符流（`Reader` / `Writer`）看起来都能读写“字符”或“字符串”，但它们的定位完全不同。数据流是字节流体系下的“类型化二进制读写”，而字符流是面向文本的“字符编码读写”。即：**数据流按 Java 基本类型读写二进制数据；字符流按字符编码读写文本。**

**注意事项**

1. **读写顺序必须一致**
   写：`writeInt → writeUTF → writeDouble`
   读：必须 `readInt → readUTF → readDouble`
2. **读基本类型遇到文件结束会抛 `EOFException`**
   不是返回 `-1`。
3. **`writeUTF` 有长度限制**
   最多 65535 字节，且是修改版 UTF-8。
4. **通常配合缓冲流使用**
   数据流负责类型转换，缓冲流负责性能。
5. **它不负责对象序列化**
   要直接读写对象，用 `ObjectInputStream` / `ObjectOutputStream`。

-------

**`DataOutput`接口常用方法**

```java
void writeBoolean(boolean v) throws IOException;//将布尔值作为1个字节写入底层输出通道
void writeByte(int v) throws IOException;//将字节写入底层输出通道
void writeShort(int v) throws IOException;//将短整数作为2个字节（高位在前）写入底层输出通道
void writeChar(int v) throws IOException;//将字符作为2个字节（高位在前）写入底层通道
void writeInt(int v) throws IOException;//将整数作为4个字节（高位在前）写入底层输出通道
void writeLong(long v) throws IOException;//将长整数作为8个字节（高位在前）写入底层输出通道
void writeFloat(float v) throws IOException;//将单精度浮点数作为4个字节（高位在前）写入底层输出通道
void writeDouble(double v) throws IOException;//将双精度浮点数作为8个字节（高位在前）写入底层输出通道
void writeUTF(String s) throws IOException;//将UTF-8编码格式的字符串以与机器无关的方式写入底层输出通道
```

**`DataOutputStream`构造方法**

```java
public DataOutputStream(OutputStream out);//根据给定的字节输出流创建一个二进制输出流
```

-------------

示例

```java
import java.io.*;

public class DataStreamDemo {
    public static void main(String[] args) {
        String file = "data.bin";

        try (DataOutputStream dos = new DataOutputStream(
                new BufferedOutputStream(
                        new FileOutputStream(file)))) {

            dos.writeInt(123);
            dos.writeDouble(3.14159);
            dos.writeBoolean(true);
            dos.writeUTF("你好，DataOutputStream");
            dos.writeLong(9876543210L);
            dos.writeChar('A');

            System.out.println("写入完成");
        } catch (IOException e) {
            e.printStackTrace();
        }
        try (DataInputStream dis = new DataInputStream(
                new BufferedInputStream(
                        new FileInputStream(file)))) {

            // 顺序必须和写入时完全一致
            int i = dis.readInt();
            double d = dis.readDouble();
            boolean b = dis.readBoolean();
            String s = dis.readUTF();
            long l = dis.readLong();
            char c = dis.readChar();

            System.out.println("int: " + i);
            System.out.println("double: " + d);
            System.out.println("boolean: " + b);
            System.out.println("String: " + s);
            System.out.println("long: " + l);
            System.out.println("char: " + c);

        } catch (EOFException e) {
            System.out.println("文件提前结束");
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

运行结果

```tex
写入完成
int: 123
double: 3.14159
boolean: true
String: 你好，DataOutputStream
long: 9876543210
char: A
```

--------

`DataInputStream`常用方法

```java
boolean readBoolean() throws IOException;//读取1个字节，非0返回true，0 返回false
byte readByte() throws IOException;//读取1个字节，返回有符号byte
int readUnsignedByte() throws IOException;// 读取1个字节，按无符号处理，返回 0~255
short readShort() throws IOException;//读取2个字节，高位在前，返回有符号 short
int readUnsignedShort() throws IOException;//读取2个字节，高位在前，按无符号处理，返回 0~65535
char readChar() throws IOException;//读取2个字节，高位在前，返回char
int readInt() throws IOException;// 读取4个字节，高位在前，返回int
long readLong() throws IOException;// 读取8个字节，高位在前，返回long
float readFloat() throws IOException;// 读取4个字节，按IEEE754 浮点格式返回 float
double readDouble() throws IOException;//读取8个字节，按IEEE754 浮点格式返回 double
String readUTF() throws IOException;//读取由writeUTF 写入的字符串，使用修改版 UTF-8，先读 2 字节长度
void readFully(byte[] b) throws IOException;//读满整个byte数组，读不满就抛 EOFException
void readFully(byte[] b, int off, int len) throws IOException;// 读满指定长度，读不满就抛EOFException
int skipBytes(int n) throws IOException;// 尝试跳过 n 个字节，返回实际跳过的字节数
```

--------

`DataInputStream`构造方法

```java
public DataInputStream(InputStream in);//根据给定的字节输入流创建一个二进制输入流
```

注意，`DataStreams`通过捕获`EOFException`来检测文件结束条件，而不是测试无效的返回值。`DataInput`方法所有实现都使用`EOFException`而不是返回值

----------

## 对象流

正如二进制数据流支持原始数据类型的I/O一样，对象流也支持对象的I/O。大多数（但不是全部）标准类支持其对象的序列化。那些类实现了序列化标记接口`Serializable`才能够序列化。

-------

**`ObjectOutput`接口常用方法**

```java
public void writeObject(Object obj) throws IOException;//将对象写入底层输出通道
```

**`ObjectOutputStream`构造方法**

```java
public ObjectOutputStream(OutputStream out) throws IOException;//将给定的字节输出流创建一个对象输出流
```

将一个对象从内存中写入磁盘文件的过程称为序列化。序列化必须要求该对象所有类型实现序列化的接口。

-----------------

**`ObjectInput`接口常用方法**

```java
public Object readObject() throws ClassNotFoundException,IOException;//读取一个对象
```

**`ObjectOutputStream`构造方法**

```java
public ObjectInputStream(InputStream in) throws IOException;//根据给定的字节流创建一个对象输入流
```

将磁盘中存储的对象信息读入内存的过程称为反序列化，需要注意的是，反序列化必须保证与序列化时使用的JDK版本一致。

---------

## 如何将字节流转换为字符流

```java
import java.io.*;

public class ex11 {
    static void main(String[] args) {

    }
    private static void write(){
        try(OutputStream os=new FileOutputStream("E:\\aa\\ooo.txt");
            OutputStreamWriter osw=new OutputStreamWriter(os);
            BufferedWriter bw=new BufferedWriter(osw)) {
            String[] lines={
                    "1",
                    "2",
                    "3"
            };
            for(String line:lines){
                bw.write(line);
                bw.newLine();
            }
            bw.flush();
        } catch (FileNotFoundException e) {
            throw new RuntimeException(e);
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }
    private static void read(){
        try (InputStream is = new FileInputStream("");
             InputStreamReader isr = new InputStreamReader(is);
             BufferedReader reader = new BufferedReader(isr);) {
            while (true) {
                String line = reader.readLine();
                if (line == null) break;
                System.out.println(line);
            }
        } catch (FileNotFoundException e) {
            throw new RuntimeException(e);
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }
}

```

-------------------------------

# 嵌套类及Lambda表达式

嵌套类的概念：Java编程语言允许在一个类中定义另一个类。这样的类称为嵌套类。

嵌套类分为两类：静态和非静态。声明为静态的嵌套类称为静态嵌套类。非静态类称为内部类。

嵌套类是其外部类的成员。**非静态嵌套类（内部类）**可以访问外部类的其它成员，即使它们被声明为私有的也可以访问。**静态嵌套类**无权访问外部类的其他成员。作为`OuterClass`的成员，可以将嵌套类声明为私有，公共，受保护或包私有（外部类只能声明为公共或包私有）。

为什么非静态嵌套类可以访问外部类，而静态嵌套类不可以？原因是，非静态内部类的每个实例都隐式绑定了一个外部类实例；静态嵌套类没有这个绑定。所以静态嵌套类不能直接访问外部类的成员，不是权限不够，而是它不知道“是哪个外部对象”。

这样设计的原因：

- 语义清晰，非静态内部类表示“我依附于某个对象”，静态内部类表示“借外部命名空间放一下，和外部对象无关”
- 保持static一致性，都属于类级别，不能直接访问实例成员。如果静态嵌套类能隐式访问外部实例成员，那它就必须偷偷持有外部实例，`static`就名不副实了
- 声明周期和内存：非静态内部类会持有外部实例引用，容易导致外部对象无法被GC。静态嵌套类不持有外部实例，可以独立创建和回收
- 能否独立实例化：静态嵌套类可以`new Outer.Nested()`不需要现有`Outer`对象。非静态嵌套类必须`outer.new Inner()`因为它本质上需要**外部实例**作上下文
- 权限和实例时两回事：嵌套类可以访问private是权限问题，能不能直接访问外部实例成员，是有没有外部实例的问题

## 静态嵌套类

与类方法和变量一样，静态嵌套类与其外部类相关联。与静态方法一样，静态嵌套类不能直接引用其外部类中定义的实例变量或方法：它只能通过对象引用来使用它们

静态嵌套类与它的外部类（和其他类）的实例成员进行交互，就像其他任何顶级类一样。实际上，静态嵌套类在行为上是顶级类，为了包装方便，该顶级类已嵌套在另一个顶级类中。

**静态嵌套类构造方法**

```java
OuterClass.InnerClass 对象名=new OuterClass.InnerClass();
```

**例子**

```java
public class Student{
    private String name;
    private int age;
    public Student(String name,int age){
        this.name=name;
        this.age=age;
    }
    public getAge(){
        return this.age;
    }
    @Override
    public String toString(){
        return age+" "+name;
    }
}
public class StudentManager{
    private Student[] stus={};
    public void addStudent(Student stu){
        stus=Arrays.copyOf(stus,stus.length+1);
        stus[stus.length-1]=stu;
    }
    public static void show(){
        //stus...我们想想，静态方法是类方法，它可以脱离对象的创建而直接用类创建，即在成员变量产生前，就已经可以调用了。而我们这个方法又需要调用stus这个实例，很显然是不行的。所以静态方法里不能使用非静态的成员变量
    }

    public void showtudent(StudentSorter sorter){
        sorter.sort(stus);
        for(stu:stus){
            System.out.println(stu);
        }
    }
    static class StudentSorter{
        private int order;//排序标志0降序1升序
        
        public StudentSorter(){
            this(0);
        }
        
        public StudentSorter(int order){
            this.order=order;
        }
        
        public void sort(S){//静态类不能调用外部成员，也是上面一样的原因。但是，我们完全可以不调用外部成员，而直接传入参数，这就强迫我们在调用的时候必须创建实例化对象，从而完美解决
            for(int i=0;i<stus.length;i++){
                for(int j=0;j<stus.length-i-1;j++){
                    int age1=stus[j].getAge();
                    int age2=stus[j+1].getAge();
                    if((order==0&&age1<age2)||(order==1&&age1>age2)){
                        Student temp=stus[j];
                        stus[j]=stus[j+1];
                        stus[j+1]=tmp;
                    }
                }
            }
        }
    }
}
```

它的用法和外部类从本质来说没区别。

------

## 内部类

与实例方法和变量一样，内部类与其所在类的实例相关联，并且可以直接访问该对象的方法和字段。另外，由于内部类与实例相关联，因此它本身**不能定义任何属于自己的静态成员**。

**构造方法**

```java
OuterClass.InnerClass 对象名=new OuterClass([参数列表]).new InnerClass([参数列表]);
```

**例子**

```java
public class Car{
    private double price;
    private String brand;
    private Engine engine;
    public Car(double price,String brand){
        this.brand=brand;
        this.engine=new Engine("国产",20000);
        this.price=pric+engine.price;
    }
    
    class Engine{
        private String type;
        private double price;
        public Engine(String type,double price){
            this.type=type;
            this.price=price;
        }
        public void show(){
            System.out.println(brand+"汽车使用的是"+type+"发动机，价格为"+price);//内部类可以直接访问外部类的所有成员
            //内部类的成员变量可以和外部类重合，但会发生变量遮蔽，遵循就近原则。要访问外部类实例字段，用Outer.this.x；要访问外部类静态字段，用Outer.x。
            //对Outer.this的理解：读取内部类里保存的那个外部对象引用
            //用super访问外部类是完全错误的，这是用来访问父类成员的！
        }
    }
}
```

---------

## 局部内部类

局部类是在一个块中定义的类，该块是一组在平衡括号之间的零个或多个语句。通常，你会在**方法的主体中**找到定义的局部类。

为什么叫局部类：在方法中定义类，大多仅在该方法中使用，外部用的少。

```java
public class Outer {
    void method() {
        class LocalInner {
            void print() {
                System.out.println("hello");
            }
        }

        LocalInner a = new LocalInner(); // 直接 new
        LocalInner b = new LocalInner(); // 可以多次 new
        a.print();
        b.print();
    }
}
```

## 匿名内部类

匿名类可以使你的代码更简洁。它们使你在声明一个类的同时实例化它。除了**没有名称**外，它们类似于局部类。如果只需要使用一次局部类，则使用它们。

匿名类表达式的语法**类似于构造方法的调用**，不同之处在于代码块中包含类定义。

我们可以把它理解成：定义一个没有名字的类，同时立刻创建它的一个对象。

大致过程：

1. 分配匿名子类对象内存；
2. 调用 `Outer` 的构造器，初始化父类部分；
3. 执行匿名类自己的字段初始化和实例初始化块；
4. 返回这个匿名类对象；
5. 赋值给 `o`。

例子

```java
public interface Calculate{
    int calculate;
}

public class AnonymousClass{
    public static void main(String[] args){

    }
    public static int calculate(int a,int b){
       /// class Calculator implements Calculate{
        ///	@Override
        ///	public int calculate(int a,int b){
         ///   	return a+b;
        ///	}
    	Calculate calculate=new Calculate(){//创建了一个实现Calculate接口的匿名内部类。当然，也可以用相同的方式继承类（注意，不是创建内部类）
            //这就是匿名内部类，把类的主体藏在父类型的构造方法中
            @Override
        	public int calculate(int a,int b){
            	return a+b;
        	}
        };//匿名内部类跟构造方法的调用很相似，不同的地方在于：匿名内部类里面还有类的主体
        Calculate c=new Calculate(){
            @Override
            public int calculate(int a,int b){
                return 0;
            }
        }
    }
}
```

---------------------

```tex
我觉得它不应该叫做匿名内部类，它更合适的叫法只是内部类。我们将它基于实现接口和基于类创建的方式相比较，匿名内部类所有的内容都是基于继承而实现的，因为实现接口的底层原理就是继承。而内部类的实现并非继承，而是作为外部类的一个成员属性。
```

回答：

- 匿名类确实是内部类的一种，但它是没有名字的内部类，不是作为外部类成员属性的内部类。

  - Java 里相关术语其实分几层：”内部类“在JLS里特质非静态嵌套类，匿名类永远不是`static`，所以它属于inner class的一种。匿名类不是成员内部类，它出现在表达式里，不是外部类的成员声明。因此，”匿名内部类“的重点是匿名，不是”成员内部类“，更精确叫匿名类最好

  | 术语                           | 含义                               |
  | :----------------------------- | :--------------------------------- |
  | 嵌套类 nested class            | 定义在另一个类里面的类             |
  | 静态嵌套类 static nested class | 带 `static` 的嵌套类               |
  | 内部类 inner class             | 非静态嵌套类，JLS 严格定义         |
  | 成员内部类                     | 作为外部类成员声明的内部类         |
  | 局部类                         | 定义在方法/代码块里的类            |
  | 匿名类                         | 没有名字的类，通常写成 `new X(){}` |

- 匿名类确实依赖继承一个类或实现一个接口来获得类型，但不能说明所有内容都是基于继承

- 匿名类其实也有内部类特征，它虽然不是成员，但它也可以捕获外部实例：

  - ```java
    class Outer {
        int x = 10;
    
        void f() {
            Runnable r = new Runnable() {
                public void run() {
                    System.out.println(x); // 访问 Outer.this.x
                }
            };
        }
    }
    ```

- 成员内部类也不是”外部类对象的一个成员属性“。它只是原马上声明在外部类里面，运行时它是独立类，并且是非静态内部类对象持有外部实例引用，方向是`Inner->Outer`

----------

## Lambda表达式

匿名类的一个问题是，如果匿名类的实现非常简单，比如包含一个方法的接口，则匿名类的语法可能看起来笨拙且不清楚。在这些情况下，你通常试图将功能作为参数传递给另一种方法，例如，当某人单击按钮是应采取什么措施。Lambda表达式使你能够执行此操作，将功能视为方法参数，或将代码视为数据。

```java
public interface Actor{
    void performance();
}

public class Test{
    public static void main(String[] args){
        Actor actor=new Actor(){
            @Override
            public void performance(){
                System.out.println("表演节目");
            }
        };
        actor.performance();//执行方法
    }
}
```

从上面的代码中可以看出：匿名内部类只是对Actor接口的实现，重点是强调其有表演节目的行为。如果能够直接将表演节目的行为赋值给actor对象的引用，使得actor对象的引用在调用接口方法时直接执行该行为，那么将大大节省代码的编写量。而Lambda表达式就能够直接实现这样的功能。

-------

Lambda表达式标准语法

```java
(参数类型1 变量名1,参数类型2 变量名2,...参数类型n 变量名n)->{
    //代码块
    [return 返回值;]
}
```

例子

```java
public interface Actor{
    void performance();
}

public class Test{
    public static void main(String[] args){
        Actor actor=new Actor()->{
			System.out.println("表演节目");
        };
        actor.performance();//执行方法
    }
}
```

Lambda表达式**只能使用在只有一个接口方法上的接口上**。只有一个接口方法的接口称为**函数接口**（Functional Interface）

------------

Lambda表达式省略规则：

- `()`中的内容可以省略，接口已经给出
- 如果`()`中有且之有一个参数，`()`可省略
- 如果`{}`中有且仅有一条语句，那么`{}`可以省略，这条语句后的分号也可以省略，return关键字也可以省略

----------

# `static`关键字

`static`是一个关键字，翻译成：静态的。它有以下特性：

- `static`修饰的变量叫静态变量。当所有对象的某个属性值是相同的，建议将该属性定义为静态变量，来节省内存开销
- 静态变量在类加载时初始化，储存在堆中
- static修饰的方法叫做静态方法
- 所有静态变量和静态方法，统一使用`类名.`调用。虽然可以使用引用来调用，但实际运行时和对象无关，所以不建议这样写，容易造成疑惑
- 使用引用来访问静态相关，即使引用为null，也不会出现空指针异常
- 静态方法中不能使用this关键字。因此无法直接访问实例变量和调用实例方法
- 静态代码块在类加载时执行，一个类中可以编写多个静态代码块，遵循自上而下的顺序依次执行
- 静态代码块代表了类加载时刻，如果你有代码需要在此时此刻执行，可以将该代码放到静态代码块中
- static还可以修饰内部类，修饰内部类，他就是一个静态内部类

--------

**静态变量在内存中：**

```tex
线程栈                         堆                                  方法区/元空间
+-------------+              +--------------------------+          +----------------------+
| main 栈帧    |              | Demo 实例1               |          | Demo 类元数据         |
| d1 ---------+------------->| id = 1                   |          | 字段表: id, count,    |
| d2 ---------+----+         | 不保存 count/name 副本    |          |        name(static)   |
+-------------+    |         +--------------------------+          | 方法字节码            |
                   |         | Demo 实例2               |          +----------------------+
                   +-------->| id = 2                   |
                             | 不保存 count/name 副本    |
                             +--------------------------+
                             | Demo.class  Class 对象    |
                             | count = 10               |  <--- 所有 Demo 实例共享
                             | name  ->  "Java"         |
                             +--------------------------+
```

---------

**静态方法：**

```tex
方法区/元空间
+----------------------------------+
| Demo 类元数据                     |
| 方法表:                          |
|   add: static, 字节码 -----------+----+
|   hello: 实例方法, 字节码         |    |
+----------------------------------+    |
                                        | 调用 Demo.add(1, 2)
线程栈                                  v
+----------------------------------+
| main 栈帧                        |
| 调用 Demo.add(1, 2)              |
+----------------------------------+
| add 栈帧                         |
| 局部变量表: a = 1, b = 2         |
| 操作数栈: 1 + 2 -> 3             |
| 没有 this                        |
+----------------------------------+
```

------

**静态代码块：**

```tex
方法区/元空间
+-------------------------------+
| Demo 类元数据                  |
| <clinit> 字节码 --------------+---- 类初始化时执行一次
+-------------------------------+
                                |
线程栈                          v
+-------------------------------+
| <clinit> 栈帧                 |
| 执行: x = 10;                 |
|       println("init");        |
+-------------------------------+

堆 / Class 对象区域
+-------------------------------+
| Demo.class  Class 对象         |
| 静态变量 x: 默认 0 -> 10       |
+-------------------------------+
```

-----------

**静态内部类：**

```tex
方法区/元空间
+----------------------+        +----------------------------+
| Outer 类元数据        |        | Inner 类元数据              |
| 名字: Outer           |        | 名字: Outer$Inner           |
| InnerClasses 属性     |        | 字段: n(static), v          |
|                      |        | 方法字节码                  |
+----------------------+        +----------------------------+

堆
+----------------------+        +----------------------------+
| Outer.class 对象      |        | Inner.class 对象            |
|                      |        | 静态变量 n = 5              |
+----------------------+        +----------------------------+

线程栈
+----------------------+
| main 栈帧            |
| inner ---------------+--------> 堆: Inner 实例 { v = ... }
+----------------------+          不持有 Outer 实例引用
```

```mermaid
flowchart TB
    subgraph MA["方法区/元空间"]
        direction LR
        A["Outer 类元数据<br/>名字: Outer<br/>InnerClasses 属性"]
        B["Inner 类元数据<br/>名字: Outer$Inner<br/>字段: n(static), v<br/>方法字节码"]
    end

    subgraph H["堆"]
        direction LR
        C["Outer.class 对象"]
        D["Inner.class 对象<br/>静态变量 n = 5"]
        E["Inner 实例<br/>{ v = ... }<br/>不持有 Outer 实例引用"]
    end

    subgraph S["线程栈"]
        F["main 栈帧<br/>inner"]
    end

    F -->|inner| E
```



-------

static关键字的使用方法基本上就是以上几类，它设计的初衷之一是减少内存开销，仅在堆中存一份static。

---------

# 集合

## 集合框架

集合（有时称为容器）只是一个将多个元素分组为一个单元的对象。集合用于存储，检索，操作和传达聚合数据。

集合框架是用于表示和操作集合的统一体系结构。

---

数组和集合的区别：使用数组对元素进行增删改查时，需要我们自己编码实现。而集合是Java平台提供的，也能进行增删改查，已经有了具体的实现。我们不需要再去实现，直接使用Java平台提供的集合即可，这无疑减少了编程的工作量。同时Java平台提供的集合无论是在数据结构还是算法设计上都具有更优的性能。

```tex
Collection ──┬── List
             ├── Set ── SortedSet
             └── Queue ── Deque

Map ──┬── SortedMap
      └── ConcurrentMap
```

```mermaid
classDiagram
    direction LR

    Collection <|-- List
    Collection <|-- Set
    Collection <|-- Queue

    Set <|-- SortedSet
    Queue <|-- Deque

    Map <|-- SortedMap
    Map <|-- ConcurrentMap
```

集合接口体系中有两个顶层接口`Collection`和`Map`，`Collection`接口属于单列集合（可以理解为一次储存一个元素），`Map`接口属于双列集合（可以理解为一次存入两个相关联的元素）。

-------

## `Collection`接口

**`Collection`接口常用方法**

```java
int size();//获取集合大小
boolean isEmpty();//判断集合是否存在元素
boolean contains(Object o);//判断集合中是否包含给定元素
Iterator<E> iterator();//获取集合的迭代器
Object[] toArray();//将集合转换为数组
<T> T[] toArray(T[] a);//将集合转换为给定类型的数组并将该数组返回
boolean add(E e);//向集合中添加元素
boolean remove(Object o);//从集合中移除给定元素
void clear();//清除集合中的元素
boolean containsAll(Collection<?> c);//判断集合中是否包含给定的集合
boolean addAll(Collection<? extends E> c);//将给定的集合添加到集合中
```

**`AbstractCollection`**

`AbstractCollection`是`Collection`接口的一个抽象骨架实现，属于单列集合的顶层抽象类。

`AbstractCollection`抽象类中没有实现的方法：它做的是：

- 实现`Collection`中很多可以基于`iterator()`和`size()`完成的通用方法
- 把最核心、依赖具体存储结构的方法留给子类实现

```java
Iterator<E> iterator();//获取集合的迭代器
int size();//获取集合的大小
boolean add(E e);//向集合中添加元素
```

由此可以看出，`AbstractCollection`并没有存储元素的容器，因此所有核心方法都没有实现。

-------

## `Iterator`迭代器

什么是迭代器：集合是用来存储元素的，存储元素的目的是为了对元素进行操作，最常用的操作就是检索元素。为了满足这种需求，JDK提供了一个`Iterable`接口（表示可迭代的），供所有单列集合来实现

```java
public interface collection<E> extends Iterable<E>;
```

可以看出`Collection`接口时`Iterable`接口的子接口，表示所有的单列集合都是可迭代的。`Iterable`接口中有一个约定：

```java
Iterator<T> iterator();//获取集合的迭代器
```

因此所有单列集合必须提供一个迭代元素的迭代器。而迭代器`Iterator`也是一个接口。其约定如下：

```java
boolean hasNext();//判断迭代器中是否有下一个元素
E next();//获取迭代器中的下一个元素
default void remove();//将元素从迭代器中移除，默认是空实现
```

Java中`remove`和C++中`erase`的区别

| 特性                  | Java `Iterator`             | C++ 迭代器               |
| :-------------------- | :-------------------------- | :----------------------- |
| 本质                  | 对象，封装遍历状态          | 泛化指针，指向元素       |
| 删除后                | 迭代器对象仍有效，内部调整  | 原迭代器失效，需用返回值 |
| `remove`/`erase` 返回 | `void`                      | 下一个有效迭代器         |
| 使用方式              | `it.remove()` 后继续用 `it` | `it = v.erase(it)`       |

我们可以将Java的迭代器理解为集合的迭代器，c++的为元素的迭代器。

----------

**自己尝试实现`Collection`，继承于顶层父类`AbstractCollection`：**

```java
import java.util.AbstractCollection;
import java.util.Arrays;
import java.util.Iterator;

public class MyCollection extends AbstractCollection {

    private Object[] elements;//Java里所有类直接或间接继承Object，所以Object[]理论上可以存放任意数据类型
    private int size;

    public MyCollection(){
        this(16);//调用本类的另一个构造器
    }

    public MyCollection(int capacity){
        elements=new Object[capacity];
    }

    @Override
    public boolean add(Object o){
        if(size==elements.length){
            int length=elements.length+(elements.length>>1)+1;
            elements= Arrays.copyOf(elements,length);//创建新数组并复制
            //不用考虑低效问题，因为不是每次都copyOf
        }
        elements[size++]=o;
        return true;
    }

    @Override
    public Iterator iterator() {
        return new CollectionIterator();
    }

    @Override
    public int size() {
        return size;
    }

    class CollectionIterator implements  Iterator{//内部类让迭代器天然绑定到当前对象，省去传参

        private int cursor;//光标，表示下一个要返回元素的下标


        @Override
        public boolean hasNext() {
            return cursor<size;
        }

        @Override
        public Object next() {
            if(cursor>=size||cursor<0){
                throw new ArrayIndexOutOfBoundsException("下标越界");
            }
            Object element=elements[cursor];
            return elements[cursor++];
        }

        @Override
        public void remove(){
            if(cursor>=size||cursor<0){
                throw new ArrayIndexOutOfBoundsException("下标越界");
            }
            //底层高效复制
            //src原数组 srcPos原数组起始下标 dest新数组 destPos新数组起始下标 length 复制几个元素
            //相当于把后面的元素整体向左移动一格
            System.arraycopy(elements,cursor,elements,cursor-1,size-cursor);
            cursor--;
            size--;//存储个数减去1
        }
    }
}

```

```java
import java.util.Iterator;

public class test {
    public static void main(String[] args){
        MyCollection collection=new MyCollection();
        collection.add("a");
        collection.add("b");
        collection.add("c");
        collection.add("d");
        collection.add("e");
        System.out.println("集合大小："+collection.size());
        Iterator iterator=collection.iterator();
        while(iterator.hasNext()){
            String s=(String)iterator.next();
            System.out.println(s);
        }
        System.out.println("============");
        collection.remove("c");
        System.out.println(collection.size());
        for(Object o :collection){
            System.out.println(o);
        }
        boolean exists=collection.contains("c");
        System.out.println("是否存在"+exists);
    }
}

```

Java里所有类直接或间接继承`Object`，所以`Object[]`理论上可以存放任意数据类型。

上面的集合中，存储的都是字符串，在使用迭代器遍历元素时，将元素强制转换为字符串，这时程序能够正常运行。当集合中存储多种数据类型时，强制类型转换将出现异常。

如果集合中只能存储同一种数据，那么这种强制类型转换的异常将得到解决。如何在编译期**限制集合只能存储同一种数据**呢？这就需要使用到泛型。

## 泛型

简言之，泛型在定义类，接口和方法时使类型（类和接口）成为参数。与方法声明中使用的更熟悉的形式参数非常相似，类型参数为你提供了一种使用不同输入重复使用相同代码的方法。区别在于形式参数的输入是值，而类型参数输入的是类型。

泛型就是一个变量，只是该变量只能使用引用数据类型来赋值，这样能够使同样的代码被不同数据类型的数据重用。

---------

**包含泛型的类定义语法：**

通常使用：E T K V

```java
访问修饰符 class 类名<泛型变量>{
    
}
```

**包含泛型的接口定义语法：**

```java
访问修饰符 interface 接口名<泛型变量>{
    
}
```

**方法使用新的泛型语法：**

```java
访问修饰符 泛型变量 返回值类型 方法名(泛型变量 变量名,数据类型1,变量名1,...数据类型n,变量n)
public <T> T[] toArray(T[] a){//必须先声明再使用
    
}
```

### 三种通配符

**泛型通配符：**

通配符解决的一个问题是：“我不知道/不关心具体类型参数是什么，但我要安全使用它。”

当使用泛型类或者接口时，如果泛型类型不能确定，可以通过通配符`?`表示。例如`Collection`接口中的约定：

```java
boolean containsAll(Collection<?> c);//判断集合是否包含给定集合中的所有元素
```

泛型通配符的集合**不能存储数据，只能读取数据。**

通配符存在的意义在于**泛型不变性**：虽然`Integer`是`Number`的子类，但`List<Integer>`不是`List<Number>`的子类。

```java
List<Integer> ints=new ArrayList<>();
List<Number> nums=ints;//编译错误

//如果允许会出现以下问题
nums.add(1.0);//Double也是Number
Integer x=ints.get(0);//里面是Double
```

泛型默认不变，但是我们确实想接收`Number`及其子类的`List`：

```java
//一个能处理Number所有子类型的方法
double sum(List<Number> list){...}
```

**泛型上限：**

表示类型参数是子类

```java
<? extends 数据类型>
```

在使用泛型时，可以设置泛型的上限，表示只能接受该类型或其子类。当集合使用泛型上限时，因为编译器只知道存储类型的上限，但不知道具体存的是什么类型，因此，该集合**不能存储元素，只能读取元素**

```java
public class GenericUpperLimit{
    public static void main(String[] args){
        //定义了一个泛型上限为Number的集合 Integer Double Short Byte Float Long
        MyCollection<? extends Number> c=new MyCollection<>();
        //添加元素时，使用的是占位符? extends Number来对泛型变量进行替换，当传入参数时，无法确定参数该怎么匹配? extends Number，因此不能存入数据
        //c.add((Integer)1);
        //c.add(1.0);
    }
}
```

既然可读不可写，为什么还有存在的必要？——在不破坏类型安全的前提下，让方法能接收“T及其子类”的集合，提高API的通用性。

**泛型下限：**

表示类型参数是父类

```java
<? super 数据类型> 
```

在使用泛型是，可以设置泛型的下限，表示只能接受该类型及其子类或该类型的父类。当集合使用泛型下限时，因为编译器知道存储类型的下限，至少可以将该类型对象存入，但不知道存储的数据有多少种父类，因此，该集合只能存储元素，不能读取元素

```java
public class GenericLowerLimit{
    public static void main(String[] args){
        //集合种存储元素类型可以是Number的子类、Number类、Number的父类
        MyCollection<? super Number> c=new MyCollection<>();
        //虽然存储元素的类型可以时Number的父类，但是由于父类类型无法确定具体多少种，所以在使用添加功能时，编译器会报错
        //c.add(new Object());
        //但是集合种可以存储Number类
        c.add(1.0);
    }
}
```



------------------

```java
import java.util.*;

// 1. 声明泛型类：<T> 是声明，T 是占位符
class Box<T> {
    T value;
    void set(T v) { value = v; }
    T get() { return value; }
}

public class Demo {
    // 2. 声明泛型方法：<T> 在返回类型前，也是声明
    static <T> T first(List<T> list) {
        return list.get(0);
    }

    public static void main(String[] args) {
        // 3. 使用泛型类：<String> 是使用，传具体类型
        Box<String> box = new Box<>();
        box.set("hi");
        String s = box.get();

        // 4. 使用泛型接口：Iterator<String> 也是使用
        List<String> list = new ArrayList<>();//在JDK7及以上版本，new对象时如果类型带有泛型，可以不具体写泛型
        list.add("a");
        list.add("b");

        Iterator<String> it = list.iterator();
        while (it.hasNext()) {
            System.out.println(it.next());
        }

        // 5. 调用泛型方法：通常自动推断；也可显式写 <Integer>
        Integer n = Demo.<Integer>first(Arrays.asList(1, 2, 3));
        System.out.println(s + n);
    }
}
```

--------

## `List`接口

列表是有序的集合（有时称为序列）。列表可能包含重复的元素

Java平台包含两个常用的List实现。`ArrayList`通常是性能较好的实现，而`LinkedList`在某些情况下可以提供更好的性能

**`List`接口常用方法**

```java
E get(int index);//获取给定位置的元素
E set(int index,E element);//修改给定位置元素
void add(int index,E element);//在给定位置插入一个元素
E remove(int index);//移除给定位置的元素
int indexOf(Object o);//获取给定元素第一次出现的下标
int lastIndexOf(Object o);//获取给定元素最后一次出现的下标
ListIterator<E> listIterator();//获取List集合专有迭代器
ListIterator<E> listIterator(int index);//获取List集合专有的迭代器，从给定的下标位置开始的迭代器
List<E> subList(int fromIndex,int toIndex);//获取List集合的一个子集合
```

### `ArrayList`

- 继承关系：`ArrayList`继承于`AbstractList`，`AbstractList`继承于`AbstractCollection`，再往上就是`Object`了

- `ListIterator`可以从前到后对集合进行遍历，也可以从前往后对集合进行遍历，还可以向集合种添加元素，修改元素。而`Iterator`只能从前往后遍历。

- `ensureCapacityInternal(int minCapacity)`确保数组有足够的容量来储存新添加的数据

- `void grow(int minCapacity)`实现数组扩容，扩容至原来的1.5倍
- `ArrayList`底层采用的是数组来存储数据，根据数组特性。`ArrayList`在随机访问时效率极高，在增加和删除元素时效率偏低，因为在增删元素时涉及到数组元素位置的移动。`ArrayList`在扩容时每次扩容到原来的1.5倍

------------

```java
import java.util.ArrayList;
import java.util.List;

public class ArrayListTest {
    static void main(String[] args) {
        ArrayList<String> list=new ArrayList<>();
        list.add("a");
        list.add("b");
        list.add("c");
        list.add("d");
        list.add(2,"n");
        String old=list.set(1,"g");
        System.out.println(old);
        System.out.println("======");
        for(String str:list){
            System.out.println();
        }
        ArrayList<String> list1=new ArrayList<>(100);
        List<Integer> numbers=new ArrayList<>();
        numbers.add(1);
        numbers.add(2);
        numbers.add(3);
        numbers.add(4);
        //移除下标为3的这个元素
        numbers.remove(3);//移除下标为3的元素还是移除3这个元素？
        //移除3这个元素
        numbers.remove((Integer) 3);
        
        List<String> subList=list.subList(2,4);//截取一小段
    }
}

```

---------

### `LinkedList`

`LinkedList`继承于`AbstractSequentList`，`AbstractSequentList`继承于`AbstractList`,`AbstractList`继承于`AbstractCollection`，再往上就是`Object`了

**重要的方法：**

```java
void add(int index,E element);
void addFirst(E e);
void addLast(E e);
E removeFirst();
E removeLast();
```

**例子**

```java
import java.util.LinkedList;

public class LinkedListTest {
    static void main(String[] args) {
        LinkedList<String> list=new LinkedList<>();
        list.add("第一个字符串");
        list.add("第二个字符串");
        list.addLast("最后一个字符串");
        list.addFirst("第一个字符串");
        String first=list.removeFirst();//将第一个链移除
        String last=list.removeLast();//将最后一个链移除
        first=list.getFirst();
        last=list.getLast();
    }
}

```

```mermaid
flowchart LR
    first[first 变量] --> N1
    last[last 变量] --> N2

    N1["Node1<br/>item = 第一个字符串<br/>prev = null"]
    N2["Node2<br/>item = 第二个字符串<br/>next = null"]

    N1 -- next --> N2
    N2 -- prev --> N1
```



`LinkedList`底层采用的是双向链表来存储数据，根据链表的特性可知，`LinkedList`在增加和删除元素时效率极高，只要在链之间进行衔接即可。在随机访问时效率较低，因为需要从链的一段遍历至链的另一端。

---------------

### 栈

Java 官方确实提供了一个栈类：`java.util.Stack`它是 Java 集合框架早期就存在的类。但是：**官方现在不推荐用它，而是推荐用 `Deque` + `ArrayDeque` 来实现栈**

```java
public class Mystack<T> extends ArratList<T>{
    public void push(T t){
        add(t);
    }
    public T pop(){
        if(size()==0) throw new IllegalArgumentException("empty");
        T t=get(size()-1);
        remove(t);
        return t;
    }
}
```

------

## `Queue`接口

队列是用于在处理之前保存元素的集合。除了基本的收集操作外，队列还提供其他插入，移除和检查操作。

队列通常不是必须以FIFO（先进先出）的方式对元素进行排序。优先队列除外，它们根据元素的值对元素进行排序。无论使用哪种排序，队列的开头都是将通过调用remove或poll删除的元素。在FIFO队列种，所有的元素都插入到队列的末尾。其他种类的队列可能使用不同的放置规则。每个Queue必须指定其排序属性。

队列实现有可能限制其持有的元素数量：这样的队列称为有界队列。java.util.concurrent中某些Queue实现是有界的，但某些不受限制。

### **`Queue`接口常用方法**

```java
boolean add(E e);//向队列中添加一个元素，如果出现异常，则直接抛出异常
boolean offer(E e);//向队列中添加一个元素，如果出现异常，则返回false
E remove();//移除队列的第一个元素，如果队列中没有元素，则将抛出异常
E poll();//移除队列中第一个元素，如果队列中没有元素，则返回null
E element();//获取队列中的第一个元素，但不会移除。如果队列为空，则将抛出异常
E peek();//获取队列中的第一个元素，但不会移除。如果队列为空，则返回null
```

### `LinkedBlockingQueue`

`LinkedBlockingQueue`是一个FIFO队列，队列有长度，超出长度范围的元素将无法存储进队列

```java
LinkedBlockingQueue<String> queue=new LinkedBlockingQueue<>(5);
```

### `PriorityQueue`

`PriorityQueue`是一个有排序规则的队列，存进去的元素是无需的，队列有长度，超出长度范围的元素将无法存储进队列。需要注意的是：如果存储的元素如果不能进行比较，也未提供任何对元素进行排序的方式，运行时会抛出异常

```java
import java.util.*;

public class PriorityQueueDemo {

    static class Person {
        private final String name;
        private final int age;

        Person(String name, int age) {
            this.name = name;
            this.age = age;
        }

        public String getName() {
            return name;
        }

        public int getAge() {
            return age;
        }

        @Override
        public String toString() {
            return name + "(" + age + ")";
        }
    }

    public static void main(String[] args) {
        // 1. 默认小顶堆：最小的元素在堆顶
        PriorityQueue<Integer> minHeap = new PriorityQueue<>();

        // 入队
        minHeap.offer(5);
        minHeap.offer(1);
        minHeap.add(3);   // add 和 offer 类似；PriorityQueue 无界，基本一样
        minHeap.offer(2);

        // 查看堆顶，不删除
        System.out.println("peek 堆顶: " + minHeap.peek()); // 1

        // 常用查询
        System.out.println("size: " + minHeap.size());
        System.out.println("isEmpty: " + minHeap.isEmpty());
        System.out.println("contains 3: " + minHeap.contains(3));

        // 出队：删除并返回堆顶
        System.out.println("poll 出队: " + minHeap.poll()); // 1
        System.out.println("remove 堆顶: " + minHeap.remove()); // 2

        // 删除指定元素
        System.out.println("remove(Object) 删除 3: " + minHeap.remove(3)); // true

        System.out.println("剩余元素: " + minHeap);

        // 2. 大顶堆：自定义比较器
        PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());
        maxHeap.offer(5);
        maxHeap.offer(1);
        maxHeap.offer(3);

        System.out.println("maxHeap.peek: " + maxHeap.peek()); // 5
        System.out.println("maxHeap.poll: " + maxHeap.poll()); // 5

        // 3. 自定义对象：按年龄升序，年龄相同按姓名升序
        PriorityQueue<Person> people = new PriorityQueue<>(
                Comparator.comparingInt(Person::getAge)
                        .thenComparing(Person::getName)
        );

        people.offer(new Person("Alice", 30));
        people.offer(new Person("Bob", 25));
        people.offer(new Person("Carol", 25));

        while (!people.isEmpty()) {
            System.out.println(people.poll());
        }

        // 4. 清空
        maxHeap.clear();
        System.out.println("clear 后 isEmpty: " + maxHeap.isEmpty());

        // 5. 遍历：iterator 不保证按优先级顺序
        PriorityQueue<Integer> pq = new PriorityQueue<>(List.of(3, 1, 2));

        System.out.print("iterator 遍历: ");
        for (int x : pq) {
            System.out.print(x + " ");
        }
        System.out.println();

        // 想按优先级顺序取出，必须用 poll
        System.out.print("poll 顺序: ");
        while (!pq.isEmpty()) {
            System.out.print(pq.poll() + " ");
        }
        System.out.println();
    }
}
```

| 方法               | 作用         | 说明                                       |
| :----------------- | :----------- | :----------------------------------------- |
| `offer(e)`         | 入队         | 推荐，失败返回 `false`                     |
| `add(e)`           | 入队         | 失败抛异常；`PriorityQueue` 无界，基本等价 |
| `peek()`           | 查看堆顶     | 不删除，空返回 `null`                      |
| `element()`        | 查看堆顶     | 不删除，空抛异常                           |
| `poll()`           | 出队         | 删除并返回堆顶，空返回 `null`              |
| `remove()`         | 出队         | 删除并返回堆顶，空抛异常                   |
| `remove(Object o)` | 删除指定元素 | 返回 `boolean`，复杂度 O(n)                |
| `size()`           | 元素个数     |                                            |
| `isEmpty()`        | 是否为空     |                                            |
| `clear()`          | 清空         |                                            |
| `contains(o)`      | 是否包含     |                                            |
| `iterator()`       | 遍历         | **不保证按优先级顺序**                     |

--------

## 比较器接口

在使用数组或者集合时，我们经常会遇到排序问题。数字能够直接比较大小，对象不能。为了解决这个问题，Java提供了`Comparable`和`Comparator`两个接口来解决

### `Comparable`接口

接口对实现该接口的每个类的对象强加了总体排序。此排序称为类的自然排序，而该类的`compareTo`方法被称为其自然比较方法

```java
public class User implements Comparable<User>{
    ....
    @Override
    public int compareTo(User o){
        if(...)return 0;
        else if(...)return 1;
        else return -1;
    }
}
```

### `Comparator`接口

比较功能，对某些对象集合施加总排序。可以将比较器传递给排序方法（例如`Collections.sort`或`Arrays.sort`），以实现对排序顺序的精确控制。

```java
Comparator<Course> c=(o1,o2)->{
    if(...)return a.compareTo(b);
    else if(...)return 1;
    else return -1;
}
Arrays.sort(x,c);
```

`Comparable`接口是有数组或者集合中的对象的类所实现，实现后对象就拥有比较的方法，因此称为内排序或者自然排序。`Comparator`接口是由外部提供的两个对象的比较方式的实现，对象本身并没有比较的方式，因此被称为外排序器。

----------

## `Map`接口

Map集合是将件映射到值的对象。映射不能包含重复的键：每个键最多可以映射到一个值。

Java平台包含三个常用Map的实现`HashMap`、`TreeMap`和`LinkedHashMap`。

**`Map`接口常用方法**

``` java
int size();//获取集合大小
boolean isEmpty();//判断集合是否为空
boolean containsKey(Object key);//判断集合中是否包含给定的键
boolean containsValue(Object value);//判断集合中是否包含给定的值
V get(Object key);//获取集合中给定键对应的值
V put(K key,V value);//将一个键值对放入集合中
V remove(Object key);//将给定的键从集合中移除
void putAll(Map<? extends K,? extends V> m);//将给定的集合添加到集合中
void clear();//清除集合中所有元素
Set<K> keySet();//获取集合中键的集合
Collection<V> values();//获取集合中值的集合
Set<Map.Entry<K,V>> entrySet();//获取集合中键值对的集合
```

**`Entry`接口常用方法**

```java
K getKey();//获取键
V getValue();//获取值
V setValue(V value);//设置值
boolean equals(Object o);//比较是否是同一个对象
in hashCode();//获取哈希码
```



-------

例子

```java
import java.util.*;

public class SimpleMap<K, V> implements Map<K, V> {

    private static class Node<K, V> {
        K key;
        V value;
        Node<K, V> next;
        Node(K key, V value) {
            this.key = key;
            this.value = value;
        }
    }

    private Node<K, V>[] table;
    private int size;

    @SuppressWarnings("unchecked")
    public SimpleMap() {
        table = new Node[16];
    }

    private int index(K key) {
        return key == null ? 0 : (key.hashCode() & 0x7fffffff) % table.length;
    }

    @Override
    public V put(K key, V value) {
        int i = index(key);
        for (Node<K, V> n = table[i]; n != null; n = n.next) {
            if (Objects.equals(n.key, key)) {
                V old = n.value;
                n.value = value;
                return old;
            }
        }
        Node<K, V> node = new Node<>(key, value);
        node.next = table[i];
        table[i] = node;
        size++;
        return null;
    }

    @Override
    public V get(Object key) {
        int i = index((K) key);
        for (Node<K, V> n = table[i]; n != null; n = n.next) {
            if (Objects.equals(n.key, key)) {
                return n.value;
            }
        }
        return null;
    }

    @Override
    public V remove(Object key) {
        int i = index((K) key);
        Node<K, V> prev = null;
        for (Node<K, V> n = table[i]; n != null; n = n.next) {
            if (Objects.equals(n.key, key)) {
                if (prev == null) {
                    table[i] = n.next;
                } else {
                    prev.next = n.next;
                }
                size--;
                return n.value;
            }
            prev = n;
        }
        return null;
    }

    @Override
    public int size() {
        return size;
    }

    @Override
    public boolean isEmpty() {
        return size == 0;
    }

    @Override
    public boolean containsKey(Object key) {
        return get(key) != null;
    }

    @Override
    public void putAll(Map<? extends K, ? extends V> m) {
        for (Entry<? extends K, ? extends V> e : m.entrySet()) {
            put(e.getKey(), e.getValue());
        }
    }

    @Override
    public void clear() {
        Arrays.fill(table, null);
        size = 0;
    }

    @Override
    public Set<K> keySet() {
        Set<K> set = new HashSet<>();
        for (Node<K, V> n : table) {
            for (; n != null; n = n.next) {
                set.add(n.key);
            }
        }
        return set;
    }

    @Override
    public Collection<V> values() {
        List<V> list = new ArrayList<>();
        for (Node<K, V> n : table) {
            for (; n != null; n = n.next) {
                list.add(n.value);
            }
        }
        return list;
    }

    @Override
    public Set<Entry<K, V>> entrySet() {
        Set<Entry<K, V>> set = new HashSet<>();
        for (Node<K, V> n : table) {
            for (; n != null; n = n.next) {
                set.add(new AbstractMap.SimpleEntry<>(n.key, n.value));
            }
        }
        return set;
    }

    @Override
    public boolean containsValue(Object value) {
        for (Node<K, V> n : table) {
            for (; n != null; n = n.next) {
                if (Objects.equals(n.value, value)) {
                    return true;
                }
            }
        }
        return false;
    }

    public static void main(String[] args) {
        Map<String, Integer> map = new SimpleMap<>();
        map.put("a", 1);
        map.put("b", 2);
        map.put("c", 3);

        System.out.println(map.get("a"));      // 1
        System.out.println(map.size());        // 3
        System.out.println(map.containsKey("b")); // true

        map.remove("b");
        System.out.println(map.size());        // 2
        System.out.println(map);               // 由 entrySet 打印
    }
}
```

-------

### `HashMap`

基于哈希表的Map接口的实现。此实现提供所有可选的映射操作，并允许空值和空键（`HashMap`类于`Hashtable`大致等效，不同之处在于它是不是同步的，并且允许为null）。该类不保证映射的顺序。特别是，它不能保证顺序会随着时间的推移保持恒定。

HashMap存储的是一组无序的键值对。存储时是根据键的哈希码来计算存储的位置，因为对象的哈希码是不确定的，因此HashMap存储的元素是无序的。

HashMap采用的是数组加单项链表加红黑树的组合来存储数据。

```java
public static void main(String[] args){
    //HashMap采用的是数组、链表以及红黑树来储存数据
    //链表的设计主要是针对于Hash碰撞而引发存储位置冲突
    //红黑树的设计主要是针对于链表过长，遍历速度太慢
    HashMap<Integer,String> map=new HashMap<>();
    map.put(1,"a");
    map.put(2,"b");
    map.put(3,"c");
    map.put(4,"d");
    map.put(5,"e");
    String value=map.get(1);
    System.out.println(value);
    System.out.println(map.size());
    System.out.println(map.isEmpty());
    System.out.println(map.containsKey);
    System.out.println(map.containsValue("e"));
    System.out.println(map.remove(17));
    HashMap<Integer,String> map1=new HashMap<>();
    map1.put(6,"pp");
    map.putAll(map1);
    Set<Integer> keySet=map.keySet();//获取键的集合
    Collection<String> values=map.values();//获取值的集合
    Set<Map.Entry<Integer,String>> entries=map.entrySet();
}
```

--------

### `TreeMap`

基于红黑树的`NavigableMap`实现。根据集合存储的键的自然排序或在映射是提供的Comparator来对键进行排序，具体取决于使用的构造方法

```java
public static void main(String[] args){
    //使用TreeMap一定要实现排序接口，或者使用Comparator外排序实现
    Comparator<Computer> c=(01,02)->Double.compare(01.getPrice(),o2.getPrice());
    
    TreeMap<Computer,Integer> map=new TreeMap<>();
    map.put(new Computer("111",200),1);
    Set<Computer> set=map.keySet();
    for(Computer comp:set){
        System.out.println(comp);
    }
    TreeMap<Computer,Integer> map1=new TreeMap<>();
}
```

### `LinkedHashMap`

Map接口的哈希表和链表实现，具有可预测的迭代顺序。此实现于HashMap的不同之处在于，它维护一个贯穿其所有条目的双向链表。此链表定义了迭代顺序，通常是将键插入映射的顺序（插入顺序）。请注意，如果将键重新插入到映射中，插入顺序不会收到影响。

有序：它插入的顺序和输出的顺序是一模一样的

其他的用法大差不差，但它有另一种遍历方法：

```java
for(Map.Entry<String,String> entry:map.entrySet()){
    System.out.println(entry.getKey()+"=>"+entry.getValue());
}
```

----

## `Set`接口

Set是一个集合，不能包含重复元素。它为数学集合抽象建模。Set接口仅包含Collection的继承方法，并增加了禁止重复元素的限制。Set还为equals和hashCode操作的行为增加了更紧密的约定，即使它们的实现类型不同，也可以有意义地比较Set实例。如果两个Set实例包含相同的元素，则它们相等

Java平台包含三个通用的Set实现：`HashSet`，`TreeSet`和`LinkedHashSet`。HashSet将其元素储存在哈希表中，是性能最好的实现。但是，它不能保证迭代的顺序。

### `TreeSet`

基于`TreeMap`的`NavigableSet`实现。元素使用其自然顺序或在集合创建时提供的Comparator进行排序，具体取决于所使用的构造方法。

### `LinkedHashSet`

Set接口的哈希表和链表实现，具有可预测的迭代顺序。此实现于HashSet的不同之处在于，它维护在其所有条目中运行的双向链接链表。此链表定义了迭代顺序，即将元素插入到集合中的顺序（插入顺序）。请注意，如果将元素重新插入到集合中，则插入顺序不会收到影响。

---------

## 总结

`ArrayList`和`LinkedList`，前者底层用数组储存，访问效率极高，后者用的是双向链表，增删改效率高

`HashMap`底层采用数组、链表以及红黑树。采用数组是因为需要使用到键的哈希码来计算数组中存储的位置，这样查找也比较快。用链表是因为不同的键哈希码计算出来的位置在数组中可能相同，即哈希碰撞。链表将冲突的键挂在同个数组位置上。红黑树是因为哈希碰撞发生过多会导致链表长度过长，因此来提高查找效率。

`Queue`接口中的`remove()`和`poll()`的区别：前者队列为空时抛出异常，后者返回null

`ListIterator`和`Iterator`：前者只是List集合的专有迭代器，而后者时`Collection`集合使用的迭代器。前者可双向遍历，而后者只能向后。

`Comparable`和`Comparator`：前者是自然排序接口，实现该接口的类所构建的对象能够与其他对象比对，对象自身有比较的方法。后者是外排序接口，实现该接口需要提供两个对象的比较方式，对象本身没有比较方法，比较方式是外部提供的。

`Set`集合的特性：只能存储一组唯一的元素。因为采用的是`Map`来存储数据，而`Map`中的键一定是唯一的，因此`Set`中的元素也是唯一的。

------

# 函数式接口和方法引用

## 方法引用

你使用lambda表达式为了创建匿名方法。但是有时候lambda表达式出来调用现有方法外什么也不能做。在这种情况下，通常更容易按名称引用现有方法。方法引用使你可以执行此操作：它们是紧凑的，对于以经由名称的方法lambda表达式更易于阅读

```java
public interface Actor{
    void perform(String item);
}
public class ActorTest{
    public static void main(String[] args){
        Actor actor=item->System.out.println(item);
        actor.perform("跳舞");//actor 是一个 Actor 类型的引用，指向一个由 Lambda 表达式实现的、实现了 Actor 接口的对象。这个对象可以理解为“JVM 运行时生成的隐藏实现类的实例”。
    }
}
//这个例子中Lambda表达式的作用就是调用System.out中的println(String msg)方法，这个方法已经有具体的实现，如果能够直接引用这个方法，代码将变得更为简洁
```

**方法引用符**：

双冒号`::`为方法引用符，而它所在的表达式被称为方法引用。如果Lambda表达式赋值的方法已经在某个类中有具体的实现，那么则可以通过双冒号来引用该方法作为Lambda表达式的替代者

```java
public interface Actor{
    void perform(String item);
}
public class ActorTest{
    public static void main(String[] args){
        Actor actor=System.out::println;
        actor.perform("跳舞");
    }
}
//Actor接口中的void perform(String item)方法在实现时用的System.out中的public void println(String x)方法。Lambda表达式可以根据实现的接口方法推导省略，方法引用也可以根据实现的接口方法进行推导省略。void perform(String item)方法中带有一个字符串类型的参数。public void println(String x)方法实现时就可以接受这个字符串参数
```

方法引用与Lambda表达式意义，只能应用于函数式接口。方法有静态方法、成员方法和构造方法之分，方法引用因此也分为静态方法引用和、成员方法引用和构造方法引用

---------

### **静态方法引用：**

```java
类名::方法名
    
Calculator c=MathUtil::minus;//静态方法minus已在MathUtil具体实现，我们引用这个静态方法
int result=c.calculate(1,10);
```

### **成员方法引用：**

可以用对象名引用，也可以视情况静态方法引用

```java
对象名::方法名
    
public interface Printable{
    void print(String msg);
}

public class Printer{
    public void print(String msg){
        System.out.println(msg);
    }
}

public class Computer{
    private Printer printer;
    public Computer(Printer printer){
        this.printer=printer;
    }
    public void print(String msg){
        /*这是一个实现接口的匿名内部类
        Printable printable=new Printable(){
            @Override
            public void print(String msg){
                printer.print(msg);
            }
        };*/
        /*Lambda表达式实现接口类型的引用
        Printable printable=(String message)->{
            printer.print(message);
        };*/
        Printable printable=printer::print;//调用成员printer的方法引用
        Printable.print(msg);
    }
}
```

注意：如果函数式接口的抽象方法中只有一个引用数据类型的参数，且实现过程只需要调用该类型中定义的成员方法，那么可以使用**静态引用方法**直接引用该成员方法，即直接类名调用

```java
public class Person{
    public void sing(){
        ...
    }
    public void dance(){
        ...
    }
}
public interface Actor{
    void perForm(Person p);
}
public class Test{
    psvm(String[] args){
        Actor a=Person::dance;
        a.perform(new Person);
        
        Actor actor=Person::sing;
        actor.perform(new Person());
    }
}
```

### `this`引用成员方法

```java
this::方法名
    
public interface Camera{
    void takePhoto(String name);
}
public class Person{
    public void takePhoto(String name){
        System.out.println("给"+name+"拍照");
    }
    public void travel(String name){
        Camera c=this::takePhoto;
        c.takePhoto(name);
    }
}
```

### `super`引用父类成员方法

```java
super::方法名

public interface Customer{
    void communicateBusyness();
}
public class SoftEngineer{
    public void analysisBusyness(){
        System.out.println("111");
    }
}
public class JavaProgrammer extends SoftEngineer{
    public void comminicateWithCustomer(){
        Customer c=super::analysisBusyness;//引用父类的方法
        c.communicateBusyness();
    }
}
```

### 构造方法引用

```java
类名::new

public class Student{
	private String name;
    private String sex;
    public Student(String name,String sex){
        this.name=name;
        this.sex=sex;
    }
    @Override
    public String toString(){
        return.....
    }
}
public interface StudentBuilder{
    Student build(String name,String sex);
}
public class Test{
    psvm(String[] args){
        StudentBuilder builder=Student::new;
        Student stu=builder.build("!!1","111");
    }
}
```

## 函数式接口

函数式接口时仅包含一种抽象方法的任何接口（一个函数式接口可能包含一个或多个默认方法或静态方法）。由于一个函数式接口仅包含一个抽象方法，因此在实现该方法时可以成略该方法的名称

**函数式接口：**

```java
public interface Hello{
    void sayHello(String msg);
}
```

JDK8专门为函数式接口提供了一个注解标识`@FunctionalInterface`，该注解只能在接口类型的定义上，表明这是一个函数式接口，编译器在编译时就是会对该接口进行检测：接口中是否只有一个抽象接口方法。如果有多个抽象接口方法或者一个抽象接口方法也没有，则将编译报错。

```java
@FunctionalInterface
public interface Hello{
    void sayHello(String msg);
}
```

注意：如果接口上没有`@FunctionalInterface`注解，但接口中只有一个抽象方法，这个接口也是函数式接口。这与`@Override`注解一样，即使方法上每写，同样是方法重写。

-------

**函数式编程：**

函数时编程是一种编程方式，在Java中，就是一个变量能够储存一个函数。而实现这种赋值操作的只有Lambda表达式

```java
Hello hello=System.out::println;
hello.sayHello("111");
```

--------

### Lambda表达式延迟执行

这段代码中，真正实现延迟的其实是可变参数，不是Lambda。Lambda只是`PrintUtil.build(infos)` 换成了方法引用，并没有承担“延迟”的职责。

```java
public interface MsgBuilder{
    String buildMsg(String...infos);//构建信息的接口
}


public class PrintUtil{
    public static void print(boolean valid,String msg){//打印方法，是否打印，打印什么
        if(valid){
            System.out.println(msg);
        }
    }
    
    private static String build(String...infos){//可变参数，本质上是一个String[]，这个方法的目的是根据存入的信息创建新的StringBuilder
        StringBuilder builder=new StringBuilder();
        for(String info:infos){
            builder.append(info);
        }
        return builder.toString();
    }
    
    public static void print(boolean valid,String...infos){//重载了上面那个老的print方法
        if(valid){
            /*
            MsgBuilder builder=new MsgBuilder(){
                @Override
                public String buildMsg(String... infos){
                    return PrintUtil.build(infos);
                }
            };*/
            /*
            MsgBuilder builder=(String... arr)->{
                return PrintUtil.build(arr);
            };*/
            //MsgBuilder builder=arr->return PrintUtil.build(arr);
            MsgBuilder builder=PrintUtil::build;
            System.out.println(builder.buildMsg(infos));
        }
    }
}



public class Test{
    psvm(String[] args){
        String name="111";
        String desc="222";
        //不会打印任何信息，但是此时已经完成了字符串的组装，这属于性能上的浪费
        PrintUtil.print(false,name+desc);
        //不会打印任何信息，但是也未构建字符串
        PrintUtil.print(false,name,desc);
        //会打印信息时才会构建字符串
        printUtil.print(true,name,desc);
    }
}
```

----------------

真正的Lambda延迟执行应该是：**把要执行的行为作为参数放进去**，而不是把数据传进去。

```java
import java.util.function.Supplier;

public class PrintUtil {

    public static void print(boolean valid, Supplier<String> msgSupplier) {//注意这一块，把要执行的行为传入，如果为true，就执行这个行为
        if (valid) {
            System.out.println(msgSupplier.get());
        }
    }

    public static void main(String[] args) {
        String name = "111";
        String desc = "222";

        System.out.println("--- 传入 false，不会拼接 ---");
        PrintUtil.print(false, () -> {
            System.out.println("（拼接代码执行了）");
            return name + desc;
        });

        System.out.println("--- 传入 true，会拼接 ---");
        PrintUtil.print(true, () -> {
            System.out.println("（拼接代码执行了）");
            return name + desc;
        });
    }
}
```

-----

### `Consumer`接口

`Consumer<T>`是Java自带的函数式接口，它的含义是：消费一个数据，没有返回值

```java
@FunctionalInterface
public interface Consumer<T> {
    void accept(T t);//接受一个被消费的数据
    
}
```

`Consumer`顾名思义就是消费者的意思。可以消费一个被接收到的数据，至于如何消费，就要看这个接口如何被实现

```java
public class ConsumerTest{
    psvm(String[] args){
        Consumer<String> c1=System.out::println;
        c1.accept("这是被消费的信息");
        
        Consumer<String> c2=s->System.out.println(s.charAt(0));
        c2.accept("This is a consumer");
        
        Consumer<String> c3=c1.andThen(c2);//一个默认方法，意思是先执行放弃Consumer，再执行after这个Consumer。可以理解成，把两个Consumer串成一条流水线，先执行自己，再执行下一个。所以会先做c1再做c2
        c3.accept("先打印再取第一个字符");
        
        List<Integer> numbers=Arrays.asList(1,2,3,4,5);//将数组转换为集合
        
        numbers.forEach(System.out::println);
        
        Set<String> names=new HashSet<>();
        names.add("1");
        names.forEach(System.out::println);
    }
}
```

`Consumer` 不是让你实现它来获得 `accept`，而是：

> **让 JDK 的通用 API 能接收你传进去的“无返回值行为”。**

`andThen` 则是：

> **把多个这种无返回值行为串成一个，按顺序执行。**

你觉得鸡肋，是因为你从“业务类实现接口”的角度看它。
但它的主战场是“把行为当参数传递”和“组合行为”。

--------

### `BiConsumer`接口

```java
void accept(T t,U u);//接受两个被消费的数据
```

`BiConsumer`也是一个消费者，只是这个消费者可以一次消费两个数据（一般是键值对）。至于如何消费，就需要看这个接口如何被实现。

```java
public class BiConsumerTest{
    psvm(String[] args){
        BiConsumer<String,Integer> bc=(s,i)->System.out.println(s+"=>"+i);
        bc.accept("a",1);
        
        Map<String,String> counties=new HashMap<>();
        counties.put("111","111");
        counties.forEach((s1,s2)->System.out.println(s1+"=>"+s2));
    }
}
```

----

### `Predicate`接口

```java
boolean test(T t);//检测是否满足条件
default Predicate<T> add(Predicate<? super T> other);//条件之间的逻辑与衔接
default Predicate<T> negate();//条件取反
default Predicate<T> or(Predicate)<? super T> other);//条件之间的逻辑或衔接
```

`Predicate`是条件的意思，可以检测给定数据是否满足条件，也可以与其他条件进行衔接。至于如何检测，就需要看这个接口被如何实现。

```java
public class Test{
    psvm(String[] args){
        Predicate<String> p1=s->s.contains("中");
        boolean result1=p1.test("中华人民共和国");
        
        Predicate<String> p2=s-> s.indexOf("啊")>0;
        boolean result2=p2.test("中华人民共和国");
        
        Predicate<String> p3=p1.negate();//取反
        boolean result3=p3.test("中华人民共和国");
        
        Predicate<String> p4=p1.and(p2);//逻辑与衔接
        boolean result4=p4.test("中华人民共和国");
        
        Predicate<String> p5=p1.or(p2);//逻辑或衔接
        boolean result5=p5.test("中华人民共和国");
    }
}
```

--------

### `Function`接口

```java
R apply(T t);//将一个对象转换为另一种数据类型的对象
default <V> Function<T,V> andThen(Function<? super R,? extends V> after);//复合转换
```

`Function`是功能的意思，可以将一种数据类型的对象转换为另一种数据类型的对象，至于如何转换，就需要看这个接口如何实现

将学生信息从文本中读取出来并转换为学生对象，存储在集合中

```java
public class Exercise{
    psvm(String[] args){
        String path="E:/a.txt";
        Function<String,Student> function=s-> new Student(s.split(","));
        List<Student> students=readStudent(path,function);
        student.forEach(System.out::println);
        System.out.println("==========");
        
        Function<String[],Student> f=Student::new;
        List<Student> stus=readStudent1(path,f);
        stus.forEach(System.out::println);
    }
    
    public static List<Student> readStudent1(String path,Function<String[],Student> function){
        List<Student> students=new ArrayList<>();
        try(FileReader reader=new FileReader(path);
            BufferedReader br=new BufferedReader(reader)){
            String line;
            while((line=br.readLine()!=null)){
                String[] arr=line.split(",");
                Student stu=function.apply(arr);
                Students.add(stu);
            }catch...
             catch...
             catch...
        }
        return students;
    }
    
    public static List<Student> readStudent(String path,Function<String,Student> function){
        List<Student> students=new ArrayList<>();
        try(FileReader reader=new FileReader(path);
           BufferedReader br=new BufferedReader(reader)){
            String line;
            while((line=br.readLine())!=null){
                Student stu=function.apply(line);
                students.add(stu);
            }
        }catch...
         catch...
         catch...
    }
    return students;
}

private static class Student{
    private String name;
    Private String sex;
    private int age;
    public Student(String[] arr){
        this.name=arr[0];
        this.sex=arr[1];
        this.age=Integer.parseInt(arr[2]);
    }
    public String getName(){
        return name;
    }
    public void setName(String name){
        this.name=name;
    }
    public String getSex(){
        return sex;
    }
    public void setSex(String sex){
        this.sex=sex;
    }
    public int getAge(){
        return age;
    }
    public void setAge(int age){
        this.age=age;
    }
    
    @Oveerride
    public String toString(){
        return "1nkan"+...+...;
    }
}
```

----

# Stream流

**管道**：

管道就是一系列的聚合操作。普通管道包含以下组件：

- 源：可以是集合，数组，生成器函数或I/O通道
- 零个或多个中间操作。诸如过滤器之类的中间操作产生新的流
- 终结操作、终端操作（例如`forEach`）会产生非流结果，例如原始值（如双精度值），集合。或者在`forEach`的情况下根本没有任何值

**流：**

流是一系列元素。与集合不同，它不是存储元素的数据结构。取而代之的是，通过管道携带来自源的值。筛选器操作返回一个新流，该包含与筛选条件（此操作参数）匹配的元素。

```mermaid
flowchart LR
    A["数据源<br/>List / Set / 数组 / 文件"] -->|"stream() 创建流"| B["Stream 流水线"]
    subgraph M["中间操作：惰性，不立即执行"]
        direction LR
        B --> C["filter<br/>过滤"]
        C --> D["map<br/>转换"]
        D --> E["sorted / distinct<br/>排序 / 去重"]
        E --> F["limit / skip<br/>截取"]
    end
    F -->|"终端操作触发执行"| G["collect / forEach / reduce / count<br/>终端操作"]
    G --> H["结果<br/>新的 List / 单个值 / 副作用"]
```

**`Stream`是什么：**它是对数据源进行函数式、声明式、链式处理的元素序列。它不存储数据，只负责计算。可以把它理解成上图所示数据处理流水线

Stream是惰性的，中间操作只记录要做什么，遇到终端操作才开始执行，元素可能不是全部处理，取决于短路操作

-----------

## **如何获取`Stream`流：**

`Collection`接口

```java
default Stream<E> stream();
```

`Stream`接口

```java
//获取流
public static<T> Stream<T> of(T... values);
//将两个流拼接成一个新的流
public static<T> Stream<T> concat(Stream<? extends T> a,Stream<? extends T> b);
```

-----------

例子

```java
import java.util.Arrays;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.stream.Stream;

public class StreamTest {
    public static void main(String[] args) {
        List<Integer> numbers1= Arrays.asList(1,2,3,4,5);
        Stream<Integer> s1=numbers1.stream();//创建方法
        Stream<Integer> s2=Stream.of(6,7,8,9,10);
        Stream<Integer> s3=Stream.concat(s1,s2);

        Map<String,Integer> map=new HashMap<>();
        map.put("a",1);
        map.put("b",2);
        Stream<Map.Entry<String,Integer>> s4=map.entrySet().stream();
    }
}

```

## `Stream`流中间聚合操作

`Stream`接口

```java
Stream<T> filter(Predicate<? super T> predicate);//根据给定的条件过滤流中的元素
<R> Stream<R> map(Function<? super T,? extends R> mapper);//将流中元素进行类型转换
Stream<T> distinct();//去重
Stream<T> sorted();//排序，如果存储元素没有实现Comparable接口或者相关集合没有提供Comparator将抛出异常
Stream<T> limit(long maxSize);//根据给定的上限，获取流中的元素
Stream<T> skip(long n);//跳过给定数量的元素

IntStream mapToInt(ToIntFunction<? super T> mapper);//将流中元素全部转为整数
LongStream mapTolong(ToLongFunction<? super T> mapper);//将流中元素全部转为长整数
DoubleStream mapToDouble(ToDoubleFunction<? super T> mapper);//将流中元素全部转化为双精度浮点数
```

-------

例子

```java
public class StreamTest {
    public static void main(String[] args) {
        Stream<Integer> s1=Stream.of(30,21,58,67,90,72,58,30,80);//获取流
        Stream<String> s2=s1.filter(number->number%2==0).distinct().skip(1).sorted().limit(2).map(integer->"字符串"+integer);
        s2.forEach(System.out::println);
    }
}

```

## `Stream`流终端(终结)操作

终端操作存在的原因：`Stream`不是集合，不是数据容器，而是一次性的计算管道。它更像迭代器，而不是`List`

终端操作是启动键，不是可有可无的。流的设计是惰性求值，`filter`、`map`、`sorted`中间操作只是记录要做什么，不会真正执行。只有遇到终端操作才会执行。

流不能重复用：因为`Stream`被设计成一次性消费，它内部有迭代状态，消费完就标记为已操作或已关闭。

为什么这样设计：

- 不是数据存储，元素来自数据源，经过管道时被逐个处理
- 可能绑定一次性数据源，比如文件、网络、生成器、随机数、无限流。没法保证重读
- 为了惰性和省内存。如果允许重复消费就得把所有元素缓存下来，那么就不是流了
- 并行流和短路操作。`findFirst`、`anyMatch`可能只消费一部分元素，消费到哪算哪，无法简单重置
- 重复消费不如重新创建

```java
void forEach(Consumer<? super T> action);//遍历操作流中元素
<A> A[] toArray(IntFunction<A[]> generator);//将流中元素按照给定的转换方式转换为数组
<R,A> R collect(Collector<? super T,A,R> collector);//将流中的元素按照给定的方式搜集起来

//Optional是一个容器类，表示一个值可能存在也可能不存在。它的主要目的是减少 NullPointerException，并让 API 调用者显式地意识到“这个结果可能没有值”。
Optional<T> min(Comparator<? super T> comparator);//根据给定的排序方式获取流中最小元素
Optional<T> max(Comparator<? super T> comparator);//根据给定的排序方式获取流中最大元素
Optional<T> findFirst();//获取流中第一个元素

long count();//获取流中元素数量
boolean anyMatch(Predicaye<? super T> predicate);//检测流中是否存在给定条件的元素
boolean allMatch(Predicate<? super T> predicate);//检测流中元素是否全部满足给定条件
boolean noneMatch(Predicate<? super T> predicate);//检测流中元素是否全部不满足给定条件
```

例子

```java
public class StreamTest {
    public static void main(String[] args) {
        List<String> numbers=Arrays.asList("30","21","58","67","90","72");
        //Stream<String> s=numbers.stream();
        //Optional<String> first=s.findFirst();
        //System.out.println(first.get());
        //Optional<String> s=numbers.stream().max((o1,o2)->o1.compareTo(o2));//创建流，按照指定排序方式获取流中最大元素
        //.max((o1,o2)->o1.compareTo(o2))，相当于调用当前对象方法，可以写成String::compareTo
        //Optional<String> optional=s.max(String::compareTo);
        //String max=optional.get();
        //Stream<String> s=numbers.stream();
        //System.out.println(s.count());//这是属于终结方法，一旦使用，就不能再使用这个流了
        /*
        numbers.stream().map(new Function<String,Integer>(){
        	@Override
        	public Integer apply(String s){
        	return Integer.parseInt(s);
        	}
        }).anyMatch(new Predicate<Integer>(){
        	return integer%2==1;
        });
    */
        boolean exists1=numbers.stream().map(Integer::parseInt).anyMatch(number->number%2==1);
        boolean exists2=numbers.stream().map(Integer::parseInt).allMatch(number->number%2==1);
        boolean exists1=numbers.stream().map(Integer::parseInt).noneMatch(number->number%2==1);
}

```

-----------

###  `Stream`流聚合操作与迭代器的区别

先讲讲`forEach`，这是Java8引入的一种聚合操作/遍历操作，本质是“内部迭代”：由集合或流自己遍历元素，你只需要传入一个动作，对每个元素执行一次。

它就是用函数式写法遍历集合或流，并对每个元素执行指定操作，适合打印、输出、保存、累加等副作用操作。如果要做转换、过滤、汇总，通常优先用`map`、`filter`、`collect`、`reduce`等操作

它接收一个函数式接口`Consumer`

```java
@FunctionalInterface
public interface Consumer<T> {
    void accept(T t);
}
```

常见形式有：

```java
List<String> list=List.of("A","B","C");
//Iterable.forEach
list.forEach(s->System.out.println(s));
//Stream.forEach终端操作
list.stream().forEach(System.out::println);
//Map.forEach接受BiConsumer
Map<String,Integer> map=Map.of("a",1,"b",2);
map.forEach((k,v)->System.out.println(k+"="+v));
```

它的特点是：

- 没有返回值，只负责消费每个元素
- `Stream.forEach`是终端操作，执行后流就被消费掉了，不能继续使用
- 并行流中`forEach`不保证顺序；如果需要顺序，用`forEachOrdered`
- lambda中不能修改外部局部变量，因为要求effectively final。可以修改对象内部状态
- 不能像普通for那样提前结束
- 不要再`forEach`中结构性修改正在遍历的集合，可能抛`ConcurrentModificationException`

---------

```tex
聚合操作（如forEach）似乎像迭代器。但是，它们有几个基本差异

它们使用内部迭代：聚合操作不包含注入next的方法来指示它们处理集合的下一个元素。使用内部委托，你的应用程序确定要迭代的集合，而JDK确定如何迭代该集合。通过外部迭代，你的应用程序既可以确定要迭代的集合，又可以确定迭代的方式。但是，外部迭代只能**顺序**地迭代集合的元素。内部迭代没有此限制。它可以更轻松地利用并行计算优势，这涉及到将问题分为子问题，同时解决这些问题，然后将解决方案的结果组合到子问题中。

它们处理流中的元素：聚合操作从流中而不是直接从集合中处理元素。因此，它们也称为流操作。

它们支持将行为作为参数：你可以将lambda表达式指定为大多数聚合操作的参数，这使你可以自定义聚合操作的行为。
```

这句话的核心是在对比迭代器（`Iterator`）和聚合操作/流操作（如`forEach`）。它们看起来都能遍历元素，但谁控制遍历过程完全不同——迭代器是主动哪下一个元素，聚合操作是把要做的动作交给JDK，JDK自己遍历并把元素交给你处理。

外部迭代这个名字的意思：迭代器给出了`next()`、`hasNext()`这类方法，那么什么时候调用就全由我们自己决定，故叫外部迭代

内部迭代就像上面代码所示，我只告诉JDK对每个元素执行打印操作，至于它内部如何，和我们没有关系，故叫内部迭代

为什么说外部迭代只能顺序，内部迭代更容易并行？首先，单个迭代器本身就是顺序的（`next()`），我们不可能让同一个迭代器被多个线程安全地`next`。如果要并行，通常得自己拆分集合、开线程、合并结果，很麻烦。而内部迭代，JDK可以自己把任务拆分成多个子任务，交给多个线程执行，最后合并。但需注意：并行流里的`forEach`不保证顺序。如果需要顺序，用`forEachOrdered`

聚合操作支持将行为作为参数：

```java
list.forEach(s -> System.out.println(s));
list.forEach(s -> saveToFile(s));
list.forEach(s -> count.addAndGet(1));
```

这里的 `s -> System.out.println(s)` 就是一个 lambda，代表“行为”。
同一个 `forEach`，你传不同 lambda，它就做不同事情。

--------

面试题：使用Stream流将一个基本数据类型的数组转换为包装类型的数组，再将包装类型的数组转换为基本数据类型数组

```java
int[] intArr1={1,2,3,4,5};
/*
Integer[] intArr2=Arrays.stream(intArr1).mapToObj(new IntFunction<Integer>(){
    @Override
    public Integer apply(int value){
        return value;
    }
}).toArray(new IntFunction<Integer[]>(){
    @Override
    public Integer[] apply(int value){
        return new Integer[value];
    }
});*/
Integer[] intArr2=Arrays.stream(intArr1).mapToObj(value->value).toArray(value->new Integer[value]);
//或者是用boxed直接转成包装类型
//Integer[] intArr2=Arrays.stream(intArr1).boxed().toArray(value->new Integer[value]);
Integer[] int Arr3={1,2,3,4,5};
int[] intArr4=Arrays.stream(intArr3).mapToInt(Integer::intValue).toArray();
```

创建一个基本数据类型`int`的原始数组。`Arrays.stream(int[])`返回一个`IntStream`，也就是一个基本类型`int`的流（这不是一个普通的`Stream<Integer>`，而是专门处理`int`的流，避免装箱）。接着`mapToObj`把`int`映射成`Integer`，这是`IntStream`的一个方法，用来把每个`int`元素转换成一个对象。它接受一个函数式接口`IntFunction<U>`，这个接口至于一个方法`U apply(int Value)`，这里的`U`是`Integer`，所以`apply`接收一个`int`，返回一个`Integer`，所以会自动装箱`int->Integer`。这一步之后，流就从`IntStream`变成了`Stream<integer>`。在`Stream<Integer>`的`toArray`方法有两个重载：`Object[] toArray()`和`A[] toArray(IntFunction<A[]> generator)`，这里重载的是第二个，传入一个`IntFunction<Integer[]>`，用来生成最终数组。

# 包装类

不论怎样，总有理由使用对象代替原始数据类型，并且Java平台为每种原始数据类型提供了包装类。这些类将“原始数据类型”包装在对象中

| 基本数据类型 | 包装类  | 基本数据类型 | 包装类    |
| ------------ | ------- | ------------ | --------- |
| int          | Integer | char         | Character |
| byte         | Byte    | boolean      | Boolean   |
| short        | Short   | float        | Float     |
| long         | Long    | double       | Double    |

**自动装箱和拆箱**

通常，包装是由编译器完成的——如果你在期望一个对象的地方使用原始数据类型，则编译器会为你将原始数据类型放入其包装类中

**自动装箱方法**

```java
包装类名.valueOf(原始数据类型的值);

//变量num期望获得一个整数对象，但赋值时给定的是一个基本数据类型int值，此时编译器将会将int值5进行包装，调用的是Integer.valueOf(5)
Integer num=5;
```

**自动拆箱**

类似地，如果在期望使用基本数据类型的情况下使用原始数据类型，则编译器会为你解包该对象

```java
包装类对象.xxxValue();

Integer num=new Integer(10);
//变量a期望获得一个基本数据类型的值，但赋值时给定的是一个引用数据类型的对象，此时编译器会将这个引用数据类型的对象中存储的数值取出来，然后赋值给变量a，调用的是num.intValue();
int a=num;
```

--------

**字符串转数字的方法**

```java
Integer.parseInt("123");//将字符串类型的数字转换为整数
Long.parseLong("123");//将字符串类型的数字转换为长整数
Byte.parseByte("13");
Short.parseShort("13");
Float.parseFloat("12.0f");
Double.parseDouble("123");
Boolean.parseBoolean("true");
```

如`int num=Integer.parseInt("11");`。如果字符串参数的内容无法正确转换为对应的基本类型，则会抛出异常

----

# 日期时间

## `Date`类

常用方法

```java
public Date();//无参构造，表示计算机系统当前时间，精确到毫秒
public Date(long date);//带参构造，表示根据给定的时间数字来构建一个日期对象，精确到毫秒

public long getTime();//获取日期对象中的时间数字，精确到毫秒
public boolean before(Date when);//判断当前对象表示的日期是否在给定日期之前
public boolean after(Date when);//判断当前对象表示的日期是否在给定日期之后
```

例子

```java
import java.util.Date;

public class DateTest {
    static void main(String[] args) {
        Date now=new Date();//获取计算机系统当前时间
        System.out.println(now);

        long time=System.currentTimeMillis();//获取系统当前时间（数字形式）
        Date date=new Date(time);
        System.out.println(date);
        long dateTime=date.getTime();//获取日期对象的数字时间
        System.out.println(dateTime);
        System.out.println(time-dateTime);

        long yesterday=time-24*60*60*1000;
        Date yesterdayDate =new Date(yesterday);//昨天
        boolean before= yesterdayDate.before(now);//昨天是否在今天之前
        boolean after=yesterdayDate.after(date);
        System.out.println(before);
        System.out.println(after);
    }
}
```

```tex
Wed Sep 23 17:58:23 CST 2026
Wed Sep 23 17:58:23 CST 2026
1790157503409
0
true
false
```

----

## `SimpleDateFormat`类

可以将日期转换为熟悉的字符串日期格式，再打印

**常用方法**

```java
public SimpleDateFormat(String pattern);//根据给定的日期格式构建一个日期格式化对象
public final String format(Date date);//架构给定日期对象进行格式化
public Date parse(String source) throws ParseExcepotion;//将给定的字符串格式日期解析为日期对象
```

| 字母 | 含义     | 说明                     |
| ---- | -------- | ------------------------ |
| y    | 年year   | 不区分大小写，一般用小写 |
| M    | 月month  | 区分大小写，只能用大写   |
| d    | 日day    | 区分大小写，只能用小写   |
| H    | 时hour   | 不区分大小写，一般用大写 |
| m    | 分minute | 区分大小写，只能使用小写 |
| s    | 秒second | 区分大小写，只能使用小写 |

```java
import java.text.SimpleDateFormat;
import java.util.Date;

public class SimpleDateFormatTest {
    static void main(String[] args) {
        String formate1="yyyy-MM-dd HH:mm:ss";
        Date date=new Date();
        SimpleDateFormat sdf=new SimpleDateFormat(formate1);
        String dateStr=sdf.format(date);
        System.out.println(dateStr);
    }
}
```

----

## `Calendar`日历类

**常用静态字段**

| 字段值       | 含义                                        |
| ------------ | ------------------------------------------- |
| YEAR         | 年                                          |
| MONTH        | 月                                          |
| DAY_OF_MONTH | 月中第几天                                  |
| HOUR         | 时（12小时制）                              |
| HOUR_OF_DAY  | 时（24小时制）                              |
| MINUTE       | 分                                          |
| SECOND       | 秒                                          |
| DAY_OF_WEEK  | 周中第几天，一周的第一天是周日，因此周日是1 |

**常用方法**

```java
public static Calendar getInstance();//获取日历对象
public final Date getTime();//获取日历表示日期对象
public final void setTime(Date date);//设置日历表示的日期对象

public int get(int field);//获取给定的字段的值
public void set(int field,int value);//设置给定字段的值
public void roll(int field,int amount);//设置给定的字段和更改数量滚动日历
public int getActualMaximum(int field);//获取给定字段的实际最大数量
```

**例子**

```java
import java.util.Calendar;
import java.util.Date;

public class CalenderTest {
    static void main(String[] args) {
        Calendar c=Calendar.getInstance();
        Date now=c.getTime();//获取日历中当前日期
        System.out.println(now);
        long time=now.getTime()-3*24*60*60*1000;
        c.setTime(new Date(time));
        System.out.println(c.getTime());
        int year=c.get(Calendar.YEAR);//获取日历中的年份
        System.out.println(year);
        //获取日历中的月份，从0开始，展示的时候+1
        int month=c.get(Calendar.MONTH)+1;
        System.out.println(month);
        int day=c.get(Calendar.DAY_OF_MONTH);//获取月中第几天
        System.out.println(day);
        int hour=c.get(Calendar.HOUR);//12小时制
        int hour_24=c.get(Calendar.HOUR_OF_DAY);//24小时制
        System.out.println(hour);
        System.out.println(hour_24);
        int minute=c.get(Calendar.MINUTE);
        int second=c.get(Calendar.SECOND);
        System.out.println(minute);
        System.out.println(second);
        c.set(Calendar.YEAR,1999);//设置年份为1999年
        c.set(Calendar.MONTH,8);//设置月份为9月
        c.set(Calendar.DAY_OF_MONTH,10);//设置天数为该月的第十天
        c.set(Calendar.HOUR_OF_DAY,18);//设置小时数为18
        c.set(Calendar.MINUTE,30);//设置分钟数为30
        c.set(Calendar.SECOND,0);//设置秒数为0
        c.roll(Calendar.YEAR,1);//年份+1
        int maxDays=c.getActualMaximum(Calendar.DAY_OF_MONTH);
        System.out.println(maxDays);
    }
}
```

----------------

# 多线程

## 并行和并发

计算机用户认为他们的系统一次可以执行多项操作时理所当然的。他们假设自己可以继续再文字处理器中工作，而其它应用程序则可以下载文件，管理打印队列和流音频。通常甚至一个应用程序一次都可以完成多项任务

Java平台是从一开始就涉及为支持并发编程，并在Java编程语言和Java类中提供基本的并发支持。从5.0开始，Java平台还包含高级并发API。接下来时一些平台的基本开发支持与`java.util.concurrent`包中的一些高级API的总结。

并发包含并行，在同一时刻执行称为并行，在某一时间段执行称为并发

```mermaid
flowchart LR
    A["并发<br/>Concurrency"] -->|包含| B["并行<br/>Parallelism"]
    A --> C["交替执行<br/>单核 / 协程"]
    B --> D["同时执行<br/>多核 / 多处理器"]
```

同一时刻和同一时间段算是一种微观概念，因为哪怕是1秒对计算机来说也是很长时间。

-----

## 进程和线程

**进程和线程：**在并发编程中，有两个基本的执行单元：进程和线程。在Java语言中，并发编程主要与线程有关。但是，进程也很重要。计算机系统通常具有许多活动的进程和线程。即使在只有一个执行核心也是如此，因此在任何给定时刻只有一个线程实际执行。单个内核的处理时间通过OS被称作时间分片的功能在进程和线程之间共享。计算机系统具有多个处理器或具有多个执行核心的处理器正变得越来越普遍。这极大地增强了系统同时执行进程和线程的能力——但即使在没有多个处理器或执行核心的简单系统上，并发也是有可能的。

**进程是资源分配单位：**进程具有独立的执行环境。进程通常具有一套完整的私有基本运行时资源，特别是，每个进程都有自己的内存空间。进程通常被视为程序或应用程序的同义词。但是，用户视为单个应用程序实际上可能是一组协作过程。为了促进进程之间通信，大多数操作系统都支持进程间通信（IPC）资源，例如管道和套接字。IPC不仅用于 同一系统上的进程之间的通信，而且还用于不同系统上的进程。Java虚拟机的大多数实现都是作为单个进程运行的。

**线程是 CPU 调度单位：**线程优势称为轻量级进程。进程和线程都提供执行环境。但是创建新线程比创建新进程需要更少的资源。线程存在于一个进程中——每个进程至少有一个。线程共享进程的资源，包括内存和打开的文件。这样可以进行有效的通信，但可能会出现问题。多线程执行是Java平台的基本功能。每个应用程序都至少有一个线程或者几个。如果算上“系统”线程做的事情，如内存管理和信号处理。但是从应用程序员的角度来看，仅从任意一个线程（称为主线程）开始。该线程具有创建其他线程的能力。

所以，进程拥有自己独立的内存空间，换言之就是计算机分配内存的单位是进程。线程是在进程中，可以共享进程的资源，比如内存。单个执行核心是通过操作系统的时间分片功能来进行进程和线程之间的处理时间的分配。

```tex
单个执行核心是通过操作系统的时间分片功能来进行进程和线程之间的共享。我要怎么理解这句话？我个人的理解是，计算机只有在多个核心时才能算真正意义上的并行。在单个核心上并不存在。线程在进程中共享进程的资源，在非常微观的时间下，计算机在不同的线程之间进行切换，从而在宏观上体现了并行的概念
```

单核上不是“真正并行”，而是并发。多核上才有可能“真正并行”——同一时刻多个核心同时执行不同指令流。更准确说，单个CPU执行核心通过操作系统的时间分片和调度，被多个可调度实体（主要是线程）轮流使用；同一进程内的线程共享进程资源。这在单核上实现的是并发，宏观上像“同时运行”。但微观上仍是交替执行。

----

## 线程

创建`Thread`实例的应用程序必须提供将在该线程中运行的代码。有两种方法可以做到这一点：

- 提供可运行的对象。`Runnable`接口定义了一个方法`run`，旨在包含在线程中执行的代码
- 子类线程，`Thread`类本身实现了`Runnable`，尽管它的`run`方法不执行任何操作

`Thread`和`Runnable`是Java多线程中最基础的两个概念：

- `Thread`是一个类，表示线程本身，负责线程的创建、启动、调度等

- `Runnable`是一个接口，表示一个可被线程执行的任务，里面只有一个方法：

  - ```java
    @FunctionalInterface
    public interface Runnable {
        void run();
    }
    ```

**`Thread`类常用的构造方法**

```java
public Thread();//创建一个线程
public Thread(String name);//创建一个依据名称的线程
public Thread(Runnalbe target);//根据给定的线程任务创建一个线程
public Thread(Runnalbe target,String name);//根据给定的线程任务和名称创建一个线程
```

**`Thread`类常用成员方法**

```java
public synchronized void start();//启动线程但不一定会执行
public final String getName();//获取线程名称
public final synchronized void setName(String name);//设置线程名称
public final void setPriority(int newPriority);//设置线程优先级
public final int getPriority();//获取线程的优先级
public final void join() throws InterruptedException;//等待线程执行完成
//等待线程执行给定的时间（单位毫秒）
public final synchronized void join(long millis) throws InterruptedException;
//等待线程执行给定的时间（单位毫秒、纳秒）
public final synchronized void join(long millis,int nanos) throws InterruptedException;
public long getId();//获取线程ID
public State getState();//获取线程的状态
public boolean isInterrupted();//检测线程是否被打断
public void interrupt();//打断线程
```

**区分`start()`和`run()`：**`start()`启动一个新线程，由JVM在新线程中调用`run()`，`run()`只是普通方法调用，不会创建新线程，仍在当前线程执行。

**`synchronized`是什么：**一个关键字，用来实现线程同步，也可以理解为Java内置的互斥锁。它的核心作用是：让多个线程在访问共享资源时，同一时刻只有一个线程能执行被保护的代码，从而避免线程安全问题。比如多个线程同时执行`count++`，如果不加同步，可能会少加。加了`synchronized`后就能包装同一时刻只有一个线程执行`count++`

synchronized 主要保证三件事：

- 原子性
  被 synchronized 保护的代码块，在同一时刻只能有一个线程执行。

- 可见性
  线程释放锁之前，会把共享变量的修改刷回主内存；
  线程获取锁时，会从主内存读取最新值。

- 有序性
  同步块内的代码执行顺序受到保护，不容易出现指令重排导致的并发问题。

```tex
我讲讲我搞不懂的点：synchronized修饰方法，目的是为了在同一时刻保证只有一个线程执行该方法，避免线程安全问题。可问题是，比如setName本身作为线程类Thread的方法，在创建一个实例后必然只有这一个实例（线程）可以执行对于它自己的setName方法（除非有继承它的类？）。并且，对于单个CPU核心，并不存在真正意义上的并行，设置锁的意义何在？我的理解是线程修改内存中的数据和其他线程共享该线程的数据并不是同步的，可以参考I/O中的flush()，通过缓冲区减少系统调用的次数但不可避免会有数据残留在缓冲区中没法被及时弹出（可能在不确定的时刻同时弹出）从而导致更新的数据没法被及时共享？
```

有两个误解：

- `Thread`实例的方法只能由这个线程自己执行——误解
- 单核没有并行，所以不需要锁——这是误解

首先，`Thread`对象的方法，任何线程都能调用，如：主线程调用`t.setName("A")`，另一个线程同时调用`t.setName("B")`，他们操作的是同一个对象t。而`setName`锁的是`this`，也就是这个对象，因此这两个线程会互斥，只有一个能先进入方法体。所以 `synchronized` 保护的不是“线程自己执行自己的方法”，而是**多个线程并发访问同一个共享对象 `t` 时的状态安全**。

单核确实没有真正意义上的并行，但有并发。而且这个并发是以时间片轮转而非程序完整执行。即线程安全问题不是“同时执行”造成的，而是“交替执行时，复合操作被打断”造成的。还是以`count++`为例，这分为三部：读、加1、返回：

```tex
线程 A：读 count = 0
时间片用完，切换到线程 B
线程 B：读 count = 0
线程 B：写 count = 1
切换回线程 A
线程 A：写 count = 1
```

--------

```tex
我还是以理解对象的方式去理解线程了，我以为线程是以对象的形式存在的，在主程序中调用另一个thread实例就是在调用另一个线程
```

这混了两件事：

- `Thread`对象是Java堆上的一个普通对象
- 操作系统线程是真正被CPU调度、执行代码的那个执行流

谁在执行代码取决于当前线程而非对象，Java里任何一行代码被执行时，都有一个当前线程`Thread.currentThread()`，创建`Thread`对象只是创建一个“遥控器”，`start()`后，JVM才会像操作系统申请一个真正的线程，让它执行`t.run()`，才是真正让线程开始。

--------------

**`Thread`类常用静态方法**

```java
public static native Thread currentThread();//获取当前运行的线程
public static boolean interrupted();//检测当前运行的线程是否被打断
public static native void yield();//暂停当前运行的线程，然后再与其它线程争抢资源，称为线程礼让
//使当前线程睡眠给定时间（单位毫秒）
public static native void sleep(long millis) throws InterruptedException;
//使当前线程睡眠给定时间（单位毫秒、纳秒）
public static void sleep(long millis,int nanos) throws InterruptedException;
```

------

```mermaid
graph LR
    %% 定义样式
    classDef stackBox fill:#f9f9f9,stroke:#333,stroke-width:1px;
    classDef heapObject fill:#e1f5fe,stroke:#0288d1,stroke-width:1px,rx:20,ry:20;
    classDef coreBox fill:#fff3e0,stroke:#f57c00,stroke-width:1px;
    classDef coreInner fill:#ffe0b2,stroke:#f57c00,stroke-width:1px,stroke-dasharray: 5 5;

    %% JVM 部分
    subgraph JVM [JVM 内存区域]
        direction TB
        
        subgraph Stack [main方法栈]
            direction TB
            S_main["main方法栈"]:::stackBox
            S_t1["Thread t1 = 0x1111"]:::stackBox
            S_t2["Thread t2 = 0x1112"]:::stackBox
            S_start1["t1.start();"]:::stackBox
            S_start2["t2.start();"]:::stackBox
        end
        
        subgraph Heap [堆]
            direction TB
            H_Sub["new SubThread()<br/>0x1111"]:::heapObject
            H_Thread["new Thread(target)<br/>0x1112"]:::heapObject
            H_Task["new ThreadTask()<br/>0x2000"]:::heapObject
        end
    end

    %% 计算机硬件部分
    subgraph Computer [计算机]
        direction TB
        C1["核心1"]:::coreBox
        subgraph C2 [核心2]
            M1["t1内存"]:::coreInner
        end
        subgraph C3 [核心3]
            M2["t2内存"]:::coreInner
        end
        C4["核心4"]:::coreBox
    end

    %% 内存与对象的指向关系
    S_t1 --> H_Sub
    S_t2 --> H_Thread
    H_Thread -. "target = 0x2000" .-> H_Task

    %% 启动线程的映射关系
    S_main --> C1
    S_start1 --> M1
    S_start2 --> M2
    
    %% 对象与线程执行的关联
    H_Sub -.-> M1
```

----------

创建线程有两种方式：实现`Runable`接口和继承`Thread`。相较于继承`Thread`，实现`Runable`接口更具有优势，在实现接口的同时还可以继承自其他的父类，避免Java中单继承的局限性；同时`Runable`接口的实现可以被多个线程重用，但继承`Thread`无法做到；后续的线程池支持`Runable`接口但不支持`Thread`

----------------

### 线程安全

```java
public class SaleThreadTest {

    static void main(String[] args) {
        SaleTask task=new SaleTask();
        Thread t1=new Thread(task,"窗口1");
        Thread t2=new Thread(task,"窗口2");
        Thread t3=new Thread(task,"窗口3");
        t1.start();
        t2.start();
        t3.start();
    }

    static class SaleTask implements Runnable{
        private int totalTickets=10;//卖10张票

        @Override
        public void run(){
            while(true){
                String name=Thread.currentThread().getName();
                if(totalTickets>=0)System.out.println(name+"卖票"+totalTickets);
                totalTickets--;
                if(totalTickets<=0)break;//==0很可能会break不掉
                try{
                    Thread.sleep(100L);
                }catch(InterruptedException e){
                    e.printStackTrace();
                }
            }
        }
    }
}
```

这就是之前说的并发异常情况。要让这段代码真正线程安全，必须保证“判断票数”和“卖票减票”是一个原子操作（要么全做完，要么全不做，中间不能被插队）

解决办法：线程同步

### 线程同步——`synchronized`

Java编程语言提供了两种基本的同步习惯用法：同步方法和同步代码块

**同步方法**

```java
访问修饰符 synchronized 返回值类型 方法名(参数列表){
    
}
```

**同步代码块**

```java
synchronized(对象){
    
}
```

--------------

```java
public class SaleThreadTest {

    static void main(String[] args) {
        SaleTask task=new SaleTask();
        Thread t1=new Thread(task,"窗口1");
        Thread t2=new Thread(task,"窗口2");
        Thread t3=new Thread(task,"窗口3");
        t1.start();
        t2.start();
        t3.start();
    }

    static class SaleTask implements Runnable{
        private int totalTickets=10;//卖10张票

        @Override
        public void run(){
            while(true){
                String name=Thread.currentThread().getName();
                synchronized(this){
                    if(totalTickets>0{
                        System.out.println(name+"卖票"+totalTickets);
                		totalTickets--;
                    }
                    else{
                    	break;
                	}
                }
                try{
                    Thread.sleep(100L);
                }catch(InterruptedException e){
                    e.printStackTrace();
                }
            }
        }
    }
}
```

虽然代码正确了，但在Java规范中`synchronized(this)`存在一个小隐患：锁对象可能被外部干扰。`this`是`SaleTask`实例，如果外部代码拿到了这个实例，并且也写了`synchronized(task)`，就会产生意料之外的锁竞争。

企业级开发的最佳实践是：使用专门的不可变的锁对象：

```java
public class SaleThreadTest {

    static void main(String[] args) {
        SaleTask task=new SaleTask();
        Thread t1=new Thread(task,"窗口1");
        Thread t2=new Thread(task,"窗口2");
        Thread t3=new Thread(task,"窗口3");
        t1.start();
        t2.start();
        t3.start();
    }

    static class SaleTask implements Runnable{
        private int totalTickets=10;//卖10张票
        //专门定义一个锁对象，private防止外部访问，final防止引用被改变
		private final Object lock=new Object();
        
        @Override
        public void run(){
            while(true){
                String name=Thread.currentThread().getName();
                synchronized(lock){//使用专门的锁对象
                    if(totakTickets>0{
                        System.out.println(name+"卖票"+totalTickets);
                		totalTickets--;
                    }
                    else{
                    	break;
                	}
                }
                try{
                    Thread.sleep(100L);
                }catch(InterruptedException e){
                    e.printStackTrace();
                }
            }
        }
    }
}
```

我们可以把锁对象理解成一个钥匙，它和它要保护的数据之间没有任何关系，谁抢到了它才有资格执行临界区代码。它什么类型，和谁有关，`synchronized`根本不关心。锁保护的不是数据，是访问数据的代码路径。只要所以线程锁同一个对象就互斥。

`synchronized`认的是具体对象实例，而不是类型。它判断互斥考点是对象引用的同一性（`==`比较的是同一个内存地址）。我们用private的目的就是为了避免外部拿到这个锁的实例。

---------

**`synchronized`锁实现原理：**

同步是围绕称为内部锁或监视器的内部实体构建的。（API规范通常将此实体简称为：监视器“）。内在所在同步的两个方面都起作用：强制对对象状态的独占访问并建立对可见性至关重要的事前关联。

每个对象都有一个与之相关的固有锁。按照约定，需要对对象的字段进行独占且一致的访问的线程必须在访问对象之前先获取对象的内在锁，然后再完成对他们的使用后释放该内在锁。据说线程在获得锁和释放锁之间拥有内部锁。只要一个线程拥有一个内在锁，其他任何线程都无法获得相同的锁。另一个线程在尝试获取锁时将阻塞。

当线程释放内在锁时，该动作与任何随后的相同锁获取之间将建立事前发生的关系。

当线程调用同步方法时，它会自动获取该对象的内在锁，并在方法返回时释放该内在锁。即使返回时由未捕获的异常引起的，也会发生锁定释放。

----

### 线程同步——Lock

这是JUC包中提供的显式锁，用来补充甚至替代`synchronized`。它的核心思想是手动加锁，手动解锁。

同步代码依赖于一种简单的可重入锁。这种锁易于使用，但有很多限制。

锁对象的工作方式非常类似于同步代码所使用的隐式锁。与隐式锁一样，一次只能有一个线程拥有一个Lock对象。

与隐式锁相比，Lock对象的最大优点是他们能够回避获取锁的企图。如果锁不能立即或在超时到期之前不可用，则`tryLock`方法将撤销（如果指定）。如果另一个线程在获取锁之前发送了中断，则`lockInterruptible`方法将退出。

--------

```java
public class LockDemo {

    public static void main(String[] args) {
        SaleTask task=new SaleTask();
        Thread t1=new Thread(task,"窗口1");
        Thread t2=new Thread(task,"窗口2");
        Thread t3=new Thread(task,"窗口3");
        t1.start();
        t2.start();
        t3.start();
    }

    static class SaleTask implements Runnable{
        private int totalTickets=10;//卖10张票
        //专门定义一个锁对象，private防止外部访问，final防止引用被改变
		private final Lock lock=new ReentrantLock();//创建一个可重入锁
        
        @Override
        public void run(){
            while(true){
                //尝试获得锁
                if(lock.tryLock()){
                    try{
                        if(totalTickets>0){
                            String name=Thread.currentThread().getName();
                        	System.out.println(name+"卖票"+totalTickets);
                			totalTickets--;
                    	}
                        else{
                        	break;
                        }
                    }finally{
                    	lock.unlock();
                	}
                }
                try{
                    Thread.sleep(100L);
                }catch(InterruptedException e){
                    e.printStackTrace();
                    Thread.currentThread().interrupt();
                }
            }
        }
    }
}
```

Lock属于轻量级，在性能上更优。

-----------

### Java `synchronized`与`Locked`的底层实现及对象监视器详解

对象监视器（Monitor）是Java同步机制的底层基石，也叫管程或监视器锁。我们可以这样理解：每一个Java对象在创建时，JVM都会为其关联一个Monitor对象。当线程要执行`synchronized`保护的代码时，本质上就是去抢占这个对象所关联的Monitor的所有权。Monitor同时承担了两种同步语义：一是互斥（同一时刻只有一个线程进入临界区，二是协作，通过`wait()`、`notify()`实现线程间的等待与唤醒，这也是为什么`Object`上的`wait()`、`notify()`必须在`synchronized`块中调用的根本原因。

我们之前提到过一种用法`stnchronized(lock)`并非创建”对象监视器“，而是创建”锁对象“，让JVM去**获取`lock`这个对象所关联的Monitor**。这里有个关键点是：每个对象都可以作为Monitor的载体，但Monitor本身并不是在Java代码里new出来的。即——这是指定用`lock`这个对象作为锁标识，去竞争JVM为它维护的Monitor。Monitor有JVM关联，Java代码只能通过`synchronized`间接去使用。

---------

```tex
我重新看了下，明白了线程类、线程任务（实现Runnable）的区别。我的体会是，锁放在的位置并不是线程，也不是线程任务，它放在可能出现多个线程的位置上。一旦我上了锁（synchronized），线程怎么拿到锁，怎么还回去都和我没有关系了，我也不需要过多设计，它自然会把我们锁起来的代码块当作原子任务执行完，是完全线程安全的。另外，我也可以手动上锁或者解锁（Lock），就是我们自己尝试获得锁并且返回锁，但这并不总是会成功，所以会抛异常
```

**对的部分：**锁不是属于线程或任务的，而是挂在共享对象上。线程和Runnalbe是执行者和要执行的任务和要执行的任务，本身不拥有锁。锁的作用是：当多个线程都要访问同一份共享状态时，用同一个锁对象把它们串行化。

**修正的部分：**

**`synchronized`并不等于完全线程安全。**它保证的是原子性、可见性（释放锁临界区内存修改刷新到主内存；获取锁时从主内存读取最新值）、有序性（临界区内的操作不会被重排序到锁外）。但它不保证复合操作的线程安全，如果在两个不同的`synchronized`块里分别操作同一份数据，中间仍可能被插入其他操作。不保证多个锁之间的一致性，用两把锁保护同一份数据等于不保护。

**`synchronized`也有代价：**对 `synchronized` 来说，获取和释放确实由 JVM 自动完成，异常时也会自动释放，你不需要写 `finally`。这是它比 `Lock` 省心的地方。但“没关系”不代表“没代价”。线程拿不到锁时会被阻塞，可能涉及用户态到内核态切换；锁竞争激烈时，大量线程阻塞/唤醒本身就有开销。这些你不需要手动管理，但需要知道它存在，才能理解为什么有时候要用 `ReentrantLock` 或 `StampedLock`。

**`Lock`并不是不总成功才抛异常：**它通常是阻塞等待，直到拿到，不是失败。真正需要`try/finally`的原因是：如果临界区代码抛异常，`unlock()`必须执行，否则锁永远不释放。真正可能失败的是`tryLock`，它会立即尝试，拿不到就返回false，不阻塞。

可以这样改正：

```tex
锁不是加在线程或任务上的，而是加在多个线程共享的对象/资源上的。多个线程只要用同一个锁对象，就会在临界区互斥。

用 synchronized 时，加锁和释放由 JVM 自动完成，异常也会自动释放，我只需要关注临界区范围；它把临界区变成原子操作，但不等于整个程序线程安全，还要看锁对象是否共享、临界区是否覆盖了完整的复合操作。

用 Lock 时，加锁和释放要我自己写，必须放在 try/finally 里保证释放。lock() 是阻塞等待，tryLock() 才可能立即失败或超时失败，lockInterruptibly() 可以被中断。它的灵活性更高，但责任也更多。

```

-----------

### 线程通信

**Object类中的通信方法**

```java
public final native void notify();//唤醒一个在监视器上等待的线程
public final native void notifyAll();//唤醒所有在监视器上等待的线程
public final void wait() throws InterruptedException;//等待
public final native void wait(long timeout) throws InterruptedException;//计时等待
public final void wait(long timeout,int nanos) throws InterruptedException;//计时等待，控制粒度更细
```

--------

**一个多线程通信示例**

```java
package interact;

public class Account {
    private  String name;//名字
    private  double balance;//余额
    private boolean hasMoney=false;//表示当前是否已经存了钱但还没被取走

    public Account(String name){
        this.name=name;
    }

    public synchronized void store(double money) throws InterruptedException {
        if(hasMoney){//已经存钱了
            System.out.println(name+"等待通知存钱");
            wait();
        }
        else{
            balance+=money;
            System.out.println(name+"存了"+money+"元");
            hasMoney=true;
            notifyAll();//通知取钱
        }
    }

    public synchronized void draw(double money) throws InterruptedException {
        if(hasMoney){
            if(balance<money){
                System.out.println(name+"没钱了");
                hasMoney=false;
                notify();//通知存钱
            }
            else{
                balance-=money;
                System.out.println(name+"取了"+money+"元");
            }
        }
        else{
            System.out.println(name+"等待存钱");
            wait();
        }
    }
}
---------------------------------------------------
package interact;
//创建存钱线程任务
public class StoreTask implements Runnable{
    private Account account;
    private double money;
    public StoreTask(Account account,double money){
        this.account=account;
        this.money=money;
    }
    @Override
    public void run(){
        while(true){
            try {
                account.store(money);
            } catch (InterruptedException e) {
                throw new RuntimeException(e);
            }
            try {
                Thread.sleep(500);
            } catch (InterruptedException e) {
                throw new RuntimeException(e);
            }
        }
    }
}
-------------------------------------
package interact;
//创建取钱线程任务
public class DrawTask implements Runnable {
    private Account account;
    private double money;
    public DrawTask(Account account,double money){
        this.account=account;
        this.money=money;
    }
    @Override
    public void run(){
        while(true){
            try {
                account.draw(money);
            } catch (InterruptedException e) {
                throw new RuntimeException(e);
            }
            try {
                Thread.sleep(500);
            } catch (InterruptedException e) {
                throw new RuntimeException(e);
            }
        }
    }
}
---------------------------------
package interact;

public class AccountTest {
    static void main(String[] args) {
        Account account=new Account("小明");
        //创建线程
        Thread t1=new Thread(new StoreTask(account,500));
        Thread t2=new Thread(new DrawTask(account,1000));
        t1.start();//线程启动
        t2.start();
    }
}
```

--------

### 线程状态

**官方源码**

```java
public enum State {
    /**
     * 尚未启动的线程的线程状态。
     */
    NEW,

    /**
     * 可运行线程的线程状态。
     * 处于可运行状态的线程正在 Java 虚拟机中执行，
     * 但它可能正在等待操作系统中的其他资源，比如处理器。
     */
    RUNNABLE,

    /**
     * 被阻塞等待监视器锁的线程的线程状态。
     * 处于阻塞状态的线程正在等待监视器锁以进入同步块/方法，
     * 或者在调用 Object.wait() 之后重新进入同步块/方法。
     */
    BLOCKED,

    /**
     * 等待线程的线程状态。
     * 一个线程处于等待状态是由于调用了以下方法之一：
     *   Object.wait() 不带超时
     *   Thread.join() 不带超时
     *   LockSupport.park()
     */
    WAITING,

    /**
     * 具有指定等待时间的等待线程的线程状态。
     * 一个线程处于定时等待状态是由于调用了以下方法之一：
     *   Thread.sleep(long)
     *   Object.wait(long)
     *   Thread.join(long)
     *   LockSupport.parkNanos()
     *   LockSupport.parkUntil()
     */
    TIMED_WAITING,

    /**
     * 已终止线程的线程状态。
     * 线程已经完成执行。
     */
    TERMINATED;
}
```

```mermaid
flowchart LR
    NEW["NEW"]:::newStyle
    RUNNABLE["RUNNABLE"]:::runnableStyle
    TERMINATED["TERMINATED"]:::terminatedStyle
    BLOCKED["BLOCKED"]:::blockedStyle
    WAITING["WAITING"]:::waitingStyle
    TIMED_WAITING["TIMED_WAITING"]:::timedWaitingStyle

    NEW --> RUNNABLE

    BLOCKED -- "抢到锁，执行" --> RUNNABLE
    RUNNABLE -- "没有抢到锁，被阻塞" --> BLOCKED

    RUNNABLE -- "await（释放锁）" --> WAITING
    WAITING -- "获得锁后 await" --> RUNNABLE
    WAITING -- "得到通知并获得锁" --> RUNNABLE
    WAITING -- "得到通知单没有获得锁" --> BLOCKED

    RUNNABLE -- "sleep、await 时间" --> TIMED_WAITING
    TIMED_WAITING -- "sleep 时间到，await 时间到，或者时间未到但得到通知，同时获得锁" --> RUNNABLE
    TIMED_WAITING -- "await 时间到或者时间未到但得到通知，但是没有获得锁" --> BLOCKED

    RUNNABLE --> TERMINATED

    classDef newStyle fill:#d6f5f5,stroke:#333,color:#000
    classDef runnableStyle fill:#2e8b57,stroke:#333,color:#fff
    classDef terminatedStyle fill:#e74c3c,stroke:#333,color:#fff
    classDef blockedStyle fill:#e066ff,stroke:#333,color:#000
    classDef waitingStyle fill:#e8a33d,stroke:#333,color:#000
    classDef timedWaitingStyle fill:#1a1aff,stroke:#333,color:#fff
```

--------

## 死锁

死锁描述了一种情况，其中两个或多个线程永远被阻塞，互相等待

**死锁发生条件：**

互斥条件：线程要求对所分配的资源进行排他性控制，即在同一时间内某资源仅为一个线程所占有。此时若有其他线程请求该资源，则请求线程只能等待

不可剥夺条件：线程所获得资源在未使用完毕之前，不能被其他线程强行夺走，即只能由获得该资源的线程自己来释放（只能是主动释放）

请求与保持条件：线程已经保持了至少一个资源，但又提出了新的资源请求，而该资源已被其他线程占用，此时请求线程被阻塞，但对自己获得的资源保持不放

循环等待：存在一种线程资源的循环等待链，链中每一个线程已获得的资源同时被链中下一个线程所请求

```java
public class DeadLockDemo {

    // 两把共享的锁对象
    private static final Object LOCK_A = new Object();
    private static final Object LOCK_B = new Object();

    public static void main(String[] args) {

        // 线程 1：先拿 A，再拿 B
        Thread t1 = new Thread(() -> {
            synchronized (LOCK_A) {
                System.out.println(Thread.currentThread().getName() + " 拿到 A，等待 B");
                sleep(100); // 睡一下，给线程 2 抢到 B 的机会
                synchronized (LOCK_B) {
                    System.out.println(Thread.currentThread().getName() + " 拿到 B，执行完毕");
                }
            }
        }, "线程1");

        // 线程 2：先拿 B，再拿 A（顺序与线程 1 相反）
        Thread t2 = new Thread(() -> {
            synchronized (LOCK_B) {
                System.out.println(Thread.currentThread().getName() + " 拿到 B，等待 A");
                sleep(100);
                synchronized (LOCK_A) {
                    System.out.println(Thread.currentThread().getName() + " 拿到 A，执行完毕");
                }
            }
        }, "线程2");

        t1.start();
        t2.start();
    }

    private static void sleep(long ms) {
        try {
            Thread.sleep(ms);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

-------------

## 线程池

### 执行器（`Excutors`）

前面的所有示例中，由新线程（由其`Runnalbe`对象定义）执行的新任务与由`Thread`对象定义的线程本身之间存在紧密的连系。这对于小型应用程序非常有效，但是在大型应用程序中，将线程管理和创建与其余应用程序分开是有意义的。封装这些功能的对象称为执行器。

**`Executor`接口方法**

```java
void execute(Runnable command);//将任务添加到线程池中，等待线程池调度执行
```

**`Executor`接口常用方法**

```java
void shutdown();//有序关闭线程池，不再接收新的线程任务，但池中已有任务会执行
List<Runnable> shutdownNow();//关闭线程池，尝试停止所有正在执行的任务，并将池中等待执行的任务返回
boolean isShutdown();//检测线程池是否已经关闭
boolean isTerminated();//检测线程池是否已经终止
Future<?> submit(Runnable task);//提交一个任务至线程池中
```

--------

### 线程池线程和任务分开管理：

`java.util.concurrent`中的大多数执行程序实现都使用线程池，该线程池由工作线程组成。这种线程与它执行的`Runnable`和`Callable`任务分开存在，通常用于执行多个任务。

使用工作线程可以最大程度地减少线程创建所带来的开销。线程对象占用大量内存，在大型应用程序中，分配和取消分配许多线程对象会产生大量内存管理开销。我们需要强调它们分开，是因为传统写法`new Thread(runnable).start()`——线程和任务绑死，一个任务一个线程，用完就销毁，开销大。而线程池把两者解耦：线程可以复用，反复执行不同的任务。

线程池的一种常见类型是固定线程池。这种类型的池始终具有指定数量的正在运行的线程。如果某个线程在仍在使用时以某种方式终止，则它将自动替换为新线程。任务通过**内部队列**提交到池中，该内部队列在活动任务多于线程时容纳额外的任务。

固定线程池的一个重要优点是**使用该线程池的应用程序可以正常降级**。上面固定线程池的核心特征是：线程数固定为n、使用一个无界队列、线程数永远不会超过n，也不会低于n（空闲线程也不回收）。**降级指的是：**当系统压力超过处理能力时，系统不是直接崩溃，而是性能平滑下降，仍能继续服务。对固定线程池来说：当提交的任务数量超过n时，多出来的任务不会导致线程数暴增，而是老老实实排队等待，由那n个线程逐个处理。系统负载被钉死在一个可控的范围内，不会因为任务堆积而把CPU/内存拖垮。

------------------------

### 线程池的构造方法（非常重要）

```java
public ThreadPoolExecutor(int corePoolSize,//核心线程数
                         int maximumPoolSize,//最大线程数
                         TimeUnit unit,//时间单位
                         BlockingQueue<Runnable> workQueue,//任务队列
                         ThreadFactory threadFactory,//线程工厂
                         RejectedExecutionHandler handler//拒绝处理器
                         )
```



```mermaid
flowchart TB
    subgraph Client["提交任务的一方"]
        A["提交 Runnable / Callable 任务<br/>execute() / submit()"]
    end

    subgraph Pool["线程池 ThreadPoolExecutor"]
        direction TB
        Q["任务队列 BlockingQueue<br/>存放待执行任务"]
        W1["工作线程 Worker 1"]
        W2["工作线程 Worker 2"]
        W3["工作线程 Worker 3"]
        C["核心线程数 corePoolSize"]
        M["最大线程数 maximumPoolSize"]
        K["空闲存活时间 keepAliveTime"]
    end

    subgraph Tasks["任务（与线程分离）"]
        T1["任务1"]
        T2["任务2"]
        T3["任务3"]
        T4["任务4"]
    end

    A --> Q
    Q --> W1
    Q --> W2
    Q --> W3

    W1 --> T1
    W1 --> T3
    W2 --> T2
    W3 --> T4

    C -.控制.-> W1
    C -.控制.-> W2
    M -.控制.-> W3
    K -.控制.-> W3
```

------------------------------

### 线程池工作流程

- 线程池创建后默认不预先启动线程，核心线程随任务提交逐步创建。
- 提交新任务时：
  - 若当前线程数小于`corePoolSize`，直接新建核心线程执行当前新任务
  - 否则，尝试把任务放入队列排队
  - 若队列已满，尝试新建非核心线程，由这个线程直接执行当前新任务
  - 若线程数已达`maxMumPoolSize`且队列仍满，除法拒绝策略

- 工作线程执行完一个任务后，会循环去队列取下一个任务执行（线程复用）
- 非核心线程空闲超过`keepAliveTime`会被回收。核心线程默认常驻，除非开启`allowCoreThreadTimeOut`
- 线程池关闭时，`shutdown()`平缓关闭（执行完已提交任务），`shutdownNow()`立即关闭

```java
package thread.pool;

import java.util.Queue;
import java.util.concurrent.*;

public class ThreadPoolTest {
    static void main(String[] args) throws InterruptedException {
        LinkedBlockingDeque<Runnable> taskQueue=new LinkedBlockingDeque<>(10);
        ThreadPoolExecutor pool=new ThreadPoolExecutor(
                5,//核心线程数
                10,//最大工作线程数
                2,//非核心线程的工作线程存活时间
                TimeUnit.SECONDS,//存活时间单位
                taskQueue,//任务队列
                Executors.defaultThreadFactory(),//线程池中线程创建工厂
                new ThreadPoolExecutor.AbortPolicy());//拒绝新线程任务的策略

        for(int i=0;i<30;i++){//循环提交任务
            pool.submit(new ThreadPoolTask(i));
            int corePoolSize=pool.getCorePoolSize();
            int size=pool.getQueue().size();//获取队列中任务个数
            long finish=pool.getCompletedTaskCount();//获取线程池执行完成任务的个数
            System.out.printf("线程池中核心线程数：%d，队列中任务个数：%d，线程池完成任务数：%d\n",corePoolSize,size,finish);
            Thread.sleep(200);
        }
        pool.shutdown();//关闭线程池，等待线程池中任务执行完成，但是不会接收新的线程任务
    }
    static class ThreadPoolTask implements  Runnable{

        private int num;
        public ThreadPoolTask(int num){
            this.num=num;
        }
        @Override
        public void run(){
            System.out.println("正在执行线程任务"+num);
            try {
                Thread.sleep(4000);
            } catch (InterruptedException e) {
                throw new RuntimeException(e);
            }
        }
    }
}

```

---

### 线程池的创建方式

```java
//创建一个给定核心线程数以及最大线程数的线程池，该线程池队列非常大
ExecutorService pool1=Executors.newFixedThreadPool(5);//注意看它的返回类型是一个接口，但是实际上new出来的对象仍是ThreadPoolExecutor或它的子类
//创建只有一个核心线程数以及最大线程数的线程池，该线程池队列非常大
ExecutorService pool2=Executors.newSingleThreadExecutor();
//创建一个核心线程为0，最大线程数为整数的最大值的可缓存的线程池
ExecutorService pool3=Executors.newCachedThreadPool();
//创建一个给定核心线程数，最大线程数为整数的最大值的可调度的线程池
ExecutorService pool4=Executors.newScheduledThreadPool(5);
```

### 线程池的使用

```java
public static void main(String[] args){
    ExecutorService service=Executors.newFixedThreadPool(5);
    for(int i=0;i<100;i++){
        int order=i;
        service.submit(()->System.out.println("正在执行任务"+order));
    }
    service.shutdown();
}
```

--------

### 关系梳理

```tex
我现在对许多概念有混乱。执行器Excutor接口里面有很多方法，可以执行对线程池有关的操作。而线程池是一个ThreadPoolExecutor类的实例，我们可以在这个示例中添加给定的实现Runnable的线程任务来按照官方封装的那套流程来执行。除了直接用构造方法创建线程池，我们也可以用Excutors这个类内置的方法来直接创建，返回的线程池的类型是ExecutorService。那么ThreadPoolExecutor和ExecutorService的区别是什么。莫非后者是前者的一个子类，这个子类创立的初衷只是为了区分构建方式的不同
```

`Executor`接口是最顶层，它只声明一个方法`execute(Runnable)`，含义是”把任务交出去执行“，至于怎么执行它不管。

`ExecutorService`接口扩展出管理能力，它在`execute`的基础上，增加了任务提交（带返回值）、关闭、状态查询等能力。所以它是一个“可管理的执行器”。但它仍然是接口，不提供具体实现。

`AbstractExecutorService`是一个抽象类，帮忙实现了一部分。但它没有实现`execute`而是把它留给子类。

`ThreadPoolExecutor`才是真正的线程池实现，它实现了`execute`，只有它才真正定义了”线程池该怎么工作“

----------

/*

```java
ExecutorService pool1=Executors.newFixedThreadPool(5);//注意看它的返回类型是一个接口，但是实际上new出来的对象仍是ThreadPoolExecutor或它的子类
```

```tex
我发现一个非常神奇的事，实现接口算是某种意义上的继承，对象类型不可能是接口必须是类，我们又常用父类类型来宏观表示与父类相关的子类类型。当父类没法创建实例时，java就会自己找寻可以实例化的子类。理论上来说这种层层嵌套的接口可以给我们极大的自由度。但问题来了，如果我创建了多个子类，Java要怎么知道具体是哪一个子类。
```

“当父类没法创建实例时，java就会自己找寻可以实例化的子类”，这个理解是错的，必须要自己写`new 具体类()`

**`Executors.newFixedThreadPool(5)` 不是"没有 new"，而是"new 被封装在方法内部"。方法的返回值是一个对象，这个对象在方法体里通过 `new ThreadPoolExecutor(...)` 创建，然后返回给你。** 你左边用 `ExecutorService` 接收，只是换个视角看它，实际类型仍然是 `ThreadPoolExecutor`。

其实没有新东西。。。

*/

-----------

## `StringBuffer`的线程安全

`StringBuffer`几乎所有对外方法都加了`synchronized`锁。

`StringBuffer`和`StringBuilder`是兄弟关系，都继承自同一个抽象父类`AbstractStringBuilder`。真正干活的逻辑（存字符、扩容、取长度）都写在这个抽象父类里。`StringBuilder`直接调用父类方法，不加锁，所以快但不安全。`StringBuffer`把父类的那些方法用`synchronized`包一层，变成线程安全版本。

-------------------

# 网络编程

## 网络基础

**软件结构分为两种**

**C/S结构：**Client客户端，Server服务器端

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器
    participant DB as 数据库

    C->>S: 发送请求（如查询数据）
    S->>DB: 读取/写入数据
    DB-->>S: 返回数据
    S-->>C: 返回响应结果
```

**B/S结构：**Browser浏览器，Server服务器端

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant WS as Web 服务器
    participant AS as 应用服务器
    participant DB as 数据库

    B->>WS: HTTP/HTTPS 请求（URL）
    WS->>AS: 转发动态请求
    AS->>DB: 查询 / 更新数据
    DB-->>AS: 返回数据
    AS-->>WS: 返回处理结果
    WS-->>B: HTTP 响应（HTML/JSON 等）
    Note over B: 浏览器解析并渲染页面
```

----------

**网络通信协议**

**TCP&UDP：**互联网上运行的计算机使用**传输控制协议（TCP）**或**用户数据报协议（UDP）**相互通信

**TCP（Transmission Control Protocol）：**TCP（传输控制协议）是基于连接的协议，可在两台计算机之间提供可靠的数据流。TCP为需要可靠通信的应用程序提供了点对点通道。

**UDP（User Datagram Protocol）：**UDP（用户数据报协议）是一种协议，它从一台计算机像另一台计算机发送独立的数据包（称为数据报），而不能保证其到达。UDP协议提供了网络上两个应用程序之间无法保证的通信。UDP不像TCP那样基于连接，而是将独立的数据包从一个应用程序发送到另一个应用程序。发送数据报就像通过邮局发送一封信一样：传递顺序并不重要，也不能保证，每条信息彼此独立。许多防火墙和路由器已配置为不允许UDP数据包。

---------

**IP和端口**

一般来说，计算机与网络具有单个物理连接。发送到特定计算机的所有数据都通过该连接到达。但是，数据可能打算供计算机上运行的不同应用程序使用。那么计算机如何知道将数据转发到哪个应用程序？——通过使用端口。

通过Internet传输的数据带有寻址信息，该信息标识了计算机及其发往的端口。该计算机由其32位IP地址标识，该IP地址用于将数据传递到网络上正确的计算机。端口由一个16位数字将数据传递到正确的应用程序。

端口号的范围是0到65，535，因为端口由16位数字表示。端口号范围从0~1023被限制；它们保留供HTTP和FTP等知名服务以及其它系统服务使用。这些端口称为众所周知的端口。你的应用程序不应尝试绑定到它们。

-----------

**URL**

URL是”统一资源定位符（Uniform Resource Locator）“的缩写。URL具有两个主要组成部分：访问资源所需的协议和资源的位置。

-----------

## `InetAddress`

这是Java中用来表示和操作IP地址的核心类（是抽象类），常用于DNS解析、获取本机IP、判断地址类型等。实际对象通常是它的子类`Inet4Address`或`Inet6Address`.

它没有公开构造器，不能`new`，通常用静态工厂方法创建

--------

## 套接字`Socket`

什么是`Socket`：套接字是网络上运行的两个程序之间双向通讯链接的一个端点。套接字类用于表示客户端程序和服务器程序之间的连接。java.net包提供了两个类——`Socket`和`ServerSocket`分别实现连接的客户端和连接的服务器。

通常，服务器在特定计算机上运行，并具有绑定到特定端口号的套接字。服务器只是等待，侦听套接字以请求客户端发出连接请求。

在客户端上：客户端知道服务器在其上运行的计算机的主机名以及服务器在其上侦听的端口号。为了发出连接请求，客户端尝试在服务器的机器和端口上与服务器会和。客户端还需要像服务器标识自己，以便客户端绑定到在此连接期间将使用的本地端口号。这通常是由系统分配的。

`Socket`表示一个已建立的TCP连接端点，用来真正读写数据。

`ServerSocket`是服务端用来监听端口，等待客户端连接。

**`Socket`常用构造方法**

```java
//创建一个套接字，连向给定IP的主机，并与该主机给定端口的应用通信
public Socket(String host,int port) throws UnknownHostException,IOException;
//创建一个套接字，连向给定IP信息的主机，并于该主机给定端口的应用通信
public Socket(InetAddress adress,int port) throw IOException; 
```

**`Socket`常用方法**

```java
public InputStream getInputStream() throws IOException;//获取读取数据的通道
public OutputStream getOutputStream() throws IOException;//获取输出数据的通道
public synchronized void setSoTimeout(int timeout) throws SocketException;//设置链接的超时时间，0表示不会超时
public void shutdownInput() throws IOException;//标识输入通道不再接收数据，如果再次向通道中读取数据，则返回-1，标识读取到末尾
public void shutdownOutput() throws IOException;//禁用输出通道，如果再次向通道中输入数据，则会报IOException
public synchronized void close() throws IOException;//关闭套接字，相关的数据通道都会被关闭
```

**`SeverSocket`常用构造方法**

```java
public ServerSocket(int port) throws IOException;//创建一个服务器套接字并占用给定的端口
```

**`ServerSocket`常用方法**

```java
public Socket accept() throws IOException;//侦听与此套接字建立的连接并接收它。该方法将阻塞，知道建立连接为止
public synchronized void setSoTimeout(int timeOut) throws SocketException;//设置链接的超时时间，0表示不会超时
```

----------------

JavaSE网络编程可以真正实现两机通信，只要先知道这些就够用：

- IP 是找电脑，端口是找程序
- TCP 和 UDP 的区别
- 客户端 / 服务器模型
- `Socket` / `ServerSocket` 怎么用
- 阻塞是什么意思
- 字节流没有消息边界，所以会有粘包/拆包
- 协议就是双方约定好的数据格式

----

```java
package network.socket;

import java.io.*;
import java.net.Socket;

//Socket套接字相关功能封装：信息接收和信息发送
public class SocketUtil {
    public static String receiveMsg(Socket socket) throws IOException {
        InputStream is=socket.getInputStream();
        InputStreamReader isr=new InputStreamReader(is);
        BufferedReader reader=new BufferedReader(isr);
        StringBuilder builder=new StringBuilder();
        String line;
        while((line=reader.readLine())!=null){
            builder.append(line);
        }
        //标识输入通道中的数据已被读取完毕，如果再读取，则直接读取到-1，表示读取结束
        socket.shutdownInput();
        return builder.toString();
    }

    //向套接字中发送信息
    public static void sendMsg(Socket socket,String msg) throws IOException {
        OutputStream os=socket.getOutputStream();
        OutputStreamWriter osw=new OutputStreamWriter(os);
        BufferedWriter writer=new BufferedWriter(osw);
        writer.write(msg);
        writer.flush();
        //客户端输出已经完成，如果再向通道中写数据，那么将会IOException
        socket.shutdownOutput();
    }
}
-----------------------------------------------
package network.socket;

import java.io.BufferedWriter;
import java.io.IOException;
import java.io.OutputStream;
import java.io.OutputStreamWriter;
import java.net.Socket;

public class Client {
    private Socket client;//客户端套接字
    public Client(String ip,int port) throws IOException {
        client=new Socket(ip,port);
    }

    public void sendMsg(String msg) throws IOException{
        SocketUtil.sendMsg(client,msg);
    }

    public String recieveMsg() throws IOException {
        return SocketUtil.receiveMsg(client);
    }

    static void main(String[] args) {
        try {
            //本机表示的方式：lovalhost 127.0.0.1 192.168.28.83
            Client client=new Client("localhost",6666);
            client.sendMsg("Hello,Server");
            System.out.println(client.recieveMsg());
        } catch (IOException e) {
            throw new RuntimeException(e);
        }

    }
}
-----------------------------------------------
package network.socket;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.net.ServerSocket;
import java.net.Socket;
import java.net.SocketException;

public class Server {
    private ServerSocket server;//服务器端套接字
    public Server(int port) throws IOException {
        this.server=new ServerSocket(port);
    }
    //服务器启动
    public void start(){
        //服务器不能挂，因此用死循环
        while(true){
            try {
                //等待客户端连接，程序会被阻塞，与Scanner的next()一样
                Socket connectionClient=server.accept();
                String msg=SocketUtil.receiveMsg(connectionClient);
                System.out.println(msg);
                SocketUtil.sendMsg(connectionClient,"Hello,Client");
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        }
    }

    static void main(String[] args) {
        try {
            Server server=new Server(6666);
            server.start();
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }

}

```

--------

**一次完整的客户端-服务器通信流程**

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant CS as Client Socket
    participant S as Server
    participant SS as ServerSocket
    participant SSock as Server端 Socket

    Note over S: new Server(6666)<br/>new ServerSocket(6666)
    S->>SS: new ServerSocket(6666)
    Note over S: server.start()
    S->>SS: accept() 阻塞等待

    Note over C: new Client("localhost",6666)
    C->>CS: new Socket("localhost",6666)
    CS->>SS: TCP 连接建立
    SS-->>S: accept() 返回 SSock (connectionClient)

    Note over C: sendMsg("Hello,Server")
    C->>CS: getOutputStream()
    C->>CS: write("Hello,Server")
    C->>CS: flush()
    C->>CS: shutdownOutput()
    CS->>SSock: 传输 "Hello,Server" + EOF

    Note over S: receiveMsg(SSock)
    S->>SSock: getInputStream()
    S->>SSock: readLine() 直到 null
    SSock-->>S: "Hello,Server"
    S->>SSock: shutdownInput()
    S->>S: 打印 "Hello,Server"

    Note over S: sendMsg(SSock,"Hello,Client")
    S->>SSock: getOutputStream()
    S->>SSock: write("Hello,Client")
    S->>SSock: flush()
    S->>SSock: shutdownOutput()
    SSock->>CS: 传输 "Hello,Client" + EOF

    Note over C: recieveMsg()
    C->>CS: getInputStream()
    C->>CS: readLine() 直到 null
    CS-->>C: "Hello,Client"
    C->>CS: shutdownInput()
    C->>C: 打印 "Hello,Client"

    Note over S: 处理完毕，回到 accept() 等待下一个客户端
```

--------------

## 数据报`Datagram`

数据报是通过网络发送的独立的自包含的消息，其是否到达、到达时间和内容无法得到保证。

`Datagram`是UDP协议里的“数据报”，`DatagramPacket`是Java对“数据报”的封装，里面装着字节长度、长度、IP和端口。

`DatagramSocket`是Java里用来发送和接收`DatagramPacket`的工具

**如何使用`Datagram`**

**`DatagramSocket`常用构造方法**

```java
public DatagramSocket() throws SocketException;//构建一个绑定在任意端口的收发数据的套接字
public DatagramSocket(int port) throws SocketException;//构建一个绑定在给定端口的收发数据报的套接字（主要在服务器端使用）
```

**`DatagramSocket`常用方法**

```java
public void send(DatagramPacket p) throws IOException;//发送给定的数据包
public synchronized void receive(DatagramPacket p) throws IOException;//接收数据至给定的数据包
public synchronized void setSoTimeout(int timeout) throws SocketException;//设置连接的超时时间，0表示不会超时
```

**`DataGramPacket`常用构造方法**

```java
public DatagramPacket(byte buf[],int length);//构建一个接收数据的数据包
public DatagramPacket(byte buf[],int offset,int length,InetAddress address,int port);//构建一个发送数据的数据包
```

**`DatagramPacket`常用方法**

```java
public synchronized InetAddress getAddress();//获取发送数据的主机IP地址
```

-----------

**UDP不能保证数据一定会准时到达，有时候可能无法接收到包**

```java
package network.datagram;

import java.io.IOException;
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;

public class DatagramUtil {
    private static final int BUFFER_SIZE=8192;

    public static void sendPacket(DatagramSocket socket, String msg, String ip, int port) throws IOException {
        byte[] data=msg.getBytes();
        InetAddress address=InetAddress.getByName(ip);
        //创建一个发送数据的数据包
        DatagramPacket packet=new DatagramPacket(data,0,data.length, address,port);
        socket.send(packet);
    }

    public static DatagramPacket receivePacket(DatagramSocket socket){
        String msg=null;
        byte[] buffer=new byte[BUFFER_SIZE];
        DatagramPacket packet=new DatagramPacket(buffer,buffer.length);
        try {
            socket.receive(packet);
            int length=packet.getLength();
            msg=new String(buffer,0,length);
            //System.out.println(msg);
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
        return packet;
    }
}
---------------------------
package network.datagram;

import java.io.IOException;
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;
import java.net.SocketException;

public class UdpServer {
    private DatagramSocket server;
    public UdpServer(int port) throws SocketException {
        server=new DatagramSocket(port);
    }

    //服务器启动
    public void start(){
        while(true){
            DatagramPacket packet=DatagramUtil.receivePacket(server);
            int length=packet.getLength();
            String msg=new String(packet.getData(),0,length);
            System.out.println(msg);
            java.lang.String ip =packet.getAddress().getHostAddress();
            int port=packet.getPort();
            try {
                DatagramUtil.sendPacket(server,"Hello Client,Im Server",ip,port);
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        }
    }

    public static void main(String[] args) {
        try {
            UdpServer server=new UdpServer(6666);
            server.start();
        } catch (SocketException e) {
            throw new RuntimeException(e);
        }
    }
}
---------------------------
package network.datagram;

import java.io.IOException;
import java.net.*;

public class UdpClient {

    private static final int BUFFER_SIZE=8192;

    private DatagramSocket client;


    public UdpClient() throws SocketException {
        client=new DatagramSocket();//绑定任意端口
    }

    public void sendPacket(String msg,String ip,int port) throws IOException{
        DatagramUtil.sendPacket(client,msg,ip,port);
    }

    public String receivePacket(){
        DatagramPacket packet=DatagramUtil.receivePacket(client);
        int length=packet.getLength();
        return new String(packet.getData(),0,length);
    }

    public static void main(String[] args) {
        UdpClient client= null;
        try {
            client = new UdpClient();
            client.sendPacket("Hello Server,Im Client","localhost",6666);
            System.out.println("发送成功");
            System.out.println(client.receivePacket());
        } catch (SocketException e) {
            throw new RuntimeException(e);
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }
}
```

-------------

# XML

XML的全称是Extensible Markup Language，可扩展标记语言

它主要用来**储存和传输结构化数据**

它不是编程语言，也不是数据库，而是一种带标签的文本格式，用自定义标签描述数据之间的关系。

**语法：**

- xml是一种**文本文档**，其后缀名为xml
- xml文档内容的第一行必须是对整个文档类型的声明
- xml文档内容中有且仅有一个根标签
- xml文档内容中的标签必须严格闭合
- xml文档内容中的标签属性值必须使用**单引号或双引号引起来**
- xml文档内容中的标签名区分大小写

```xml
<?xml version="1.0" encoding="UTF-8"?>
<students>
	<student name="张三" age="111" sex="男"></student>
	<STUDENT>
		<NAME>张三</NAME>
		<AGE>111</AGE>
		<SEX>男</SEX>
	</STUDENT>
</students>
```

如果遇到小于号这类特殊符号，使用标签CDATA来完成，CDATA标签的内容会按原样展示

```xml
<![CDATA[
	<!--内容-->
]]>
```

XML文档可以自定义标签，为了更规范使用XML文档，可以使用XML约束来限定XML文档中的标签使用

XML约束可以通过DTD文档和Schema文档来实现。其中DTD文档比较简单，后缀名为dtd，而Schema技术则比较复杂，后缀名为xsd

----

## DTD约束

### DTD约束元素

元素类型：

- **EMPTY（空元素）**，元素不包含任何数据，但是可以有属性，如：`<student name="111" sex="111" age="111" />`

- **#PCDATA（字符串）**，PCDATA是指被解析器解析的文本也就是字符串内容，不能包含其它类型的元素，如

  - ```java
    <NAME>张三</NAME>
    <AGE>111</AGE>
    <SEX>男</SEX>

- **ANY（任何内容都可以）**

---------

**DTD约束元素出现顺序及次数**

| 情景       | 语法                     | 描述                                            |
| :--------- | :----------------------- | :---------------------------------------------- |
| 顺序出现   | `<!ELEMENT name (a, b)>` | 子元素a、b必须同时出现，且a必须在b之前出现      |
| 选择出现   | `<!ELEMENT name (a|b)>`  | 子元素a、b只能有一个出现，要么是a，要么是b      |
| 只出现一次 | `<!ELEMENT name (a)>`    | 子元素a只能且必须出现一次                       |
| 一次或多次 | `<!ELEMENT name (a+)>`   | 子元素a要么出现一次，要么出现多次               |
| 零次或多次 | `<!ELEMENT name (a*)>`   | 子元素a可以出现任意次（包括不出现，即出现零次） |
| 零次或一次 | `<!ELEMENT name (a?)>`   | 子元素a可以出现一次或不出现                     |

**元素格式**

```dtd
<!ELEMENT 元素名称 元素类型>

<!ELEMENT students (students*)>
<!ELEMENT student (name,sex,age)>
<!ELEMENT name (#PCDATA)>
```

-----------

### DTD约束元素属性

**属性值类型**

- **CDATA**属性值为普通文本字符串

- **Enumerated**属性值的类型是一组取值的列表，XML文件中设置的属性值只能是这个列表中的某一个值。

- **ID**表示属性值必须唯一，且不能以数字开头

**属性值设置**

- **#REQUIRRD**必须设置该属性
- **#IMPLIED**该属性值可以设置也可以不设置
- **#FIXED**该属性值为固定的

**属性格式**

```dtd
<!ATTLIST 元素名 属性名 属性值类型 设置说明>

<!ATTLIST student number ID #REQUIRED>
<!ATTLIST student name CDATA #IMPLIED>
<!ATTLIST student sex(男|女|其他) #IMPLIED>
<!ATTLIST student age CDATA #REQUIRED>
<!--  这段代码是错的，正确的是以下两种 <!ATTLIST student country(中国) CDATA #FIXED>  -->
<!ATTLIST student country CDATA #FIXED "中国">
<!ATTLIST student country (中国) #REQUIRED>
```

------------

## XML解析

**解析方式：**

- DOM解析：将XML文档一次性加载进内存，在内存中形成一颗dom树（XML语法本身就是嵌套结构），优点是操作方便，可以对文档进行CURD的所有操作，缺点是占内存
- SAX解析：将XML文档逐行读取，是基于事件驱动的，优点是不占内存，缺点是只能读取，不能增删改。

对于XML操作，通常以读取为主，增删改的情况较少。SAX解析最优实现是Dom4j解析器

----

**Dom4j解析XML**

IDEA中选择从Maven库中下载`org.dom4j:dom4j:2.1.4`

用dom4j解析XML文件，并打印根标签名以及根元素下所有直接子元素的属性。

有两种方法：

```java
package xml;

import org.dom4j.Attribute;
import org.dom4j.Document;
import org.dom4j.DocumentException;
import org.dom4j.Element;
import org.dom4j.io.SAXReader;

import java.io.InputStream;
import java.util.Iterator;
import java.util.List;

public class XmlParser {
    static void main(String[] args) {
        SAXReader reader=new SAXReader();//构建一个SAX读取器
        InputStream is=XmlParser.class.getResourceAsStream("student.xml");//通过类的字节码对象获取一个给定资源，并将该资源读取到流的通道中
        try {
            //SAX读取器从通道中读取一个文档对象
            Document document=reader.read(is);
            //获取文档的根元素，因为XML只会有一个根元素
            Element root=document.getRootElement();

            //获取根元素的标签名
            String tagName=root.getQualifiedName();
            System.out.println("XML文档根标签："+tagName);
            //获取根元素的下一级子元素
//            List<Element> elements=root.elements();
//            for(Element element:elements){
//                //获取元素的标签名
//                String tag=element.getQualifiedName();
//                //获取元素的所有属性
//                List<Attribute> attributes=element.attributes();
//                for(Attribute attr:attributes){
//                    //获取属性名
//                    String name=attr.getName();
//                    //获取属性值
//                    String value=attr.getValue();
//                    System.out.println("属性："+name+"=>"+value+"\t");
//                }
//                System.out.println();
//            }
            Iterator<Element> iterator=root.elementIterator();
            while(iterator.hasNext()){
                Element element=iterator.next();
                //获取元素的标签名
                String tag=element.getQualifiedName();
                //获取元素的所有属性
                List<Attribute> attributes=element.attributes();
                for(Attribute attr:attributes){
                    //获取属性名
                    String name=attr.getName();
                    //获取属性值
                    String value=attr.getValue();
                    System.out.println("属性："+name+"=>"+value+"\t");
                }
                System.out.println();
            }
        } catch (DocumentException e) {
            throw new RuntimeException(e);
        }

    }
}

```

