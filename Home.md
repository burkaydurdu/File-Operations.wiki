# Java Dosya İşlemleri

 Java Dosya işlemleri  giriş/cıkış işlemleri olarak nitelediğimiz bir olay olup, bir dosyadan verileri okumak veya bir dosyaya verileri yazmak için kullanılır.
 Giriş cıkış işlemlerini java'da gerçekleştirmek için **java.io** paketini projemize eklememiz gerekiyor. 
 > `import java.io.*;`

 Java'da veri aktarım işlemleri, **karakter bazlı** ve **byte bazlı** olarak ikiye ayrilir.Karakter bazli aktarim islemi,verileri karakterler halinde ulaştırır ilgili yere **unicode**_(diğer alfabeleri destekleme)_ desteği vardır. Byte bazli aktarim isleminde ise karakter topluluklari halinde aktarim yapilir. Bu yontem karakter tabanliya gore performans oranı daha yuksektir.
 Karakter tabanlı verı ıletimi **Writer** ve **Reader** sınıfları ile yapılır. Bu sınıflarda kendi içinde sınıflara ayrılırlar.
> Reader:
> *  InputStreamReader
> *  BufferedReader
> *  FileReader
> *  FilterReader
> *  StringReader

> Writer:
> * OutputStreamWriter
> *  BufferedWriter
> *  FileWriter
> *  FilterWriter
> *  StringWriter
> *  PrintWriter

 Örnek olarak :

   `import java.io.FileReader;   `  
   `import java.io.FileWriter; `  
 
   `private FileReader fileReader = null; `  
   `private FileWriter fileWriter = null; `  

   `fileWriter = new FileWriter(file); `  
   `for(char character : dat) `  
   `fileWriter.write(character); `  
   `fileWriter.close();`  
 

 Burda **fileWriter** ile karakter karakter yazdırdık dosyamıza burda _dat_ char dizisi türünde bir degişken  burda **int** tipinde verebiliyoruz aslinda doğru kullanim o şekildedir. **A** yazilicaksa a'nin asci karşılıgını verirsek bunu o degerin karsılık geldiği karakteri dosyaya yazar. Bizim burda yaptığımız şey, asci değeri vermedik, karakter karşılığını yazdık.



 