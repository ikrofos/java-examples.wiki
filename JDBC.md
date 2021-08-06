1. Создаём соединение
2. Создаём выражение
3. Выполняем запрос


```java
import java.sql.*;

public class Application {
    public static void main(String[] args) {
        String url = "jdbc:postgresql://localhost:5432/db_name";
        String login = "postgres";
        String password = "postgres";
        try (Connection connection = DriverManager.getConnection(url, login, password)) {
            Statement statement = connection.createStatement();
            ResultSet resultSet = statement.executeQuery("SELECT * FROM jc_street WHERE street_code > 2");

            while (resultSet.next()) {
                System.out.println(resultSet.getInt(1) + " - " + resultSet.getString(2));

            }
        } catch (SQLException e) {
            System.out.println(e.getMessage());
        }
    }
}
```