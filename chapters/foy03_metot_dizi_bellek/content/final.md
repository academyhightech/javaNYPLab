---
title: "Föy 3: Metotlar, Diziler ve Bellek Modeli"
subtitle: "Java ile Nesneye Yönelik Programlama — Laboratuvar Kitabı"
author: "Prof. Dr. İsmail KIRBAŞ"
date: "2027"
lang: tr-TR
documentclass: report
toc: true
toc-depth: 3
numbersections: true
project-alias: java-ile-nesneye-yonelik-programlama-lab
chapter-alias: foy03_metot_dizi_bellek
chapter_id: foy03_metot_dizi_bellek
chapter_type: core
automation_profile: academic_technical_book_v1
numbering: auto
qr_policy: none
companion-chapter: ch03_metot_dizi_bellek
---

# Föy 3: Metotlar, Diziler ve Bellek Modeli

## Bu föyde

Bölüm 3'ü okuduktan sonra bu isteğe bağlı föyü kendi başınıza 60–90 dakikada tamamlayabilirsiniz. Föyde not verilmez ve öğretim elemanı beklenmez. Her deneyde önce sonucu kâğıda yazın, sonra programı çalıştırıp tahmininizle karşılaştırın. Bütün çözümler föyün sonundaki `## Çözümler` bölümündedir. Bir tahmin yanlış çıktığında yalnızca sonucu düzeltmekle yetinmeyin; hangi değişkenin hangi diziyi gösterdiğini ya da hangi bildirimin seçildiğini nerede yanlış izlediğinizi not edin.

- Aşırı yüklenmiş bir çağrının hangi bildirime bağlandığını argüman türlerinden çıkaracaksınız.
- Bir metot çağrısının öncesi ve sonrası için yığıt ve öbek şeması çizeceksiniz.
- Düzensiz bir dizide yanlış döngü sınırından doğan hatayı bulup düzelteceksiniz.
- Katalog araması ve kredi raporunu aynı veri kümesi üzerinde adım adım kuracaksınız.

**Bölüm Kod Deposu:** Bu föydeki Java programlarının ve çözümlerinin tamamına GitHub üzerinden erişebilirsiniz: [javaNYPKodlar — Föy 3](https://github.com/bmdersleri/javaNYPKodlar/tree/main/lab/foy03_metot_dizi_bellek)

![Kod sayfası QR](assets/foy03_metot_dizi_bellek_qr_sayfa.png){width=2cm}

## Hazırlık

`java -version` komutunu çalıştırın ve ana sürümün 25 olduğunu doğrulayın. Kurulumda bir sorun varsa Bölüm 1'e dönün. Föy için bir çalışma klasörü açın ve her programı kendi alt klasörüne, `public class` adıyla aynı adlı bir dosyaya UTF-8 olarak kaydedin. Tek dosyalı programları derleme adımı olmadan `java Dosya.java` biçiminde çalıştırabilirsiniz. Föydeki hiçbir program klavyeden girdi beklemez; girdi gereken yerlerde `Scanner` sabit bir metinden okur. Tahminlerinizi dosya adlarıyla eşleştirirseniz sonraki denemelerde doğru çıktıyla karşılaştırmanız kolaylaşır.

## Görev 1: Kodu oku, çıktıyı tahmin et

**Temel düzey · 15 dk.**

Aşağıdaki dört programın çıktıları burada verilmez. Her program için önce beklediğiniz satırları yazın, sonra çalıştırın ve `## Çözümler` bölümündeki aynı adlı çıktıyla karşılaştırın.

### A. Hangi `sinirTuru` çalışır?

Bölüm 3'teki `sinirTuru(long)` ve `sinirTuru(double)` bildirimlerine bir `sinirTuru(int)` eklenmiştir. Beş çağrının her biri için önce argümanın türünü yazın: `24`, `24L`, `24.0`, `short` türündeki bir değişken ve bir `char` sabiti. Sonra o tür için tam eşleşen bir bildirim olup olmadığına, yoksa hangi genişletmenin uygulanabileceğine karar verin. Karıştırdığınız satırlar için Bölüm 3, Şekil 3.1'e dönün.

<!-- CODE_META
code_id: ch03_metot_dizi_bellek_lab_code_001
file: CagriSecimi.java
validation_mode: runnable
language: java
-->
```java
public class CagriSecimi {
    static String sinirTuru(int sinir) {
        return "int sürümü: " + sinir;
    }

    static String sinirTuru(long sinir) {
        return "long sürümü: " + sinir;
    }

    static String sinirTuru(double sinir) {
        return "double sürümü: " + sinir;
    }

    public static void main(String[] args) {
        short kisa = 18;
        System.out.println(sinirTuru(24));
        System.out.println(sinirTuru(24L));
        System.out.println(sinirTuru(24.0));
        System.out.println(sinirTuru(kisa));
        System.out.println(sinirTuru('A'));
    }
}
```

Programı çalıştırdıktan sonra `sinirTuru(int)` bildirimini silin ve yeniden tahmin edin. Hangi çağrıların davranışı değişir, hangileri aynı bildirime bağlanmaya devam eder? `char` sabitinin sayıya dönüşmesi sizi şaşırttıysa bunun bir genişletme olduğunu ve ekrandaki harfle ilgisi olmadığını not edin.

### B. Çerçeveyi çiz

Çağıranda `int kredi = 4` ve `int[] krediler = {4, 6}` vardır. `rapor` değişkeni aynı diziye ikinci bir erişim yoludur. Metot önce `sayi = 9` ve `dizi[0] = 9` işlemlerini yapar, ardından `dizi = new int[] {1}` atamasını gerçekleştirir. Kodu çalıştırmadan önce çağrı anı, ilk iki atamanın sonu ve son atamanın sonu için üç küçük şema çizin. Her şemada `main` ve `degistir` çerçevelerini ayrı kutular, öbekteki dizileri de ayrı kutular olarak gösterin. Bölüm 3, Şekil 3.3'teki panel düzeni size örnek olabilir.

<!-- CODE_META
code_id: ch03_metot_dizi_bellek_lab_code_002
file: CerceveCiz.java
validation_mode: runnable
language: java
-->
```java
import java.util.Arrays;

public class CerceveCiz {
    static void degistir(int sayi, int[] dizi) {
        sayi = 9;
        dizi[0] = 9;
        dizi = new int[] {1};
        System.out.println("Metot sonunda: " + sayi + " " + Arrays.toString(dizi));
    }

    public static void main(String[] args) {
        int kredi = 4;
        int[] krediler = {4, 6};
        int[] rapor = krediler;
        degistir(kredi, krediler);
        System.out.println("kredi: " + kredi);
        System.out.println("krediler: " + Arrays.toString(krediler));
        System.out.println("rapor: " + Arrays.toString(rapor));
        System.out.println("Aynı dizi: " + (rapor == krediler));
    }
}
```

Şemanızda `rapor` değişkenini unuttuysanız üçüncü çıktı satırını yanlış tahmin etmiş olabilirsiniz. İkinci denemede `int[] rapor = krediler;` satırını `int[] rapor = Arrays.copyOf(krediler, krediler.length);` ile değiştirin. Hangi iki satır değişir? Bu deney, takma ad ile kopya arasındaki farkı tek bir satır üzerinden görmenizi sağlar.

### C. İkili aramayı yorumla

Katalogdaki ilk üç kod ayrı bir arama dizisine alınır ve bu kopya sıralanır. Önce sıralı kopyayı kâğıda yazın. Sonra üç arama için dönen değeri hesaplayın: bulunan bir kod, bütün kodlardan sonra gelen `ZZZ100` ve bütün kodlardan önce gelen `AAA100`. Bulunamayan kodlar için `-(eklemeNoktasi) - 1` kuralını kullanın. Son satırda katalog dizisinin sırasının değişip değişmediğini de tahmin edin.

<!-- CODE_META
code_id: ch03_metot_dizi_bellek_lab_code_003
file: IkiliAramaYorumu.java
validation_mode: runnable
language: java
-->
```java
import java.util.Arrays;

public class IkiliAramaYorumu {
    public static void main(String[] args) {
        String[] katalog = {"MAT201", "BLM204", "BLM202", "FIZ201"};
        String[] arama = Arrays.copyOfRange(katalog, 0, 3);
        Arrays.sort(arama);

        int ilk = Arrays.binarySearch(arama, "BLM202");
        int son = Arrays.binarySearch(arama, "ZZZ100");
        int bas = Arrays.binarySearch(arama, "AAA100");
        System.out.println("Arama dizisi: " + Arrays.toString(arama));
        System.out.println("BLM202: " + ilk);
        System.out.println("ZZZ100: " + son + ", ekleme noktası " + (-son - 1));
        System.out.println("AAA100: " + bas + ", ekleme noktası " + (-bas - 1));
        System.out.println("Katalog: " + Arrays.toString(katalog));
    }
}
```

Çalıştırdıktan sonra `ZZZ100` için bulunan ekleme noktasını arama dizisinin uzunluğuyla karşılaştırın. `AAA100` sonucunun neden `-1` olduğunu ve bunun “0 indisinde bulundu” sonucundan nasıl ayrıldığını bir cümleyle yazın.

Son olarak `Arrays.sort(arama);` satırını geçici olarak kaldırın ve aynı üç aramayı yeniden çalıştırın. Sıralanmamış dizide API geçerli bir sonuç taahhüt etmez; bir kodun bazı denemelerde bulunması bu kullanımı doğru yapmaz. Gözlediğiniz sonucu not edin, sonra satırı geri koyun. Bu deneyin amacı bir hata yakalamak değil, ikili aramanın önkoşulunun neden kodda açıkça görünmesi gerektiğini fark etmektir.

### D. `Scanner` konumunu izle

Girdi metninin ilk satırı `4` ve ardından iki boşluktan oluşur. İkinci satır tamamen boştur, üçüncü satırda ders kodu vardır. `nextInt()` sayıyı okuduktan sonra üç `nextLine()` çağrısının her birinin hangi metni döndüreceğini köşeli parantezler içinde yazın. Boşlukları görünür kılmak için kâğıtta her boşluğu bir nokta ile işaretleyebilirsiniz.

<!-- CODE_META
code_id: ch03_metot_dizi_bellek_lab_code_004
file: ScannerKonumu.java
validation_mode: runnable
language: java
-->
```java
import java.util.Scanner;

public class ScannerKonumu {
    public static void main(String[] args) {
        try (Scanner girdi = new Scanner("4  \n\nBLM204\n")) {
            int kredi = girdi.nextInt();
            String birinci = girdi.nextLine();
            String ikinci = girdi.nextLine();
            String ucuncu = girdi.nextLine();
            System.out.println("Kredi: " + kredi);
            System.out.println("Birinci: [" + birinci + "] uzunluk " + birinci.length());
            System.out.println("İkinci: [" + ikinci + "] boş mu " + ikinci.isEmpty());
            System.out.println("Üçüncü: [" + ucuncu + "]");
            System.out.println("Başka satır var mı: " + girdi.hasNextLine());
        }
    }
}
```

Bu deneyde boş bir satır ile girdinin bitmesi arasındaki farkı da görürsünüz. İkinci satır boş bir metindir ama okunabilir. Son satırdan sonra ise okunacak satır kalmaz. Bölüm 3'teki `sayiOku` metodu bu iki durumu `hasNextLine()` denetimiyle ayırır.

Programı çalıştırdıktan sonra `birinci` değişkenini `girdi.nextLine().strip()` ile okuyun ve uzunluğun nasıl değiştiğini gözleyin. Ardından girdi metnini tek satırlık `"4 BLM204\n"` yapın ve yalnızca bir `nextLine()` çağrısı bırakın. Bu kez ilk `nextLine()` sonucunu atmak ders kodunu da kaybettirir. Hangi girdi biçiminde hangi okuma yönteminin uygun olduğunu iki cümleyle yazın.

## Görev 2: Hata ayıklama

**Orta düzey · 20 dk.**

### Belirti

Danışman üç öğrencinin toplam kredisini tek ekranda görmek ister. Test verisinde öğrencilerin ders kredilerini elle topladığınızda satır toplamları 3, 10 ve 12 olur. Bu nedenle beklenen rapor toplamı 25'tir. Aşağıdaki program derlenir ve çalışır, fakat iki farklı veri düzeninde iki farklı belirti gösterir. Birinci testte sessizce yanlış bir sayı üretir. Aynı satırların sırası değiştirilen ikinci testte ise hesaplama yarıda kalır. Önce çıktıyı aynen üretin ve iki belirtinin aynı kusurdan doğup doğmadığını düşünün.

<!-- CODE_META
code_id: ch03_metot_dizi_bellek_lab_code_005
file: KrediRaporuHatali.java
validation_mode: runnable
language: java
-->
```java
public class KrediRaporuHatali {
    static int toplamKredi(int[][] kayitlar) {
        int toplam = 0;
        for (int satir = 0; satir < kayitlar.length; satir++) {
            for (int sutun = 0; sutun < kayitlar[0].length; sutun++) {
                toplam += kayitlar[satir][sutun];
            }
        }
        return toplam;
    }

    public static void main(String[] args) {
        int[][] kisaIlkSatir = {{3}, {4, 6}, {5, 3, 4}};
        int[][] uzunIlkSatir = {{4, 6}, {3}, {5, 3, 4}};
        System.out.println("Birinci test, beklenen 25: " + toplamKredi(kisaIlkSatir));
        try {
            System.out.println("İkinci test, beklenen 25: " + toplamKredi(uzunIlkSatir));
        } catch (ArrayIndexOutOfBoundsException hata) {
            System.out.println("İkinci test durdu: " + hata.getClass().getSimpleName());
        }
    }
}
```
<!-- OUTPUT_FOR: ch03_metot_dizi_bellek_lab_code_005 -->
```text
Birinci test, beklenen 25: 12
İkinci test durdu: ArrayIndexOutOfBoundsException
```

### Nereye bakmalı?

1. **Hangi elemanlar toplandı?** Birinci testte 12 sonucunu veren elemanları bulun. Her satırdan kaç eleman okunduğunu yazın ve bu sayının nereden geldiğini işaretleyin. Henüz kodu değiştirmeyin.
2. **Döngü sınırını izleyin.** İç döngünün koşulunu dış döngünün her adımı için ayrı ayrı yazın. Koşuldaki dizi, o anda işlenen satır mı? Bölüm 3, Şekil 3.2'deki gibi her satırın kendi uzunluğuna sahip olduğunu hatırlayın.
3. **İkinci belirtiyi aynı nedene bağlayın.** İkinci testte ilk satırın uzunluğu 2'dir. Dış döngü `{3}` satırına geldiğinde `sutun` hangi değere ulaşır? `try` bloğunu geçici olarak kaldırıp programı çalıştırırsanız yığıt izinin ilk `at` satırı hangi metodu gösterir? Bu satır hatanın doğduğu yeri, sonraki `at` satırı ise çağrı noktasını verir.

İki belirti aynı satırdan doğar. Sınır kısa bir satırdan alınırsa uzun satırların elemanları atlanır ve program hata vermeden yanlış sonuç üretir. Sınır uzun bir satırdan alınırsa kısa satırlarda dizinin dışına çıkılır. Bu yüzden bir testin amacı yalnızca istisnayı engellemek değil, bütün elemanların gerçekten toplandığını doğrulamaktır. Düzeltmeyi yaptıktan sonra aynı iki veri düzenine ek olarak boş satır içeren bir düzeni ve hiç satırı olmayan bir dış diziyi de deneyin. Hepsinde beklediğiniz toplamı önceden kâğıda yazın.

Tanı sırasını da kayıt altına alın. Önce yanlış davranışı çalıştırarak görünür hâle getirdiniz. Sonra hangi elemanların toplandığını elle saydınız ve sınırın hangi diziden okunduğunu buldunuz. Son olarak aynı satırı düzeltip baştaki iki belirtiyi yeniden sınadınız. Bu sırayı korumak, davranış değişikliğinin başka bir düzenlemeden gelmediğini denetlemenizi sağlar. Testlerde bütün satırları aynı uzunlukta seçmek bu hatayı tamamen gizler; bu yüzden biri kısa, biri uzun ve biri boş satır içeren düzenler kullanın.

Düzeltilmiş çözümünüzde satırların `null` olmadığı kabul edilir. Henüz yüklenmemiş kayıtlar da kabul edilecekse, bunların raporda nasıl gösterileceği ayrı bir iş kuralıdır. Görev 3 bu kuralı ele alır.

## Görev 3: Mini uygulama — Danışman kredi raporu

**İleri düzey · 40 dk.**

Danışman, girdi olarak verilen ders kodlarının katalogda bulunup bulunmadığını ve varsa o dersin kaç kredi olduğunu görmek ister. Öğrenci kredi özetleri de aynı oturumda hazırlanır. Ders kodları ve katalog kredileri iki paralel diziyle, öğrenci kredileri ise satır uzunlukları farklı bir `int[][]` ile temsil edilir. Katalogdaki her kod benzersizdir ve aynı indisteki katalog kredisiyle eşleşir. Dış öğrenci dizisindeki boş satır, kaydı alınmış ama dersi bulunmayan öğrenciyi; `null` satır ise henüz yüklenmemiş kaydı gösterir. Uygulama kayıt düzeltmek için kullanılmaz; kopya ile takma ad farkını göstermek için değişiklik yalnızca ayrı bir önizleme dizisinde yapılır.

### Adım 1 — İskeleti çalıştırın

Aşağıdaki iskeleti `DanismanKrediRaporu.java` adıyla kaydedip çalıştırın. Program asıl kataloğun bir kopyasını sıralar ve `katalogIndisi` metoduyla bir kodu asıl dizide `equals` kullanarak arar.

<!-- CODE_META
code_id: ch03_metot_dizi_bellek_lab_code_006
file: DanismanKrediRaporu.java
validation_mode: runnable
language: java
-->
```java
import java.util.Arrays;

public class DanismanKrediRaporu {
    static int katalogIndisi(String[] dersKodlari, String arananKod) {
        for (int i = 0; i < dersKodlari.length; i++) {
            if (arananKod.equals(dersKodlari[i])) {
                return i;
            }
        }
        return -1;
    }

    public static void main(String[] args) {
        String[] dersKodlari = {"MAT201", "BLM204", "BLM202"};
        int[] katalogKredileri = {3, 4, 6};

        String[] siraliKodlar = Arrays.copyOf(dersKodlari, dersKodlari.length);
        Arrays.sort(siraliKodlar);
        System.out.println("Katalog sırası: " + Arrays.toString(dersKodlari));
        System.out.println("Arama sırası: " + Arrays.toString(siraliKodlar));

        int indis = katalogIndisi(dersKodlari, "BLM202");
        System.out.println("BLM202 katalog indisi: " + indis + ", kredi " + katalogKredileri[indis]);
    }
}
```
<!-- OUTPUT_FOR: ch03_metot_dizi_bellek_lab_code_006 -->
```text
Katalog sırası: [MAT201, BLM204, BLM202]
Arama sırası: [BLM202, BLM204, MAT201]
BLM202 katalog indisi: 2, kredi 6
```

**Kendini denetle**

- İki sıra birbirinden farklıdır ve katalog sırası hâlâ `[MAT201, BLM204, BLM202]` biçimindedir.
- `BLM202` için kredi 6 çıkmalıdır. 3 görüyorsanız `Arrays.sort` çağrısını yanlışlıkla `dersKodlari` üzerinde yapmış olabilirsiniz.
- `katalogIndisi` içinde `==` kullandıysanız bu örnekte sabitler aynı nesneyi paylaştığı için doğru sonuç almanız hatayı gizler. İçeriği `equals` ile karşılaştırın.

### Adım 2 — Sorguları satır satır okuyun

`kataloguSorgula(String veri, String[] dersKodlari, int[] katalogKredileri, String[] siraliKodlar)` adlı bir `static void` metot ekleyin. Metot, `veri` metnini `new Scanner(veri)` ile okusun ve `hasNextLine()` doğru olduğu sürece her satırı `strip()` ile temizlesin. Her kod için önce sıralı kopyada `Arrays.binarySearch` yapın. Sonuç negatifse `BLM203 katalogda yok (sonuç: -2).` biçiminde bir satır yazdırıp sonraki sorguya geçin. Sonuç negatif değilse krediyi `katalogIndisi` ile bulunan asıl indisten okuyun. `main` içinden metodu `" BLM202 \nBLM203\n"` metniyle çağırın.

**Kendini denetle**

- `BLM202: 6 kredi (katalog indisi 2, sıralı indis 0)` satırı görünmelidir.
- `BLM203 katalogda yok (sonuç: -2).` satırı görünmelidir.
- `BLM202` için kredi 3 görüyorsanız krediyi sıralı indisle okuyorsunuzdur; Bölüm 3'teki sıralı kopya tuzağına dönün.
- ` BLM202 ` sorgusu bulunamıyorsa çevre boşluklarını temizlemeyi unutmuş olabilirsiniz.

### Adım 3 — Öğrenci kredilerini toplayın

`int[][] ogrenciKredileri = {{4, 6}, {}, {3}, null};` dizisini ekleyin. Bölüm 3'teki iki `toplamKredi` aşırı yüklemesini yazın; iki boyutlu sürüm `null` satırları atlasın. Her öğrenci için bir satır yazdırın: satır `null` ise `henüz yüklenmedi`, değilse toplamı ve ardından ` kredi` sözcüğünü gösterin. En sonda yüklenmiş kayıtların toplamını yazdırın.

**Kendini denetle**

- Beklenen satırlar `Öğrenci 1: 10 kredi`, `Öğrenci 2: 0 kredi`, `Öğrenci 3: 3 kredi`, `Öğrenci 4: henüz yüklenmedi` biçimindedir.
- Toplam satırı `Yüklenmiş kayıtların toplamı: 13` olmalıdır.
- Program `NullPointerException` ile duruyorsa iki boyutlu `toplamKredi` içinde ya da öğrenci döngüsünde `null` denetimini satırı kullanmadan önce yapıp yapmadığınıza bakın.
- Dördüncü öğrenci için `0 kredi` görüyorsanız yokluk ile boşluğu aynı sonuca indirgemişsinizdir.

### Adım 4 — Kopya ile takma adı ayırın

`int[] asil = ogrenciKredileri[0];` ile ilk öğrencinin satırını alın. `onizleme` adında `Arrays.copyOf` ile bağımsız bir kopya, `takmaAd` adında ise `onizleme` ile aynı diziyi gösteren ikinci bir değişken oluşturun. Önce `Arrays.equals(asil, onizleme)` sonucunu yazdırın. Ardından `takmaAd[0] = 5;` yazın ve `takmaAd == onizleme` sonucunu, önizlemeyi ve asıl kaydı yazdırın.

**Kendini denetle**

- `Başlangıçta içerikler eşit: true` ve `Takma ad ve önizleme aynı dizi: true` satırları görünmelidir.
- `Önizleme: [5, 6]` ve `Asıl kayıt: [4, 6]` satırları görünmelidir.
- Asıl kayıt da `[5, 6]` olduysa `onizleme` değişkenini `Arrays.copyOf` yerine doğrudan `asil` ile başlatmışsınızdır.

### Adım 5 — Varsayımları değiştirerek sınayın

Tam programınız çözümdekiyle aynı çıktıyı verdiğinde üç deney yapın. Her deneyden sonra özgün değeri geri koyun.

1. İlk sorguyu `MAT201` yapın. İkili arama sıralı dizinin son elemanını bulur, asıl katalog indisi ise 0 olur. Kredi 3 kalmalıdır.
2. Dördüncü öğrenci satırını `new int[0]` yapın. Rapor bu öğrencinin yüklendiğini ve sıfır kredi aldığını gösterir, fakat genel toplam 13 kalır. Ardından aynı satıra `{5, 4}` verin; toplam 22 olmalıdır.
3. `onizleme` değişkenini doğrudan `asil` ile başlatıp sonucu önce tahmin edin.

**Kendini denetle**

- Birinci deneyde `MAT201: 3 kredi (katalog indisi 0, sıralı indis 2)` satırını görmelisiniz.
- İkinci deney, yalnızca toplam sayısını sınamanın yokluk ile boşluk arasındaki anlam farkını yakalayamadığını gösterir. Öğrenci satırındaki açıklamayı da doğrulayın.
- Üçüncü deneyde üç ad aynı diziye erişir ve asıl kayıt da 5 değerini gösterir. Bir testte en az bir aranan kodun iki dizideki indislerinin farklı olmasına özen gösterin; aksi hâlde indis karışıklığı gizlenebilir.

### Denemeleri kayıt altına alın

Deneylere başlamadan önce dosyanın çalışan sürümünü bir kopyada saklayın. Her yeni denemede yalnızca tek bir girdiyi değiştirin. İki varsayımı aynı anda değiştirirseniz çıktıdaki farkın hangi değişiklikten geldiğini ayırmak zorlaşır.

Deneylerinizi küçük bir tabloya yazın. Her satırda değiştirdiğiniz girdi, beklediğiniz çıktı satırı ve gerçek çıktı satırı yer alsın. Katalog sorgusu için sıralı indisi ve katalog indisini ayrı sütunlarda tutun. Öğrenci raporu için yalnızca toplamı değil, her öğrencinin açıklamasını da kaydedin; “henüz yüklenmedi” ile “0 kredi” arasındaki fark ancak böyle görünür.

Boş bir konsol satırı, uzunluğu sıfır olan bir dizi ve `null` bir referans üç ayrı durumdur. Görev 1'in D bölümünde boş satırı, bu görevde ise boş diziyi ve `null` satırı ayrı ayrı gördünüz. Bir satırın sınırını `ogrenciKredileri[0].length` gibi başka bir satırdan almak, Görev 2'deki hatayı yeniden üretir. Tamamen boş bir dış dizinin `[0]` elemanı da bulunmaz. Her satırı kendi uzunluğuyla dolaşın ve `null` denetimini satırı kullanmadan önce yapın.

**Takılırsanız üç ipucunu sırayla açın.** Her ipucundan sonra yeniden deneyin.

1. Boş satırla yüklenmemiş satır aynı mı?
2. Satıra erişmeden önce null denetimi yapın.
3. Şu parçayı kendi değişken adlarınıza uyarlayın — `if (krediler == null)`

**Çıktı kontrolü.** Kod deposunun tamamını indirdiyseniz föy klasöründe `testler/README.md` yönergelerini izleyin. Denetim seçilmiş çıktı satırlarını karşılaştırır.

**İsteğe bağlı dönem projesi · Hafta 3 — Diziden kredi toplamı.** Kod deposunda `donem/Hafta03.java` dosyasını çalıştırın. Önceki haftaya göre eklenen kuralı ve bunu sınayan bir girdiyi yazın.

## Ek görevler

**İsteğe bağlı · İleri düzey · görev başına 15–25 dk.** Bu süre ana çalışmaya dahil değildir.

1. **Döngüyü izleyin.** `{{4, 6}, {}, {3}}` dizisi üzerinde Bölüm 3'teki iki `toplamKredi` aşırı yüklemesinin çağrı sırasını ve her çağrının döndürdüğü değeri yazın. Ardından sıfır uzunluklu dış dizi için sonucu hesaplayın.
   İpucu: Bölüm 3, Şekil 3.4'teki panelleri kendi kâğıdınızda yeniden çizin.
2. **Aşırı yükleyin.** Bir `enYuksekKredi(int[])` ve bir `enYuksekKredi(int[][])` yazın. Boş girdi için 0 döndürün ve kredilerin pozitif olduğunu varsayın. Farklı satır uzunluklarıyla ve boş dış diziyle sınayın.
   İpucu: İki boyutlu sürüm her satır için tek boyutlu sürümü çağırsın.
3. **Bağımsız kopya oluşturun.** Düzensiz bir `int[][]` diziyi her iç satırıyla kopyalayan bir metot yazın. Başlangıçta `Arrays.deepEquals` sonucunu sınayın, sonra kopyada bir değeri değiştirip asıl dizinin korunduğunu doğrulayın.
   İpucu: `Arrays.copyOf` yalnızca dış diziye uygulanırsa satırlar paylaşılmaya devam eder.
4. **Ders koduyla güncelleyin.** Bölüm 3'teki `BolumUygulamasi` programını, sıra numarası yerine ders kodu alacak biçimde değiştirin. Geçerli kodu, bilinmeyen kodu ve girdinin sona ermesini ayrı girdi metinleriyle sınayın.
   İpucu: Kodu `equals` ile arayan `katalogIndisi` metodu burada da işe yarar.
5. **Girdi sözleşmesini sınayın.** `BolumUygulamasi` programında `new Scanner("\n0\n2\n5\n")` ifadesini `new Scanner(System.in)` ile değiştirin. Sırasıyla boş satır, geçerli ders sırası, aralık dışı kredi ve geçerli kredi verin. Ayrı bir denemede ders sırasından hemen sonra girdiyi kapatın.
   İpucu: Girdiyi kapatmak için Windows'ta Ctrl+Z ve Enter, Linux ile macOS'ta Ctrl+D kullanılır.

## Çözümler

### Görev 1

**A.** Tam eşleşme varken `int`, `long` ve `double` sabitleri kendi bildirimlerine gider. `short` ve `char` için tam eşleşme yoktur; ikisi de en özgül genişletme olan `int` sürümüne bağlanır. `'A'` karakterinin sayısal değeri 65'tir. `sinirTuru(int)` silindiğinde `24`, `kisa` ve `'A'` çağrıları `long` sürümüne geçer; `24L` ve `24.0` çağrıları değişmez.

<!-- OUTPUT_FOR: ch03_metot_dizi_bellek_lab_code_001 -->
```text
int sürümü: 24
long sürümü: 24
double sürümü: 24.0
int sürümü: 18
int sürümü: 65
```

**B.** Çağıranın `kredi` değeri 4 kalır. `dizi[0] = 9` ortak diziye yazdığı için hem `krediler` hem `rapor` `[9, 6]` gösterir. Parametreye bağlanan `[1]` dizisi çağıranın hiçbir değişkenine atanmaz. `rapor` bir kopyayla başlatılırsa `rapor` satırı `[4, 6]` olur ve son satır `false` verir.

<!-- OUTPUT_FOR: ch03_metot_dizi_bellek_lab_code_002 -->
```text
Metot sonunda: 9 [1]
kredi: 4
krediler: [9, 6]
rapor: [9, 6]
Aynı dizi: true
```

**C.** Kopya `[BLM202, BLM204, MAT201]` sırasına gelir. `ZZZ100` bütün elemanlardan sonra yer alacağı için ekleme noktası 3'tür ve dizinin uzunluğuna eşittir. `AAA100` başa eklenirdi; ekleme noktası 0 olduğunda sonuç `-1` olur, bu yüzden bulunan bir değerin 0 indisiyle karışmaz. Katalog sırası korunur.

<!-- OUTPUT_FOR: ch03_metot_dizi_bellek_lab_code_003 -->
```text
Arama dizisi: [BLM202, BLM204, MAT201]
BLM202: 0
ZZZ100: -4, ekleme noktası 3
AAA100: -1, ekleme noktası 0
Katalog: [MAT201, BLM204, BLM202, FIZ201]
```

**D.** `nextInt()` yalnızca `4` belirtecini tüketir. İlk `nextLine()` aynı satırın kalan iki boşluğunu döndürür. İkinci çağrı boş satırı, üçüncü çağrı ders kodunu okur. Bundan sonra okunacak satır kalmaz.

<!-- OUTPUT_FOR: ch03_metot_dizi_bellek_lab_code_004 -->
```text
Kredi: 4
Birinci: [  ] uzunluk 2
İkinci: [] boş mu true
Üçüncü: [BLM204]
Başka satır var mı: false
```

### Görev 2

İç döngünün sınırı, o anda işlenen satırdan alınmalıdır. Dış dizi kaç öğrencinin dolaşılacağını, güncel iç dizi ise o öğrenci için kaç kredi değeri okunacağını belirler. Düzeltilmiş program iki eski testin yanında boş satırlı bir düzeni ve boş dış diziyi de sınar.

<!-- CODE_META
code_id: ch03_metot_dizi_bellek_lab_code_007
file: KrediRaporuDuzeltilmis.java
validation_mode: runnable
language: java
-->
```java
public class KrediRaporuDuzeltilmis {
    static int toplamKredi(int[][] kayitlar) {
        int toplam = 0;
        for (int satir = 0; satir < kayitlar.length; satir++) {
            int[] krediler = kayitlar[satir];
            for (int sutun = 0; sutun < krediler.length; sutun++) {
                toplam += krediler[sutun];
            }
        }
        return toplam;
    }

    public static void main(String[] args) {
        int[][] kisaIlkSatir = {{3}, {4, 6}, {5, 3, 4}};
        int[][] uzunIlkSatir = {{4, 6}, {3}, {5, 3, 4}};
        int[][] bosSatirliKayitlar = {{4, 6}, {}, {5, 3, 4}};
        System.out.println("Birinci test, beklenen 25: " + toplamKredi(kisaIlkSatir));
        System.out.println("İkinci test, beklenen 25: " + toplamKredi(uzunIlkSatir));
        System.out.println("Boş satırla toplam: " + toplamKredi(bosSatirliKayitlar));
        System.out.println("Boş dış dizide toplam: " + toplamKredi(new int[0][]));
    }
}
```
<!-- OUTPUT_FOR: ch03_metot_dizi_bellek_lab_code_007 -->
```text
Birinci test, beklenen 25: 25
İkinci test, beklenen 25: 25
Boş satırla toplam: 22
Boş dış dizide toplam: 0
```

İlk iki test veri kaybı olmadığını gösterir. Boş satırın iç döngüsü hiç çalışmaz. Boş dış dizide ise dış döngünün gövdesine hiç girilmez ve 0 döner. İndisler gerekmiyorsa iki geliştirilmiş `for` döngüsü de aynı işi yapar; indisli sürüm ise hata ayıklayıcıda `satir` ve `sutun` değerlerini izlemeyi kolaylaştırır.

### Görev 3

Tam programda arama, öğrenci raporu ve önizleme aynı veri kümesi üzerinde birleşir. Sıralı kopyadaki konum yalnızca kodun varlığını sınamak için, katalog indisi ise krediyi okumak için kullanılır.

<!-- CODE_META
code_id: ch03_metot_dizi_bellek_lab_code_008
file: DanismanKrediRaporu.java
validation_mode: runnable
language: java
-->
```java
import java.util.Arrays;
import java.util.Scanner;

public class DanismanKrediRaporu {
    static int katalogIndisi(String[] dersKodlari, String arananKod) {
        for (int i = 0; i < dersKodlari.length; i++) {
            if (arananKod.equals(dersKodlari[i])) {
                return i;
            }
        }
        return -1;
    }

    static int toplamKredi(int[] krediler) {
        int toplam = 0;
        for (int kredi : krediler) {
            toplam += kredi;
        }
        return toplam;
    }

    static int toplamKredi(int[][] ogrenciKredileri) {
        int toplam = 0;
        for (int[] krediler : ogrenciKredileri) {
            if (krediler != null) {
                toplam += toplamKredi(krediler);
            }
        }
        return toplam;
    }

    static void kataloguSorgula(String veri, String[] dersKodlari,
                                int[] katalogKredileri, String[] siraliKodlar) {
        try (Scanner girdi = new Scanner(veri)) {
            while (girdi.hasNextLine()) {
                String arananKod = girdi.nextLine().strip();
                int siraliIndis = Arrays.binarySearch(siraliKodlar, arananKod);
                if (siraliIndis < 0) {
                    System.out.println(arananKod + " katalogda yok (sonuç: " + siraliIndis + ").");
                    continue;
                }

                int indis = katalogIndisi(dersKodlari, arananKod);
                System.out.printf("%s: %d kredi (katalog indisi %d, sıralı indis %d)%n",
                        arananKod, katalogKredileri[indis], indis, siraliIndis);
            }
        }
    }

    public static void main(String[] args) {
        String[] dersKodlari = {"MAT201", "BLM204", "BLM202"};
        int[] katalogKredileri = {3, 4, 6};
        int[][] ogrenciKredileri = {{4, 6}, {}, {3}, null};

        String[] siraliKodlar = Arrays.copyOf(dersKodlari, dersKodlari.length);
        Arrays.sort(siraliKodlar);
        System.out.println("Katalog sırası: " + Arrays.toString(dersKodlari));
        System.out.println("Arama sırası: " + Arrays.toString(siraliKodlar));
        kataloguSorgula(" BLM202 \nBLM203\n", dersKodlari, katalogKredileri, siraliKodlar);

        for (int i = 0; i < ogrenciKredileri.length; i++) {
            int[] krediler = ogrenciKredileri[i];
            String ozet = krediler == null ? "henüz yüklenmedi" : toplamKredi(krediler) + " kredi";
            System.out.println("Öğrenci " + (i + 1) + ": " + ozet);
        }
        System.out.println("Yüklenmiş kayıtların toplamı: " + toplamKredi(ogrenciKredileri));

        int[] asil = ogrenciKredileri[0];
        int[] onizleme = Arrays.copyOf(asil, asil.length);
        int[] takmaAd = onizleme;
        System.out.println("Başlangıçta içerikler eşit: " + Arrays.equals(asil, onizleme));
        takmaAd[0] = 5;
        System.out.println("Takma ad ve önizleme aynı dizi: " + (takmaAd == onizleme));
        System.out.println("Önizleme: " + Arrays.toString(onizleme));
        System.out.println("Asıl kayıt: " + Arrays.toString(asil));
    }
}
```
<!-- OUTPUT_FOR: ch03_metot_dizi_bellek_lab_code_008 -->
```text
Katalog sırası: [MAT201, BLM204, BLM202]
Arama sırası: [BLM202, BLM204, MAT201]
BLM202: 6 kredi (katalog indisi 2, sıralı indis 0)
BLM203 katalogda yok (sonuç: -2).
Öğrenci 1: 10 kredi
Öğrenci 2: 0 kredi
Öğrenci 3: 3 kredi
Öğrenci 4: henüz yüklenmedi
Yüklenmiş kayıtların toplamı: 13
Başlangıçta içerikler eşit: true
Takma ad ve önizleme aynı dizi: true
Önizleme: [5, 6]
Asıl kayıt: [4, 6]
```

`BLM202` için ikili arama 0, `katalogIndisi` ise 2 döndürür; kredi dizisinden alınan 6 değeri katalog indisinden gelir. `BLM203` için sonuç negatif olduğundan kredi okunmaz. Kısa bir katalogda iki arama yapılması burada iki ayrı dizinin indis alanını öğretmek içindir. `asil` dış dizinin ilk elemanındaki referansı, `onizleme` yeni bir diziyi, `takmaAd` ise önizlemenin referansını tutar. Bu yüzden yazma işlemi önizlemede görünür, asıl kayıt 4'ü korur.

### Ek görevler

**1.** İç dizilerin toplamları sırasıyla 10, 0 ve 3'tür; dış toplam 13'tür. Sıfır uzunluklu dış dizi, döngü gövdesine hiç girilmediği için 0 verir.

**2.** Aşağıdaki çözüm, iki boyutlu sürümde her satırın en yüksek değerini tek boyutlu sürümden alır. Boş satır ve boş dış dizi 0 verir.

<!-- CODE_META
code_id: ch03_metot_dizi_bellek_lab_code_009
file: EnYuksekKredi.java
validation_mode: runnable
language: java
-->
```java
public class EnYuksekKredi {
    static int enYuksekKredi(int[] krediler) {
        int enYuksek = 0;
        for (int kredi : krediler) {
            if (kredi > enYuksek) {
                enYuksek = kredi;
            }
        }
        return enYuksek;
    }

    static int enYuksekKredi(int[][] kayitlar) {
        int enYuksek = 0;
        for (int[] satir : kayitlar) {
            int satirEnYuksek = enYuksekKredi(satir);
            if (satirEnYuksek > enYuksek) {
                enYuksek = satirEnYuksek;
            }
        }
        return enYuksek;
    }

    public static void main(String[] args) {
        System.out.println("Tek satır: " + enYuksekKredi(new int[] {4, 6, 3}));
        System.out.println("Düzensiz dizi: " + enYuksekKredi(new int[][] {{4, 6}, {}, {3}}));
        System.out.println("Uzun satırlı: " + enYuksekKredi(new int[][] {{3}, {5, 3, 4}, {2, 8}}));
        System.out.println("Boş dış dizi: " + enYuksekKredi(new int[0][]));
    }
}
```
<!-- OUTPUT_FOR: ch03_metot_dizi_bellek_lab_code_009 -->
```text
Tek satır: 6
Düzensiz dizi: 6
Uzun satırlı: 8
Boş dış dizi: 0
```

**3.** Sığ kopyada ilk satır asıl diziyle paylaşılır; derin kopyada her satır ayrı bir dizidir. Kopyadaki değişiklikten sonra derin eşitlik bozulur ve asıl dizi önceki değerini taşır.

<!-- CODE_META
code_id: ch03_metot_dizi_bellek_lab_code_010
file: DerinKopya.java
validation_mode: runnable
language: java
-->
```java
import java.util.Arrays;

public class DerinKopya {
    static int[][] derinKopya(int[][] kayitlar) {
        int[][] kopya = new int[kayitlar.length][];
        for (int i = 0; i < kayitlar.length; i++) {
            kopya[i] = Arrays.copyOf(kayitlar[i], kayitlar[i].length);
        }
        return kopya;
    }

    public static void main(String[] args) {
        int[][] asil = {{4, 6}, {}, {3}};
        int[][] sigKopya = Arrays.copyOf(asil, asil.length);
        int[][] kopya = derinKopya(asil);
        System.out.println("Başlangıçta derin eşit: " + Arrays.deepEquals(asil, kopya));
        System.out.println("İlk satır paylaşılıyor mu (sığ): " + (sigKopya[0] == asil[0]));
        System.out.println("İlk satır paylaşılıyor mu (derin): " + (kopya[0] == asil[0]));
        kopya[0][0] = 5;
        System.out.println("Değişiklikten sonra derin eşit: " + Arrays.deepEquals(asil, kopya));
        System.out.println("Asıl: " + Arrays.deepToString(asil));
        System.out.println("Kopya: " + Arrays.deepToString(kopya));
    }
}
```
<!-- OUTPUT_FOR: ch03_metot_dizi_bellek_lab_code_010 -->
```text
Başlangıçta derin eşit: true
İlk satır paylaşılıyor mu (sığ): true
İlk satır paylaşılıyor mu (derin): false
Değişiklikten sonra derin eşit: false
Asıl: [[4, 6], [], [3]]
Kopya: [[5, 6], [], [3]]
```

**4.** Ders kodunu bir satır olarak okuyun ve `katalogIndisi` ile arayın. Bilinen bir kod tek bir indise eşlenir. Bilinmeyen kod güncellemeye yol açmaz; aynı istem yeniden gösterilir ya da program kaydı değiştirmeden döner. Girdi bitince uygulama kayıtları değiştirmeden sonlanır.

**5.** İlk denemede iki geçerli yanıt alındıktan sonra seçilen dersin kredisi güncellenir. Öğrenci toplamı ve genel toplam `yeni kredi − eski kredi` kadar değişir. Ders sırasından hemen sonra girdi kapanırsa `Girdi sona erdi. Kayıt değişmedi.` satırı görünür ve her iki toplam da korunur.
