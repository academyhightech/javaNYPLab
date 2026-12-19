---
title: "Föy 12: Modern Java Yapıları: enum, record, sealed ve Pattern Matching"
subtitle: "Java ile Nesneye Yönelik Programlama — Laboratuvar Kitabı"
author: "Prof. Dr. İsmail KIRBAŞ"
date: "2027"
lang: tr-TR
documentclass: report
toc: true
toc-depth: 3
numbersections: true
project-alias: java-ile-nesneye-yonelik-programlama-lab
chapter-alias: foy12_modern_java
chapter_id: foy12_modern_java
chapter_type: core
automation_profile: academic_technical_book_v1
numbering: auto
qr_policy: none
companion-chapter: ch12_modern_java
---

# Föy 12: Modern Java Yapıları: enum, record, sealed ve Pattern Matching

## Bu föyde

Ön koşul Bölüm 12'yi okumaktır. Yaklaşık 75 dakika ayırın. İlk göreve 15–20 dakika, hata ayıklamaya yaklaşık 15 dakika ve mini uygulamaya yaklaşık 40 dakika ayırabilirsiniz. Bu föy isteğe bağlıdır, kendi başınıza ilerleyebilirsiniz. Görevleri tamamladıktan sonra en sondaki çözümlerle kendi çıktınızı karşılaştırın.

- Enum sabitlerinin bildirim sırasını ve karşılaştırma sonucunu tahmin edin.
- Record örneklerini eşitlik ve kimlik bakımından karşılaştırın.
- Korumalı bir switch kolunun ardından hangi kolun deneneceğini izleyin.
- Dönem not dökümünü kurup izin listesi değiştiğinde derleyicinin verdiği tepkiyi gözlemleyin.

**Bölüm Kod Deposu:** Bu föydeki Java programlarının ve çözümlerinin tamamına GitHub üzerinden erişebilirsiniz: [javaNYPKodlar — Föy 12](https://github.com/bmdersleri/javaNYPKodlar/tree/main/lab/foy12_modern_java)

![Kod sayfası QR](assets/foy12_modern_java_qr_sayfa.png){width=2cm}

## Hazırlık

Terminalde `java -version` komutuyla sürümün 25 olduğunu doğrulayın. Uygun sürüm yoksa Bölüm 1'deki kurulum ve yol ayarlarına dönün. Yalnızca bu föy için bir çalışma klasörü açın. Her programı kodun üstündeki dosya adıyla UTF-8 olarak kaydedin. Örneğin `java NotSirasi.java` komutu kaynak dosyayı tek başına çalıştırır. Aynı üst düzey tür adları farklı programlarda yeniden kullanıldığından komutları dosya dosya çalıştırın. Derleyici deneyi için ayrıca `javac -version` ile aynı sürümü doğrulayın. Bu föy için `--enable-preview` bayrağı gerekmez.

## Görev 1: Kodu oku, çıktıyı tahmin et

**Temel düzey · 20 dk.**

Her programda önce beklediğiniz çıktıyı satır satır kâğıda yazın. Bir satırın hangi ifadeden geldiğini yanına not edin. Sonra dosyayı çalıştırın ve ilk farkın hangi satırda olduğunu bulun. Yalnızca sonuçları okumak yerine, farkın yanlış sıra tahmininden, yanlış karşılaştırmadan ya da metin birleştirme sırasından gelip gelmediğini belirtin. İlk turda programlarda değişiklik yapmayın. Çözümler bölümündeki çıktılar özgün programlar içindir.

Tahmin kâğıdınızda istisna beklediğiniz bir yer varsa, bunun hangi satırda ve hangi koşulda ortaya çıkacağını da yazın. Çalışan örneklerde beklenmedik bir derleyici iletisi çıkarsa önce kopyalanan dosyanın adını ve eşleşen public sınıfı kontrol edin. Ardından parantezleri ve tırnakları karşılaştırın. Kod bir kez çalıştıktan sonra yaptığınız deney değişikliklerini ayrı bir kopyada tutarsanız, özgün çıktı ile deney çıktısını çözümlerde karıştırmazsınız.

### Görev 1.1 — Notların sırası

Döngünün kaç satır yazacağını belirleyin. Her satır için `name()` ve `ordinal()` sonuçlarını ayrı bir sütuna yazın. Son satırın hangi iki sabiti karşılaştırdığını ve ifadenin doğru olup olmadığını ayrıca not edin. Programı denedikten sonra, bir kopyada `BA` ile `BB`'nin bildirimdeki konumlarını değiştirin. Yeni çıktıda değişmesini beklediğiniz satırları tahmin edin. Sabitlerin adları aynı kaldığına göre gözlediğiniz değişimin hangi bilgiden kaynaklandığını tek cümleyle yazın. Bölüm 12, Şekil 12.2'ye dönerek çizimdeki bildirim ve sıra ilişkisini kontrol edebilirsiniz.

<!-- CODE_META
code_id: ch12_modern_java_lab_code_001
file: NotSirasi.java
validation_mode: runnable
language: java
-->
```java
enum HarfNotu { AA, BA, BB, CB, FF }

public class NotSirasi {
    public static void main(String[] args) {
        for (HarfNotu harf : HarfNotu.values()) {
            System.out.println(harf.name() + " " + harf.ordinal());
        }
        System.out.println(HarfNotu.BA.compareTo(HarfNotu.BB) < 0);
    }
}
```

### Görev 1.2 — Ayrı nesneler, aynı değerler

Üç satırın bileşenlerini ayrı bir tabloda yazın. İlk ve ikinci nesneyi önce bileşenler açısından, sonra hangi `new` çağrısından geldikleri açısından karşılaştırın. Üçüncü nesnede ilk farklı bileşenin hangisi olduğunu işaretleyin. Son satır için record tipinin ve bileşen adlarının nerelerde görüneceğini köşeli parantezler dâhil tahmin edin. İsterseniz bir kopyada ikinci değişkeni yeni bir satır kurmak yerine ilk değişkene bağlayın ve yalnızca hangi çıktı satırının değişeceğini önceden yazın. Sonucu Bölüm 12, Şekil 12.3 ile karşılaştırın.

<!-- CODE_META
code_id: ch12_modern_java_lab_code_002
file: SatirKarsilastir.java
validation_mode: runnable
language: java
-->
```java
enum Donem { GUZ, BAHAR }
enum HarfNotu { AA, BA, BB, CB, FF }

record TranskriptSatiri(Donem donem, String kod, int kredi, HarfNotu harf) {}

public class SatirKarsilastir {
    public static void main(String[] args) {
        TranskriptSatiri ilk = new TranskriptSatiri(Donem.GUZ, "NYP101", 4, HarfNotu.AA);
        TranskriptSatiri ikinci = new TranskriptSatiri(Donem.GUZ, "NYP101", 4, HarfNotu.AA);
        TranskriptSatiri ucuncu = new TranskriptSatiri(Donem.BAHAR, "NYP101", 4, HarfNotu.AA);
        System.out.println(ilk.equals(ikinci));
        System.out.println(ilk == ikinci);
        System.out.println(ilk.equals(ucuncu));
        System.out.println(ucuncu);
    }
}
```

### Görev 1.3 — Korumalı kolun izini sürmek

Her ders için üç sütun hazırlayın. Birinci sütunda zorunlu ders sınamasını, ikinci sütunda seçmeli ders sınaması ve kredi koşulunu, üçüncü sütunda genel seçmeli kolunu değerlendirin. Bir kol seçildikten sonra sonraki sütunları boş bırakın. Kodu çalıştırınca üç satırın hangisinde kredi koşulunun sonucu belirlediğini bulun. Ardından koşulu geçici olarak `s.kredi() >= 2` yapın. Bu değişikliğin yalnızca bir sonuç satırını etkilediğini doğrulayın ve deney bitince eşiği dörde döndürün.

<!-- CODE_META
code_id: ch12_modern_java_lab_code_003
file: KorumaliDurum.java
validation_mode: runnable
language: java
-->
```java
import java.util.List;

sealed interface Ders permits ZorunluDers, SecmeliDers {
    String kod();
    String ad();
    int kredi();
}

record ZorunluDers(String kod, String ad, int kredi) implements Ders {}
record SecmeliDers(String kod, String ad, int kredi, String alan) implements Ders {}

public class KorumaliDurum {
    static String etiket(Ders ders) {
        return switch (ders) {
            case ZorunluDers z -> "Zorunlu";
            case SecmeliDers s when s.kredi() >= 4 -> "Yüksek kredili seçmeli";
            case SecmeliDers s -> "Seçmeli";
        };
    }

    public static void main(String[] args) {
        List<Ders> dersler = List.of(new ZorunluDers("NYP101", "Yazılım", 4),
                new SecmeliDers("NYP104", "Tasarım", 4, "Tasarım"),
                new SecmeliDers("NYP105", "Ağlar", 2, "Ağ Teknolojileri"));
        for (Ders ders : dersler) {
            System.out.println(ders.kod() + " -> " + etiket(ders));
        }
    }
}
```

### Görev 1.4 — Bileşenleri yeni sırada yazmak

Dört bileşeni record başlığındaki sırayla listeleyin. Ardından `println` ifadesindeki ilk ve son değeri işaretleyerek çıktıyı yazın. `Object` türündeki değişkenin eşleştiği kolun içine girildiğini hangi satırdan anlayacağınızı belirleyin. Ek bir sınama için ayrı kopyada `veri` değişkenine `"NYP104"` atayın. İlk programla aynı ders kodu metni bulunmasına rağmen bu kez neden çıktı gelmediğini tahmin edin ve çalıştırın. Bölüm 12, Şekil 12.6'da tip sınamasının hangi panelde yer aldığını kontrol edin.

<!-- CODE_META
code_id: ch12_modern_java_lab_code_004
file: DesenleAyir.java
validation_mode: runnable
language: java
-->
```java
enum Donem { GUZ, BAHAR }
enum HarfNotu { AA, BA, BB, CB, FF }

record TranskriptSatiri(Donem donem, String kod, int kredi, HarfNotu harf) {}

public class DesenleAyir {
    public static void main(String[] args) {
        Object veri = new TranskriptSatiri(Donem.BAHAR, "NYP104", 4, HarfNotu.BB);
        if (veri instanceof TranskriptSatiri(var donem, var kod, var kredi, HarfNotu harf)) {
            System.out.println(kod + " | " + harf + " | " + donem + " | " + kredi);
        }
    }
}
```

## Görev 2: Hata ayıklama

**Orta düzey · 15 dk.**

Bir raporda Veri Yapıları dersi beş kredi ve `BB`, Tasarım dersi dört kredi ve `CB` olarak yer alıyor. Raporun kullandığı sözleşmeye göre bu iki katsayı sırasıyla 3,00 ve 2,50. Program daha sonra `CC` sabitini de tanıyacak biçimde genişletilmiş. Bu iki satırın notları ve kredileri değişmediği hâlde raporda hesaplanan ortalama düşmüş. Önce programı olduğu gibi kaydedip çalıştırın. Üç çıktı satırından hangisinin yanlış başladığını, hangisinin bu hatadan türediğini ayırın.

<!-- CODE_META
code_id: ch12_modern_java_lab_code_005
file: KaymisKatsayi.java
validation_mode: runnable
language: java
-->
```java
import java.util.Locale;

enum HarfNotu {
    AA, BA, BB, CC, CB, FF;

    double katsayi() {
        return this == FF ? 0.0 : 4.0 - ordinal() * 0.5;
    }
}

public class KaymisKatsayi {
    public static void main(String[] args) {
        HarfNotu ilk = HarfNotu.BB;
        HarfNotu ikinci = HarfNotu.CB;
        System.out.println("BB: " + String.format(Locale.ROOT, "%.2f", ilk.katsayi()));
        System.out.println("CB: " + String.format(Locale.ROOT, "%.2f", ikinci.katsayi()));
        double ortalama = (5 * ilk.katsayi() + 4 * ikinci.katsayi()) / 9;
        System.out.println("Ortalama: " + String.format(Locale.ROOT, "%.2f", ortalama));
    }
}
```
<!-- OUTPUT_FOR: ch12_modern_java_lab_code_005 -->
```text
BB: 3.00
CB: 2.00
Ortalama: 2.56
```

1. **Birinci ipucu.** Ortalamanın payını kâğıtta hesaplayın. Ders başına katkıyı yazınca sorun kredilerde mi, katsayılardan birinde mi anlaşılır. Bölme işlemini ancak paydaki iki çarpımı denetledikten sonra inceleyin.
2. **İkinci ipucu.** `CB` sabitinin bildirim konumunu sıfırdan sayın. `CC` eklenmeden önce hangi konumda olacağını not edin. `ordinal()` ile elde edilen konumu formüle yerleştirip ekrandaki katsayıyla karşılaştırın.
3. **Üçüncü ipucu.** Her sabite katsayıyı açıkça verin ve aynı değeri örnek alanında taşıyın. Bu görevde `CC` için 2,00 kullanın. `FF` için sıfır, mevcut diğer notlar için Bölüm 12'deki değerler geçerlidir.

Düzeltme sırasında kredileri ve ortalama hesabını olduğu gibi bırakın. `CB` için 2,50 elde edince, eski formülde neden yalnızca `ordinal()` değerini bir azaltmanın güvenilir bir çözüm olmayacağını yazın. Ardından ayrı kopyada `CC` sabitini `CB`'den sonraya taşıyın. Programın katsayı çıktılarının sabit kaldığını doğrulayın. Bu son kontrol, onarımın yalnızca verilen sırada tesadüfen çalışması ihtimalini ayırır.

Şu sırayla ilerleyerek bir değişikliğin etkisini gözleyebilirsiniz. Önce yalnızca hata verdiğini düşündüğünüz `CB` katsayısını ayrı yazdırın. Sonra araya eklenmiş sabiti geçici olarak kaldırıp katsayıyı yeniden ölçün. Değer eski hâline geliyorsa bu, çıktı değişiminin eklenen sabitle ilişkili olduğunu gösterir. Kalıcı düzeltmeye geçerken sabiti yeniden ekleyin. En sonunda hem `CC`'nin varlığını hem de `CB` sonucunu aynı çalıştırmada gözleyin. Aksi durumda yanlışlıkla özelliği geri alarak hatayı ortadan kaldırmış olabilirsiniz.

Düzeltilmiş örnekte `BB` satırı `3.00`, `CB` satırı `2.50` ve ortalama `2.78` olmalıdır. Özgün dosyada `BB` zaten doğru olduğundan, onarım sonucunda aynı satırı görmeniz de bir kontroldür. Ortalama için `5 × 3,00 + 4 × 2,50` hesabını yapın ve sonucu dokuza bölün. En sonda yuvarlayın. Gezinme sırasını ayrıca incelemek isterseniz yalnızca yeni bir deneme satırı ekleyin ve teslim edilmesi gerekmeyen çalışma kopyasında tutun.

## Görev 3: Mini uygulama — Dönem not dökümü

**İleri düzey · 40 dk.**

Dört dersin dönemlere ayrıldığı, tür etiketlerinin yazıldığı ve her dönem için ağırlıklı ortalamanın hesaplandığı tek dosyalık bir program kurun. Bir adımın kontrolü tamamlanınca sonraki adıma geçin. Ara denemelerde kullanılan geçersiz kayıtları ve tanı amaçlı yazdırmaları temizleyin. Çözümlerdeki program son çalışan hâli gösterir. Adımlardaki denemeler çalışma kopyasında yapılır.

Başlamadan önce iki dönem için küçük bir kontrol tablosu hazırlayın. Güz ve bahar için ders kodu, kredi, not ve beklenen tür etiketini yazın. Son sütuna biriken puanı ekleyin. Bir çıktı beklediğinizden farklı olursa önce katalog satırını, sonra transkript satırındaki dönem ve notu, en son hesaplayan metodu denetleyin. Örneğin doğru ders kodunun yanında yanlış harf görünürse önce switch ifadesini değiştirmeye çalışmayın. Switch yalnızca tür etiketiyle ilgilenir. Bir satırdaki değerlerin hangi metottan geldiğini bilmek, hatayı daha küçük bir yerde aramanızı sağlar.

### Adım 1 — Kataloğu doğrulayın

Başlangıç programını `DonemDokumu.java` olarak kaydedin ve çalıştırın. Bu dosyadaki alt tür bildirimleri, ilerleyen adımlarda kullanılacak ortak erişimcileri hazırlar. İlk geçişte derslerin satır sırasını ve kredi toplamını kâğıda yazın. Ardından dosyayı `TamDonemDokumu.java` adıyla kopyalayın ve public sınıf adını da `TamDonemDokumu` yapın. Sonraki eklemeleri bu kopyada uygulayın. Program hâlâ aynı katalog satırlarını yazmalıdır.

<!-- CODE_META
code_id: ch12_modern_java_lab_code_006
file: DonemDokumu.java
validation_mode: runnable
language: java
-->
```java
import java.util.List;

sealed interface Ders permits ZorunluDers, SecmeliDers {
    String kod();
    String ad();
    int kredi();
}

record ZorunluDers(String kod, String ad, int kredi) implements Ders {}
record SecmeliDers(String kod, String ad, int kredi, String alan) implements Ders {}

public class DonemDokumu {
    public static void main(String[] args) {
        List<Ders> katalog = List.of(
                new ZorunluDers("NYP101", "Yazılım", 4),
                new ZorunluDers("NYP103", "Veri Yapıları", 5),
                new SecmeliDers("NYP104", "Tasarım", 4, "Tasarım"),
                new SecmeliDers("NYP105", "Ağlar", 2, "Ağ Teknolojileri"));
        for (Ders ders : katalog) {
            System.out.println(ders.kod() + " | " + ders.ad() + " | " + ders.kredi());
        }
    }
}
```
<!-- OUTPUT_FOR: ch12_modern_java_lab_code_006 -->
```text
NYP101 | Yazılım | 4
NYP103 | Veri Yapıları | 5
NYP104 | Tasarım | 4
NYP105 | Ağlar | 2
```

**Kendini denetle**

- İlk satır `NYP101 | Yazılım | 4`, son satır `NYP105 | Ağlar | 2` olmalı.
- Kredi toplamı 15 olmalı. `NYP103` için beş kredi kullanıldığını kontrol edin.
- Public sınıf adı hatasına rastlarsanız dosya adı ile sınıf bildirimini birlikte okuyun.

### Adım 2 — Dönem ve not bilgisi ekleyin

Bölüm 12'deki katsayılı `HarfNotu` ve etiketli `Donem` bildirimlerini dosyaya üst düzey türler olarak ekleyin. `Donem` için bildirim sırası önce `GUZ`, sonra `BAHAR` olsun. Yeni `TranskriptSatiri` record'u `Donem donem`, `Ders ders` ve `HarfNotu harf` bileşenlerini alsın. Kompakt kurucuda üç referansın dolu olmasını `Objects.requireNonNull` ile denetleyin. Ders kodunun boş veya kredinin birden küçük olması durumunda `IllegalArgumentException` fırlatın. Kayıt kuralını sınamak için katalogdan ayrı olarak sıfır kredili bir nesne kurun ve onu geçici bir `try`/ `catch` içinde satıra çevirmeyi deneyin. Deneme sonrasında bu geçersiz nesneyi ve yakalama kodunu kaldırın.

Katalogdaki ilk iki dersi güz dönemine, son ikisini bahar dönemine yerleştirin. Sırasıyla `AA`, `BA`, `BB` ve `FF` notlarını verin. İlk transkript satırını kısa süreliğine yazdırıp kurulmuş değeri gözleyin. Katalog nesnelerini satıra verirken aynı dört dersi yeniden kurmanız gerekmez.

**Kendini denetle**

- Güz döneminde `NYP101` ve `NYP103` bulunmalı. Baharda `NYP104` ve `NYP105` bulunmalı.
- Sıfır kredili dersle satır kurulmaya çalışıldığında yakalanan sınıf `IllegalArgumentException` olmalı.
- `Objects` bulunamadığında dosyanın başındaki `java.util.Objects` içe aktarmasını kontrol edin.

### Adım 3 — Ders türünü etiketleyin

Sınıfa, `Ders` alan ve bir `String` döndüren `etiket` metodu ekleyin. Zorunlu türü bir tip deseniyle karşılayın. Seçmeli türün `alan` bileşenini record deseniyle ayırıp parantez içinde ekleyin. Switch ifadesinin sonucunu doğrudan döndürün. Her iki iznin de açıkça sayılması için switch sonuna `default` koymayın. Önce etiketi tek başına iki katalog nesnesi üzerinde gözleyin. Ardından satır yazdırma işini `donemiYaz` metoduna taşıyın ve katalogdaki geçici yazdırma döngüsünü kaldırın.

**Kendini denetle**

- `NYP101` satırının etiketi `Zorunlu`, `NYP104` satırının etiketi `Seçmeli (Tasarım)` olmalı.
- Record deseni bileşenlerinin sırasını `SecmeliDers` başlığından okuyun. Alan, son bileşendir.
- Switch ifadesini yazdıktan sonra yalnızca bir ders türü için çalıştırmakla yetinmeyin. İki dal için de metni görün.

### Adım 4 — Dönem toplamlarını hesaplayın

`main` içinde `Donem.values()` sırasıyla yürüyün ve her dönem için `donemiYaz` çağırın. Metodun içinde sayaçları sıfırdan başlatın. İlgili döneme ait olmayan satırları atlayın. Kalan her satır için kodu, tür etiketini ve harf notunu yazdırın. `gectiMi()` sonucuna göre krediyi geçilen ya da kalınan toplama ekleyin. Aynı döngüde ağırlıklı puanı kredi ile katsayıyı çarparak biriktirin.

Bir koşulun ters yazılmasını ayırt etmek için önce güz döneminde her iki satırın da çıktıda göründüğünü doğrulayın. Sonra bahar döneminde `FF` satırını bulun. Bu satır görünüyorsa ama kalınan kredi sıfırsa sorun dönem süzmesinden sonra, harf notuna göre topladığınız yerdedir. Bahar bölümünde güz satırları görünüyorsa önce `satir.donem() != donem` koşulunun hangi akışı atladığını izleyin. Sonucu düzeltmek için koşulları bir arada değiştirmek yerine ilk hatalı satırın üretildiği yeri bulun.

Ortalamanın paydası iki kredi toplamının toplamıdır. Hiç ders olmayan dönem için uzun çizgi yazdırın. Ders bulunan dönemde `String.format(Locale.ROOT, "%.2f", ortalama)` ile sonucu iki basamaklı gösterin. Bir deneme için bahar satırlarını içermeyen ayrı bir listeyi `donemiYaz` metoduna verin. Bahar başlığının ardından sıfır kredi ve uzun çizgili ortalama satırı bekleyin. Sonra asıl dört satıra dönün. Böylece boş dönem davranışı da normal programı bozmadan sınanır.

**Kendini denetle**

- Güz için `Ortalama: 3.72 | Geçilen: 9 | Kalınan: 0` satırını bulun.
- Bahar için `Ortalama: 2.00 | Geçilen: 4 | Kalınan: 2` satırını bulun.
- Bahar için `3.00` çıkarsa paydaya `FF` alınan dersin iki kredisinin eklenip eklenmediğine bakın.
- Dönemler arasında değerler birikiyorsa sayaçların nerede başlatıldığını kontrol edin.

### Adım 5 — Yeni bir izinli türle kapsamı sınayın

Çalışan dosyanın bir kopyasında `permits` listesine `StajDersi` ekleyin ve `String kod, String ad, int kredi` bileşenlerini taşıyan bir `StajDersi` record'u bildirerek `Ders` arayüzünü gerçekleştirin. Katalog verisine yeni nesne eklemeden `javac -J-Duser.language=en TamDonemDokumu.java` çalıştırın. İzin listesi ile record bildirimi uyumlu olduğunda derleyici switch ifadesini işaret etmelidir. Bu deneyde önemli olan, çalışma anında bir staj nesnesinin listeye konmasını beklemeden eksik kararın ortaya çıkmasıdır.

Deneme kopyasında `case StajDersi s -> "Staj";` kolunu ekleyin ve yeniden derleyin. Önceki hatanın kalktığını görün. Ardından iki türü kullanan özgün çalışan dosyaya dönün. Önceki adımın dönem toplamlarını tekrar çalıştırarak denemenin raporu değiştirmediğini kontrol edin.

**Kendini denetle**

- İlk derlemenin işaret ettiği yerin `etiket` metodundaki switch ifadesi olduğunu kontrol edin.
- Hata `permits` listesinde görünüyorsa yeni türün adı ve `implements Ders` bildirimi eşleşiyor mu bakın.
- Yeni kol eklendiğinde derleme başarılı olmalı. Özgün raporun sekiz satırı aynı sırayla yazılmalı.

Son bir veri denemesinde bahardaki `NYP105` notunu geçici olarak `CB` yapın ve programı çalıştırmadan önce bahar ortalamasının payını yeniden hesaplayın. İki kredilik ders bu kez beş ağırlıklı puan ekler. Payda altı olarak kalır, geçilen kredi altıya çıkar ve kalınan kredi sıfıra iner. Güz özetinde bir fark beklenmez. Bu denemede hangi üç değerin değiştiğini belirledikten sonra `FF` notunu geri yükleyin. Çözümlerdeki rapor, bu özgün girdi için verilmiştir.

**Takılırsanız üç ipucunu sırayla açın.** Her ipucundan sonra yeniden deneyin.

1. Ders türüyle dönem bilgisi aynı şey mi?
2. Döneme göre gruplayın, etiketi türe göre üretin.
3. Şu parçayı kendi değişken adlarınıza uyarlayın — `switch (ders)`

**Çıktı kontrolü.** Kod deposunun tamamını indirdiyseniz föy klasöründe `testler/README.md` yönergelerini izleyin. Denetim seçilmiş çıktı satırlarını karşılaştırır.

**İsteğe bağlı dönem projesi · Hafta 12 — Kapalı türler ve kayıtlar.** Kod deposunda `donem/Hafta12.java` dosyasını çalıştırın. Önceki haftaya göre eklenen kuralı ve bunu sınayan bir girdiyi yazın.

## Ek görevler

**İsteğe bağlı · İleri düzey · görev başına 15–25 dk.** Bu süre ana çalışmaya dahil değildir.

Görevleri bağımsız kopyalarda deneyin. Bir görevdeki geçici veri, sonraki görevin deneme listesini değiştirmesin. Aynı dört satırı başlangıç olarak kullanırsanız sayaçla ilgili çıktılar aşağıdaki çözümle karşılaştırılabilir.

1. `HarfNotu.valueOf` ile `"BA"`, `"ba"` ve `"CC"` girdilerini deneyin. Uygulamadaki beş sabiti kullanın ve başarısız dönüşümler için yalnızca istisna sınıfının adını yazdırın.
   **İpucu:** Her girdiyi ayrı bir `try` içinde sınayın ki ilk hata sonraki girdiyi engellemesin.
2. `TranskriptSatiri` içine yeni değer döndüren `notuDegistir(HarfNotu yeniHarf)` metodunu ekleyin. Bir `FF` satırını `CB` olarak yeniden kurup iki satırın kredi ve harf bilgilerini karşılaştırın.
   **İpucu:** Yeni satırın kurucusuna aynı dönem ve ders bileşenlerini verin.
3. Her harfin kaç kez kullanıldığını gösteren `EnumMap<HarfNotu, Integer>` oluşturun. Önce her sabiti sıfırla başlatın, sonra satırları dolaşıp ilgili harfin sayacını artırın.
   **İpucu:** `entrySet()` dolaşımı sabitlerin bildirim sırasını izler. Ayrıntılar için [Java SE 25 EnumMap API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/EnumMap.html).

## Çözümler

### Görev 1

**1.1** Döngü beş sabiti bildirim sırasıyla okur. Son satırda negatif olup olmadığı sınanan karşılaştırma, `BA`'nın `BB`'den önce bildirilmesine dayanır. İki satırın yerini değiştirince konumları ve karşılaştırmanın sonucu değişir.

<!-- OUTPUT_FOR: ch12_modern_java_lab_code_001 -->
```text
AA 0
BA 1
BB 2
CB 3
FF 4
true
```

**1.2** İlk iki nesne aynı dört değeri taşır. Ayrı kuruldukları için kimlikleri farklıdır. Üçüncü nesnenin dönemi `BAHAR` olduğu için ilk değerle eşleşmez. İkinci değişken ilk nesneye bağlanırsa `==` sonucu da doğru olur.

<!-- OUTPUT_FOR: ch12_modern_java_lab_code_002 -->
```text
true
false
false
TranskriptSatiri[donem=BAHAR, kod=NYP101, kredi=4, harf=AA]
```

**1.3** Dört kredili seçmeli ders korumalı kola girer. İki kredili seçmeli ders sonraki kola gider. Eşik ikiye indirilince yalnızca `NYP105` satırının etiketi değişir. `NYP101`, kredisi dört olduğu hâlde, zorunlu ders kolunu seçer.

<!-- OUTPUT_FOR: ch12_modern_java_lab_code_003 -->
```text
NYP101 -> Zorunlu
NYP104 -> Yüksek kredili seçmeli
NYP105 -> Seçmeli
```

**1.4** Desen bileşenleri bildirildikleri sırayla bağlar. Yazdırma ifadesi ise kodu başa, krediyi sona koyar. `veri` bir dizge olduğunda record deseni eşleşmez ve program herhangi bir satır yazdırmaz.

<!-- OUTPUT_FOR: ch12_modern_java_lab_code_004 -->
```text
NYP104 | BB | BAHAR | 4
```

### Görev 2

Sorun `CB` katsayısının kaymasıdır. Yeni `CC` sabiti `CB`'nin konumunu üçten dörde çıkarır. Özgün hesap bu yüzden `4.0 - 4 × 0.5` ile 2,00 verir. Açık alan değerlerine geçildiğinde `CB` yine 2,50 taşır. `CC` sonraya taşındığında değişecek şey bildirim sırası ve konumdur. `BB` ile `CB`'nin katsayıları ve rapor ortalaması aynı kalır.

<!-- CODE_META
code_id: ch12_modern_java_lab_code_007
file: SabitKatsayi.java
validation_mode: runnable
language: java
-->
```java
import java.util.Locale;

enum HarfNotu {
    AA(4.0), BA(3.5), BB(3.0), CC(2.0), CB(2.5), FF(0.0);

    private final double katsayi;

    HarfNotu(double katsayi) {
        this.katsayi = katsayi;
    }

    double katsayi() { return katsayi; }
    boolean gectiMi() { return this != FF; }
}

public class SabitKatsayi {
    public static void main(String[] args) {
        HarfNotu ilk = HarfNotu.BB;
        HarfNotu ikinci = HarfNotu.CB;
        System.out.println("BB: " + String.format(Locale.ROOT, "%.2f", ilk.katsayi()));
        System.out.println("CB: " + String.format(Locale.ROOT, "%.2f", ikinci.katsayi()));
        double ortalama = (5 * ilk.katsayi() + 4 * ikinci.katsayi()) / 9;
        System.out.println("Ortalama: " + String.format(Locale.ROOT, "%.2f", ortalama));
    }
}
```
<!-- OUTPUT_FOR: ch12_modern_java_lab_code_007 -->
```text
BB: 3.00
CB: 2.50
Ortalama: 2.78
```

### Görev 3

Programın çıktısını denetlerken önce güz başlığı ile onu izleyen iki dersin yerini belirleyin. Bahar başlığı geldiğinde yeni dönem hesabı başlar. İki dönemin dersleri birbirine girmişse `donemiYaz` metodunda dönem karşılaştırmasının rapor satırı yazılmadan önce yapılıp yapılmadığını inceleyin. Güz dönemi doğru, bahar dönemi yanlışsa her iki dönem için de yeni sayaçların kurulduğunu ve kredi toplama işleminin yalnızca eşleşen satırlara uygulandığını doğrulayın.

Bir rapor satırının `NYP105 | Seçmeli (Ağ Teknolojileri) | FF` olarak görünmesi üç ayrı kontrol sağlar. Kod katalogdan gelmiştir, tür etiketi seçmeli record'un alanını içerir ve harf transkript satırında saklanmıştır. Bu üç parça doğruysa ama son bahar toplamı yanlışsa sorun büyük olasılıkla metin üretimi bittikten sonraki kredi veya puan hesabındadır. Bu ayrımı görebilmek için yalnızca ortalamayı veren bir çıktı yerine, çözümdeki ders satırlarını da karşılaştırın.

Program katalog nesnelerini bir kez kurar, satırları bunlardan üretir ve dönemleri bildirim sırasıyla yazdırır. Güz puanı `4 × 4,00 + 5 × 3,50`, bahar puanı `4 × 3,00 + 2 × 0,00` olur. Her iki hesapta da yuvarlama bölme işleminden sonra yapılır. Son adımdaki derleme deneyi bu çalışan çözümün ayrı kopyasına uygulanır. Deneyde yeni türün bildirimini doğru eklemek tek başına yetmez, tür için rapor kararının da olması gerekir.

<!-- CODE_META
code_id: ch12_modern_java_lab_code_008
file: TamDonemDokumu.java
validation_mode: runnable
language: java
-->
```java
import java.util.List;
import java.util.Locale;
import java.util.Objects;

enum HarfNotu {
    AA(4.0), BA(3.5), BB(3.0), CB(2.5), FF(0.0);

    private final double katsayi;

    HarfNotu(double katsayi) {
        this.katsayi = katsayi;
    }

    double katsayi() { return katsayi; }
    boolean gectiMi() { return this != FF; }
}

enum Donem {
    GUZ("Güz"), BAHAR("Bahar");

    private final String etiket;

    Donem(String etiket) {
        this.etiket = etiket;
    }

    String etiket() { return etiket; }
}

sealed interface Ders permits ZorunluDers, SecmeliDers {
    String kod();
    String ad();
    int kredi();
}

record ZorunluDers(String kod, String ad, int kredi) implements Ders {}
record SecmeliDers(String kod, String ad, int kredi, String alan) implements Ders {}

record TranskriptSatiri(Donem donem, Ders ders, HarfNotu harf) {
    TranskriptSatiri {
        Objects.requireNonNull(donem);
        Objects.requireNonNull(ders);
        Objects.requireNonNull(harf);
        if (ders.kod() == null || ders.kod().isBlank() || ders.kredi() < 1) {
            throw new IllegalArgumentException("Ders kodu ve kredi geçerli olmalıdır.");
        }
    }
}

public class TamDonemDokumu {
    static String etiket(Ders ders) {
        return switch (ders) {
            case ZorunluDers z -> "Zorunlu";
            case SecmeliDers(var kod, var ad, var kredi, var alan) -> "Seçmeli (" + alan + ")";
        };
    }

    static void donemiYaz(Donem donem, List<TranskriptSatiri> satirlar) {
        System.out.println(donem.etiket());
        int gecilen = 0;
        int kalinan = 0;
        double puan = 0.0;
        for (TranskriptSatiri satir : satirlar) {
            if (satir.donem() != donem) {
                continue;
            }
            Ders ders = satir.ders();
            System.out.printf("%s | %s | %s%n", ders.kod(), etiket(ders), satir.harf());
            if (satir.harf().gectiMi()) {
                gecilen += ders.kredi();
            } else {
                kalinan += ders.kredi();
            }
            puan += ders.kredi() * satir.harf().katsayi();
        }
        int toplamKredi = gecilen + kalinan;
        String ortalama = toplamKredi == 0 ? "—"
                : String.format(Locale.ROOT, "%.2f", puan / toplamKredi);
        System.out.printf("Ortalama: %s | Geçilen: %d | Kalınan: %d%n", ortalama, gecilen, kalinan);
    }

    public static void main(String[] args) {
        List<Ders> katalog = List.of(
                new ZorunluDers("NYP101", "Yazılım", 4),
                new ZorunluDers("NYP103", "Veri Yapıları", 5),
                new SecmeliDers("NYP104", "Tasarım", 4, "Tasarım"),
                new SecmeliDers("NYP105", "Ağlar", 2, "Ağ Teknolojileri"));
        List<TranskriptSatiri> satirlar = List.of(
                new TranskriptSatiri(Donem.GUZ, katalog.get(0), HarfNotu.AA),
                new TranskriptSatiri(Donem.GUZ, katalog.get(1), HarfNotu.BA),
                new TranskriptSatiri(Donem.BAHAR, katalog.get(2), HarfNotu.BB),
                new TranskriptSatiri(Donem.BAHAR, katalog.get(3), HarfNotu.FF));
        for (Donem donem : Donem.values()) {
            donemiYaz(donem, satirlar);
        }
    }
}
```
<!-- OUTPUT_FOR: ch12_modern_java_lab_code_008 -->
```text
Güz
NYP101 | Zorunlu | AA
NYP103 | Zorunlu | BA
Ortalama: 3.72 | Geçilen: 9 | Kalınan: 0
Bahar
NYP104 | Seçmeli (Tasarım) | BB
NYP105 | Seçmeli (Ağ Teknolojileri) | FF
Ortalama: 2.00 | Geçilen: 4 | Kalınan: 2
```

### Ek görevler

`"BA"` sabite dönüşür. Küçük harfli `"ba"` ile beş sabit arasında olmayan `"CC"` için `IllegalArgumentException` görülür. Dönüşümden önce yazımı değiştiren ek bir işlem uygulanırsa program başka bir girdi politikası izlemiş olur. Verilen görevin kontrolü doğrudan `valueOf` üzerindedir.

Notu değiştiren metot, aynı dönem ve dersle yeni bir satır kurar. `FF` olan özgün satır aynı notu taşımayı sürdürür. Ders kredisi iki satırda da aynıdır. Yeni not `CB` olunca `gectiMi()` sonucu değişir ve iki satır değer bakımından eşit değildir.

Dört satırlık listede `AA`, `BA`, `BB` ve `FF` birer kez, `CB` sıfır kez bulunur. Önceden sıfır değeri vermek, hiç görülmeyen bir notun da raporda bir satır almasını sağlar. Başlangıç sırası karışık verilse bile harita gezildiğinde anahtarlar enum bildirim sırasıyla görünür.
