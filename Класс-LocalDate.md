[**LocalDate (java 8)**](https://docs.oracle.com/javase/8/docs/api/java/time/LocalDate.html) из пакета **java.time** - предназначен для вывода дат без часового пояса в календарной системе [**ISO-8601**](https://ru.wikipedia.org/wiki/ISO_8601), например 2007-12-03.


```public int getDayOfMonth()``` - получает день месяца (с 1 по 31).

```public DayOfWeek getDayOfWeek()``` - получает день недели в виде перечисления [DayOfWeek  ](https://docs.oracle.com/javase/8/docs/api/java/time/DayOfWeek.html).

```static LocalDate of(int year, int month, int dayOfMonth)``` - получает экземпляр LocalDate из кода, месяца и дня недели.

```public static LocalDate parse(CharSequence text)``` - получает экземпляр LocalDate из текстовой строки в формате 2007-12-03.


```java
import java.time.LocalDate;

public class TestLocalDate {
    public static void main(String[] args) {
        LocalDate date = LocalDate.now();
        System.out.println("Год: " + date.getYear());
        System.out.println("Месяц: " + date.getMonthValue() + " (" + date.getMonth()+ ")");
        System.out.println("День: " + date.getDayOfMonth() + " (" + date.getDayOfWeek()+ ")");
    }
}
```
Вывод в консоль:
```console
Год: 2021
Месяц: 8 (AUGUST)
День: 6 (FRIDAY)
```

Пример использования LocalDate.parse();
---
```java
import java.time.LocalDate;

public class TestLocalDate {
    public static void main(String[] args) {
        LocalDate date = LocalDate.parse("2120-12-03");
        System.out.println("Год: " + date.getYear());
        System.out.println("Месяц: " + date.getMonthValue() + " (" + date.getMonth()+ ")");
        System.out.println("День: " + date.getDayOfMonth() + " (" + date.getDayOfWeek()+ ")");
    }
}
```
Вывод в консоль:
```console
Год: 2120
Месяц: 12 (DECEMBER)
День: 3 (TUESDAY)
```
Пример использования LocalDate.parse(); с верным форматом ISO-8601
---
Задавать дату необходимо в формате ISO-8601
```java
import java.time.LocalDate;

public class TestLocalDate {
    public static void main(String[] args) {
        LocalDate date = LocalDate.parse("0120-12-03");
        System.out.println("Год: " + date.getYear());
        System.out.println("Месяц: " + date.getMonthValue() + " (" + date.getMonth()+ ")");
        System.out.println("День: " + date.getDayOfMonth() + " (" + date.getDayOfWeek()+ ")");
    }
}
```
Вывод в консоль:
```console
Год: 120
Месяц: 12 (DECEMBER)
День: 3 (TUESDAY)
```

Если изменить задание даты на ```120-12-03``` в ```LocalDate date = LocalDate.parse("120-12-03");``` то получим исключение
```console
Exception in thread "main" java.time.format.DateTimeParseException: Text '120-12-03' could not be parsed at index 0
```