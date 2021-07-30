- [Конструкторы (спецификация языка)](https://docs.oracle.com/javase/specs/jls/se7/html/jls-12.html#jls-12.5)

1. У всех классов есть `конструктор по умолчанию` (он создаётся как конструктор без параметров). 
2. При инициализации другого конструктора (`без параметров` или `с параметрами`) конструктор по умолчанию не создаётся.
3. Вызов любого конструктора (`без параметров` или `с параметрами` или `по умолчанию`) из класса потомка автоматически добавляет к нему вызов super() (без параметров).
4. Выполнение констректоров происходит рекурсивно. То есть потомок вызывает предка и вначале инициализируется предок, а после него потомок

**Пример**: вызов конструктора по умолчанию. 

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

Пример: вызов конструктора суперкласса без параметров.

Вызывается конструктор суперкласса с параметром, к которому неявно добавляется `super()`. После чего происходит вызов конструктора суперкласса `без параметров`.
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

