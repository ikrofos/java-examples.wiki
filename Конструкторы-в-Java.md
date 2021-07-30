- [Конструкторы (спецификация языка)](https://docs.oracle.com/javase/specs/jls/se7/html/jls-12.html#jls-12.5)

У всех классов есть `конструктор по умолчанию` (он создаётся как конструктор без параметров). 
При инициализации другого конструктора (`без параметров` или `с параметрами`) конструктор по умолчанию не создаётся.
Вызов любого конструктора (`без параметров` или `с параметрами`) из класса потомка автоматически добавляет к нему вызов super() (без параметров).

Пример: вызов конструктора по умолчанию
---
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

Пример: вызывается кон
```java
public class MyConstruct {
    public static void main(String[] args) {
        SecondClass test = new SecondClass(1);
    }
}
```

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

```java
public class SecondClass extends FirstClass {
//    public SecondClass() {
//        this(2);
//        System.out.println("Вызван SecondClass");
//    }

    public SecondClass(int a) {
        System.out.println("Вызван SecondClass: " + a);
    }
}
```
**console**
```console
Вызван FirstClass
Вызван SecondClass: 1
```

```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```




Вызываем конструктора класса SecondClass (SecondClass унаследован от FirstClass). У SecondClass создаётся конструктор по умолчанию. А затем неявно вызывает конструктор суперкласса (пункт 3). Выполняется вызов конструктора суперкласса, а затем и вызвавшего класса.

**Вывод в console**
```console
Вызван FirstClass
```

Изменим SecondClass добавив в него конструктор
```java
public class SecondClass extends FirstClass {
    public SecondClass() {
        System.out.println("Вызван SecondClass");
    }
}
```
Вызывается конструктор класса без параметров

```console
Вызван FirstClass
Вызван SecondClass
```

