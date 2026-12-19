---
title: "Föy 14: Dosya İşlemleri, Birim Testi ve Bütünleştirme"
subtitle: "Java ile Nesneye Yönelik Programlama — Laboratuvar Kitabı"
author: "Prof. Dr. İsmail KIRBAŞ"
date: "2027"
lang: tr-TR
documentclass: report
toc: true
toc-depth: 3
numbersections: true
project-alias: java-ile-nesneye-yonelik-programlama-lab
chapter-alias: foy14_dosya_test
chapter_id: foy14_dosya_test
chapter_type: core
automation_profile: academic_technical_book_v1
numbering: auto
qr_policy: none
companion-chapter: ch14_dosya_test
---

# Föy 14: Dosya İşlemleri, Birim Testi ve Bütünleştirme

## Bu föyde

Ön koşul Bölüm 14'ü okumaktır. Föy isteğe bağlıdır ve yaklaşık 80 dakika sürer. İlk göreve 15–20 dakika, hata ayıklamaya 15–20 dakika, katalog uygulamasına 40–50 dakika ayırabilirsiniz. Görevleri kendi başınıza tamamladıktan sonra dosyanın sonundaki çözümlerle karşılaştırın.

- Dosyaya erişmeden yapılan yol işlemlerinin ve kaynak kapatmanın çıktılarını tahmin edin.
- Tekrar kaydetmede çoğalan başlık ve kayıt satırlarını bulup düzeltin.
- UTF-8 katalog dosyasını yazın, okuyun ve geçersiz satırı numarasıyla ayırın.
- Gidiş-dönüşü ve iki geçersiz girdiyi denetleyin.

Bu son föyün ardından ders kayıt sisteminin uçtan uca uygulamasını Ek A'da inceleyebilirsiniz.

**Bölüm Kod Deposu:** Bu föydeki Java programlarının ve çözümlerinin tamamına GitHub üzerinden erişebilirsiniz: [javaNYPKodlar — Föy 14](https://github.com/bmdersleri/javaNYPKodlar/tree/main/lab/foy14_dosya_test)

![Kod sayfası QR](assets/foy14_dosya_test_qr_sayfa.png){width=2cm}

## Hazırlık

Terminalde `java -version` ile JDK 25'i doğrulayın. Kurulum için Bölüm 1'e dönün. Çalışma klasörünüzde her Java örneğini gösterilen adla UTF-8 olarak kaydedin. Örneğin `java YolTahmini.java` komutu o dosyayı tek başına çalıştırır. Dosya kullanan programlar kendi geçici dizinlerini kurar ve sonunda siler. Çalışma klasöründe kaynak dosyanız dışında yeni bir dosya oluşmamalıdır. Görev 3 için JUnit 5’i hazırlayın. Gerekli proje ayarı için Ek B'yi kullanın.

## Görev 1: Kodu oku, çıktıyı tahmin et

**Temel düzey · 15 dk.**

Her örnekten önce beklediğiniz satırları kâğıda yazın. Bir satırın yanında onu üreten ifade veya metodu belirtin. Çıktı gelmeyeceğini düşündüğünüz çağrıları ayrıca işaretleyin. Sonra örnekleri sırayla çalıştırıp ilk farkı bulun. Çözümlerdeki çıktılar değiştirilmemiş programlara aittir. Alt görevlerdeki ek denemeleri ayrı kopyada yaparak özgün dosyayı karşılaştırma için saklayın.

Bir hata ayıklama notu hazırlarken “dosya okundu”, “bir dizge ayrıldı” ve “bir değer yazdırıldı” adımlarını ayrı satırlara yazabilirsiniz. Bu föyün ilk görevindeki yol örneğinde ilk adım hiç oluşmaz. Okuyucu örneğinde kaynak diskteki dosya yerine bellekteki metindir. Daha sonra katalog dosyasını oluşturduğunuzda, önceki iki örneğe göre tam olarak hangi yeni işlemin eklendiğini bu notlar üzerinden işaretleyin. Böylece bir araç adının dosya çağrışımı yapmasıyla gerçekten diske erişmesi arasındaki farkı kendi denemenizde görebilirsiniz.

### Adresin son iki bileşeni

`temel` değişkenindeki iki bileşeni yazın. Sonra `resolve` sonrasındaki bileşenleri sıraya dizin. `normalize` işleminden sonra kalan son ve sondan bir önceki bileşeni bulun. Birinci yazdırmanın bir dosya adı, ikincisinin üst yolun son bileşeni olduğunu dikkate alın. Yolun tamamını yazdırmayın. Böylece farklı işletim sistemlerinin ayırıcı karakterini karşılaştırmaya katmamış olursunuz.

Ayrı kopyada yalnız `aktarim` adını `kontrol` ile değiştirin ve sonucu yeniden tahmin edin. `..` zaten o bileşeni kaldırdığı için yazdırılan son iki bileşenin değişip değişmeyeceğini sınayın. Daha sonra `..` bileşenini çıkararak iki değişiklik arasındaki farkı gözlemleyebilirsiniz.

<!-- CODE_META
code_id: ch14_dosya_test_lab_code_001
file: YolTahmini.java
validation_mode: runnable
language: java
-->
```java
import java.nio.file.Path;

public class YolTahmini {
    public static void main(String[] args) {
        Path temel = Path.of("donem", "2027");
        Path dosya = temel.resolve(Path.of("aktarim", "..", "notlar.csv")).normalize();
        System.out.println(dosya.getFileName());
        System.out.println(dosya.getParent().getFileName());
    }
}
```

### Okuyucu ne zaman kapanır?

`IzliOkuyucu` sınıfı kapanırken kendi mesajını yazar. Bölüm 9'daki örnekte yaptığınız gibi program akışını satır satır izleyin. İlk çağrı neyi okur? İkinci satırdaki işaretle karşılaşılınca üçüncü satır yazdırılır mı? Kapanış satırı ile `catch` satırının sırasını özellikle not edin. Bozuk değer yüzünden döngü veya blok erken bittiğinde kaynağın kapatılmasının hangi aşamada gerçekleştiğini Bölüm 14, Şekil 14.2 ile karşılaştırın.

Ek denemede `!` yerine `NYP102` yazın. `if` koşulu yanlış olur. İlk ve üçüncü satırlar yazdırılır, ikinci satır yalnız denetim için okunur. Bu kez `catch` çıkışının görünmemesine rağmen okuyucunun kapanış mesajının kalacağını kontrol edin.

<!-- CODE_META
code_id: ch14_dosya_test_lab_code_002
file: KapanisTahmini.java
validation_mode: runnable
language: java
-->
```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.StringReader;

final class IzliOkuyucu extends BufferedReader {
    IzliOkuyucu(String metin) { super(new StringReader(metin)); }
    public void close() throws IOException {
        super.close();
        System.out.println("Okuyucu kapandı.");
    }
}

public class KapanisTahmini {
    public static void main(String[] args) {
        try (IzliOkuyucu okuyucu = new IzliOkuyucu("NYP101\n!\nNYP103\n")) {
            System.out.println(okuyucu.readLine());
            if ("!".equals(okuyucu.readLine())) { throw new IOException("Ayırıcı geçersiz."); }
            System.out.println(okuyucu.readLine());
        } catch (IOException hata) {
            System.out.println("Yakalandı: " + hata.getClass().getSimpleName());
        }
    }
}
```

### Boş son sütun

Örnekteki satırı noktalı virgülleriyle birlikte kâğıda yazın. Baştan sona her ayırıcının iki tarafında hangi değer bulunduğunu işaretleyin. İlk `split` çağrısının çıkardığı dizi uzunluğunu, ikinci çağrıyla oluşan uzunluktan ayrı tahmin edin. Son alanı yazdırmak yerine onun boş olup olmadığının yazdırıldığını unutmayın. Hatayı ayıklamak için bir ayrıştırıcıda `alanlar[3]`'e erişmeden önce uzunluk kontrolü yapılması gerektiğini göz önünde bulundurun.

Çalışan kopyaya dokunmadan üç alanlık bir satırla dört alanı olup sonuncusu boş olan satırı yan yana yazın. `split(";", -1)` bu iki giriş arasında hangi farkın korunmasını sağlar? Sonraki mini uygulamada eksik alanı ve sayı olmayan alanı ayrı denetimler olarak kullanacaksınız.

<!-- CODE_META
code_id: ch14_dosya_test_lab_code_003
file: BosSutunlar.java
validation_mode: runnable
language: java
-->
```java
public class BosSutunlar {
    public static void main(String[] args) {
        String satir = "NYP101;Yazılım;4;";
        System.out.println(satir.split(";").length);
        String[] alanlar = satir.split(";", -1);
        System.out.println(alanlar.length);
        System.out.println("Son alan boş: " + alanlar[3].isEmpty());
    }
}
```

### Geçen ve kalan denetimler

Her kesir için önce yalnız tamsayı işlemini hesaplayın. Dıştaki `double` dönüşümünün hangi aşamada uygulandığına bakın. İki denetimin her birinde soldaki beklenen metin ile sağdaki gerçek metni karşılaştırın. Son satırın payı geçen denetim sayısı, paydası ise toplam denetim sayısıdır. Bir test başarısız olduğunda neden hâlâ üç çıktı satırı beklenebileceğini düşünün. Yardımcı, sonucu yazdırır ve kalan denetimlerin çağrılmasını engellemez.

İkinci çağrıdaki böleni ayrı kopyada `2.0` yapın. Beklenen değeri değiştirmeden çalıştırın. Çıktı düzelirse hatanın biçimlendirme sırasında değil, bölme sırasında oluştuğunu gösteren kanıtı yazın.

<!-- CODE_META
code_id: ch14_dosya_test_lab_code_004
file: DenetimTahmini.java
validation_mode: runnable
language: java
-->
```java
import java.util.Locale;

final class Denetim {
    private int dogru, toplam;
    void esitMi(String ad, Object beklenen, Object gercek) {
        toplam++;
        boolean gecti = java.util.Objects.equals(beklenen, gercek);
        if (gecti) { dogru++; }
        String ayrinti = gecti ? "" : " (beklenen=" + beklenen + ", gerçek=" + gercek + ")";
        System.out.println((gecti ? "GEÇTİ: " : "KALDI: ") + ad + ayrinti);
    }
    void sonuc() { System.out.println("Sonuç: " + dogru + "/" + toplam); }
}

public class DenetimTahmini {
    public static void main(String[] args) {
        Denetim d = new Denetim();
        d.esitMi("tam bölüm", "85,00", String.format(Locale.forLanguageTag("tr-TR"), "%.2f", (double) ((80 + 90) / 2)));
        d.esitMi("kesirli bölüm", "82,50", String.format(Locale.forLanguageTag("tr-TR"), "%.2f", (double) ((80 + 85) / 2)));
        d.sonuc();
    }
}
```

## Görev 2: Hata ayıklama

**Orta düzey · 15 dk.**

Bir katalog üç veri kaydı içeriyor. Program aynı listeyi iki kez kaydediyor. Son kontrolde iki başlık ve altı veri kaydı görülüyor. Hedef, her kaydetmede katalog listesinin o anki hâlini saklamaktır. Verileri değiştirmeyin ve yükleme sırasında aynı kodları silerek sorunu gizlemeyin. İlk iş olarak `KALDI` iletisinde görülen beklenen sayı ile gerçek sayıyı karşılaştırın.

<!-- CODE_META
code_id: ch14_dosya_test_lab_code_005
file: CiftKayit.java
validation_mode: runnable
language: java
-->
```java
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import java.nio.file.StandardOpenOption;

public class CiftKayit {
    public static void main(String[] args) {
        try {
            Path dizin = Files.createTempDirectory("jnyp-");
            Path dosya = dizin.resolve("transkript.csv");
            try {
                String baslik = "kod;ad;kredi;bosYer";
                String metin = String.join("\n", List.of(baslik,
                        "NYP101;Yazılım;4;0", "NYP103;Veri Yapıları;5;3", "NYP105;Ağlar;2;0")) + "\n";
                for (int kayit = 0; kayit < 2; kayit++) {
                    Files.writeString(dosya, metin, StandardCharsets.UTF_8, StandardOpenOption.CREATE, StandardOpenOption.APPEND);
                }
                List<String> satirlar = Files.readAllLines(dosya, StandardCharsets.UTF_8);
                long veri = satirlar.stream().filter(s -> !s.equals(baslik)).count();
                long baslikSayisi = satirlar.stream().filter(baslik::equals).count();
                System.out.println("Başlık sayısı: " + baslikSayisi);
                System.out.println("Veri kaydı: " + veri);
                System.out.println(veri == 3 ? "GEÇTİ: kayıt sayısı"
                        : "KALDI: kayıt sayısı (beklenen=3, gerçek=" + veri + ")");
            } finally {
                try { Files.deleteIfExists(dosya); }
                finally { Files.deleteIfExists(dizin); }
            }
        } catch (IOException hata) {
            System.out.println("Dosya işlemi: " + hata.getClass().getSimpleName());
        }
    }
}
```
<!-- OUTPUT_FOR: ch14_dosya_test_lab_code_005 -->
```text
Başlık sayısı: 2
Veri kaydı: 6
KALDI: kayıt sayısı (beklenen=3, gerçek=6)
```

1. **Birinci ipucu.** Çıktıda artan tek sayı veri sayısı değil. Başlığın da iki kez görülmesi, çoğalmanın tek bir satırın yanlış ayrıştırılmasından gelmediğini düşündürür. Hazırlanan metnin tamamının kaç kez yazıldığına bakın.
2. **İkinci ipucu.** Döngünün her adımında yazılan metin aynıdır. İkinci adımda önceki dosya içeriği korunuyorsa, hangi yazma seçeneğinin bunu istediğini bulun. Dosya oluşturma seçeneği ile var olan dosyanın sonuna ekleme seçeneğinin rollerini ayrı yazın.
3. **Üçüncü ipucu.** Kaydetme çağrısında `APPEND` seçimini kaldırın. Açık UTF-8 kodlamasını ve `\n` ile birleştirilmiş satırları koruyun. Aynı programı iki kez değil, aynı program çalışırken kaydetmeyi iki kere çağırarak sonucu karşılaştırın.

Düzeltmeden sonra başlık sayısı 1 ve veri kaydı sayısı 3 olmalıdır. Döngüyü ayrı bir kopyada üçüncü kez çalışacak biçimde uzatın. Başlık ve veri sayısı yine aynı kalmalıdır. Bu deneme, örneğin yalnızca bir önceki başlığı atlayarak sorunu geçici olarak çözmediğinizi gösterir. Başlık denetimini kaldırmak veya yazma döngüsünü tek çalıştırmaya indirmek, asıl kaydetme davranışını düzeltmez.

Daha sonra ilk kaydetmede dört satır, ikinci kaydetmede iki satır üreten iki ayrı liste düşünün. Kalıcı dosyanın ikinci çağrıdan sonra hangi satırları içermesi gerektiğini önce kâğıtta yazın. Daha kısa ikinci liste dosyanın sonunda eski satır bırakmamalıdır. Bir kaydetmenin amacı geçmişi saklamak olsaydı ekleme seçeneği farklı bir sözleşmeye hizmet ederdi. Burada denetlenen sözleşme güncel listenin tamamıdır.

## Görev 3: Mini uygulama — Ders kataloğunu kaydetmek ve sınamak

**İleri düzey · 50 dk.**

Kataloğun her satırında kod, ad, kredi ve boş kontenjan değeri bulunacak. Her adım küçük bir değişikliktir. Bir adımın çıktısını doğrulamadan bir sonrakine geçmeyin. Başlangıç programını saklayın ve sonunda oluşacak uygulama için `KatalogUygulamasi.java` adlı yeni bir kopya açın. Dosya adıyla public sınıf adını birlikte değiştirin. Adımlar sonunda yalnız geçerli derslerin bulunduğu listeyi, bozuk satır numarasını ve açık kontenjanlı ders kodlarını elde edeceksiniz.

### Adım 1 — Ders ve metin arasında dönüşüm kurun

Başlangıç programı `Ders` record'undaki dört alanı `satiraCevir` ile noktalı virgülle birleştirir. `satirdanOku` ile aynı alanlardan bir `Ders` kurar. Kutucuklara sırasıyla kod, ad, kredi ve boş yer yazın. `NYP103` satırını aynen geçirerek Türkçe ad ile iki sayının kaybolmadığını görün. Ayrı kopyada son alanı geçici olarak 0 yaparak yeni nesnenin önceki dersle neden eşit sayılmayacağını düşünün. Daha sonra başlangıç değerini geri yükleyin.

<!-- CODE_META
code_id: ch14_dosya_test_lab_code_006
file: KatalogBaslangici.java
validation_mode: runnable
language: java
-->
```java
record Ders(String kod, String ad, int kredi, int bosYer) {}

final class KatalogDeposu {
    static final String BASLIK = "kod;ad;kredi;bosYer";

    static String satiraCevir(Ders ders) {
        return ders.kod() + ";" + ders.ad() + ";" + ders.kredi() + ";" + ders.bosYer();
    }

    static Ders satirdanOku(String metin) {
        String[] a = metin.split(";", -1);
        if (a.length != 4 || a[0].isBlank() || a[1].isBlank()) {
            throw new IllegalArgumentException("Dört dolu alan bekleniyor.");
        }
        int kredi;
        int bosYer;
        try {
            kredi = Integer.parseInt(a[2]);
            bosYer = Integer.parseInt(a[3]);
        } catch (NumberFormatException hata) {
            throw new IllegalArgumentException("Kredi ve boş yer tamsayı olmalı.", hata);
        }
        if (kredi < 1 || bosYer < 0) { throw new IllegalArgumentException("Kredi veya boş yer aralık dışında."); }
        return new Ders(a[0], a[1], kredi, bosYer);
    }
}

public class KatalogBaslangici {
    public static void main(String[] args) {
        Ders ilk = new Ders("NYP103", "Veri Yapıları", 5, 3);
        String satir = KatalogDeposu.satiraCevir(ilk);
        System.out.println(satir);
        System.out.println("Eşit: " + ilk.equals(KatalogDeposu.satirdanOku(satir)));
    }
}
```
<!-- OUTPUT_FOR: ch14_dosya_test_lab_code_006 -->
```text
NYP103;Veri Yapıları;5;3
Eşit: true
```

**Kendini denetle**

- İlk satır `NYP103;Veri Yapıları;5;3`, ikinci satır `Eşit: true` olmalı.
- Kredinin dizge olarak kalmadığını ve boş yerle yer değiştirmediğini kontrol edin.
- Bir koşulu değiştirirken iki dönüşüm metodunun da aynı sütun sırasını kullandığından emin olun.

### Adım 2 — Üç dönüşüm denetimi ekleyin

Gidiş-dönüş kontrolünü koruyun. Buna ek olarak `NYP101;Yazılım;4` metnini eksik alan, `NYP102;Algoritmalar;uc;1` metnini sayı olmayan kredi durumu olarak kullanın. Her deneme, diğerine geçilebilmesi için kendi yakalama yoluna sahip olsun. Bir yardımcı metot, verilen satırın kabul edilmesi durumunda başarısızlık yazabilir. İstisna yakalanırsa kendi beklenen iletinizi gerçek iletiyle karşılaştırın.

Sadece herhangi bir istisna oluşmasına bakmak, yanlış kontrolün çalıştığını gizleyebilir. İlk girdide alan sayısı, ikincisinde kredi dönüşümü sorun olmalıdır. Birinden diğerine geçerken metinlerin sütun sayısını ayrı ayrı sayın. Her iki görüntüde de dört sayısı yazılmış olsa bile bunun bir kredi değeri mi, bir alan konumu mu olduğuna bakın.

**Kendini denetle**

- Dönüşümün iki ilk çıktı satırı aynı kalmalı.
- `GEÇTİ: eksik alan` ve `GEÇTİ: sayı olmayan kredi` görülmeli.
- Beklenen iletilerin büyük ve küçük harfleri ile noktalamasını çözümdeki iletilerle karşılaştırın.

Bu aşamanın sonunda ayrıştırıcınıza bir de `NYP101;Yazılım;4;` satırını verin. Dört alan bulunmasına rağmen sonuncusu boş olduğundan sayıya dönüşümün başarısız olması beklenir. Bir önceki eksik alan örneği üç sütun üretirken bu örnek dört sütun üretir. Bu iki sınamayı yan yana tutmak, bir hatayı yalnız alan sayısıyla açıklamadığınızı gösterir. Deneme kodunu son programda bırakmanız gerekmez. İki farklı hata nedenini kâğıtta ayırmanız yeterlidir.

### Adım 3 — Geçici dizinde dosyayı yazın

`KatalogDeposu` içine `kaydet(List<Ders> dersler, Path dosya)` ekleyin. Dosya yolu metodun parametresi olsun. İlk satıra `kod;ad;kredi;bosYer` başlığını koyun, sonra listedeki dersleri sırayla dönüştürün. Metni LF satır sonlarıyla kurup açık `StandardCharsets.UTF_8` ile yazın. `main` içindeki örnekte `Files.createTempDirectory` ile dizin oluşturun ve `katalog.csv` adını ona göre çözün. `finally` bölümüne önce dosyayı, sonra dizini silecek çağrıları ekleyin. Bu temizliği yükleme tamamlandıktan sonra devreye almayı beklemeyin.

Yazmayı kısa süreli denetlemek için aynı programda `readAllLines` çağrısıyla ham satır sayısına bakın. Geçici çıktıyı doğruladığınızda deneme satırını kaldırabilirsiniz. Dosyayı elinizle açmak için mutlak yolu yazdırmanız gerekmez.

**Kendini denetle**

- Üç dersle başlık dâhil dört fiziksel satır olmalı.
- İlk çağrıdan sonra ikinci kez `kaydet` çağırdığınızda başlık çoğalmamalı.
- Program bittiğinde oluşturduğunuz geçici dosya ve dizin silinmeli.

### Adım 4 — Başlığı ve bozuk satırı ayırın

`yukle(Path dosya)` metodunda okuyucuyu kaynakla try içinde açın. İlk `readLine` çağrısında başlığı karşılaştırın. Başlık geçerliyse bir sonraki fiziksel satırın numarasını iki olarak izleyin. Her satırı `satirdanOku` ile dönüştürün. Başarılı dönüşümü listeye ekleyin. Geçersiz girdide kendi belirlediğiniz nedeni ve sıra numarasını yazıp sıradaki satıra geçin. `IOException` dosyanın açılması veya okunmasıyla ilgilidir. Tek bir veri satırından gelen `IllegalArgumentException` ile aynı yerde yakalanmamalıdır.

Tam program `NYP101`, `NYP103` ve `NYP104` satırlarını sakladıktan sonra `NYP102;Algoritmalar;uc;1` satırını bilerek en sona ekler. Bu ekleme yalnız hata yolunu denemek içindir. Fiziksel satır numarasını tahmin ederken ilk başlığı da sayın.

**Kendini denetle**

- Hata `Satır 5: Kredi ve boş yer tamsayı olmalı.` iletisiyle çıkmalı.
- `Yüklenen: 3` satırı gelmeli. Bozuk satır geçerli listeye girmemeli.
- Sayı dört görünüyorsa başlıkla bozuk satırın hangi aşamada işlendiğini ayrı ayrı izleyin.

### Adım 5 — Boş yeri olan dersleri listeleyin

Yüklenen katalog üzerinden Bölüm 11'deki gibi bir akış kurun. Önce `bosYer() > 0` koşulunu kullanın. Ardından yalnız kodları çıkarıp sırayla listeleyin. İlk katalogdaki `NYP101` sıfır, `NYP103` üç ve `NYP104` iki boş yer taşır. Bu değerler filtre sonucunu gözden geçirmek için yeterlidir. Tüm yüklenen listeyi değiştirmeden yalnız rapor için daha küçük bir kod listesi üretin.

**Kendini denetle**

- `Katalog eşitliği: true` satırı ile yeniden yüklenen bütün listeyi doğrulayın.
- `Boş yeri olan: NYP103, NYP104` satırı yükleme sırasını izlemeli.
- `NYP101` görünüyorsa yalnız toplam krediye bakmadığınızı ve doğru erişimciyi kullandığınızı kontrol edin.

Yalnız filtrelemenin çalıştığını görmek için ayrı kopyada `NYP104` dersinin boş yerini geçici olarak sıfıra indirin. Yüklenen kayıt sayısı üç, katalog eşitliği doğru kalmalı. Yalnız uygun kodlar listesi bir öğeye düşmelidir. Değişiklik yazmadan önce başlangıç listesinde yapıldığı için, tekrar yüklenen değerlerin de güncellenmesi beklenir. Filtre sonucunu üretmek için listeyi silen veya dersleri yeniden sıralayan bir metot kullandıysanız katalog eşitliği kontrolüyle yeniden karşılaştırın.

### Adım 6 — İki JUnit 5 testi yazın

Çözümü açmadan `KatalogDeposuTest` sınıfında iki ayrı `@Test` metodu yazın. İlkinde bir dersi satıra çevirip yeniden okuyun ve `assertEquals` ile özgün dersle karşılaştırın. İkincisinde `"NYP101;Yazılım;4"` girdisinin `IllegalArgumentException` ürettiğini `assertThrows` ile doğrulayın. Testleri üretim sınıflarıyla aynı pakette çalıştırın. İlk testin beklenen değerini değiştirip başarısızlığı gözleyin, sonra geri alın. Sayı olmayan kredi için üçüncü test isteğe bağlıdır.

**Kendini denetle**

- Sınanan iki üretim metodunun adları `satiraCevir` ve `satirdanOku` olmalı.
- Gidiş-dönüşte beklenen ders ilk argümanda, gerçek ders ikinci argümanda olmalı.
- Geçersiz girdi için istisnayı doğrudan fırlatmak yerine çağrıyı `assertThrows` içine verin.

Kapanış denemesi için programı üç dersle tekrar çalıştırın ve ekrana çıkan ilk ret ile son rapor satırını kontrol edin. Daha sonra çalışma klasörünü inceleyin. Burada `katalog.csv` görüyorsanız uygulama, kendi oluşturduğu geçici yolun yerine sabit göreli ad kullanıyor olabilir. Temizlik mesajını eklemekten önce gerçekten hangi `Path` nesnesinin yazma ve silme çağrılarına gönderildiğine bakın.

**Takılırsanız üç ipucunu sırayla açın.** Her ipucundan sonra yeniden deneyin.

1. Satırın son alanı boşsa ne olur?
2. Önce sütun sayısını, sonra içerikleri ve sayıları doğrulayın.
3. Şu parçayı kendi değişken adlarınıza uyarlayın — `satir.split(";", -1)`

**Çıktı kontrolü.** Kod deposunun tamamını indirdiyseniz föy klasöründe `testler/README.md` yönergelerini izleyin. Denetim seçilmiş çıktı satırlarını karşılaştırır.

**İsteğe bağlı dönem projesi · Hafta 14 — Dosyada saklama ve test.** Kod deposunda `donem/Hafta14.java` dosyasını çalıştırın. Önceki haftaya göre eklenen kuralı ve bunu sınayan bir girdiyi yazın.

## Ek görevler

**İsteğe bağlı · İleri düzey · görev başına 15–25 dk.** Bu süre ana çalışmaya dahil değildir.

1. Başarılı kayıttan sonra `Files.lines` ile ilk iki satırı okuyun. Akışı kaynakla try içinde açın.
   **İpucu:** Akış tembel çalışır ve altında açık bir dosya kaynağı tutabilir.
2. Hiç dosya yoksa boş katalog göstermeyi, diğer okuma hatalarını bildirmeyi seçin. Deneme için geçici dizinde henüz yazılmamış sabit adlı bir yol kullanın.
   **İpucu:** Yalnız yokluk durumunu ayrı ele alın. Her `IOException` için boş liste dönmeyin.
3. Ders adına noktalı virgül koyduğunuzda sütunların nasıl kaydığını kâğıtta gösterin. Böyle bir adın reddedileceği ya da destekleneceği bir biçim kuralı yazın.
   **İpucu:** Tırnaklama eklemek, sıradan bir `split` çağrısından farklı bir ayrıştırma gerektirir.
4. Ek A için bir yeni denetim fikri hazırlayın. Başlangıç koşulunu, çağıracağınız işlemi ve beklenen sonucu birer cümleyle yazın.
   **İpucu:** Bir kredi sınırı veya yinelenen bir başvuru belirgin bir sınama sunar.

## Çözümler

### Görev 1

**Adresin son iki bileşeni.** `resolve` göreli yolu ekler. `normalize` aktarma bileşeni ile ardından gelen `..` parçasını eler. Son dosya bileşeni `notlar.csv`, üst yolun adı `2027` olur. Ek denemede elenen adın değiştirilmesi bu iki sonucu etkilemez.

<!-- OUTPUT_FOR: ch14_dosya_test_lab_code_001 -->
```text
notlar.csv
2027
```

**Okuyucu ne zaman kapanır?** İlk satır yazılır, ikinci satır istisna yolunu açar. Kaynakla try okuyucuyu kapatır ve ancak ardından yakalama bloğu çalışır. Üçüncü satırın çıktısı yoktur. Ek denemede hata işareti kaldırılırsa üçüncü satır görülebilir, kapanış da normal yolda yine gerçekleşir.

<!-- OUTPUT_FOR: ch14_dosya_test_lab_code_002 -->
```text
NYP101
Okuyucu kapandı.
Yakalandı: IOException
```

**Boş son sütun.** Varsayılan ayırma, boş son alanı saklamadığı için üç alan bulur. Negatif sınırla yapılan ayırma dördüncü alanı boş dizge olarak saklar. Dördüncü alanın olması ile bu alanın bir sayı taşıması farklı denetimlerdir.

<!-- OUTPUT_FOR: ch14_dosya_test_lab_code_003 -->
```text
3
4
Son alan boş: true
```

**Geçen ve kalan denetimler.** Birinci bölümden 85 çıkar. İkinci bölümden 82 çıkar ve ancak o aşamadan sonra `double` tipine geçilir. Diğer biçim verilse de 82,50 oluşmaz. İkinci ifadede `2.0` kullanıldığında tekrar çalıştırılan özet `Sonuç: 2/2` olur.

<!-- OUTPUT_FOR: ch14_dosya_test_lab_code_004 -->
```text
GEÇTİ: tam bölüm
KALDI: kesirli bölüm (beklenen=82,50, gerçek=82,00)
Sonuç: 1/2
```

### Görev 2

Yazma çağrısında ekleme seçeneği kaldırılmıştır. Bu kullanımdaki varsayılan yazma, dosyayı yoksa kurar, varsa metni yazmadan önce önceki içeriğini keser. İkinci kaydetmeden sonra dosyadaki başlık ve veri satırları, son gönderilen listenin metnidir. Okuma aşamasında aynı kodlar için ayıklama yapılmadığı için düzeltmenin etkisi doğrudan satır sayısında görülebilir.

<!-- CODE_META
code_id: ch14_dosya_test_lab_code_007
file: TekKayit.java
validation_mode: runnable
language: java
-->
```java
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;

public class TekKayit {
    public static void main(String[] args) {
        try {
            Path dizin = Files.createTempDirectory("jnyp-");
            Path dosya = dizin.resolve("transkript.csv");
            try {
                String baslik = "kod;ad;kredi;bosYer";
                String metin = String.join("\n", List.of(baslik,
                        "NYP101;Yazılım;4;0", "NYP103;Veri Yapıları;5;3", "NYP105;Ağlar;2;0")) + "\n";
                for (int kayit = 0; kayit < 2; kayit++) {
                    Files.writeString(dosya, metin, StandardCharsets.UTF_8);
                }
                List<String> satirlar = Files.readAllLines(dosya, StandardCharsets.UTF_8);
                long veri = satirlar.stream().filter(s -> !s.equals(baslik)).count();
                long baslikSayisi = satirlar.stream().filter(baslik::equals).count();
                System.out.println("Başlık sayısı: " + baslikSayisi);
                System.out.println("Veri kaydı: " + veri);
                System.out.println(veri == 3 ? "GEÇTİ: kayıt sayısı"
                        : "KALDI: kayıt sayısı (beklenen=3, gerçek=" + veri + ")");
            } finally {
                try { Files.deleteIfExists(dosya); }
                finally { Files.deleteIfExists(dizin); }
            }
        } catch (IOException hata) {
            System.out.println("Dosya işlemi: " + hata.getClass().getSimpleName());
        }
    }
}
```
<!-- OUTPUT_FOR: ch14_dosya_test_lab_code_007 -->
```text
Başlık sayısı: 1
Veri kaydı: 3
GEÇTİ: kayıt sayısı
```

Yeni bir `APPEND` denemesi yaparken ilk ve ikinci listeyi farklı tutup sorunu daha görünür kılabilirsiniz. Birinci listeden kaldırdığınız bir kod ikinci dosya içeriğinde bulunuyorsa, sorun kayıtları okurken değil, eski dosya içeriğinin saklanmış olmasındadır. Tekrar kaydetmenin başarılı olduğunu yalnız aynı kaydı iki kez görmemeye göre değerlendirmeyin. Son dosyanın son listenin sırasını ve son listeye ait bütün değerleri taşıdığına da bakın.

### Görev 3

Tamamlanmış program, bellekteki üç dersi dosyaya yazıp dördüncü veri satırını bir deneme hatası olarak ekler. Başlık karşılaştırması okuma döngüsünden önce yapılır. `satirdanOku` eksik alan veya geçersiz sayı yüzünden bir değer üretemezse yalnız o satır raporlanır. Üç sağlam ders sırayla korunur. En son akış, tüm katalog eşitliği denetlendikten sonra pozitif boş yeri olan dersleri seçer.

<!-- CODE_META
code_id: ch14_dosya_test_lab_code_008
file: KatalogUygulamasi.java
validation_mode: runnable
language: java
-->
```java
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.io.BufferedReader;
import java.nio.file.StandardOpenOption;
import java.util.ArrayList;
import java.util.List;

record Ders(String kod, String ad, int kredi, int bosYer) {}

final class KatalogDeposu {
    static final String BASLIK = "kod;ad;kredi;bosYer";

    static String satiraCevir(Ders ders) {
        return ders.kod() + ";" + ders.ad() + ";" + ders.kredi() + ";" + ders.bosYer();
    }

    static Ders satirdanOku(String metin) {
        String[] a = metin.split(";", -1);
        if (a.length != 4 || a[0].isBlank() || a[1].isBlank()) {
            throw new IllegalArgumentException("Dört dolu alan bekleniyor.");
        }
        int kredi;
        int bosYer;
        try {
            kredi = Integer.parseInt(a[2]);
            bosYer = Integer.parseInt(a[3]);
        } catch (NumberFormatException hata) {
            throw new IllegalArgumentException("Kredi ve boş yer tamsayı olmalı.", hata);
        }
        if (kredi < 1 || bosYer < 0) { throw new IllegalArgumentException("Kredi veya boş yer aralık dışında."); }
        return new Ders(a[0], a[1], kredi, bosYer);
    }
    static void kaydet(List<Ders> dersler, Path dosya) throws IOException {
        List<String> metin = new ArrayList<>(List.of(BASLIK));
        for (Ders ders : dersler) { metin.add(satiraCevir(ders)); }
        Files.writeString(dosya, String.join("\n", metin) + "\n", StandardCharsets.UTF_8);
    }

    static List<Ders> yukle(Path dosya) throws IOException {
        List<Ders> dersler = new ArrayList<>();
        try (BufferedReader okuyucu = Files.newBufferedReader(dosya, StandardCharsets.UTF_8)) {
            if (!BASLIK.equals(okuyucu.readLine())) { throw new IOException("Başlık geçersiz."); }
            String metin;
            int no = 1;
            while ((metin = okuyucu.readLine()) != null) {
                no++;
                try { dersler.add(satirdanOku(metin)); }
                catch (IllegalArgumentException hata) {
                    System.out.println("Satır " + no + ": " + hata.getMessage());
                }
            }
        }
        return List.copyOf(dersler);
    }
}

public class KatalogUygulamasi {
    static void reddiDene(String ad, String metin, String beklenen) {
        try {
            KatalogDeposu.satirdanOku(metin);
            System.out.println("KALDI: " + ad);
        } catch (IllegalArgumentException hata) {
            System.out.println((beklenen.equals(hata.getMessage()) ? "GEÇTİ: " : "KALDI: ") + ad);
        }
    }

    public static void main(String[] args) {
        List<Ders> ilk = List.of(new Ders("NYP101", "Yazılım", 4, 0),
                new Ders("NYP103", "Veri Yapıları", 5, 3), new Ders("NYP104", "Tasarım", 4, 2));
        String satir = KatalogDeposu.satiraCevir(ilk.get(1));
        System.out.println(satir);
        System.out.println("Eşit: " + ilk.get(1).equals(KatalogDeposu.satirdanOku(satir)));
        reddiDene("eksik alan", "NYP101;Yazılım;4", "Dört dolu alan bekleniyor.");
        reddiDene("sayı olmayan kredi", "NYP102;Algoritmalar;uc;1", "Kredi ve boş yer tamsayı olmalı.");
        try {
            Path dizin = Files.createTempDirectory("jnyp-");
            Path dosya = dizin.resolve("katalog.csv");
            try {
                KatalogDeposu.kaydet(ilk, dosya);
                Files.writeString(dosya, "NYP102;Algoritmalar;uc;1\n",
                        StandardCharsets.UTF_8, StandardOpenOption.APPEND);
                List<Ders> yuklenen = KatalogDeposu.yukle(dosya);
                System.out.println("Yüklenen: " + yuklenen.size());
                System.out.println("Katalog eşitliği: " + ilk.equals(yuklenen));
                List<String> uygun = yuklenen.stream().filter(d -> d.bosYer() > 0).map(Ders::kod).toList();
                System.out.println("Boş yeri olan: " + String.join(", ", uygun));
            } finally {
                try { Files.deleteIfExists(dosya); }
                finally { Files.deleteIfExists(dizin); }
            }
        } catch (IOException hata) {
            System.out.println("Dosya işlemi: " + hata.getClass().getSimpleName());
        }
    }
}
```
<!-- OUTPUT_FOR: ch14_dosya_test_lab_code_008 -->
```text
NYP103;Veri Yapıları;5;3
Eşit: true
GEÇTİ: eksik alan
GEÇTİ: sayı olmayan kredi
Satır 5: Kredi ve boş yer tamsayı olmalı.
Yüklenen: 3
Katalog eşitliği: true
Boş yeri olan: NYP103, NYP104
```

JUnit testi, `KatalogUygulamasi.java` içindeki `KatalogDeposu` ve `Ders` ile aynı pakette yer alır. Geçerli değer üretmeyen iki testin girdileri aynı değildir. Birinde sütun eksiktir, ötekinde doğru sayıda sütun bulunmasına rağmen tamsayı ayrıştırması başarısızdır.

<!-- CODE_META
code_id: ch14_dosya_test_lab_code_009
file: KatalogDeposuTest.java
validation_mode: review_only
language: java
-->
```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import org.junit.jupiter.api.Test;

class KatalogDeposuTest {
    @Test
    void dersGidisDonusteKorunur() {
        Ders beklenen = new Ders("NYP103", "Veri Yapıları", 5, 3);
        assertEquals(beklenen, KatalogDeposu.satirdanOku(KatalogDeposu.satiraCevir(beklenen)));
    }

    @Test
    void eksikAlanReddedilir() {
        IllegalArgumentException hata = assertThrows(IllegalArgumentException.class,
                () -> KatalogDeposu.satirdanOku("NYP101;Yazılım;4"));
        assertEquals("Dört dolu alan bekleniyor.", hata.getMessage());
    }

    @Test
    void sayiOlmayanKrediReddedilir() {
        assertThrows(IllegalArgumentException.class,
                () -> KatalogDeposu.satirdanOku("NYP102;Algoritmalar;uc;1"));
    }
}
```

Bir denetim başarısız olduğunda önce kodun hangi aşamada yanlış veriyi kullandığını işaretleyin. Eşitlik yanlış, yükleme sayısı doğruysa ders nesnelerinden birinin alanı farklı kurulmuş olabilir. Satır numarası yanlış ama ret nedeni doğruysa sayacın başlığı okuyunca hangi değerden başladığına bakın. Katalog eşit olduğu hâlde boş kontenjan listesi hatalıysa dosyayı yeniden yazmak yerine akışın koşuluna dönün. Birbiriyle ilişkili bu üç belirti üç ayrı sınırda ortaya çıkar.

### Ek görevler

`Files.lines` kullanılıyorsa kaynakla try bloğunun içinde bir son işlem yapın. Örneğin ilk iki satırı almak için `limit(2).toList()` kullanabilirsiniz. Kendiliğinden kapanmasını beklemeyin. Katalog yazılıp okunuyorsa, geçici dosyayı silme adımından önce akış bloğu bitmiş olmalıdır.

Yolun yokluğunu ayrı ele almanın bir yolu, `NoSuchFileException` yakalayıp boş liste oluşturmaktır. `Files.exists` bir ön gözlem sağlar, fakat dosya gözlem ile okuma arasında kaybolabilir. Ayrıca erişim belirlenemiyorsa yoklukla aynı sonucu verebilir. Başka bir okuma hatasında boş katalog gösterilirse, önceden kaydedilmiş verinin bulunmadığı izlenimi oluşur.

Alan içinde noktalı virgül örneği için `NYP104;Tasarım; Atölye;4;2` satırında kaç metin parçası elde edildiğini sayın. Ders adı mümkün olduğunca geniş bir ad alanı taşıyacaksa geliştirilecek biçim bu içerik ayrımlarını temsil edebilmelidir. Basit öğretim biçiminde en kısa karar, kaydetmeden önce böyle bir adı reddetmek ve nedenini kullanıcıya bildirmektir.

Ek A için örneğin bir başvurunun toplam krediyi tam sınıra getirdiği durumu seçebilirsiniz. Sonra bir kredi daha eklendiğinde kabul kararının nasıl değişmesi gerektiğini yazın. Beklentiyi sadece ekrandaki metne bağlamayın. Kayıt sayısı veya toplam kredi gibi bir durum değişikliğini de seçerseniz sonraki denemede hangi davranışı doğruladığınız belli olur.
