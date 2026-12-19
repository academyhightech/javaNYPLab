---
title: "Föy 1: Java'ya Giriş: JDK, JVM ve İlk Program"
subtitle: "Java ile Nesneye Yönelik Programlama — Laboratuvar Kitabı"
author: "Prof. Dr. İsmail KIRBAŞ"
date: "2027"
lang: tr-TR
documentclass: report
toc: true
toc-depth: 3
numbersections: true
project-alias: java-ile-nesneye-yonelik-programlama-lab
chapter-alias: foy01_java_giris
chapter_id: foy01_java_giris
chapter_type: core
automation_profile: academic_technical_book_v1
numbering: auto
qr_policy: none
companion-chapter: ch01_java_giris
---

# Föy 1: Java'ya Giriş: JDK, JVM ve İlk Program

## Bu föyde

Bu föy isteğe bağlıdır. Bölüm 1'i okuduktan sonra tek başınıza, bir öğretim elemanı eşliğine gerek duymadan çalışabilirsiniz. Tahmini süre **60–90 dakika**. Görevler notlandırılmaz. Önce tahmininizi veya kodunuzu yazın, ardından föyün sonundaki çözümlerle karşılaştırın. Föyün amacı, bölümde okuduğunuz komutları ve program biçimlerini kendi makinenizde denemek, derleyicinin ve başlatıcının iletilerini okumaya alışmaktır.

- JDK kurulumunuzu `javac -version` ve `java -version` ile doğrulayabilir, `PATH` sorununu tanıyabilirsiniz.
- Sadeleştirilmiş, geleneksel ve örnek `main` biçimlerindeki programların çıktısını çalıştırmadan önce tahmin edebilirsiniz.
- Derleme, başlatma ve mantık hatalarını ortaya çıktıkları aşamaya göre ayırabilirsiniz.
- Paralel dizilerle çalışan küçük bir kayıt özeti programını adım adım kurabilir ve iki yoldan çalıştırabilirsiniz.

**Bölüm Kod Deposu:** Bu föydeki Java programlarının ve çözümlerinin tamamına GitHub üzerinden erişebilirsiniz: [javaNYPKodlar — Föy 1](https://github.com/bmdersleri/javaNYPKodlar/tree/main/lab/foy01_java_giris)

![Kod sayfası QR](assets/foy01_java_giris_qr_sayfa.png){width=2cm}

## Hazırlık

Bir terminal açın ve önce derleyiciyi, sonra başlatıcıyı sorgulayın: `javac -version` ve `java -version`. İki komutun da ana sürüm olarak 25 bildirmesi gerekir. Satıcı adı ve yama numarası kurulumunuza göre farklı olabilir, önemli olan iki aracın aynı sürümü göstermesidir. Aynı denetimi `jshell --version` ile de yapın. Ek görevlerdeki JShell denemeleri bu araca dayanır. Kurulum adımları ve JDK, JRE, JVM ayrımı için Bölüm 1'e (Şekil 1.1) başvurun.

`java -version` çalıştığı hâlde `javac -version` "tanınmıyor" ya da `javac is not recognized` diyorsa iki olasılık vardır. Ya bilgisayarda yalnızca bir çalışma ortamı kuruludur ya da JDK'nın `bin` klasörü `PATH` ortam değişkenine eklenmemiştir. Windows'ta `where javac`, Linux ve macOS'ta `which javac` komutu derleyicinin hangi klasörden bulunduğunu gösterir. Komut hiçbir şey döndürmüyorsa JDK kurulum klasöründeki `bin` dizinini `PATH` değişkenine ekleyip yeni bir terminal açın. Birden çok JDK kuruluysa listede ilk görünen klasör kullanılır. Sürüm 25 değilse sıralamayı denetleyin.

Föy için bir çalışma klasörü açın ve her programı kendi alt klasörüne, kodun ilk satırındaki `// File:` yorumunda yazan adla UTF-8 olarak kaydedin. Programları `java Dosya.java` komutuyla derleme adımı olmadan çalıştırabilirsiniz. Görev 2 ve Görev 3'te `.class` dosyası üretmeniz istendiğinde `javac` kullanacaksınız. Windows konsolunda Türkçe karakterler bozuk görünürse `chcp 65001` komutunu deneyin.

## Görev 1: Kodu oku, çıktıyı tahmin et

**Temel düzey · 15 dk.**

Aşağıdaki dört programı ayrı ayrı inceleyin. Her program için önce ekrana yazılacak satırları sırasıyla kâğıda yazın, sonra programı çalıştırın. Çıktılar burada verilmez, föyün sonundaki `## Çözümler` bölümündedir. Tahmininizde ilk yanlış satırı işaretleyin ve o satırı üreten kodu bulun. Amaç yalnızca doğru çıktıyı bulmak değil, hangi satırın neden önce çalıştığını açıklayabilmektir.

### Görev 1.1 — Önce nesne mi, önce main mi?

Bölüm 1'deki örnek `main` anlatımına ve `DersKayitBaslat` programına dönün. Aşağıdaki sınıfta bir alan, bir kurucu ve `static` olmayan bir `main` vardır. Kurucu, alandaki sayıyı bir artırır. Tahmininizi yazarken üç soruyu yanıtlayın: JVM `main`'i çağırmadan önce ne yapar, kurucu hangi değeri görür ve `main` hangi değeri yazar?

<!-- CODE_META
code_id: ch01_java_giris_lab_code_001
file: ch01_java_giris_lab_code_001.java
validation_mode: runnable
language: java
-->
```java
// File: KayitMasasi.java
// Örnek main: alan, kurucu ve main hangi sırayla çalışır?
class KayitMasasi {

    // Alanlar nesne üretilirken ilk değerlerini alır
    String masaAdi = "Kayit masasi";
    int acikDersSayisi = 3;

    // Kurucu, main'den önce çalışır ve alanı değiştirir
    KayitMasasi() {
        IO.println("Kurucu: " + masaAdi);
        acikDersSayisi = acikDersSayisi + 1;
    }

    // static olmayan, parametresiz giriş noktası
    void main() {
        IO.println("main: acik ders sayisi " + acikDersSayisi);
        IO.println(masaAdi + " hazir.");
    }
}
```

### Görev 1.2 — İki aday, bir seçim

Bölüm 1'deki Şekil 1.5'e bakın. Aşağıdaki dosyada iki `main` adayı vardır ve ikisi de `static`'tir. Hangisinin giriş noktası olarak seçileceğini belirleyin. Ardından seçilen metodun içindeki `main();` çağrısının ne yaptığını düşünün. Seçilmeyen aday, programın başka bir yerinden çağrılabilir mi?

<!-- CODE_META
code_id: ch01_java_giris_lab_code_002
file: AdaySecimi.java
validation_mode: runnable
language: java
-->
```java
// File: AdaySecimi.java
// İki main adayı: başlatıcı hangisini seçer?
public class AdaySecimi {

    // Parametresiz aday
    static void main() {
        System.out.println("Parametresiz aday");
    }

    // String[] parametreli aday
    public static void main(String[] args) {
        System.out.println("Parametreli aday, argüman: " + args.length);
        // Seçilmeyen aday sıradan bir metot gibi çağrılabilir
        main();
    }
}
```

### Görev 1.3 — Bölme ve biçimlendirme

Üç dersin kredisi 4, 4 ve 3'tür. Program ortalamayı üç ayrı biçimde yazar. Her satır için değerin tamsayı mı ondalıklı mı olduğunu, ondalık ayırıcının nokta mı virgül mü olacağını ve kaç basamak görüneceğini not edin. İkinci satırdaki basamak sayısını tam olarak bilemiyorsanız yaklaşık değerini yazın ve çözümle karşılaştırın.

<!-- CODE_META
code_id: ch01_java_giris_lab_code_003
file: KrediOrtalamasi.java
validation_mode: runnable
language: java
-->
```java
// File: KrediOrtalamasi.java
// Aynı ortalamanın üç farklı yazımı
import java.util.Locale;

public class KrediOrtalamasi {
    public static void main(String[] args) {
        int toplamKredi = 4 + 4 + 3;
        int dersSayisi = 3;

        // İki int değerin bölümü
        System.out.println("Tamsayi bolmesi : " + toplamKredi / dersSayisi);

        // Bölmeden önce double türüne çevirme
        double ortalama = (double) toplamKredi / dersSayisi;
        System.out.println("Ondalikli bolme : " + ortalama);

        // Türkçe yerel ayarla iki basamak
        String metin = String.format(Locale.of("tr", "TR"), "%.2f", ortalama);
        System.out.println("Bicimli (tr)    : " + metin);
    }
}
```

### Görev 1.4 — Argümansız selamlayıcı

Aşağıdaki sadeleştirilmiş dosya `void main(String[] args)` biçimini kullanır. Programı önce argüman vermeden, `java Selamlayici.java` komutuyla çalıştıracağınızı varsayın ve çıktıyı tahmin edin. Sonra `java Selamlayici.java Hatice Ahmet` komutu için ikinci bir tahmin yazın. İki tahminde de son satırdaki sayıya dikkat edin.

<!-- CODE_META
code_id: ch01_java_giris_lab_code_004
file: ch01_java_giris_lab_code_004.java
validation_mode: runnable
language: java
-->
```java
// File: Selamlayici.java
// Sadeleştirilmiş dosya: komut satırı argümanlarını selamlar
void main(String[] args) {
    // Hiç argüman yoksa bilgi verilir
    if (args.length == 0) {
        IO.println("Arguman verilmedi");
    }
    // Her argüman için bir selamlama satırı
    for (String ad : args) {
        IO.println("Merhaba, " + ad + "!");
    }
    IO.println("Toplam arguman: " + args.length);
}
```

Dört programı bitirdiğinizde tahminlerinizi iki sütunda toplayın: doğru tahmin ettiğiniz satırlar ve yanıldığınız satırlar. Yanıldığınız her satır için nedeni tek cümleyle yazın. Nedenlerin çoğu iki gruptan birine girer: çalışma sırası (kurucu, `main`, çağrılan metot) ve değerin türü (tamsayı ya da ondalıklı). Hangi grupta daha çok yanıldığınızı bilmek, Bölüm 1'de hangi alt bölüme dönmeniz gerektiğini gösterir.

## Görev 2: Hata ayıklama

**Orta düzey · 20 dk.**

Bir danışman, tek bir dersin bilgisini ve öğrencinin dört derslik dönem yükünün ortalama kredisini yazan bir program istedi. Dört dersin toplam kredisi 15'tir, beklenen ortalama 3,75'tir. Aşağıdaki program derlenir ve hatasız çalışır. Yine de son satır beklenen değeri vermez.

<!-- CODE_META
code_id: ch01_java_giris_lab_code_005
file: DersKayit.java
validation_mode: runnable
language: java
-->
```java
// File: DersKayit.java
// Bir dersin kredisini ve dönem kredi ortalamasını yazar
public class DersKayit {
    public static void main(String[] args) {
        String dersAdi = "Nesneye Yonelik Programlama";
        int kredi = 4;
        int toplamKredi = 15;
        int dersSayisi = 4;
        double ortalamaKredi = toplamKredi / dersSayisi;
        System.out.println("Ders: " + dersAdi);
        System.out.println("Kredi: " + kredi);
        System.out.println("Ortalama kredi: " + ortalamaKredi);
    }
}
```
<!-- OUTPUT_FOR: ch01_java_giris_lab_code_005 -->
```text
Ders: Nesneye Yonelik Programlama
Kredi: 4
Ortalama kredi: 3.0
```

**Belirti.** Ortalama `3.0` olarak yazılıyor, oysa 15 bölü 4 işleminin sonucu 3,75'tir. Ortalamanın değişkeni `double` olduğu hâlde kesir kaybolmuştur. Derleyici bir uyarı vermez ve programın çıkış kodu başarılıdır. Bu tür hataya mantık hatası denir: kod geçerlidir ama istenen şeyi hesaplamaz.

**İpucu 1.** Sorun yazdırma satırlarında değil, değerin üretildiği satırdadır. Hangi satır `ortalamaKredi` değişkenine değer veriyor?

**İpucu 2.** Atamanın sağ tarafındaki iki değişkenin türüne bakın. Bölme işlemi sonucu `double` bir değişkene koyulmadan önce hangi türde hesaplanır? Görev 1.3'teki ilk satırla karşılaştırın.

**İpucu 3.** Bölmeye girmeden önce işlenenlerden birini `double` türüne çevirmek yeterlidir. Çevirmeyi bölmenin sonucuna uygularsanız kesir zaten kaybolmuş olur.

Düzeltmeyi yaptıktan sonra programı yeniden çalıştırın ve son satırın `Ortalama kredi: 3.75` olduğunu doğrulayın. `println` ondalık ayırıcı olarak noktayı kullanır. Virgüllü gösterim istiyorsanız Görev 1.3'teki `String.format` satırını uyarlayın.

### Görev 2.2 — Programın ilk sürümü

Danışmanın elindeki ilk sürüm bundan daha kötüydü: aynı programda yedi hata vardı. Mantık hatası yukarıda düzelttiğiniz bölme satırıdır. Diğer altı hata aşağıdaki tabloda, satırın o sürümdeki hâliyle verilmiştir. Program `DersKayit.java` adlı dosyaya kaydedilmişti.

| # | İlk sürümdeki satır | Hata türü |
| --- | --- | --- |
| 1 | `public class DersKayitSistemi {` | Bildirim hatası |
| 2 | `public static void main(String args) {` | Giriş noktası hatası |
| 3 | `string dersAdi = "Nesneye Yonelik Programlama";` | Tür hatası |
| 4 | `int kredi = "4";` | Tür hatası |
| 5 | `System.out.println("Ders: " + dersAdi)` | Sözdizimi hatası |
| 6 | `System.out.printn("Kredi: " + kredi);` | Sembol hatası |

Her satır için iki şey yazın: doğru biçimi ve hatanın hangi aşamada ortaya çıkacağını (`javac` derlerken mi, `java` başlatırken mi). Sonra şu dört soruyu yanıtlayın:

1. Altı hatadan hangileri `javac` aşamasında, hangisi başlatma aşamasında ortaya çıkar? Neden?
2. Mantık hatası derleyici tarafından neden yakalanmaz?
3. Aynı dosya `java DersKayit.java` ile çalıştırılsaydı 1 numaralı hata hâlâ sorun yaratır mıydı?
4. Derleyici birden çok ileti verdiğinde hangi sırayla ilerlemek en güvenlisidir?

İsterseniz tablodaki satırları kendi kopyanıza tek tek ekleyip `javac` iletilerini gözlemleyebilirsiniz. Her denemede yalnızca bir hata ekleyin. Böylece her iletinin hangi satırdan geldiğini karıştırmazsınız.

Gözlemlerinizi üç sütunlu bir çizelgeye yazın: eklediğiniz satır, gördüğünüz iletinin ilk satırı ve iletinin geldiği komut. İletinin ilk satırında dosya adı ile satır numarası iki nokta işaretiyle ayrılır. Bu numara, düzeltmeye nereden başlayacağınızı söyler. Giriş noktası hatasında ise `javac` hiçbir şey söylemez. İleti ancak `java DersKayit` komutunu çalıştırdığınızda gelir ve kaynaktaki bir satırı değil, aranan metodu tarif eder. Çizelgenin üçüncü sütunu bu farkı görünür kılar. Aynı denemeyi büyük harfli `Main` ile de yapın ve Bölüm 1'deki C# tuzak kutusundaki iletiyle karşılaştırın. İki hatanın ortak yanı, derleyicinin geçerli bir metot gördüğü hâlde başlatıcının giriş noktası bulamamasıdır.

## Görev 3: Mini uygulama — Kayıt özeti

**İleri düzey · 40 dk.**

Bu görevde Bölüm 1'deki `BolumUygulamasi` programının küçük bir kardeşini adım adım kuracaksınız. Program bir öğrencinin bu dönem aldığı üç dersi, kredilerini, toplam krediyi ve ortalama krediyi yazacak. Öğrencinin adı komut satırından gelecek, verilmezse varsayılan bir ad kullanılacak. Ders adları ve kredileri, bölümdeki gibi paralel dizilerde tutulacak. Her adımın sonunda programı çalıştırın ve "Kendini denetle" listesine bakın.

### Adım 1 — İskeleti çalıştırın

Aşağıdaki iskeleti `KayitOzetiBaslangic.java` adıyla kaydedip `java KayitOzetiBaslangic.java` ile çalıştırın. Program henüz yalnızca dersleri listeler. Kendi çözümünüz için bu dosyayı `KayitOzeti.java` adıyla kopyalayın ve sınıf adını da `KayitOzeti` olarak değiştirin.

<!-- CODE_META
code_id: ch01_java_giris_lab_code_006
file: KayitOzetiBaslangic.java
validation_mode: runnable
language: java
-->
```java
// File: KayitOzetiBaslangic.java
// Görev 3 başlangıç iskeleti: dersler paralel dizilerde tutulur
public class KayitOzetiBaslangic {
    public static void main(String[] args) {
        // Aynı sıradaki ad ve kredi aynı derse aittir
        String[] dersAdlari = {"Veri Yapilari", "Ayrik Matematik", "Isletim Sistemleri"};
        int[] krediListesi = {4, 3, 4};

        System.out.println("=== Kayit Ozeti ===");
        for (int sira = 0; sira < dersAdlari.length; sira++) {
            System.out.println((sira + 1) + ". " + dersAdlari[sira]
                    + " (" + krediListesi[sira] + " kredi)");
        }
    }
}
```
<!-- OUTPUT_FOR: ch01_java_giris_lab_code_006 -->
```text
=== Kayit Ozeti ===
1. Veri Yapilari (4 kredi)
2. Ayrik Matematik (3 kredi)
3. Isletim Sistemleri (4 kredi)
```

**Kendini denetle**

- Çıktı dört satırdır ve ilk satır `=== Kayit Ozeti ===` olur.
- Kopyaladığınız dosyada `public class KayitOzeti` yazıyor ve dosya adı `KayitOzeti.java` ise `javac KayitOzeti.java` hatasız çalışmalıdır.
- `class KayitOzetiBaslangic is public, should be declared in a file named KayitOzetiBaslangic.java` iletisini görüyorsanız sınıf adını değiştirmeyi unutmuşsunuzdur.

### Adım 2 — Öğrenci adını ekleyin

`main` içinde, başlık satırından hemen sonra bir `String ogrenciAdi` değişkeni tanımlayın ve ilk değerini `"Misafir"` yapın. Komut satırında en az bir argüman varsa (`args.length > 0`), değişkene `args[0]` değerini atayın. Ardından `Ogrenci: ` önekiyle bir satır yazdırın. Koşul için bir `if` deyimi yeterlidir.

**Kendini denetle**

- `java KayitOzeti.java` komutu başlığın altına `Ogrenci: Misafir` yazmalıdır.
- `java KayitOzeti.java Hatice` komutu aynı satırı `Ogrenci: Hatice` olarak yazmalıdır.
- Argümansız çalıştırmada `ArrayIndexOutOfBoundsException` görüyorsanız `args[0]` değerini koşulun dışında okuyorsunuzdur.

### Adım 3 — Toplam krediyi bir metotla hesaplayın

Sınıfın içine, `main`'in üstüne `static int toplamKredi(int[] krediler)` adlı bir yardımcı metot yazın. Metot dizideki değerleri geliştirilmiş `for` döngüsüyle toplasın ve sonucu döndürsün. `main` içinde ders listesinden sonra bu metodu çağırıp `Toplam kredi: ` satırını yazdırın. Bölümdeki `toplamKrediHesapla` metodu size örnek olabilir.

**Kendini denetle**

- Çıktıda `Toplam kredi: 11` satırı görünmelidir.
- `non-static method toplamKredi(int[]) cannot be referenced from a static context` iletisini alıyorsanız metodun başına `static` yazmayı unutmuşsunuzdur.
- Toplam 11 yerine 0 çıkıyorsa döngünün içinde topladığınız değişkenin döngüden önce tanımlandığını ve metodun o değişkeni döndürdüğünü denetleyin.

### Adım 4 — Ortalamayı Türkçe biçimde yazın

`static double ortalamaKredi(int[] krediler)` adlı ikinci bir metot yazın. Metot `toplamKredi` metodunu çağırsın ve sonucu dizinin uzunluğuna ondalıklı olarak bölsün. `main` içinde dönen değeri `String.format(Locale.of("tr", "TR"), "%.2f", ortalama)` biçiminde bir çağrıyla biçimlendirip `Ortalama kredi: ` satırını yazdırın. Dosyanın en üstüne `import java.util.Locale;` satırını eklemeyi unutmayın.

**Kendini denetle**

- Son satır `Ortalama kredi: 3,67` olmalıdır.
- `3,00` görüyorsanız Görev 2'deki tamsayı bölmesi hatasını yinelemişsinizdir.
- `cannot find symbol` iletisinde `symbol:   variable Locale` görüyorsanız `import` satırı eksiktir.

### Adım 5 — İki yoldan çalıştırın ve bayt koduna bakın

Programı önce `javac KayitOzeti.java` ile derleyin ve klasörde `KayitOzeti.class` dosyasının oluştuğunu görün. Sonra `java KayitOzeti Hatice` ile çalıştırın. Ardından `.class` dosyasını silip aynı programı `java KayitOzeti.java Hatice` ile çalıştırın ve klasörde yeni bir `.class` dosyası oluşmadığını doğrulayın. Son olarak yeniden derleyip `javap -c KayitOzeti` komutunun çıktısında `toplamKredi` metodunu bulun.

**Kendini denetle**

- İki yolun çıktısı aynıdır. Fark yalnızca klasörde kalan dosyadadır.
- `java KayitOzeti.class` yazdıysanız `Could not find or load main class` iletisini görürsünüz. `java` komutuna sınıf adı verilir.
- `javap -c` çıktısındaki `toplamKredi` gövdesinde toplama için `iadd`, döngü koşulu için `if_icmpge` ya da benzeri bir karşılaştırma komutu bulunmalıdır.

**Takılırsanız üç ipucunu sırayla açın.** Her ipucundan sonra yeniden deneyin.

1. Argüman verilmezse hangi ad görünmeli?
2. Önce varsayılan adı kurun, sonra gerekirse değiştirin.
3. Şu parçayı kendi değişken adlarınıza uyarlayın — `if (args.length > 0)`

**Çıktı kontrolü.** Kod deposunun tamamını indirdiyseniz föy klasöründe `testler/README.md` yönergelerini izleyin. Denetim seçilmiş çıktı satırlarını karşılaştırır.

**İsteğe bağlı dönem projesi · Hafta 1 — Konsol çıktısı.** Kod deposunda `donem/Hafta01.java` dosyasını çalıştırın. İlk çıktıyı kaydedin.

## Ek görevler

**İsteğe bağlı · İleri düzey · görev başına 15–25 dk.** Bu süre ana çalışmaya dahil değildir.

1. **Karşılama dosyası.** `Karsilama.java` adlı sadeleştirilmiş bir kaynak dosyası yazın. `ogrenciAdi` ve `dersAdi` adlı iki `String` değişkeni tanımlayın ve `IO.println` ile `Hos geldiniz, Hatice Kirbas` ve `Kayit olunan ders: Nesneye Yonelik Programlama` satırlarını yazdırın.

   İpucu: Dosyada sınıf bildirimi olmasın, yalnızca `void main()` yazın ve `java Karsilama.java` ile çalıştırın.

2. **JShell oturumu.** Üç dersin kredilerini (4, 4, 3) JShell'de üç ayrı değişkene atayın ve ortalamayı hesaplayan bir ifade yazın. Ardından bir ders adı üzerinde `length()` ve `toUpperCase(Locale.ROOT)` metotlarını deneyin.

   İpucu: Ortalama ifadesinde bölen `3.0` olmalıdır, aksi hâlde sonuç tamsayıya iner.

3. **Üç biçimin karşılaştırması.** Aynı selamlama programını sadeleştirilmiş, geleneksel ve örnek `main` biçimlerinde yazın. Üçünü de `javac` ile derleyin ve `javap -p` çıktısındaki `main` imzalarını bir tabloya geçirin.

   İpucu: `javap -p` `private` olmayan ve olan bütün üyeleri gösterir. Sadeleştirilmiş dosyada bile bir sınıf adı göreceksiniz.

4. **Sürüm denetçisi.** `SurumDenetcisi` adlı geleneksel bir sınıf yazın. İlk komut satırı argümanını gerekli en düşük Java sürümü olarak okuyun ve `Runtime.version().feature()` ile karşılaştırın. Sürüm yetersizse bir ileti yazdırıp programı `System.exit(1)` ile sonlandırın.

   İpucu: Metni sayıya çevirmek için `Integer.parseInt(args[0])` kullanın. Çıkış kodunu Windows'ta `echo %ERRORLEVEL%`, Git Bash, Linux ve macOS'ta `echo $?` ile görebilirsiniz.

5. **Döngünün bayt kodu.** Bölüm 1'deki `toplamKrediHesapla` metodunun mantığını önce JShell'de `int[] krediler = {4, 4, 3, 4}` dizisiyle deneyin. Sonra `BolumUygulamasi` programını derleyip `javap -c BolumUygulamasi` çıktısında bu metodun döngüsünü oluşturan komutları bulun.

   İpucu: Döngünün geri dönüşü bir `goto` komutuyla, toplama `iadd` ile yapılır. Önce `iadd` satırını bulup oradan yukarı doğru okuyun.

## Çözümler

### Görev 1 — Beklenen çıktılar

**1.1 Önce nesne.** JVM önce `KayitMasasi` nesnesini üretir. Nesne üretilirken alanlar ilk değerlerini alır, ardından kurucu çalışır. Kurucu `masaAdi` değerini yazar ve sayıyı 3'ten 4'e çıkarır. `main` bu nesne üzerinde çağrıldığı için 4 değerini görür. Kurucunun satırı her zaman `main` satırlarından önce gelir.

<!-- OUTPUT_FOR: ch01_java_giris_lab_code_001 -->
```text
Kurucu: Kayit masasi
main: acik ders sayisi 4
Kayit masasi hazir.
```

**1.2 Parametreli aday.** Başlatıcı önce `String[]` parametreli adayı arar ve bulur. Parametresiz aday giriş noktası olarak seçilmez, ama sıradan bir metot olarak kalır. Bu yüzden seçilen metodun içindeki `main();` çağrısı onu çalıştırır. İki adayın ikisi de `static` olduğundan nesne üretilmez.

<!-- OUTPUT_FOR: ch01_java_giris_lab_code_002 -->
```text
Parametreli aday, argüman: 0
Parametresiz aday
```

**1.3 Bölme.** İlk satırda iki `int` bölünür ve kesir atılır: 11 bölü 3 işleminin sonucu `3` olur. İkinci satırda bölmeden önce `double` türüne çevirme yapıldığı için tam ondalıklı değer görünür. Üçüncü satır aynı değeri Türkçe yerel ayarla, virgülle ve iki basamağa yuvarlayarak yazar.

<!-- OUTPUT_FOR: ch01_java_giris_lab_code_003 -->
```text
Tamsayi bolmesi : 3
Ondalikli bolme : 3.6666666666666665
Bicimli (tr)    : 3,67
```

**1.4 Selamlayıcı.** Argüman verilmediğinde `args` boş bir dizidir, `null` değildir. Bu yüzden koşul doğru olur, döngü hiç dönmez ve son satır `0` yazar. `java Selamlayici.java Hatice Ahmet` komutunda ise ilk satır yazılmaz. Program `Merhaba, Hatice!`, `Merhaba, Ahmet!` ve `Toplam arguman: 2` satırlarını yazar.

<!-- OUTPUT_FOR: ch01_java_giris_lab_code_004 -->
```text
Arguman verilmedi
Toplam arguman: 0
```

### Görev 2 — Düzeltilmiş program

Hatalı satırda `toplamKredi / dersSayisi` iki `int` değerin bölümüdür. Sonuç `3` olarak hesaplanır ve ancak ondan sonra `double` değişkene `3.0` olarak yerleşir. Düzeltmede bölünen, bölmeden önce `double` türüne çevrilir. Düzeltilmiş dosyayı hatalı sürümden ayrı bir alt klasöre kaydedin, çünkü iki dosyanın adı aynıdır.

<!-- CODE_META
code_id: ch01_java_giris_lab_code_007
file: DersKayit.java
validation_mode: runnable
language: java
-->
```java
// File: DersKayit.java
// Düzeltilmiş sürüm: ortalama ondalıklı bölmeyle hesaplanır
public class DersKayit {
    public static void main(String[] args) {
        String dersAdi = "Nesneye Yonelik Programlama";
        int kredi = 4;
        int toplamKredi = 15;
        int dersSayisi = 4;
        double ortalamaKredi = (double) toplamKredi / dersSayisi;
        System.out.println("Ders: " + dersAdi);
        System.out.println("Kredi: " + kredi);
        System.out.println("Ortalama kredi: " + ortalamaKredi);
    }
}
```
<!-- OUTPUT_FOR: ch01_java_giris_lab_code_007 -->
```text
Ders: Nesneye Yonelik Programlama
Kredi: 4
Ortalama kredi: 3.75
```

**2.2 İlk sürümdeki hatalar.** Doğru biçimler şunlardır: (1) dosya adı `DersKayit.java` olduğu için sınıf `public class DersKayit` olmalıdır. (2) Giriş metodunun parametresi `String[] args` olmalıdır. (3) Tür adı büyük harfle `String` yazılır. (4) Metin değil sayı atanır: `int kredi = 4;`. (5) Satırın sonuna noktalı virgül eklenir. (6) Metodun adı `println` olmalıdır.

1. Hata 1, 3, 4, 5 ve 6 `javac` aşamasında yakalanır, çünkü dosya adı, tür, sözdizimi ve sembol kuralları kaynak okunurken denetlenir. Hata 2 derlenir, çünkü `main(String args)` geçerli bir metot bildirimidir. Sorun başlatıcı uygun bir giriş metodu aradığında ortaya çıkar.
2. Tamsayı bölmesi geçerli bir Java ifadesidir ve sonucu `double` değişkene atanabilir. Derleyici programcının 3,75 beklediğini bilemez.
3. Hayır. Kaynak başlatıcı, `public` sınıf adının dosya adıyla aynı olması kuralını uygulamaz (bkz. Bölüm 1, Şekil 1.3). Aynı dosya `javac` ile derlenirken ise reddedilir.
4. İlk iletiden başlamak en güvenlisidir. Eksik bir noktalı virgül ya da yanlış bir tür, sonraki satırlarda başka iletilere yol açabilir. İlk hatayı düzeltip yeniden derlemek çoğu zaman ileti sayısını birden azaltır.

### Görev 3 — Kayıt özetinin tamamı

Aşağıdaki program beş adımın birleşimidir. Yardımcı metotlar `static` olduğu için `main` onları nesne üretmeden çağırır. `ortalamaKredi`, toplamı yeniden hesaplamak yerine `toplamKredi` metodunu kullanır. Böylece toplama kuralı tek bir yerde durur.

<!-- CODE_META
code_id: ch01_java_giris_lab_code_008
file: KayitOzeti.java
validation_mode: runnable
language: java
-->
```java
// File: KayitOzeti.java
// Görev 3 tam çözümü: öğrenci adı, ders listesi, toplam ve ortalama kredi
import java.util.Locale;

public class KayitOzeti {

    // Kredileri toplayan yardımcı metot
    static int toplamKredi(int[] krediler) {
        int toplam = 0;
        for (int kredi : krediler) {
            toplam += kredi;
        }
        return toplam;
    }

    // Ortalamayı ondalıklı bölmeyle hesaplayan yardımcı metot
    static double ortalamaKredi(int[] krediler) {
        return (double) toplamKredi(krediler) / krediler.length;
    }

    public static void main(String[] args) {
        String[] dersAdlari = {"Veri Yapilari", "Ayrik Matematik", "Isletim Sistemleri"};
        int[] krediListesi = {4, 3, 4};

        System.out.println("=== Kayit Ozeti ===");

        // Argüman verilmezse varsayılan ad kullanılır
        String ogrenciAdi = "Misafir";
        if (args.length > 0) {
            ogrenciAdi = args[0];
        }
        System.out.println("Ogrenci: " + ogrenciAdi);

        for (int sira = 0; sira < dersAdlari.length; sira++) {
            System.out.println((sira + 1) + ". " + dersAdlari[sira]
                    + " (" + krediListesi[sira] + " kredi)");
        }

        String ortalamaMetni = String.format(Locale.of("tr", "TR"), "%.2f",
                ortalamaKredi(krediListesi));
        System.out.println("Toplam kredi: " + toplamKredi(krediListesi));
        System.out.println("Ortalama kredi: " + ortalamaMetni);
    }
}
```
<!-- OUTPUT_FOR: ch01_java_giris_lab_code_008 -->
```text
=== Kayit Ozeti ===
Ogrenci: Misafir
1. Veri Yapilari (4 kredi)
2. Ayrik Matematik (3 kredi)
3. Isletim Sistemleri (4 kredi)
Toplam kredi: 11
Ortalama kredi: 3,67
```

`java KayitOzeti.java Hatice` komutunda ikinci satır `Ogrenci: Hatice` olur, diğer satırlar değişmez. Birden çok argüman verilirse yalnızca ilki kullanılır. Programınız bu çıktıyı veriyor ama koddaki yerleşim farklıysa sorun yoktur. Önemli olan, toplama kuralının tek bir metotta durması ve ortalamanın tamsayı bölmesine düşmemesidir.

### Ek görevlerin denetimi

1. Tam çözüm aşağıdadır. Dosya adı `Karsilama.java` olduğunda derleyici `Karsilama` adlı örtük bir sınıf üretir.

<!-- CODE_META
code_id: ch01_java_giris_lab_code_009
file: ch01_java_giris_lab_code_009.java
validation_mode: runnable
language: java
-->
```java
// File: Karsilama.java
// Sadeleştirilmiş kaynak dosyası: iki değişken, iki satır
void main() {
    String ogrenciAdi = "Hatice Kirbas";
    String dersAdi = "Nesneye Yonelik Programlama";
    IO.println("Hos geldiniz, " + ogrenciAdi);
    IO.println("Kayit olunan ders: " + dersAdi);
}
```
<!-- OUTPUT_FOR: ch01_java_giris_lab_code_009 -->
```text
Hos geldiniz, Hatice Kirbas
Kayit olunan ders: Nesneye Yonelik Programlama
```

2. `(kredi1 + kredi2 + kredi3) / 3.0` ifadesi `3.6666666666666665` verir. Bölen `3` olursa sonuç `3` olur. Bir ders adında `length()` boşluklar dahil karakter sayısını verir. `toUpperCase(Locale.ROOT)` ise yerel ayardan bağımsız olarak büyük harfe çevirir. JShell'de `Locale` için ayrıca `import` yazmanız gerekmeyebilir. Aynı satırı dosyaya taşıdığınızda ise gerekir.
3. Tablonuzda geleneksel sınıf için `public static void main(java.lang.String[])`, örnek main için `void main()` imzası görünür. Sadeleştirilmiş dosyada da bir sınıf adı (dosya adı) ve `void main()` imzası bulunur. Fark, sınıfın kaynakta yazılmamış olmasıdır.
4. `java SurumDenetcisi 21` için `JVM 25, gerekli 21: uygun`, `java SurumDenetcisi 99` için `JVM 25, gerekli 99: yetersiz` biçiminde iki ileti hedefleyin. İkinci durumda çıkış kodu 1 olmalıdır. Argüman verilmezse `args[0]` okunmadan önce bir varsayılan değer seçmeyi unutmayın.
5. JShell'de dizinin toplamı `15` çıkar. `javap -c` çıktısında `toplamKrediHesapla` gövdesinde dizinin uzunluğunu okuyan `arraylength`, toplamayı yapan `iadd` ve döngünün başına dönen `goto` komutları görülür. Komut numaraları derleyici sürümüne göre değişebilir.
