[url](https://metanit.com/java/tutorial/7.3.php)

Их различие состоит в том, что класс **StringBuffer** синхронизированный и **потокобезопасный**. То есть класс **StringBuffer** удобнее использовать в многопоточных приложениях, где объект данного класса может меняться в различных потоках. Если же речь о многопоточных приложениях не идет, то лучше использовать класс **StringBuilder**, который **не потокобезопасный**, но при этом работает быстрее, чем StringBuffer в однопоточных приложениях.


<p align="center">
  <img src="https://raw.githubusercontent.com/ikrofos/java-examples/main/src/Overview.png" width="100%">
</p>

http://www.seostella.com/ru/article/2012/02/05/formatirovanie-daty-v-java.html