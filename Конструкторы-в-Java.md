https://docs.oracle.com/javase/specs/jls/se7/html/jls-12.html#jls-12.5

Перед тем как будет возвращена ссылка на созданный объект, конструктор указанный при вызове нового объекта обрабатывается следующим образом:

параметры – переменные  в круглых скобках при объявлении метода. 
Аргументы – переменные передающиеся в метод при его вызове.

1. При вызове конструктора его аргументы передаются в параметры конструктора расположенного в классе.
```java
MyObject(12, "test"); -> public MyObject(int a, String b);

```
2. Если конструктор явно вызывает другой конструктор этого же класса (используя `this()`), тогда обрабатывается вызов конструктора рекурсивно. Переходим к шагу 5.

3. Если конструктор явно не вызывает конструктор этого же класса (используя `this()`) и если это конструктор не класса Object, то этот конструктор начнется с явного или неявного вызова конструктора суперкласса (используя `super()`). Рекурсивно обрабатывается вызов суперкласса. Переходим к шагу 4.

4. Инициализация полей экземпляра. Переходим к шагу 5.

5. Выполните остальную часть тела этого конструктора.

```java 
    public Adult(String surName, String givenName, String patronymic, LocalDate dateOfBirth) {
        super(surName, givenName, patronymic, dateOfBirth);
    }
```


You can use the diff language tag to generate some colored text:

```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```


Пример:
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