- [Конструкторы (спецификация языка)](https://docs.oracle.com/javase/specs/jls/se7/html/jls-12.html#jls-12.5)

1. У всех классов есть `конструктор по умолчанию` (он создаётся как конструктор без параметров). 
2. При инициализации другого конструктора (`без параметров` или `с параметрами`) конструктор по умолчанию не создаётся.
3. Вызов любого конструктора (`без параметров` или `с параметрами` или `по умолчанию`) из класса потомка автоматически добавляет к нему вызов `super()` (без параметров). Выражение `super()` не добавляется если это вызов конструктора у класса Object.
4. Вызов конструкторов происходит рекурсивно. То есть потомок вызывает предка и вначале инициализируется предок, а после него потомок
5. Конструкторы не наследуются.

Вызов конструктора по умолчанию
---
В классе SecondClass вызывается `конструктор по умолчанию`. Который в свою очередь вызывает конструктор суперкласса MyConstruct. 
## 

**MyConstruct.java**
```java
public class MyConstruct  {
    public static void main(String[] args) {
        SecondClass test = new SecondClass();
    }
}
```

**SecondClass.java**
```java
public class SecondClass extends FirstClass {
    // неявно создаётся
    // public SecondClass(){
    //     super()
    // }

}
```

**FirstClass.java**
```java
public class FirstClass {
    public FirstClass() {
        System.out.println("Вызван FirstClass");
    }
}
```
**Вывод в console**
```console
Вызван FirstClass
```

Изменим SecondClass добавив в него конструктор.

```java
public class SecondClass extends FirstClass {
    public SecondClass() {
        System.out.println("Вызван SecondClass");
    }
}
```

**console**
```console
Вызван FirstClass
Вызван SecondClass
```



Вызов конструктора суперкласса без параметров
---
Вызывается конструктор подкласса `SecondClass` с параметром, к которому неявно добавляется `super()`. После чего происходит вызов конструктора суперкласса `без параметров`.
##

**MyConstruct.java**
```java
public class MyConstruct {
    public static void main(String[] args) {
        SecondClass test = new SecondClass(1);
    }
}
```

**SecondClass.java**
```java
public class SecondClass extends FirstClass {
    public SecondClass(int a) {
//      неявно создаётся
//      public SecondClass(){
//          super()
//      }
        System.out.println("Вызван SecondClass: " + a);
    }
}
```

**FirstClass.java**
```java
public class FirstClass {
    public FirstClass() {
        System.out.println("Вызван FirstClass");
    }
    public FirstClass(int a) {
        System.out.println("Вызван FirstClass: " + a);
    }
}
```

**console**
```console
Вызван FirstClass
Вызван SecondClass: 1
```



Вызов конструктора текущего класса с параметром
---
Вызываем конструктор без параметров класса SecondClass, который вызывает конструктор этого же класса с параметром (используя this(2)). Конструктор с параметром неявно вызывает конструктор суперкласса, а затем выполняется сам. После чего выполняется конструктор без параметров класса SecondClass.
##

**MyConstruct.java**
```java
public class MyConstruct {
    public static void main(String[] args) {
        new SecondClass();
    }
}
```

**SecondClass.java**
```java
public class SecondClass extends FirstClass {
    public SecondClass() {
        this(2);
        System.out.println("Вызван SecondClass");
    }

    public SecondClass(int a) {
        System.out.println("Вызван SecondClass: " + a);
    }
}
```

**FirstClass.java**
```java
public class FirstClass {
    public FirstClass() {
        System.out.println("Вызван FirstClass");
    }
    public FirstClass(int a) {
//      неявно создаётся
//      public SecondClass(){
//          super()
//      }
        System.out.println("Вызван FirstClass: " + a);
    }
}
```

**console**
```console
Вызван FirstClass
Вызван SecondClass: 2
Вызван SecondClass
```



```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```


```
new Foo();
```

Это создает новый объект, выделяя память и вызывая конструктор.