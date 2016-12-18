# Java Dosya Islemleri

 Java Dosya islemleri  giris/cikis islemleri olarak niteledigimiz bir olay olup, bir dosyadan verileri okumak veya bir dosyaya verileri yazmak icin kullanilir.
 Giris cikis islemlerini java'da gerceklestirmek icin **java.io** paketini projemize eklememiz gerekiyor. 
 > `import java.io.*;`

 Java'da veri aktarim islemleri, **karakter bazli** ve **byte bazli** olarak ikiye ayrilir.Karakter bazli aktarim islemi,verileri karakterler halinde ulastirir ilgili yere **unicode**_(diger alfabeleri destekleme)_ destegi vardir. Byte bazli aktarim isleminde ise karakter topluluklari halinde aktarim yapilir. Bu yontem karakter tabanliya gore performans orani daha yuksektir.
 Karakter tabanli veri iletimi **Writer** ve **Reader **siniflari ile yapilir. Bu siniflarda kendi icinde siniflara ayrilirlar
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

 Ornek olarak :
  import java.io.FileReader;
  import java.io.FileWriter; 
 
   private FileReader fileReader = null; 
   private FileWriter fileWriter = null; 

   fileWriter = new FileWriter(file); 
   for(char character : dat) 
     fileWriter.write(character); 
   fileWriter.close();
 
 Burda fileWriter ile karakter karakter yazdırdık dosyamıza burda dat char dizisi türünde bir degişken  burda **int **tipinde verebiliyoruz aslinda doğru kullanim o şekildedir. **a **yazilicaksa a'nin asci karşılıgını verirsek bunu o degerin karsılık geldiği karakteri dosyaya yazar. Bizim burda direk olarak karakter verebiliyoruz.

 