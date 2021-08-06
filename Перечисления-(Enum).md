В класса [Enum (java 8)](https://docs.oracle.com/javase/8/docs/api/java/lang/Enum.html) есть метод [toString](https://docs.oracle.com/javase/8/docs/api/java/lang/Enum.html#toString--)

```java 
public String toString()
```
Возвращает имя константы в перечислении

Примеры
---

Структура файлов
```console
enum_type
├─ EnumType.java 
└─ Language.java 
```

Вывод всех перечислений
```java 
package enum_type;

enum Language {
    JAVA,
    PHP,
    C,
    JavaScript
}
```

```java 
package enum_type;

public class EnumType {
    public static void main(String[] args) {

        for (Language language : Language.values()) {
            System.out.println(language);
        }
    }
}
```

```console
JAVA
PHP
C
JavaScript
```

---
Вывод одного элемента перечисления
```java 
package enum_type;

public class EnumType {
    public static void main(String[] args) {
        System.out.println(Language.JAVA);
    }
}
```

```console
JAVA
```

[Сноска 1](https://www.inf.unibz.it/~calvanese/teaching/06-07-ip/lecture-notes/uni03/node44.html) - Методы print() и println() вызывают для параметра типа Object метод toString(), а затем распечатывают полученную строку.

