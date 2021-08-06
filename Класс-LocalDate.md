[**LocalDate (java 8)**](https://docs.oracle.com/javase/8/docs/api/java/time/LocalDate.html) из пакета **java.time** - предназначен для вывода дат без часового пояса в календарной системе [**ISO-8601**](https://ru.wikipedia.org/wiki/ISO_8601), например 2007-12-03.


```public int getDayOfMonth()``` - получает день месяца (с 1 по 31).

```public DayOfWeek getDayOfWeek()``` - получает день недели в виде перечисления [DayOfWeek  ](https://docs.oracle.com/javase/8/docs/api/java/time/DayOfWeek.html).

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

```console
Год: 2021
Месяц: 8 (AUGUST)
День: 6 (FRIDAY)
```