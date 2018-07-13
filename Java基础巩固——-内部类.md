
在Java中，可以将一个类定义在另一个类中，或者一个方法中，这样的类成为内部类。广泛意义上的内部类一般包括
- 成员内部类
- 局部内部类
- 匿名内部类
- 静态内部类

### 使用内部类的原因
- 内部类可以有多个实例，每个实例都有自己的信息状态，并且与其他外围类的信息相互独立。
- 在单个外围类中，可以让多个内部类以不同的方式实现同一个接口，或者继承同一个类。
- 创建内部类对象的时刻并不依赖外围类对象的创建
- 内部类并没有令人迷惑的“is - a”关系，他就是一个独立的实体。
- 内部类提供了更好的封装，除了该外围类，其他类都不能访问。

简而言之，内部类的最大优点是解决了多重继承的问题。

如下例子

``` stylus

public class Son {
    private class SonFather extends Father {
        @Override
        public String strong() {
            return "儿子" + super.strong();
        }
    }

    private class SonMother extends Mother {
        @Override
        public String kind() {
            return "儿子" + super.kind();
        }
    }

    public String getStrong() {
        return new SonFather().strong();
    }

    public String getKind() {
        return new SonMother().kind();
    }

    public static void main(String[] args) {
        Son son = new Son();
        System.out.println(son.getKind());
        System.out.println(son.getStrong());
    }
}

class Father {
    public String strong() {
        return "强壮";
    }
}

class Mother {
    public String kind() {
        return "温柔";
    }
}
-----------
结果
儿子温柔
儿子强壮
```

儿子继承了父亲和母亲的特性，通过两个内部类分别继承Father类，Mother类，可以非常自然地获取两者的特性。
说明内部类确实可以继承一个与外部类无关的类。
说明内部类具有独立性，同时也实现了多继承的效果。

### 内部类基础 
#### 成员内部类
最基本的内部类，
成员内部类中不存在任何static的变量和方法。
成员内部类是依附于外部类的，所以只有先创建了外部类才能创建内部类。
``` stylus
public class OuterClass {
    private String name;
    private int age;
    private static int count = 1;

    class InnerClass {
        public InnerClass() {
            name = "张三";
            age = 10;
        }

        public void display() {
            System.out.println("InnerClass" + " name = "+name + "  age = "+age+" count = "+count);
        }
    }

    public static void main(String[] args) {
        OuterClass outerClass = new OuterClass();
        InnerClass innerClass = outerClass.new InnerClass();
        innerClass.display();
    }

}
------------
运行结果
InnerClass name = 张三  age = 10 count = 1
```
我们可以发现，内部类可以直接使用外部类的成员变量，即使是被private修饰的成员变量或者是静态变量。
内部类的创建需要依赖于外部类的创建。
``` stylus
 InnerClass innerClass = outerClass.new InnerClass();
```


**注意**
当成员内部类拥有和外部类同名的成员变量或者方法时，会发生隐藏现象，即默认情况下访问的是成员内部类的成员。如果要访问外部类的同名成员，需要以下的方式进行访问。

``` stylus
外部类.this.成员变量
外部类.this.成员方法

------
public class OuterClass {
    private String name = "李四";
    private int age = 11;
    private static int count = 1;

    class InnerClass {
        private String name;
        private int age;

        public InnerClass() {
            name = "张三";
            age = 10;
        }

        public void display() {
            System.out.println("InnerClass" + " name = " + name + "  age = " + age + " count = " + count);
            System.out.println("OutClass" + " name = " + OuterClass.this.name + "  age = " + OuterClass.this.age + " count = " + count);
        }
    }

    public static void main(String[] args) {
        OuterClass outerClass = new OuterClass();
        InnerClass innerClass = outerClass.new InnerClass();
        innerClass.display();
    }

}
-------
结果显示
InnerClass name = 张三  age = 10 count = 1
OutClass name = 李四  age = 11 count = 1
```

虽然成员内部类可以无条件地访问外部类的成员，但是外部类想要访问内部类的成员，就必须要创建内部类的对象，才能访问内部类的成员和方法。

``` stylus
public class OuterClass {
    private String name = "李四";
    private int age = 11;
    private static int count = 1;

   public OuterClass() {
        getInnerClass().display();
   }

   public InnerClass getInnerClass(){
       return new InnerClass();
   }

    class InnerClass {
        private String name;
        private int age;

        public InnerClass() {
            name = "张三";
            age = 10;
        }

        public void display() {
            System.out.println("InnerClass" + " name = " + name + "  age = " + age + " count = " + count);
            System.out.println("OutClass" + " name = " + OuterClass.this.name + "  age = " + OuterClass.this.age + " count = " + count);
        }
    }

    public static void main(String[] args) {
        OuterClass outerClass = new OuterClass();
    }

}
-----
结果
InnerClass name = 张三  age = 10 count = 1
OutClass name = 李四  age = 11 count = 1
```

可以看见上方的代码中，在外部类中创建了内部类的实例后，才能调用了内部类的display() 方法。

 **小结**
成员内部类是依附外部类存在的，也就是说，如果要创建成员内部类的对象，前提是必须存在一个外部类对象。创建成员内部类的方式有两种。

``` stylus
public static void main(String[] args) {
        OuterClass outerClass = new OuterClass();
        //第一种方法
        OuterClass.InnerClass innerClass = outerClass.new InnerClass();
        //第二种方法，要在外部类中先创建了 InnerClass的对象
        OuterClass.InnerClass innerClass1 = outerClass.getInnerClass();
    }
```
成员内部类也可以用有private，protected，public以及default访问权限。它的效果和类内成员变量和成员方法的效果一样。

#### 局部内部类
局部内部类是定义在一个方法或者一个作用域里面的类，它和成员内部类的区别在于局部内部类的访问仅限于方法内或者该作用域内。
**注意**
局部内部类就像是方法里面的一个局部变量一样，是不能有public，protected,private以及static 修饰的
**使用意图**
主要应用于解决比较复杂的问题，想创建一个类来辅助我们的解决方案，又不希望这个类是公共可用的，所以就产生了局部内部类。

**方法中的内部类**
``` stylus
public class People {

    public People getWoman() {
        class Woman extends People {
            int age = 10;

            @Override
            public String toString() {
                return "年龄" + age;
            }
        }
        return new Woman();
    }

    public static void main(String[] args) {
        People people = new People();
        System.out.println(people.getWoman());
    }
}
-------
结果
年龄10
```
**定义在作用域**

``` stylus
public class Parcel {

    private void internalTracking(boolean b) {
        if (b) {
            class TrackingSlip{
                private String id;

                TrackingSlip(String s) {
                    id = s;
                }

                String getId(){
                    return  id;
                }
            }

            TrackingSlip trackingSlip = new TrackingSlip("hehe");
            System.out.println(trackingSlip.getId());
        }
    }

    public static void main(String[] args) {
        Parcel parcel = new Parcel();
        parcel.internalTracking(true);
    }
}
----
结果
hehe
```
#### 匿名内部类
匿名内部类也就是没有名字的内部类
正是因为没有名字，所以匿名内部类只能使用一次，他通常用来简化代码编写

**不使用匿名内部类来实现抽象方法**

``` stylus
abstract  class Person{
    abstract  void eat();
}

class Child extends  Person{

    @Override
    void eat() {
        System.out.println("eat something");
    }
}
 public static void main(String[] args) {
        Person person = new Child();
        person.eat();
    }
-----
结果
eat something
```
从上面可以看到，为了实现抽象类Person，我们特地创建了一个Child类来继承，并使用它。
然而Child类只使用了一次，为了使用Person这个抽象类特地编写一个Child类就显得很麻烦和多余了。

所以这里我们可以引用到匿名内部类。
**匿名内部类的基本使用**

``` stylus
public class Demon {

    public static void main(String[] args) {
        Person person = new Person() {
            @Override
            void eat() {
                System.out.println("eat something");
            }
        };
        person.eat();
    }
}


abstract  class Person{
    abstract  void eat();
}
-----
结果
eat something
```
可以看到，我们直接将抽象类Person中的方法在大括号中实现了，这样可以省略一个类的书写。

**在接口上使用匿名内部类**

``` stylus
public class Demon {

    public static void main(String[] args) {
        Person person = new Person() {
            @Override
            public void eat() {
                System.out.println("eat something");
            }
        };
        person.eat();
    }
}


interface Person {
    void eat();
}

-----
运行结果
eat something
```
从这些例子中我们可以看出一个类是抽象的或者是一个接口，下面是多线程的实例

``` stylus
 public static void main(String[] args) {

        Thread t = new Thread() {
            @Override
            public void run() {
                for (int i = 0; i <= 5; i++) {
                    System.out.println(i + " ");
                }
            }
        };
        t.start();
    }
```

Runnable接口实现内部类

``` stylus
 public static void main(String[] args) {

        Runnable runnable = new Runnable() {
            @Override
            public void run() {
                for (int i = 0; i <= 5; i++) {
                    System.out.println(i + " ");
                }
            }
        };
        Thread thread = new Thread(runnable);
        thread.start();
    }
```
**注意**
当所在的方法中的形参被内部类里面使用的时候，该形参必须要为final

这涉及到了生命周期的问题。
局部变量的生命周期和局部内部类的生命周期是不一致的。

设方法 f() 被调用，他的调用栈中生成了变量i，此时产生了一个局部内部类对象inner_object，他访问了该局部变量i。当方法 f() 运行结束后，局部变量i就死亡了，不存在了。但局部内部类对象inner_object还可能一直存在。（只能没有人再引用该对象的时候，它才死亡）他，它不会随着f()方法的结束而死亡的。这时，出现了一个问题就是，局部内部类要访问的那个变量i已经不存在了。

面对这样的问题要如何解决呢？
当变量是final时，通过将final局部变量“复制”一份，复制品直接作为局部内部类中的数据成员，这样当局部内部类访问局部变量时，其实真正访问的是这个局部变量的”复制品“（这个复制品就代表了那个局部变量）。因此当运行栈中的真正的局部变量死亡时，局部内部类对象仍然可以访问局部变量，给人的感觉就是局部变量的“生命周期”延长了。

还值得注意的一点是，对于基本数据类型是将值复制一份，对于引用类型（对象），其复制品与原始引用变量是一样的，永远指向同一个对象。

#### 静态内部类 
静态内部类也是定义在另一个类里面的类，只不过在类前面多了一个关键字static。静态内部类是**不需要依赖于外部类**的，这点和类的静态成员属性有点类似。前面的几个内部类都是依赖于外部类的。需要创建了外部类以后才能创建内部类。

既然拥有静态成员属性，那么静态内部类是**不能使用外部类的非static成员变量或者方法**。因为没有外部类对象的情况下，也是可以创建静态内部类的对象。

如果允许访问外部类的非static成员就会产生矛盾，因为外部类的非static成员必须依附于具体的对象。

``` stylus
public class OuterClass {
    public OuterClass() {
    }
    static class InnerClass {
    }
}

public static void main(String[] args) {
        OuterClass.InnerClass innerClass = new OuterClass.InnerClass();
    }
```

主要到了静态内部类中创建内部类的方式是这样的

``` stylus
OuterClass.InnerClass innerClass = new OuterClass.InnerClass();
```
而成员内部类创建内部类的方式是

``` stylus
OuterClass outerClass = new OuterClass();
InnerClass innerClass = outerClass.new InnerClass();
```

经过对比可以明确的看到，静态内部类是完全不依赖于 外部类的。

静态内部类和成员内部类的各自的优势为
- 成员内部类可以自由地使用外部类的所有变量和方法
- 静态内部类不依赖于外部类，不使用外部类的非静态的变量和方法，是为了更方便地管理类结构。同时使用static还能够提高效率。



[Java内部类详解][1]

[java提高篇——详解内部类][2]

[匿名内部类使用外面的类为什么要用final类型][3]


  [1]: https://www.cnblogs.com/dolphin0520/p/3811445.html
  [2]: https://www.cnblogs.com/chenssy/p/3388487.html
  [3]: https://blog.csdn.net/hejjunlin/article/details/38326133