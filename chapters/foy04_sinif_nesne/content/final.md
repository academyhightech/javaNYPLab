---
title: "Föy 4: Sınıf ve Nesne"
subtitle: "Java ile Nesneye Yönelik Programlama — Laboratuvar Kitabı"
author: "Prof. Dr. İsmail KIRBAŞ"
date: "2027"
lang: tr-TR
documentclass: report
toc: true
toc-depth: 3
numbersections: true
project-alias: java-ile-nesneye-yonelik-programlama-lab
chapter-alias: foy04_sinif_nesne
chapter_id: foy04_sinif_nesne
chapter_type: core
automation_profile: academic_technical_book_v1
numbering: auto
qr_policy: none
companion-chapter: ch04_sinif_nesne
---

# Föy 4: Sınıf ve Nesne

## Bu föyde

Bu föy isteğe bağlıdır. Bölüm 4'ü okuduktan sonra tek başınıza, bir öğretim elemanına ihtiyaç duymadan çalışabilirsiniz. Tahmini süre **60–90 dakika**. Görevler notlandırılmaz. Önce tahmininizi ya da kodunuzu yazın, ardından föyün sonundaki çözümlerle karşılaştırın. Föy kavramları yeniden anlatmaz. Bir noktada takılırsanız bölümdeki ilgili şekle dönün. Görev 2'deki program hatasız derlenir ve çalışır, ama yanlış sonuç verir. Bu yüzden programın sessizce bitmesi, sonucun doğru olduğunu göstermez.

- Alan ile parametre arasındaki gölgelemeyi, `null` dizi yuvalarını ve takma adı kod okuyarak fark edebilirsiniz.
- Bir metoda nesne geçirildiğinde neyin değişip neyin değişmediğini çıktıdan önce söyleyebilirsiniz.
- Kurucu zinciri ve doğrulama ile geçersiz nesnelerin oluşmasını engelleyebilirsiniz.
- Kontenjanlı bir kayıt masasını adım adım genişletip her adımı beklenen çıktıyla denetleyebilirsiniz.

**Bölüm Kod Deposu:** Bu föydeki Java programlarının ve çözümlerinin tamamına GitHub üzerinden erişebilirsiniz: [javaNYPKodlar — Föy 4](https://github.com/bmdersleri/javaNYPKodlar/tree/main/lab/foy04_sinif_nesne)

![Kod sayfası QR](assets/foy04_sinif_nesne_qr_sayfa.png){width=2cm}

## Hazırlık

Terminalde `java -version` komutunu çalıştırın ve ana sürümün 25 olduğunu doğrulayın. Kurulum için Bölüm 1'e başvurun. Her programı, içindeki `public class` adıyla aynı adlı bir dosyaya kaydedin. Örneğin ilk programı `LabGolgeleme.java` olarak kaydedip `java LabGolgeleme.java` komutuyla çalıştırın. Föydeki programların birçoğu `Ogrenci` ve `Ders` adlı yardımcı sınıflar içerir. Aynı klasörde derlenmiş eski sınıf dosyaları karışıklık yaratmasın diye çalışma klasörünüzün altında her program için ayrı bir alt klasör açın.

Tahminlerinizi kâğıda ya da bir metin dosyasına, her programın dosya adıyla birlikte yazın. Program çalıştıktan sonra ilk tahmininizi silmeyin. Beklemediğiniz ilk satırı işaretleyin ve o satırın hangi koddan geldiğini bulun.

## Görev 1: Kodu oku, çıktıyı tahmin et

**Temel düzey · 15 dk.**

Aşağıdaki dört programı sırayla okuyun. Her biri için çalıştırılan `new` ifadelerini izleyin. Oluşan dizi nesnelerini ve sınıf örneklerini ayrı sayın. Sonra hangi değişkenin hangi nesneyi gösterdiğini küçük kutular ve oklarla çizin. Bölüm 4'teki Şekil 4.3 bu çizimin biçimini gösterir. Çıktıyı ancak bu iki adımdan sonra yazın. Doğru çıktılar `## Çözümler` bölümünde, aynı program adıyla verilmiştir.

### A. Aynı ad, iki anlam

İki sınıf aynı alanlara ve aynı parametrelere sahiptir. Fark yalnızca kurucu gövdesindedir. Her kurucuda atamanın sol tarafındaki adın alanı mı, parametreyi mi gösterdiğini yazın. Program derlenir mi? Derlenirse ilk satırda hangi değerler görünür?

<!-- CODE_META
code_id: ch04_sinif_nesne_lab_code_001
file: LabGolgeleme.java
validation_mode: runnable
language: java
-->
```java
public class LabGolgeleme {
    public static void main(String[] args) {
        HataliDers hataliDers = new HataliDers("BLM204", 4);
        DogruDers dogruDers = new DogruDers("BLM204", 4);
        System.out.println("Hatalı: " + hataliDers.kod + " / " + hataliDers.kredi);
        System.out.println("Doğru: " + dogruDers.kod + " / " + dogruDers.kredi);
    }
}

class HataliDers {
    String kod;
    int kredi;

    // Parametre alanı gölgeler: atama parametreyi kendisine yapar
    HataliDers(String kod, int kredi) {
        kod = kod;
        kredi = kredi;
    }
}

class DogruDers {
    String kod;
    int kredi;

    DogruDers(String kod, int kredi) {
        this.kod = kod;
        this.kredi = kredi;
    }
}
```

### B. Boş yuvalar

`new Ders[3]` ifadesinden sonra dizide kaç `Ders` nesnesi vardır? Programın kaç kez `new Ders` çağırdığını ayrıca sayın. `dersler[2] = dersler[0];` satırından sonra `dersler[2].kredi = 5;` ataması hangi nesneyi değiştirir? Döngünün her turunda yazılacak satırı ve son iki satırı tahmin edin.

<!-- CODE_META
code_id: ch04_sinif_nesne_lab_code_002
file: LabNullYuva.java
validation_mode: runnable
language: java
-->
```java
public class LabNullYuva {
    public static void main(String[] args) {
        Ders[] dersler = new Ders[3];
        dersler[0] = new Ders("BLM204", 4);
        dersler[2] = dersler[0];
        dersler[2].kredi = 5;
        int dolu = 0;
        for (Ders ders : dersler) {
            if (ders == null) {
                System.out.println("boş yuva");
            } else {
                dolu++;
                System.out.println(ders.kod + " " + ders.kredi);
            }
        }
        System.out.println("Dolu yuva: " + dolu + ", aynı nesne: " + (dersler[0] == dersler[2]));
        try {
            dersler[1].kredi = 3;
        } catch (NullPointerException hata) {
            System.out.println("dersler[1]: " + hata.getClass().getSimpleName());
        }
    }
}

class Ders {
    String kod;
    int kredi;

    Ders(String kod, int kredi) {
        this.kod = kod;
        this.kredi = kredi;
    }
}
```

### C. Kopya mı, takma ad mı?

Bu programda iki ayrı "kopya" girişimi vardır. İlki atama, ikincisi kopya kurucudur. Her girişimden sonra kaç `Ogrenci` nesnesi bulunduğunu yazın. Son satır iki öğrencinin `ad` alanlarını `==` ile karşılaştırır. Kopya kurucu adı taşıyan `String` nesnesini de kopyalar mı, yoksa yalnızca referansını mı aktarır?

<!-- CODE_META
code_id: ch04_sinif_nesne_lab_code_003
file: LabKopyaKurucu.java
validation_mode: runnable
language: java
-->
```java
public class LabKopyaKurucu {
    public static void main(String[] args) {
        Ogrenci asilOgrenci = new Ogrenci("Hatice Kırbaş", 2);
        Ogrenci sahteKopya = asilOgrenci;
        sahteKopya.sinif = 4;
        System.out.println("Asıl sınıf: " + asilOgrenci.sinif);
        Ogrenci gercekKopya = new Ogrenci(asilOgrenci);
        gercekKopya.sinif = 1;
        System.out.println("Asıl sınıf: " + asilOgrenci.sinif);
        System.out.println("Kopya sınıf: " + gercekKopya.sinif);
        System.out.println("Aynı ad nesnesi: " + (asilOgrenci.ad == gercekKopya.ad));
    }
}

class Ogrenci {
    String ad;
    int sinif;

    Ogrenci(String ad, int sinif) {
        this.ad = ad;
        this.sinif = sinif;
    }

    // Kopya kurucu: başka bir Ogrenci'nin alanlarını yeni nesneye aktarır
    Ogrenci(Ogrenci baska) {
        this(baska.ad, baska.sinif);
    }
}
```

### D. Metoda ne geçer?

Üç yardımcı metot, çağıranın verisini değiştirmeye çalışır. Birincisi nesnenin alanına yazar, ikincisi parametreye yeni bir nesne atar, üçüncüsü bir `int` parametreyi artırır. Her çağrıdan sonra `hatice` değişkeninin hangi nesneyi gösterdiğini ve yerel `sinif` değişkeninin değerini tablo halinde yazın. `static` sözcüğü burada da yalnızca kalıp olarak okunur.

<!-- CODE_META
code_id: ch04_sinif_nesne_lab_code_004
file: LabDegerleGecirme.java
validation_mode: runnable
language: java
-->
```java
public class LabDegerleGecirme {
    static void ortalamaGuncelle(Ogrenci ogrenci, double yeniOrtalama) {
        ogrenci.notOrtalamasi = yeniOrtalama;
    }

    static void referansiDegistirmeDene(Ogrenci ogrenci) {
        ogrenci = new Ogrenci("Geçici Öğrenci");
        ogrenci.notOrtalamasi = 0.0;
    }

    static void sinifiArtir(int sinif) {
        sinif = sinif + 1;
    }

    public static void main(String[] args) {
        Ogrenci hatice = new Ogrenci("Hatice Kırbaş");
        int sinif = 2;
        ortalamaGuncelle(hatice, 3.4);
        referansiDegistirmeDene(hatice);
        sinifiArtir(sinif);
        System.out.println(hatice.ad + ", ortalama: " + hatice.notOrtalamasi + ", sınıf: " + sinif);
    }
}

class Ogrenci {
    String ad;
    double notOrtalamasi;

    Ogrenci(String ad) {
        this.ad = ad;
    }
}
```

Dört programı bitirdiğinizde aşağıdaki ifadelerin her birindeki yanlışı tek cümleyle düzeltin. Yanıtlar çözümlerde, Görev 1 çıktılarının ardındadır.

1. "`Ogrenci b = a;` satırı `a` nesnesinin bir kopyasını oluşturur."
2. "Kurucu dönüş tipi taşımadığı için `new Ogrenci(...)` ifadesi bir değer üretmez."
3. "Kurucuda `ad = ad;` yazmak ile `this.ad = ad;` yazmak aynı sonucu verir, çünkü derleyici soldaki adı alan sayar."
4. "`gecici = null;` satırı çalıştığı anda nesne bellekten silinir ve aynı nesneyi gösteren diğer referanslar da `null` olur."
5. "Doğrulama kodunu iki kurucuda ayrı ayrı yazmak, `this(...)` ile zincirlemekten daha güvenlidir."

## Görev 2: Hata ayıklama

**Orta düzey · 20 dk.**

### Belirti

Bölüm sekreterliği, Hatice'nin bu dönemki kaydını ve gelecek yıl için hazırlanan ayrı bir plan kaydını yan yana görmek istiyor. Hatice bu dönem 2. sınıftadır. Gelecek yılın planında sınıf 3 olmalı, bu dönemin kaydı ise değişmemelidir. `MAT201` dersinin kredisi belirtilmediği için 3 kredi varsayılmalıdır. Aşağıdaki program derlenir, istisna vermeden çalışır ve aşağıdaki çıktıyı üretir.

<!-- CODE_META
code_id: ch04_sinif_nesne_lab_code_005
file: LabKayitHatali.java
validation_mode: runnable
language: java
-->
```java
public class LabKayitHatali {
    public static void main(String[] args) {
        Ders nesneyeYonelik = new Ders("BLM204", "Nesneye Yönelik Programlama", 4);
        Ders ayrikMatematik = new Ders("MAT201", "Ayrık Matematik");
        Ogrenci hatice = new Ogrenci("Hatice Kırbaş", "20240001", 2);
        hatice.dersEkle(nesneyeYonelik);
        hatice.dersEkle(ayrikMatematik);
        // Gelecek yılın planı için ayrı bir kayıt hazırlanıyor
        Ogrenci gelecekYil = hatice;
        gelecekYil.sinif = hatice.sinif + 1;
        hatice.ozetYaz();
        gelecekYil.ozetYaz();
    }
}

class Ders {
    String kod, ad;
    int kredi;

    Ders(String kod, String ad, int kredi) {
        this.kod = kod;
        this.ad = ad;
        this.kredi = kredi;
    }

    // Kredisi belirtilmeyen ders için 3 kredi varsayılır
    Ders(String kod, String ad) {
        new Ders(kod, ad, 3);
    }
}

class Ogrenci {
    String ad, ogrenciNo;
    int sinif;
    Ders[] kayitliDersler = new Ders[4];
    int dersSayisi;

    Ogrenci(String ad, String ogrenciNo, int sinif) {
        ad = ad;
        this.ogrenciNo = ogrenciNo;
        this.sinif = sinif;
    }

    void dersEkle(Ders ders) {
        kayitliDersler[dersSayisi] = ders;
        dersSayisi++;
    }

    int toplamKredi() {
        int toplam = 0;
        for (int sira = 0; sira < dersSayisi; sira++) {
            toplam += kayitliDersler[sira].kredi;
        }
        return toplam;
    }

    void ozetYaz() {
        System.out.println(ad + " (" + ogrenciNo + "), sınıf " + sinif + ", toplam kredi " + toplamKredi());
        for (int sira = 0; sira < dersSayisi; sira++) {
            Ders ders = kayitliDersler[sira];
            System.out.println("  " + ders.kod + " - " + ders.ad + " (" + ders.kredi + " kredi)");
        }
    }
}
```
<!-- OUTPUT_FOR: ch04_sinif_nesne_lab_code_005 -->
```text
null (20240001), sınıf 3, toplam kredi 4
  BLM204 - Nesneye Yönelik Programlama (4 kredi)
  null - null (0 kredi)
null (20240001), sınıf 3, toplam kredi 4
  BLM204 - Nesneye Yönelik Programlama (4 kredi)
  null - null (0 kredi)
```

Beklenen çıktıda ilk kayıt `Hatice Kırbaş (20240001), sınıf 2, toplam kredi 7` satırıyla başlamalı, ikinci kayıt ise aynı ad ve numarayla `sınıf 3` göstermelidir. Her iki kayıtta da `MAT201 - Ayrık Matematik (3 kredi)` satırı yer almalıdır. Çıktıda üç ayrı belirti vardır: öğrencinin adı `null`, bu dönemin sınıfı yanlış ve ikinci dersin bütün alanları varsayılan değerde. Her belirtiyi ayrı bir satıra yazın ve hangi sınıfın hangi satırından doğabileceğini tahmin edin. Belirtilerin her biri farklı bir hatadan gelir. Biri düzeltildiğinde öbürleri kendiliğinden kaybolmaz.

### Nereye bakmalı?

**İpucu 1.** Üç belirtinin üçü de "bir değer beklenen yere yazılmadı" ya da "beklenmeyen yere yazıldı" türündendir. Varsayılan değerlerin (`null`, `0`) göründüğü her alan için, o alana değer yazması gereken satırı bulun. Bölüm 4'teki Şekil 4.1 hangi alanların varsayılan değer aldığını hatırlatır.

**İpucu 2.** `Ogrenci` kurucusunda atamanın sol tarafındaki ad neyi gösterir? `Ders` sınıfının iki parametreli kurucusu yeni bir nesne oluşturuyor mu, yoksa oluşmakta olan nesneyi mi dolduruyor? Programda kaç `new Ders` ifadesi çalışır ve bunların kaçının referansı bir değişkende saklanır?

**İpucu 3.** `Ogrenci gelecekYil = hatice;` satırından sonra kaç `Ogrenci` nesnesi vardır? İki ayrı kayıt isteniyorsa ikinci nesnenin `new` ile oluşturulması gerekir. Görev 1'in C programındaki kopya kurucu burada işe yarar. Kopya, Hatice'nin ders dizisini paylaşmamalı, kendi dizisine aynı `Ders` nesnelerinin referanslarını yazmalıdır.

Düzeltmeyi yaptıktan sonra programı yeniden çalıştırın ve çıktıyı beklenen satırlarla karşılaştırın. Ardından kendinize şu soruları sorun: Kopya kurucu dizinin kendisini kopyalasaydı, yani `this.kayitliDersler = baska.kayitliDersler;` yazsaydı, plan kaydına eklenen yeni bir ders bu dönemin kaydında da görünür müydü? `ayrikMatematik` dersinin kredisi sonradan 4 yapılsa iki kaydın toplamı da değişir mi? İkinci sorunun yanıtının "evet" olması bir hata mıdır, yoksa aynı dersin paylaşılmasının doğal sonucu mu?

### Derleyicinin yakaladıkları

Görev 2'deki hataları derleyici yakalayamaz, çünkü her satır dilin kurallarına uygundur. Bölümün eski hata ayıklama alıştırmasındaki bazı hatalar ise derleme aşamasında durur: eksik noktalı virgül, `int` değeri `String` değişkene atamak ve kurucuya `void` dönüş tipi yazmak. Aşağıdaki program bunların sonuncusuna yakın bir hatayı, parantezsiz metot çağrısını içerir. Çalıştırmadan önce derleyicinin hangi satırda duracağını ve iletinin ilk satırını tahmin edin. Sonra `javac LabParantezsizCagri.java` komutuyla doğrulayın.

<!-- CODE_META
code_id: ch04_sinif_nesne_lab_code_006
file: LabParantezsizCagri.java
validation_mode: compile_only
intent: expected_compile_error
language: java
-->
```java
public class LabParantezsizCagri {
    public static void main(String[] args) {
        Ogrenci hatice = new Ogrenci("Hatice Kırbaş", 2);
        int sonraki = hatice.sonrakiSinif;
        System.out.println("Sonraki sınıf: " + sonraki);
    }
}

class Ogrenci {
    String ad;
    int sinif;

    Ogrenci(String ad, int sinif) {
        this.ad = ad;
        this.sinif = sinif;
    }

    int sonrakiSinif() {
        return sinif + 1;
    }
}
```

Derleyici `LabParantezsizCagri.java:4: error: cannot find symbol` satırını yazar. Parantez yazılmadığında derleyici `sonrakiSinif` adlı bir alan arar ve bulamaz. Derleme hatalarını yukarıdan aşağıya tek tek gidermek en güvenli yoldur. Bir hata düzeltildiğinde altta yeni hatalar ortaya çıkabilir, çünkü derleyici bazı hataları ilk hata giderilmeden raporlamaz.

## Görev 3: Mini uygulama — Kontenjanlı kayıt masası

**İleri düzey · 40 dk.**

Bu görevde Bölüm 4'ün Çalışan Örnek'indeki kayıt masasını adım adım genişleteceksiniz. Her dersin en çok iki öğrenci alabildiği bir kontenjanı olacak, geçersiz kredili dersler hiç oluşmayacak ve öğrenciler bir dersten çekilebilecek. Kontenjan ve kredi sınırları öğretim amaçlıdır. Her adımın sonunda **Kendini denetle** listesindeki satırları kendi çıktınızla karşılaştırın. Bir adım tutmuyorsa sonrakine geçmeyin.

### Adım 1 — Başlangıç programını çalıştırın

Aşağıdaki iskelet üç öğrenci ve iki ders oluşturur, dört kayıt dener ve öğrencilerin özetini yazar. Bu sürümde kontenjan yoktur, bu yüzden üç öğrencinin üçü de `BLM204` dersine kabul edilir. Programı `LabKontenjanBaslangic.java` adıyla kaydedip çalıştırın. Sonraki adımlarda kendi sürümünüz için farklı bir dosya ve sınıf adı seçin, örneğin `LabKontenjanliKayit`.

<!-- CODE_META
code_id: ch04_sinif_nesne_lab_code_007
file: LabKontenjanBaslangic.java
validation_mode: runnable
language: java
-->
```java
public class LabKontenjanBaslangic {
    static void kayitDene(Ogrenci ogrenci, Ders ders) {
        String durum = ogrenci.dersEkle(ders) ? "KABUL" : "RED";
        System.out.println(durum + ": " + ogrenci.ad + " -> " + ders.kod);
    }

    public static void main(String[] args) {
        Ders nesneyeYonelik = new Ders("BLM204", "Nesneye Yönelik Programlama", 4);
        Ders ayrikMatematik = new Ders("MAT201", "Ayrık Matematik", 3);
        Ogrenci hatice = new Ogrenci("Hatice Kırbaş", "20240001");
        Ogrenci ahmet = new Ogrenci("Ahmet Çifci", "20240002");
        Ogrenci yasemin = new Ogrenci("Yasemin Cömert", "20240003");
        kayitDene(hatice, nesneyeYonelik);
        kayitDene(ahmet, nesneyeYonelik);
        kayitDene(yasemin, nesneyeYonelik);
        kayitDene(hatice, ayrikMatematik);
        hatice.ozetYaz();
        ahmet.ozetYaz();
        yasemin.ozetYaz();
    }
}

class Ders {
    String kod, ad;
    int kredi;

    Ders(String kod, String ad, int kredi) {
        this.kod = kod;
        this.ad = ad;
        this.kredi = kredi;
    }
}

class Ogrenci {
    String ad, ogrenciNo;
    int krediSiniri = 10;
    Ders[] kayitliDersler = new Ders[4];
    int dersSayisi;

    Ogrenci(String ad, String ogrenciNo) {
        this.ad = ad;
        this.ogrenciNo = ogrenciNo;
    }

    boolean dersEkle(Ders ders) {
        if (ders == null || dersSayisi == kayitliDersler.length
                || toplamKredi() + ders.kredi > krediSiniri) {
            return false;
        }
        kayitliDersler[dersSayisi] = ders;
        dersSayisi++;
        return true;
    }

    int toplamKredi() {
        int toplam = 0;
        for (int sira = 0; sira < dersSayisi; sira++) {
            toplam += kayitliDersler[sira].kredi;
        }
        return toplam;
    }

    void ozetYaz() {
        System.out.print(ad + " (" + ogrenciNo + "): " + toplamKredi() + " kredi |");
        for (int sira = 0; sira < dersSayisi; sira++) {
            System.out.print(" " + kayitliDersler[sira].kod);
        }
        System.out.println();
    }
}
```
<!-- OUTPUT_FOR: ch04_sinif_nesne_lab_code_007 -->
```text
KABUL: Hatice Kırbaş -> BLM204
KABUL: Ahmet Çifci -> BLM204
KABUL: Yasemin Cömert -> BLM204
KABUL: Hatice Kırbaş -> MAT201
Hatice Kırbaş (20240001): 7 kredi | BLM204 MAT201
Ahmet Çifci (20240002): 4 kredi | BLM204
Yasemin Cömert (20240003): 4 kredi | BLM204
```

**Kendini denetle**

- Dört `KABUL` satırı ve üç özet satırı görmelisiniz.
- Hatice'nin satırı `7 kredi` göstermelidir: 4 + 3.
- `BLM204` üç öğrencinin dizisinde de aynı nesnedir. Programda yalnızca iki `new Ders` ifadesi olduğunu sayarak bunu doğrulayın.
- Program derlenmiyorsa dosya adının `public class` adıyla aynı olup olmadığına bakın.

### Adım 2 — Geçersiz krediyi reddedin, varsayılan krediyi zincirleyin

`Ders` kurucusuna bir doğrulama ekleyin: kredi 1'den küçük ya da 8'den büyükse kurucu `IllegalArgumentException` fırlatsın ve ileti `kredi 1 ile 8 arasında olmalı: 12` biçiminde geçersiz değeri de göstersin. Ardından iki parametreli (`kod`, `ad`) ikinci bir kurucu yazın. Bu kurucu kredi için 3 varsayılanını kendisi atamasın, işi `this(...)` çağrısıyla üç parametreli kurucuya devretsin. Böylece doğrulama tek yerde kalır. `main` içinde `MAT201` dersini iki parametreli kurucuyla oluşturun ve `try` bloğu içinde `new Ders("BLM999", "Deneme Dersi", 12)` ifadesini deneyin. `catch` bloğu `Ders oluşmadı: ` önekiyle iletiyi yazsın.

**Kendini denetle**

- İlk çıktı satırı `Ders oluşmadı: kredi 1 ile 8 arasında olmalı: 12` olmalıdır.
- Hatice'nin özeti yine `7 kredi` göstermelidir. Gösteriyorsa iki parametreli kurucu krediyi doğru tamamlıyordur.
- `MAT201` satırı `0 kredi` ya da `null` gösteriyorsa ikinci kurucuda `this(...)` yerine `new Ders(...)` yazmış olabilirsiniz. Bu, Görev 2'deki hatanın aynısıdır.
- İki parametreli kurucuda doğrulama kodunu yeniden yazdıysanız silin. Doğrulama yalnızca üç parametreli kurucuda bulunmalı, `this(...)` çağrısı ise kurucunun ilk satırında durmalıdır.

### Adım 3 — Derse kontenjan ekleyin

`Ders` sınıfına iki alan ekleyin: `int kontenjan = 2;` ve başlangıçta 0 olan `int kayitliSayi;`. Bir de `boolean yerVarMi()` metodu yazın. Metot, kayıtlı öğrenci sayısı kontenjandan küçükse `true` döndürsün. `Ogrenci.dersEkle` içindeki ret koşuluna `!ders.yerVarMi()` denetimini ekleyin. Ekleme başarılı olduğunda öğrencinin kendi sayacının yanında dersin `kayitliSayi` alanını da bir artırın. Son olarak `kayitDene` metodunun yazdığı satırın sonuna dersin boş yer sayısını ekleyin: `" (boş yer: " + (ders.kontenjan - ders.kayitliSayi) + ")"`.

**Kendini denetle**

- `KABUL: Hatice Kırbaş -> BLM204 (boş yer: 1)` ve `KABUL: Ahmet Çifci -> BLM204 (boş yer: 0)` satırlarını görmelisiniz.
- Yasemin için satır `RED: Yasemin Cömert -> BLM204 (boş yer: 0)` olmalıdır.
- Yasemin kabul ediliyorsa `kayitliSayi` alanının gerçekten arttığını kontrol edin. Artırmayı `dersEkle` içindeki `return true;` satırından sonra yazdıysanız o satır hiç çalışmaz.
- Boş yer sayısı her öğrenci için ayrı görünüyorsa sayacı `Ders` yerine `Ogrenci` sınıfına koymuş olabilirsiniz. Kontenjan dersin durumudur ve tek bir `Ders` nesnesinde tutulmalıdır.

### Adım 4 — Dersten çekilmeyi ekleyin

`Ogrenci` sınıfına `boolean dersCikar(Ders ders)` metodu yazın. Metot, dersi `kayitliDersler` dizisinde `==` ile arasın. Bulursa sonraki elemanları birer yuva sola kaydırsın, son dolu yuvayı `null` yapsın, `dersSayisi` değerini ve dersin `kayitliSayi` alanını birer azaltsın ve `true` döndürsün. Bulamazsa hiçbir şeyi değiştirmeden `false` döndürsün. `main` içinde Ahmet'i `BLM204` dersinden iki kez çıkarmayı deneyin ve iki sonucu yazdırın. Sonra Yasemin için kaydı yeniden deneyin.

Arama için `==` kullanılmasının nedeni, öğrencinin dizisindeki yuvanın kayıt masasındaki aynı `Ders` nesnesini göstermesidir. Bölüm 4'teki Şekil 4.3'te gördüğünüz gibi `==` iki referansın aynı nesneye varıp varmadığını sınar. Bu görevde aranan şey de tam olarak budur.

**Kendini denetle**

- `Ahmet BLM204 çıkardı mı: true` ve ardından `Ahmet BLM204 yine çıkardı mı: false` satırlarını görmelisiniz.
- Yasemin'in ikinci denemesi `KABUL: Yasemin Cömert -> BLM204 (boş yer: 0)` olmalıdır.
- Ahmet'in özeti `0 kredi |` ile bitmelidir. Burada `NullPointerException` alıyorsanız son yuva `null` yapılmış ama `dersSayisi` azaltılmamış olabilir. Bu durumda `toplamKredi` döngüsü boş yuvaya ulaşır.
- İkinci çekilme denemesi `true` dönüyorsa metot, ders bulunmadığında da bir şeyleri değiştiriyordur.

### Adım 5 — Bütün akışı doğrulayın

Programı baştan sona çalıştırın ve çıktıyı satır satır izleyin. Her `KABUL` ya da `RED` satırının yanına, o anda `BLM204` dersinin `kayitliSayi` değerini not edin. Hatice'nin `MAT201` kaydının neden kabul edildiğini hem kredi sınırı hem kontenjan açısından gerekçelendirin.

**Kendini denetle**

- Çıktı on bir satırdır ve sonraki üç satırla biter: `Hatice Kırbaş (20240001): 7 kredi | BLM204 MAT201`, `Ahmet Çifci (20240002): 0 kredi |`, `Yasemin Cömert (20240003): 4 kredi | BLM204`.
- `MAT201` satırında boş yer 1 görünmelidir, çünkü bu derse yalnızca Hatice kayıtlıdır.
- Toplam kredi ile ders listesi uyuşmuyorsa `dersCikar` içindeki kaydırma döngüsünün sınırını kontrol edin: döngü `dersSayisi - 1` değerine kadar dönmelidir.

Bitirdikten sonra iki sınır durumunu ayrıca deneyin. İlkinde aynı öğrenciyi aynı derse iki kez kaydetmeyi deneyin. Mevcut kurallar bunu engeller mi? Engellemiyorsa hangi denetimin eksik olduğunu yazın. İkincisinde bir öğrenciye beş ders eklemeye çalışın. Hangi koşul önce devreye girer: dizi kapasitesi mi, kredi sınırı mı? Bu iki deneme, kuralların hangi sırayla denetlendiğini görmenizi sağlar.

**Takılırsanız üç ipucunu sırayla açın.** Her ipucundan sonra yeniden deneyin.

1. Geçersiz krediyle nesne kurulabilir mi?
2. Kısa kurucuyu tüm kuralları bilen kurucuya yönlendirin.
3. Şu parçayı kendi değişken adlarınıza uyarlayın — `if (kredi < 1 || kredi > 8)`

**Çıktı kontrolü.** Kod deposunun tamamını indirdiyseniz föy klasöründe `testler/README.md` yönergelerini izleyin. Denetim seçilmiş çıktı satırlarını karşılaştırır.

**İsteğe bağlı dönem projesi · Hafta 4 — Ders nesnesi.** Kod deposunda `donem/Hafta04.java` dosyasını çalıştırın. Önceki haftaya göre eklenen kuralı ve bunu sınayan bir girdiyi yazın.

## Ek görevler

**İsteğe bağlı · İleri düzey · görev başına 15–25 dk.** Bu süre ana çalışmaya dahil değildir.

1. `Kayit` sınıfını `Ogrenci`, `Ders`, `vizeNotu` ve `finalNotu` alanlarıyla yazın. `ortalama()` metodu vizenin yüzde 40'ı ile finalin yüzde 60'ını toplasın, `gectiMi()` ise ortalamanın 50 ve üzeri olup olmadığını döndürsün. 60 vize ve 80 final için `Hatice Kırbaş - BLM204: ortalama 72.0, geçti` satırını üretin.

   İpucu: `(40 * vizeNotu + 60 * finalNotu) / 100.0` ifadesi ondalık yuvarlama artıklarını önler.

2. Görev 3'teki `Ders` sınıfına `OgretimUyesi dersiVeren` alanı ekleyin. `OgretimUyesi` sınıfı `ad` ve `unvan` alanlarını ve ikisini birleştiren `tamAd()` metodunu taşısın. Öğretim üyesi atanmamış dersin özeti "atanmadı" yazsın.

   İpucu: Bölüm 4'ün Çalışan Örnek'indeki `Ders(String kod, String ad, int kredi)` kurucusu, eksik bilgiyi `null` ile ana kurucuya zincirler.

3. En çok 10 `Kayit` tutan bir `KayitDefteri` sınıfı yazın. `kayitEkle(Ogrenci ogrenci, Ders ders)` metodu aynı öğrenci ile aynı dersin ikinci kez kaydedilmesini engellesin ve defter dolduğunda `false` döndürsün. Beklenen çıktı: `Kayıt eklendi: true`, `Aynı kayıt tekrar eklendi: false`, `Toplam kayıt: 1`.

   İpucu: "Aynı kayıt" kararını öğrenci ve ders referanslarını `==` ile karşılaştırarak verin.

4. Görev 3'ün tamamlanmış sürümü için UML sınıf diyagramını kâğıda çizin. `kontenjan`, `kayitliSayi` ve `dersCikar` yeni satırlarını doğru bölmelere yerleştirin ve çarpanlıkları yazın.

   İpucu: Bölüm 4'teki Şekil 4.5'in düzenini izleyin. Görünürlük işaretlerini kullanmayın.

5. Görev 3'teki `Ogrenci.dersEkle` metodu için JUnit 5 ile üç test yazın: başarılı ekleme, kapasite dolduğunda `false` dönmesi ve `null` dersin reddedilmesi. Her testte `@Test` ek açıklaması ile `assertTrue` ya da `assertFalse` kullanın.

   İpucu: JUnit 5 bir derleme aracı gerektirmez, ancak kütüphanesinin sınıf yoluna eklenmesi gerekir. En yalın yol, ana kitabın Ek B'sindeki tek JAR dosyalı `junit-platform-console-standalone` ile `javac` ve `java` komutlarıdır. Maven veya Gradle gibi araçlar yalnızca bu bağımlılığın yönetimini kolaylaştırır. Test yazımı Bölüm 14'te ele alınır, bu görevi o bölümden sonra yeniden açabilirsiniz.

## Çözümler

### Görev 1 — Beklenen çıktılar

**A. Gölgeleme.** `HataliDers` kurucusunda yalın `kod` ve `kredi` adları parametreleri gösterir. `kod = kod;` parametreyi kendisine atar ve alanlar varsayılan `null` ve 0 değerinde kalır. Program derlenir, çünkü atama dil kurallarına uygundur. `DogruDers` kurucusunda `this.kod` alanı açıkça seçer.

<!-- OUTPUT_FOR: ch04_sinif_nesne_lab_code_001 -->
```text
Hatalı: null / 0
Doğru: BLM204 / 4
```

**B. Boş yuvalar.** Program yalnızca bir `new Ders` çağırır. `dersler[0]` ve `dersler[2]` aynı nesneyi gösterir, bu yüzden 5 kredi iki satırda da görünür. Ortadaki yuva `null` kalır ve alanına yazma denemesi `NullPointerException` üretir. Dizi tanımı yalnızca referans yuvalarını ayırır. Her yuvaya `new` ile bir nesne bağlamak programcının işidir.

<!-- OUTPUT_FOR: ch04_sinif_nesne_lab_code_002 -->
```text
BLM204 5
boş yuva
BLM204 5
Dolu yuva: 2, aynı nesne: true
dersler[1]: NullPointerException
```

**C. Kopya ve takma ad.** `sahteKopya` atamasından sonra hâlâ tek öğrenci nesnesi vardır ve sınıfı 4 olur. Kopya kurucu ikinci bir nesne üretir. Bu nesnenin sınıfını 1 yapmak asıl öğrenciyi etkilemez. Son satır, kopyanın yüzeysel olduğunu gösterir: iki öğrencinin `ad` alanı aynı `String` nesnesini gösterir. `String` değiştirilemez olduğu için bu paylaşım burada zararsızdır, ancak değiştirilebilir bir dizi paylaşılsaydı Görev 2'deki sorun ortaya çıkardı.

<!-- OUTPUT_FOR: ch04_sinif_nesne_lab_code_003 -->
```text
Asıl sınıf: 4
Asıl sınıf: 4
Kopya sınıf: 1
Aynı ad nesnesi: true
```

**D. Değerle geçirme.** `ortalamaGuncelle`, referansın kopyasıyla asıl nesneye ulaşır ve ortalamayı 3.4 yapar. `referansiDegistirmeDene`, yalnızca kendi yerel kopyasını yeni bir nesneye yönlendirir. `hatice` eski nesneyi göstermeye devam eder ve ortalama 0.0 olmaz. `sinifiArtir` ise `int` değerinin kopyasını artırır, `main` içindeki `sinif` 2 kalır.

<!-- OUTPUT_FOR: ch04_sinif_nesne_lab_code_004 -->
```text
Hatice Kırbaş, ortalama: 3.4, sınıf: 2
```

**Yanlış ifadelerin düzeltilmesi.**

1. Atama yeni nesne oluşturmaz, aynı nesneye ikinci bir referans verir.
2. `new` ifadesi oluşan nesnenin referansını üretir. Kurucunun dönüş tipi olmaması bunu değiştirmez.
3. Yalın `ad` parametreyi gösterir. `ad = ad;` alanı değiştirmez, yalnızca `this.ad = ad;` alana yazar.
4. `null` atanan yalnızca o değişkendir. Diğer referanslar nesneyi göstermeye devam eder, nesne ancak son referans da bırakılınca erişilemez olur ve geri alma sonra gerçekleşir.
5. Kod iki yerde yazıldığında biri güncellenip öbürü unutulabilir. `this(...)` doğrulamayı tek kurucuda toplar.

### Görev 2 — Düzeltilmiş program

Üç düzeltme yapılır. `Ogrenci` kurucusunda `this.ad = ad;` yazılır. `Ders` sınıfının iki parametreli kurucusunda `new Ders(kod, ad, 3);` yerine `this(kod, ad, 3);` yazılır. Eski satır ayrı bir nesne oluşturup hemen kaybediyordu, oluşmakta olan nesnenin alanları ise varsayılan değerde kalıyordu. Son olarak gelecek yılın kaydı için bir kopya kurucu eklenir. Kopya kurucu ders dizisini paylaşmaz, kendi dizisine aynı `Ders` referanslarını `dersEkle` ile yazar.

<!-- CODE_META
code_id: ch04_sinif_nesne_lab_code_008
file: LabKayitDuzeltilmis.java
validation_mode: runnable
language: java
-->
```java
public class LabKayitDuzeltilmis {
    public static void main(String[] args) {
        Ders nesneyeYonelik = new Ders("BLM204", "Nesneye Yönelik Programlama", 4);
        Ders ayrikMatematik = new Ders("MAT201", "Ayrık Matematik");
        Ogrenci hatice = new Ogrenci("Hatice Kırbaş", "20240001", 2);
        hatice.dersEkle(nesneyeYonelik);
        hatice.dersEkle(ayrikMatematik);
        // Kopya kurucu ayrı bir nesne üretir
        Ogrenci gelecekYil = new Ogrenci(hatice);
        gelecekYil.sinif = hatice.sinif + 1;
        hatice.ozetYaz();
        gelecekYil.ozetYaz();
    }
}

class Ders {
    String kod, ad;
    int kredi;

    Ders(String kod, String ad, int kredi) {
        this.kod = kod;
        this.ad = ad;
        this.kredi = kredi;
    }

    // Kredisi belirtilmeyen ders için 3 kredi varsayılır
    Ders(String kod, String ad) {
        this(kod, ad, 3);
    }
}

class Ogrenci {
    String ad, ogrenciNo;
    int sinif;
    Ders[] kayitliDersler = new Ders[4];
    int dersSayisi;

    Ogrenci(String ad, String ogrenciNo, int sinif) {
        this.ad = ad;
        this.ogrenciNo = ogrenciNo;
        this.sinif = sinif;
    }

    // Kopya kurucu: kendi dizisine aynı derslerin referanslarını yazar
    Ogrenci(Ogrenci baska) {
        this(baska.ad, baska.ogrenciNo, baska.sinif);
        for (int sira = 0; sira < baska.dersSayisi; sira++) {
            dersEkle(baska.kayitliDersler[sira]);
        }
    }

    void dersEkle(Ders ders) {
        kayitliDersler[dersSayisi] = ders;
        dersSayisi++;
    }

    int toplamKredi() {
        int toplam = 0;
        for (int sira = 0; sira < dersSayisi; sira++) {
            toplam += kayitliDersler[sira].kredi;
        }
        return toplam;
    }

    void ozetYaz() {
        System.out.println(ad + " (" + ogrenciNo + "), sınıf " + sinif + ", toplam kredi " + toplamKredi());
        for (int sira = 0; sira < dersSayisi; sira++) {
            Ders ders = kayitliDersler[sira];
            System.out.println("  " + ders.kod + " - " + ders.ad + " (" + ders.kredi + " kredi)");
        }
    }
}
```
<!-- OUTPUT_FOR: ch04_sinif_nesne_lab_code_008 -->
```text
Hatice Kırbaş (20240001), sınıf 2, toplam kredi 7
  BLM204 - Nesneye Yönelik Programlama (4 kredi)
  MAT201 - Ayrık Matematik (3 kredi)
Hatice Kırbaş (20240001), sınıf 3, toplam kredi 7
  BLM204 - Nesneye Yönelik Programlama (4 kredi)
  MAT201 - Ayrık Matematik (3 kredi)
```

Görev 2'nin sonundaki sorular için: kopya kurucu diziyi paylaşsaydı plan kaydına eklenen bir ders bu dönemin kaydında da görünürdü, çünkü iki öğrenci aynı dizi nesnesini gösterirdi. Ders nesneleri ise bilerek paylaşılır. `ayrikMatematik` dersinin kredisi değişirse iki kaydın toplamı da değişir. Bu bir hata değildir, Bölüm 4'ün Çalışan Örnek'inde gördüğünüz paylaşılan dersin doğal sonucudur.

### Görev 3 — Tamamlanmış kayıt masası

Program önce geçersiz kredili dersi reddeder. Hatice ve Ahmet `BLM204` kontenjanını doldurur, Yasemin reddedilir. Ahmet çekildiğinde dersin sayacı azalır ve Yasemin'in ikinci denemesi kabul edilir. Ahmet'in ikinci çekilme denemesi, ders artık dizisinde bulunmadığı için `false` döner.

<!-- CODE_META
code_id: ch04_sinif_nesne_lab_code_009
file: LabKontenjanliKayit.java
validation_mode: runnable
language: java
-->
```java
public class LabKontenjanliKayit {
    static void kayitDene(Ogrenci ogrenci, Ders ders) {
        String durum = ogrenci.dersEkle(ders) ? "KABUL" : "RED";
        System.out.println(durum + ": " + ogrenci.ad + " -> " + ders.kod
                + " (boş yer: " + (ders.kontenjan - ders.kayitliSayi) + ")");
    }

    public static void main(String[] args) {
        Ders nesneyeYonelik = new Ders("BLM204", "Nesneye Yönelik Programlama", 4);
        Ders ayrikMatematik = new Ders("MAT201", "Ayrık Matematik");
        try {
            new Ders("BLM999", "Deneme Dersi", 12);
        } catch (IllegalArgumentException hata) {
            System.out.println("Ders oluşmadı: " + hata.getMessage());
        }
        Ogrenci hatice = new Ogrenci("Hatice Kırbaş", "20240001");
        Ogrenci ahmet = new Ogrenci("Ahmet Çifci", "20240002");
        Ogrenci yasemin = new Ogrenci("Yasemin Cömert", "20240003");
        kayitDene(hatice, nesneyeYonelik);
        kayitDene(ahmet, nesneyeYonelik);
        kayitDene(yasemin, nesneyeYonelik);
        kayitDene(hatice, ayrikMatematik);
        System.out.println("Ahmet BLM204 çıkardı mı: " + ahmet.dersCikar(nesneyeYonelik));
        System.out.println("Ahmet BLM204 yine çıkardı mı: " + ahmet.dersCikar(nesneyeYonelik));
        kayitDene(yasemin, nesneyeYonelik);
        hatice.ozetYaz();
        ahmet.ozetYaz();
        yasemin.ozetYaz();
    }
}

class Ders {
    String kod, ad;
    int kredi;
    int kontenjan = 2;
    int kayitliSayi;

    Ders(String kod, String ad, int kredi) {
        if (kredi < 1 || kredi > 8) {
            throw new IllegalArgumentException("kredi 1 ile 8 arasında olmalı: " + kredi);
        }
        this.kod = kod;
        this.ad = ad;
        this.kredi = kredi;
    }

    // Kredisi belirtilmeyen ders için 3 kredi varsayılır
    Ders(String kod, String ad) {
        this(kod, ad, 3);
    }

    boolean yerVarMi() {
        return kayitliSayi < kontenjan;
    }
}

class Ogrenci {
    String ad, ogrenciNo;
    int krediSiniri = 10;
    Ders[] kayitliDersler = new Ders[4];
    int dersSayisi;

    Ogrenci(String ad, String ogrenciNo) {
        this.ad = ad;
        this.ogrenciNo = ogrenciNo;
    }

    boolean dersEkle(Ders ders) {
        if (ders == null || dersSayisi == kayitliDersler.length
                || toplamKredi() + ders.kredi > krediSiniri || !ders.yerVarMi()) {
            return false;
        }
        kayitliDersler[dersSayisi] = ders;
        dersSayisi++;
        ders.kayitliSayi++;
        return true;
    }

    // Dersi referansla arar, sonraki yuvaları bir sola kaydırır
    boolean dersCikar(Ders ders) {
        for (int sira = 0; sira < dersSayisi; sira++) {
            if (kayitliDersler[sira] == ders) {
                for (int kaydir = sira; kaydir < dersSayisi - 1; kaydir++) {
                    kayitliDersler[kaydir] = kayitliDersler[kaydir + 1];
                }
                kayitliDersler[dersSayisi - 1] = null;
                dersSayisi--;
                ders.kayitliSayi--;
                return true;
            }
        }
        return false;
    }

    int toplamKredi() {
        int toplam = 0;
        for (int sira = 0; sira < dersSayisi; sira++) {
            toplam += kayitliDersler[sira].kredi;
        }
        return toplam;
    }

    void ozetYaz() {
        System.out.print(ad + " (" + ogrenciNo + "): " + toplamKredi() + " kredi |");
        for (int sira = 0; sira < dersSayisi; sira++) {
            System.out.print(" " + kayitliDersler[sira].kod);
        }
        System.out.println();
    }
}
```
<!-- OUTPUT_FOR: ch04_sinif_nesne_lab_code_009 -->
```text
Ders oluşmadı: kredi 1 ile 8 arasında olmalı: 12
KABUL: Hatice Kırbaş -> BLM204 (boş yer: 1)
KABUL: Ahmet Çifci -> BLM204 (boş yer: 0)
RED: Yasemin Cömert -> BLM204 (boş yer: 0)
KABUL: Hatice Kırbaş -> MAT201 (boş yer: 1)
Ahmet BLM204 çıkardı mı: true
Ahmet BLM204 yine çıkardı mı: false
KABUL: Yasemin Cömert -> BLM204 (boş yer: 0)
Hatice Kırbaş (20240001): 7 kredi | BLM204 MAT201
Ahmet Çifci (20240002): 0 kredi |
Yasemin Cömert (20240003): 4 kredi | BLM204
```

Sınır denemeleri için: mevcut kurallar aynı dersin aynı öğrenciye ikinci kez eklenmesini engellemez, eksik olan, dizide aynı referansın zaten bulunup bulunmadığını soran bir denetimdir. Beşinci ders denemesinde hangi koşulun önce devreye gireceği derslerin kredisine bağlıdır. Krediler küçükse dört yuvalık dizi önce dolar, büyükse 10 kredilik sınır önce aşılır.

### Ek görevlerin denetimi

1. Aşağıdaki program ilk ek görevin bir çözümüdür. `Kayit` nesnesi öğrenciyi ve dersi kopyalamaz, referanslarını tutar. İki kaydın aynı öğrenciyi göstermesi bu yüzden `true` sonucunu verir.

<!-- CODE_META
code_id: ch04_sinif_nesne_lab_code_010
file: LabKayitNotu.java
validation_mode: runnable
language: java
-->
```java
public class LabKayitNotu {
    public static void main(String[] args) {
        Ogrenci hatice = new Ogrenci("Hatice Kırbaş");
        Ders nesneyeYonelik = new Ders("BLM204");
        Kayit birinci = new Kayit(hatice, nesneyeYonelik, 60, 80);
        Kayit ikinci = new Kayit(hatice, new Ders("MAT201"), 30, 45);
        System.out.println(birinci.ozetMetni());
        System.out.println(ikinci.ozetMetni());
        System.out.println("Aynı öğrenci: " + (birinci.ogrenci == ikinci.ogrenci));
    }
}

class Ogrenci {
    String ad;
    Ogrenci(String ad) { this.ad = ad; }
}

class Ders {
    String kod;
    Ders(String kod) { this.kod = kod; }
}

class Kayit {
    Ogrenci ogrenci;
    Ders ders;
    int vizeNotu, finalNotu;

    Kayit(Ogrenci ogrenci, Ders ders, int vizeNotu, int finalNotu) {
        this.ogrenci = ogrenci;
        this.ders = ders;
        this.vizeNotu = vizeNotu;
        this.finalNotu = finalNotu;
    }

    // Vize yüzde 40, final yüzde 60 ağırlıklıdır
    double ortalama() {
        return (40 * vizeNotu + 60 * finalNotu) / 100.0;
    }

    boolean gectiMi() {
        return ortalama() >= 50;
    }

    String ozetMetni() {
        String durum = gectiMi() ? "geçti" : "kaldı";
        return ogrenci.ad + " - " + ders.kod + ": ortalama " + ortalama() + ", " + durum;
    }
}
```
<!-- OUTPUT_FOR: ch04_sinif_nesne_lab_code_010 -->
```text
Hatice Kırbaş - BLM204: ortalama 72.0, geçti
Hatice Kırbaş - MAT201: ortalama 39.0, kaldı
Aynı öğrenci: true
```

2. `Ders` sınıfına `OgretimUyesi dersiVeren` alanını ve dört parametreli bir ana kurucu ekleyin. Üç parametreli kurucu `this(kod, ad, kredi, null)` çağrısıyla zincirlenir. Özet metninde `dersiVeren == null` sınaması yapılmadan `tamAd()` çağrılırsa atanmamış derste `NullPointerException` oluşur.
3. `KayitDefteri` içinde `Kayit[] kayitlar = new Kayit[10];` ve bir sayaç tutun. `kayitEkle` önce dolu yuvaları dolaşıp `kayitlar[sira].ogrenci == ogrenci && kayitlar[sira].ders == ders` koşulunu arar, sonra kapasiteyi denetler. Aynı ad ve kodla `new` ile oluşturulmuş ikinci bir öğrenci nesnesi bu denetimden geçer. İçerik eşitliği sonraki bölümlerin konusudur.
4. `Ders` kutusunun alan bölmesine `kontenjan : int` ve `kayitliSayi : int`, metot bölmesine `yerVarMi() : boolean` eklenir. `Ogrenci` kutusunun metot bölmesine `dersCikar(ders : Ders) : boolean` gelir. `Ogrenci` ile `Ders` arasındaki `0..4` çarpanlığı değişmez.
5. Üç testin her biri yeni bir `Ogrenci` ve gereken `Ders` nesnelerini kendisi oluşturmalıdır. Testler birbirinin nesnelerini paylaşırsa biri diğerinin sonucunu etkileyebilir. Kapasite testi için dört küçük kredili ders ekleyip beşincide `assertFalse` bekleyin.
