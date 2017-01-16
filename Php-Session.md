# PHP Session

Üye girişleri gibi kullanıcıyı hatırlamaya yönelik bilgilerin geçici olarak saklamaya yarayan bir yapıdır ve alışveriş sepeti uygulamalarında  kullandığımız  **Session** yapısının calışma pirensibini anlatacağım. Bu yapı Tarayacı kapanana kadar bize  local bir değişkenmiş gibi erişme kolaylığı sunuyor. Bu yapı aslında Tarayıcıda tutulmuyor, sunucu üzerinde tutuluyor. Guvenlik açısından hashlenerek sunuluyor. Kısaca vereceğimiz bilgi bu şekilde, şimdi Nasıl oluşturulur bunu inceleyelim.

```
 <?php
  session_start();
  $_SESSION["degisken_adı"]="veri";
```

  Bu şekilde öncelikle  **session_start** ile session başlatıyoruz, sonra sessıon'u olusturuyoruz.

  ```
<?php
  session_start();
  $veri = $_SESSION["degisken_adı"];
```
  Session okumak icin bu yolu izliyoruz.

```
  <?php
    session_start();
    if(isset($_SESSION["degisken_adı"])){}
```
  Session tanımlımı değilmi diye test etmek istiyorsak **isset**  kullanabiliriz. Bu fonksiyon bize `true` yada `false` geri döndürür.
```
  <?php
    session_start();
    unset($_SESSION["degisken_adı"]);
    unset($_SESSION["degisken_adı"],$_SESSION["degisken_adı"]);
  ```
  Burada `unset` fonksiyonu sayesinde tanımlı sessıonları sılebılıyoruz, hem çoklu hemde tek olarak.
```
  <?php
    session_start();
    session_destroy();
  ```
  `session_destroy` sayesinde oluşturulan bütün sessionları silebiliyoruz.
