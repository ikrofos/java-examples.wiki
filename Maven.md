- [Введение](https://www.youtube.com/watch?v=c2sBG5emv1o)
- [Использование JAVA_HOME для JDK](https://roufid.com/no-compiler-is-provided-in-this-environment/)
- [Source option 5 is no longer supported. Use 6 or later](https://github.com/jflex-de/jflex/issues/400)



https://proselyte.net/tutorials/maven/introduction/


Ниже указаны значения по умолчанию для исходного кода проекта и других модулей.

| - | - |
| --- | --- |
Исходный код | /src/main/java |
Ресурсы | /src/main/resources |
Тесты | /src/test |
Дистрибутив JAR | /target |
Скомпилированный байт-код | /target/classes |


POM (Project Object Model) является базовым модулем Maven. Это специальный XML-файл, который всегда хранится в базовой директории проекта и называется pom.xml.

Файл POM содержит информацию о проекте и различных деталях конфигурации, которые используются Maven для создания проекта.

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
   xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
   http://maven.apache.org/xsd/maven-4.0.0.xsd">
   <modelVersion>4.0.0</modelVersion>

   <groupId>com.companyname.project-group</groupId>
   <artifactId>project</artifactId>
   <version>1.0</version>
 
</project>
```