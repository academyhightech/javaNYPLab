---
title: "Föy 5: Kapsülleme, Erişim Belirleyiciler ve Paketler"
subtitle: "Java ile Nesneye Yönelik Programlama — Laboratuvar Kitabı"
author: "Prof. Dr. İsmail KIRBAŞ"
date: "2027"
lang: tr-TR
documentclass: report
toc: true
toc-depth: 3
numbersections: true
project-alias: java-ile-nesneye-yonelik-programlama-lab
chapter-alias: foy05_kapsulleme
chapter_id: foy05_kapsulleme
chapter_type: core
automation_profile: academic_technical_book_v1
numbering: auto
qr_policy: none
companion-chapter: ch05_kapsulleme
---

# Föy 5: Kapsülleme, Erişim Belirleyiciler ve Paketler

## Bu föyde

Bu föy Bölüm 5'i okuduktan sonra kendi başınıza çalışmanız için hazırlanmıştır. Tahmini süre 60–90 dakikadır. Föy isteğe bağlıdır, not verilmez ve bir öğretim elemanının yönlendirmesini gerektirmez. Her görevde önce kâğıda tahmin yazın, sonra programı çalıştırıp tahmininizle karşılaştırın. Bütün çözümler föyün sonundaki `## Çözümler` bölümündedir. Bir tahmininiz yanlış çıktığında yalnızca sonucu düzeltmeyin. Hangi alanın, hangi nesnenin ya da hangi sınıfın sahipliğini yanlış okuduğunuzu da yazın.

Bu föyün sonunda şunları yapabilirsiniz:

- Doğrulamanın atamadan önce mi sonra mı yapıldığını, reddedilen çağrıdan sonraki alan değerine bakarak ayırt etmek.
- Bir dizinin sızdığı yolu bularak getter'a savunmacı kopya eklemek ve sığ kopyanın sınırını göstermek.
- Örnek alanı ile `static` alanın sahipliğini iki nesneli bir denemeyle sınamak.
- Paylaşılan değişmez bir ders kodu ile değişen bir şube kaydını adım adım kurmak.

**Bölüm Kod Deposu:** Bu föydeki Java programlarının ve çözümlerinin tamamına GitHub üzerinden erişebilirsiniz: [javaNYPKodlar — Föy 5](https://github.com/bmdersleri/javaNYPKodlar/tree/main/lab/foy05_kapsulleme)

![Kod sayfası QR](assets/foy05_kapsulleme_qr_sayfa.png){width=2cm}

## Hazırlık

Komut satırında `java -version` çalıştırın ve ana sürümün 25 olduğunu doğrulayın. Kurulum gerekiyorsa Bölüm 1'e dönün. Föy için bir çalışma klasörü açın ve her programı kendi alt klasörüne, dosya adı `public` sınıfın adıyla aynı olacak biçimde UTF-8 olarak kaydedin. Bazı örnekler aynı yardımcı sınıf adlarını farklı biçimlerde kullandığı için dosyaları birlikte derlemeyin. Her programı kendi klasöründe `java Dosya.java` komutuyla çalıştırın. Tahminlerinizi dosya adlarıyla eşleştirirseniz sonraki denemelerde karşılaştırma kolaylaşır.

## Görev 1: Kodu oku, çıktıyı tahmin et

**Temel düzey · 15 dk.**

Bu görevde dört kısa program var. Her birinde çıktıyı satır satır tahmin edin, ardından programı çalıştırın. Çıktılar burada verilmez. Karşılaştırmayı `## Çözümler` altındaki aynı adlı başlıkta yapın. Tahmin yazarken her satır için iki bilgiyi not edin: değerin hangi nesnede ya da sınıfta saklandığı ve o satıra gelmeden önce hangi çağrının onu değiştirdiği. Bu iki not, yanlış tahminlerin nedenini sonradan bulmanızı kolaylaştırır.

### A. Doğrulamanın sırası

Bir öğrenci 4. sınıf olarak oluşturulur ve sırasıyla 1, 0 ve 5 değerleri denenir. Her denemeden sonra alanın tuttuğu değeri yazın. Programın ikinci yarısında aynı kural, değeri önce atayıp sonra sınayan bir sınıfta uygulanır. Bu sürüm Bölüm 5'te kurulan kurala benzer görünse de istisnadan sonra ne kaldığını ayrıca tahmin edin.

<!-- CODE_META
code_id: ch05_kapsulleme_lab_code_001
file: SinifDenemeleri.java
validation_mode: runnable
language: java
-->
```java
public class SinifDenemeleri {
    public static void main(String[] args) {
        SinifliOgrenci ogrenci = new SinifliOgrenci(4);
        int[] denemeler = {1, 0, 5};
        for (int deger : denemeler) {
            try {
                ogrenci.setSinif(deger);
                System.out.println(deger + " kabul edildi");
            } catch (IllegalArgumentException hata) {
                System.out.println(deger + " reddedildi: " + hata.getMessage());
            }
            System.out.println("Alandaki değer: " + ogrenci.getSinif());
        }

        OnceAtayanOgrenci ikinci = new OnceAtayanOgrenci(2);
        try {
            ikinci.setSinif(9);
        } catch (IllegalArgumentException hata) {
            System.out.println("Önce atayan sürüm: " + hata.getMessage());
        }
        System.out.println("Önce atayan sürümde alan: " + ikinci.getSinif());
    }
}

class SinifliOgrenci {
    private int sinif;

    SinifliOgrenci(int sinif) {
        this.sinif = gecerliSinif(sinif);
    }

    public void setSinif(int sinif) {
        this.sinif = gecerliSinif(sinif);
    }

    public int getSinif() {
        return sinif;
    }

    private static int gecerliSinif(int sinif) {
        if (sinif < 1 || sinif > 4) {
            throw new IllegalArgumentException("Sınıf 1 ile 4 arasında olmalı");
        }
        return sinif;
    }
}

class OnceAtayanOgrenci {
    private int sinif;

    OnceAtayanOgrenci(int sinif) {
        this.sinif = sinif;
    }

    public void setSinif(int sinif) {
        this.sinif = sinif;
        if (sinif < 1 || sinif > 4) {
            throw new IllegalArgumentException("Sınıf 1 ile 4 arasında olmalı");
        }
    }

    public int getSinif() {
        return sinif;
    }
}
```

Çalıştırdıktan sonra `OnceAtayanOgrenci.setSinif` metodunda iki satırın yerini değiştirin ve programı yeniden çalıştırın. Son satırın neden değiştiğini Bölüm 5, Şekil 5.2 ile açıklayın. Bir metot birden fazla alanı değiştiriyorsa aynı ilke nasıl uygulanır? Örneğin sınıf düzeyi ile danışman kodunu birlikte güncelleyen bir metotta, ikinci değer reddedildiğinde birinci alanın da eski değerinde kalması için atamaların hangi sırada yapılması gerektiğini iki satırlık bir taslakla yazın.

### B. Hücre mi, eleman mı?

`DersListesi` getter'ında dizi kopyalanır. Ders nesnelerinin kredisi ise bir setter ile değiştirilebilir. Önce kopyanın bir hücresine yeni bir ders yazılır, sonra kopyadaki bir dersin kredisi değiştirilir. Her adımda listenin toplam kredisini tahmin edin.

<!-- CODE_META
code_id: ch05_kapsulleme_lab_code_002
file: SigKopyaDeneyi.java
validation_mode: runnable
language: java
-->
```java
import java.util.Arrays;

public class SigKopyaDeneyi {
    public static void main(String[] args) {
        DersListesi liste = new DersListesi(new DegisenDers("BLM204", 4), new DegisenDers("MAT201", 3));
        System.out.println("Başlangıç toplamı: " + liste.toplamKredi());

        DegisenDers[] kopya = liste.getDersler();
        kopya[0] = new DegisenDers("FIZ201", 2);
        System.out.println("Hücre değiştikten sonra: " + liste.toplamKredi());

        kopya[1].setKredi(9);
        System.out.println("Eleman değiştikten sonra: " + liste.toplamKredi());
        System.out.println("Aynı dizi mi: " + (kopya == liste.getDersler()));
    }
}

class DegisenDers {
    private final String kod;
    private int kredi;

    DegisenDers(String kod, int kredi) {
        this.kod = kod;
        this.kredi = kredi;
    }

    String getKod() {
        return kod;
    }

    int getKredi() {
        return kredi;
    }

    void setKredi(int kredi) {
        this.kredi = kredi;
    }
}

class DersListesi {
    private final DegisenDers[] dersler;

    DersListesi(DegisenDers ilk, DegisenDers ikinci) {
        dersler = new DegisenDers[] {ilk, ikinci};
    }

    DegisenDers[] getDersler() {
        return Arrays.copyOf(dersler, dersler.length);
    }

    int toplamKredi() {
        int toplam = 0;
        for (DegisenDers ders : dersler) {
            toplam += ders.getKredi();
        }
        return toplam;
    }
}
```

Tahmininizi yaparken her ders nesnesine kaç referansın ulaştığını bir kâğıda çizin. Bölüm 5, Şekil 5.3'teki sığ kopya oklarıyla kendi çiziminizi karşılaştırın. Ardından `DegisenDers` sınıfını değişmez yapmak için hangi üyeyi kaldırmanız ve hangi alanı `final` yapmanız gerektiğini yazın. Ders nesnelerini değişebilir bırakmak zorunda olsaydınız, getter'ın her ders için yeni bir nesne üretmesi ne kazandırır, ne kaybettirir? Kopya almanın uzunlukla orantılı bir maliyeti olduğunu ve yalnızca toplam gereken bir ekran için toplamı döndürmenin yeterli olabileceğini de değerlendirin.

### C. Sahipliği karışmış iki alan

Aşağıdaki sınıfta iki alanın sahipliği yanlış seçilmiştir. Hangi alanların hangisi olduğunu söylemeden önce yalnızca çıktıyı tahmin edin.

<!-- CODE_META
code_id: ch05_kapsulleme_lab_code_003
file: SahiplikDeneyi.java
validation_mode: runnable
language: java
-->
```java
public class SahiplikDeneyi {
    public static void main(String[] args) {
        KarisikOgrenci hatice = new KarisikOgrenci("Hatice", 2);
        KarisikOgrenci ahmet = new KarisikOgrenci("Ahmet", 1);

        System.out.println(hatice.getAd() + " — sınıf: " + hatice.getSinif() + ", no: " + hatice.getNumara());
        System.out.println(ahmet.getAd() + " — sınıf: " + ahmet.getSinif() + ", no: " + ahmet.getNumara());
    }
}

class KarisikOgrenci {
    private static int sinif;
    private int sayac;
    private final String ad;
    private final int numara;

    KarisikOgrenci(String ad, int sinif) {
        this.ad = ad;
        KarisikOgrenci.sinif = sinif;
        this.numara = 20240000 + ++sayac;
    }

    String getAd() {
        return ad;
    }

    int getSinif() {
        return sinif;
    }

    int getNumara() {
        return numara;
    }
}
```

Çıktıyı gördükten sonra hangi alanın örneğe, hangisinin sınıfa ait olması gerektiğini belirleyin ve iki belirleyiciyi düzeltin. Düzelttiğiniz programda Hatice'nin sınıfı 2, Ahmet'in numarası 20240002 olmalıdır. Bu denemeyi tek bir öğrenciyle yapsaydınız hatalardan birini görebilir miydiniz? Yanıtınızı yazdıktan sonra programa üçüncü bir öğrenci ekleyin ve düzeltilmiş sürümde üç öğrencinin numaralarının ardışık, sınıf düzeylerinin ise birbirinden bağımsız kaldığını gözleyin.

### D. Reddedilen kurulum numara tüketir mi?

İki sınıf aynı sayaç kuralını uygular, yalnızca sayacın arttığı satırın yeri farklıdır. Her iki sürümde ortadaki kurulum geçersiz sınıf düzeyiyle reddedilir. Dört numarayı tahmin edin.

<!-- CODE_META
code_id: ch05_kapsulleme_lab_code_004
file: NumaraTuketimi.java
validation_mode: runnable
language: java
-->
```java
public class NumaraTuketimi {
    public static void main(String[] args) {
        DenetleyenKayit ilk = new DenetleyenKayit(2);
        try {
            new DenetleyenKayit(7);
        } catch (IllegalArgumentException hata) {
            System.out.println("Denetleyen sürüm reddetti: " + hata.getMessage());
        }
        DenetleyenKayit ikinci = new DenetleyenKayit(3);
        System.out.println("Önce denetleyen: " + ilk.getNumara() + ", " + ikinci.getNumara());

        SayanKayit ucuncu = new SayanKayit(2);
        try {
            new SayanKayit(7);
        } catch (IllegalArgumentException hata) {
            System.out.println("Sayan sürüm reddetti: " + hata.getMessage());
        }
        SayanKayit dorduncu = new SayanKayit(3);
        System.out.println("Önce sayan: " + ucuncu.getNumara() + ", " + dorduncu.getNumara());
    }
}

class DenetleyenKayit {
    private static int sayac;
    private final int sinif;
    private final int numara;

    DenetleyenKayit(int sinif) {
        if (sinif < 1 || sinif > 4) {
            throw new IllegalArgumentException("Sınıf 1 ile 4 arasında olmalı");
        }
        this.sinif = sinif;
        this.numara = 20240000 + ++sayac;
    }

    int getNumara() {
        return numara;
    }
}

class SayanKayit {
    private static int sayac;
    private final int sinif;
    private final int numara;

    SayanKayit(int sinif) {
        this.numara = 20240000 + ++sayac;
        if (sinif < 1 || sinif > 4) {
            throw new IllegalArgumentException("Sınıf 1 ile 4 arasında olmalı");
        }
        this.sinif = sinif;
    }

    int getNumara() {
        return numara;
    }
}
```

Hangi sürümün Bölüm 5'teki `KayitMasasi` içindeki `Ogrenci` kurucusuyla aynı sırayı izlediğini bulun. Kayıt sisteminde numaralarda boşluk oluşması hangi raporlarda sorun yaratabilir? Kısa bir paragrafla yanıtlayın. Ardından iki sürümün kurucusunu yan yana yazın ve sayacın arttığı satırı işaretleyin. Doğrulamanın kurucunun en başında yapılmasının, reddedilen bir çağrının hiçbir sınıf düzeyi durumu bırakmamasını nasıl sağladığını kendi sözcüklerinizle açıklayın.

## Görev 2: Hata ayıklama

**Orta düzey · 20 dk.**

### Belirti

Bir kayıt kartı en fazla 10 krediye izin verir. Kartın kurucusu iki dersin toplamını denetler. Danışman ekranı listeyi göstermek için kartın getter'ını çağırır ve geçici bir düzenleme için aldığı dizinin ilk hücresini değiştirir. Bu işlemden sonra kart 12 kredi gösterir. Oysa kartın içinde sınırı kaldıran bir metot yoktur. Ders nesneleri değişmezdir ve kurucu dışarıdan dizi kabul etmez. İncelenecek tek dolaylı yazma yolu getter'dır. Programı çalıştırıp aşağıdaki çıktıyı aynen üretin.

<!-- CODE_META
code_id: ch05_kapsulleme_lab_code_005
file: SizintiliKayitKarti.java
validation_mode: runnable
language: java
-->
```java
public class SizintiliKayitKarti {
    public static void main(String[] args) {
        HataliKart kart = new HataliKart(new KartDersi(4), new KartDersi(4));
        System.out.println("İlk toplam: " + kart.toplamKredi());

        KartDersi[] ekran = kart.getDersler();
        ekran[0] = new KartDersi(8);

        System.out.println("Ekran güncellemesinden sonra: " + kart.toplamKredi());
    }
}

final class KartDersi {
    private final int kredi;

    KartDersi(int kredi) {
        if (kredi < 1 || kredi > 10) {
            throw new IllegalArgumentException("Geçersiz kredi");
        }
        this.kredi = kredi;
    }

    int getKredi() {
        return kredi;
    }
}

class HataliKart {
    private static final int AZAMI_KREDI = 10;
    private final KartDersi[] dersler;

    HataliKart(KartDersi ilk, KartDersi ikinci) {
        if (ilk.getKredi() + ikinci.getKredi() > AZAMI_KREDI) {
            throw new IllegalArgumentException("Kredi sınırı aşıldı");
        }
        dersler = new KartDersi[] {ilk, ikinci};
    }

    KartDersi[] getDersler() {
        return dersler;
    }

    int toplamKredi() {
        return dersler[0].getKredi() + dersler[1].getKredi();
    }
}
```
<!-- OUTPUT_FOR: ch05_kapsulleme_lab_code_005 -->
```text
İlk toplam: 8
Ekran güncellemesinden sonra: 12
```

### Nereye bakmalı?

1. **Önce değişen şeyi adlandırın.** Ders nesnelerinden hiçbiri değişmemiştir, çünkü `KartDersi` alanını `final` tutar ve setter sunmaz. O hâlde 4 değeri nerede 8'e dönüşmüş olabilir? Bir nesnenin mi, yoksa bir dizi hücresinin mi değiştiğine karar verin.
2. **Referansları izleyin.** `kart.getDersler()` çağrısının döndürdüğü değer ile kartın `dersler` alanının aynı dizi nesnesini gösterip göstermediğini bulun. Bunun için `ekran == kart.getDersler()` ifadesini geçici olarak yazdırabilirsiniz. `final` alanın neden bu yazmayı engellemediğini Bölüm 5'teki tuzak kutusuyla karşılaştırın.
3. **Sınırı belirleyin.** Sızıntı girişte mi, çıkışta mı oluşuyor? Düzeltmeyi yalnızca o sınırda yapın ve kartın kendi alanlarını dışarıya hiç açmadan getter'ın ne döndürmesi gerektiğini yazın.

Bir hata ayıklayıcı kullanıyorsanız `ekran[0] = new KartDersi(8);` satırında durun. Kartın `dersler` alanı ile `ekran` değişkeninin aynı dizi nesnesine eriştiğini ve iki ders nesnesinin kredilerinin hâlâ 4 olduğunu gözleyin. Alan `final` olduğu hâlde çağıranın dizinin bir hücresini değiştirebildiğini not edin. Hata ayıklayıcı kullanmıyorsanız aynı gözlemi geçici `System.out.println` satırlarıyla yapabilirsiniz.

Düzeltmenizi sınarken yalnızca toplamın 8 kalmasına güvenmeyin. Bir eleman artarken başka bir eleman azalırsa toplam yine aynı kalabilir. Bu nedenle ekrandaki kopyanın ilk kredisini ve kartın kendi ilk kredisini ayrı ayrı yazdırın. Düzeltilmiş programda ekran kopyası 8, kartın korunan ilk kredisi 4 göstermelidir. Sınıf ileride iki ders yerine bir dizi kabul eden bir kurucu edinirse aynı risk girişte de ortaya çıkar. Bu durumda kurucuda da kopya gerekir.

Ek bir deneme olarak Bölüm 5'teki `DersPlaniKopyasi` programını kopyalayın. Önce yalnızca kurucudaki `Arrays.copyOf` çağrısını kaldırıp diziyi olduğu gibi saklayın. Ayrı bir çalıştırmada kurucuyu geri alın ve bu kez yalnızca `dersleriKopyala` metodunda kopyayı kaldırıp `dersler` dizisini döndürün. Her iki çalıştırmada `Saklanan plan` satırının nasıl değiştiğini ve değişikliğin hangi referans yolunu kullandığını yazın.

## Görev 3: Mini uygulama — Bir ders şubesinin kontenjanı

**İleri düzey · 40 dk.**

Bölüm 5'teki kayıt masası öğrencinin seçtiği dersleri tutuyordu. Bu görevde aynı alanın diğer tarafını kuracaksınız. Bir ders şubesi kendisine yazılan öğrenci numaralarını ve kalan kontenjanı yönetir. Dersin kodu paylaşılabilir bir değerdir. Kontenjanın doluluğu ise oturum boyunca değişen bir kayıttır. Aynı kodu taşıyan iki şube farklı öğrenci listelerine sahip olabilir. Kodu ve listeyi aynı nesnenin değişmezi gibi düşünmek, hangi verinin paylaşılabileceğini belirsizleştirir. Bu yüzden görevde iki ayrı sınıf kuracaksınız. Her adımda yalnızca bir metot ekleyin, programı çalıştırın ve "Kendini denetle" listesindeki satırları gördükten sonra bir sonraki adıma geçin.

`DersKodu` metni baştaki ve sondaki boşluklardan arındırır, harfleri yerel ayardan bağımsız olarak büyük harfe çevirir ve üç harf ile üç rakam kuralını uygular. Geçerli olduktan sonra değişiklik metodu sunmaz. `DersKaydi` öğrenci numaralarını bir dizide tutar. Dizinin kapasitesi şube açılırken belirlenir. Dolu bölümü `kayitSayisi` izler. Bu sayının aralık içinde ve dolu hücrelerle uyumlu kalması şubenin sınıf değişmezidir.

### Adım 1 — İskeleti çalıştırın

Aşağıdaki iskeleti `SubeIskeleti.java` adıyla kaydedip çalıştırın. Kod ve iki şube kurulur. Geçersiz bir kod denemesi reddedilir.

<!-- CODE_META
code_id: ch05_kapsulleme_lab_code_006
file: SubeIskeleti.java
validation_mode: runnable
language: java
-->
```java
import java.util.Locale;

public class SubeIskeleti {
    public static void main(String[] args) {
        DersKodu kod = new DersKodu(" blm204 ");
        DersKaydi sabah = new DersKaydi(kod, 2);
        DersKaydi aksam = new DersKaydi(kod, 1);

        System.out.println("Paylaşılan ders kodu: " + kod.getDeger());
        System.out.println("Sabah şubesinde boş yer: " + sabah.kalanKontenjan());
        System.out.println("Akşam şubesinde boş yer: " + aksam.kalanKontenjan());
        try {
            new DersKodu("BLM2O4");
        } catch (IllegalArgumentException hata) {
            System.out.println("Geçersiz kod: " + hata.getMessage());
        }
    }
}

final class DersKodu {
    private final String deger;

    DersKodu(String girdi) {
        if (girdi == null) {
            throw new IllegalArgumentException("Ders kodu gerekli");
        }
        String duzenliKod = girdi.strip().toUpperCase(Locale.ROOT);
        if (!duzenliKod.matches("[A-Z]{3}[0-9]{3}")) {
            throw new IllegalArgumentException("Ders kodu üç harf ve üç rakam içermeli");
        }
        this.deger = duzenliKod;
    }

    String getDeger() {
        return deger;
    }
}

final class DersKaydi {
    private final DersKodu kod;
    private final String[] numaralar;
    private int kayitSayisi;

    DersKaydi(DersKodu kod, int kontenjan) {
        if (kod == null || kontenjan < 1) {
            throw new IllegalArgumentException("Ders kodu ve pozitif kontenjan gerekli");
        }
        this.kod = kod;
        this.numaralar = new String[kontenjan];
    }

    DersKodu getKod() {
        return kod;
    }

    int kalanKontenjan() {
        return numaralar.length - kayitSayisi;
    }
}
```
<!-- OUTPUT_FOR: ch05_kapsulleme_lab_code_006 -->
```text
Paylaşılan ders kodu: BLM204
Sabah şubesinde boş yer: 2
Akşam şubesinde boş yer: 1
Geçersiz kod: Ders kodu üç harf ve üç rakam içermeli
```

**Kendini denetle**

- İlk satır `Paylaşılan ders kodu: BLM204` olmalıdır. Kod girdisindeki boşluklar ve küçük harfler kurucuda düzeltilir.
- `BLM2O4` girdisinde dördüncü karakter sıfır değil, büyük O harfidir. Bu yüzden `Geçersiz kod: Ders kodu üç harf ve üç rakam içermeli` satırı görünür.
- `toUpperCase()` çağrısını yerel ayar vermeden yazarsanız Türkçe yerel ayarlı bir makinede `i` harfi beklenmedik biçimde dönüşebilir. `Locale.ROOT` bu farkı ortadan kaldırır.

### Adım 2 — Kayıt işlemini ekleyin

`DersKaydi` sınıfına `boolean kaydet(String numara)` metodunu ekleyin. Metot önce numarayı doğrulasın. Boş ya da `null` numara bir argüman hatasıdır ve `IllegalArgumentException` ile reddedilir. Bunun için `numaraDogrula` adında `private static` bir yardımcı yazın. Ardından kontenjan dolu mu, numara zaten kayıtlı mı diye bakın. İkisinden biri doğruysa `false` döndürün. Numaranın dizideki yerini bulan `kayitIndisi` adında `private` bir yardımcı yazın. Bulamazsa `-1` döndürsün. Her iki koşul uygunsa numarayı ilk boş hücreye yazın ve `kayitSayisi` değerini artırın. `main` içinde sabah şubesine sırasıyla Hatice (`20240001`), tekrar Hatice, Ahmet (`20240002`) ve Bahar (`20240003`) için kayıt deneyin.

**Kendini denetle**

- Beklenen satırlar `Hatice, sabah: true`, `Hatice, tekrar: false`, `Ahmet, sabah: true` ve `Bahar, dolu şube: false` olur.
- Hatice'nin tekrar denemesinde kontenjan henüz dolmamıştır. Sonucu belirleyen kural numaranın zaten bulunmasıdır.
- Akşam şubesinde hâlâ bir yer kalmalıdır: `Akşam şubesinde boş yer: 1`. Sabah kayıtları akşamı etkiliyorsa `numaralar` ya da `kayitSayisi` alanını yanlışlıkla `static` yapmış olabilirsiniz.

### Adım 3 — Listeyi kopya olarak verin

`String[] getKayitliNumaralar()` metodunu yazın. Metot yalnızca dolu bölümü, `Arrays.copyOf(numaralar, kayitSayisi)` ile ayrı bir diziye alsın. Kayıtlardan sonra listeyi `Arrays.toString` ile yazdırın. Ardından dönen kopyanın ilk hücresine geçici olarak başka bir numara yazıp listeyi şubeden yeniden alın.

**Kendini denetle**

- İki kayıttan sonra liste `[20240001, 20240002]` biçiminde görünür.
- Kopyaya yazdığınız numara şubeden yeniden alınan listede görünmemelidir.
- Listede `null` görüyorsanız kopyalama uzunluğu olarak `numaralar.length` kullanmışsınızdır. Boş hücreler bir öğrenci kaydını temsil etmez.

### Adım 4 — Kaydı bırakmayı ekleyin

`boolean kaydiBirak(String numara)` metodunu yazın. Metot numarayı doğrulasın ve `kayitIndisi` ile yerini bulsun. Numara yoksa diziyi değiştirmeden `false` döndürsün. Varsa sonraki hücreleri bir konum sola kaydırsın, `kayitSayisi` değerini azaltsın ve dolu bölümün son hücresini `null` yapsın. `main` içinde, Ahmet'in kaydını bırakmadan önce listeyi `oncekiListe` adlı bir değişkene alın. Sonra Ahmet'in kaydını bırakın ve Bahar'ı yeniden deneyin.

**Kendini denetle**

- Beklenen satırlar `Ahmet, kayıt bırakma: true` ve `Bahar, yeniden deneme: true` olur.
- `Önceki liste: [20240001, 20240002]` ile `Güncel liste: [20240001, 20240003]` birlikte görünmelidir. Önceki liste değiştiyse Adım 3'teki kopyayı yeniden denetleyin.
- Son durumda `Kalan kontenjan: 0` olur. Ahmet son sırada olduğu için bu çalıştırmada kaydırma döngüsü hiç çalışmaz. Döngüyü sınamak için Adım 5'e geçin.

### Adım 5 — Silme sonrası değişmezi sınayın

Şubedeki ilk öğrenciyi, yani Hatice'yi çıkarın. Böylece kaydırma döngüsü gerçekten çalışır. Ardından kalan listeyi yazdırın, Hatice'yi ikinci kez çıkarmayı deneyin ve son kontenjanı yazdırın. Çalıştırmadan önce dört satırı tahmin edin.

**Kendini denetle**

- Beklenen satırlar `Hatice, kayıt bırakma: true`, `Kaydırılmış liste: [20240003]`, `Hatice, ikinci bırakma: false` ve `Son kontenjan: 1` olur.
- Kaydırılmış listede `null` ya da iki kez aynı numara görünüyorsa döngünün üst sınırına ve son hücrenin temizlenmesine bakın.
- İkinci bırakma denemesi `false` döndürmeli ve kayıtları değiştirmemelidir. Bulunmayan numara bir argüman hatası değil, olağan bir ret kararıdır.

### Durum geçişlerini izleyin

Programın son hâlini çalıştırdıktan sonra şube durumunu bir tabloya yazın. Her satırda çağrılan işlemi, dönen değeri, `kayitSayisi` değerini ve dizinin dolu bölümünü belirtin. Aşağıdaki dört soru tabloyu okumanıza yardım eder.

1. **Kodu paylaşma.** Aynı `DersKodu` nesnesi sabah ve akşam şubesine verilir. Şubeler kodu değiştiremez. Aynı kodun kullanılması, iki şubenin aynı kontenjanı paylaştığı anlamına gelir mi?
2. **Kapasiteyi değiştiren işlemler.** Bahar'ın ilk denemesi hangi kural nedeniyle reddedilir? Aynı numara akşam şubesine gönderilseydi sonuç ne olurdu?
3. **Kaydı bırakma.** Ahmet'in bırakmasında kaydırma döngüsü kaç kez çalışır? Hatice'nin bırakmasında kaç kez çalışır?
4. **Önceki ve güncel liste.** `oncekiListe` hangi anın verisini taşır? Aynı şube nesnesine bağlı çalışan bir kullanıcı iki ayrı anın listesini nasıl karşılaştırabilir?

Tabloyu bitirdikten sonra şubenin değişmezini her satır için denetleyin. `kayitSayisi` sıfır ile kapasite arasında mı? Dolu bölümdeki her hücre bir numara, dolu bölümün dışındaki her hücre `null` mı? Bir satırda bu koşullardan biri bozuluyorsa ilgili metodu yeniden okuyun.

**Takılırsanız üç ipucunu sırayla açın.** Her ipucundan sonra yeniden deneyin.

1. Listeyi alan kişi şubeyi değiştirebilir mi?
2. Dışarıya dönen diziyle iç diziyi ayırın.
3. Şu parçayı kendi değişken adlarınıza uyarlayın — `return java.util.Arrays.copyOf(kayitlar, sayi);`

**Çıktı kontrolü.** Kod deposunun tamamını indirdiyseniz föy klasöründe `testler/README.md` yönergelerini izleyin. Denetim seçilmiş çıktı satırlarını karşılaştırır.

**İsteğe bağlı dönem projesi · Hafta 5 — Korunan kapasite.** Kod deposunda `donem/Hafta05.java` dosyasını çalıştırın. Önceki haftaya göre eklenen kuralı ve bunu sınayan bir girdiyi yazın.

## Ek görevler

**İsteğe bağlı · İleri düzey · görev başına 15–25 dk.** Bu süre ana çalışmaya dahil değildir.

1. **Açık alanı sınırlayın.** Bölüm 5'in açılışındaki `AcikOgrenci` sınıfında numara alanını `private final` yapın ve yalnızca bir okuma metodu açın. Önce getter çağrısını, sonra `main` içindeki doğrudan atamanın derleyicideki sonucunu sınayın.
   İpucu: Derleyici iletisini Bölüm 5'teki `DisaridanAtama` iletisiyle karşılaştırın.
2. **Ret koşullarını ayrı ayrı sınayın.** Bölüm 5'teki `KayitMasasi` programında bir öğrenciyle önce toplamı tam 10 krediye getirip 1 kredilik bir ders deneyin. Ayrı bir çalıştırmada dört farklı 1 kredilik ders ekleyip beşincisini deneyin. Üçüncü bir denemede toplam sınırını aşmadan aynı kodu yeniden ekleyin.
   İpucu: Her denemede yalnızca bir ret koşulunun doğru olmasını sağlayın.
3. **İki dilde erişim sözleşmesi yazın.** Numarası yalnızca okunabilen, sınıf düzeyi ise doğrulamayla değişebilen bir öğrenci için Java metotlarını ve C# property karşılıklarını kâğıda yazın. Ders eklemenin neden ayrı bir metot olduğunu bir örnekle açıklayın.
   İpucu: Yalnızca `get` olan property ile `private set` arasındaki farkı tartışın.
4. **Paket içi yardımcıyı deneyin.** Bölüm 5'teki paket örneğinde `KayitEkrani` içinden `tr.edu.universite.kayit.model.NumaraKurali.dogrula` metodunu tam nitelikli adla çağırmayı deneyin. Derleme sonucunu, çağıranın `Ogrenci` kurucusunu kullanmasıyla karşılaştırın.
   İpucu: Tam nitelikli ad yalnızca adı çözer, erişim iznini değiştirmez.
5. **Değişmez ve değişebilir modelleri karşılaştırın.** Bir danışmanın önceki ders kodunun korunmasını istediği katalog düzeltmesi ile öğrencinin şubedeki yerini bırakmasını ayrı ayrı modelleyin. Hangi durumda yeni nesne, hangi durumda doğrulanan davranış metodu kullanacağınızı yazın.
   İpucu: Değişikliği iki farklı gözlemcinin görmesi gerekip gerekmediğine bakın.

## Çözümler

### Görev 1

**A.** Kabul edilen 1 değeri alana yazılır. 0 ve 5 reddedilir ve alan her iki retten sonra 1 olarak kalır. Önce atayan sürümde ise istisna fırlatılmadan önce 9 alana yazılmıştır. Çağıran istisnayı yakalasa bile nesnede geçersiz değer kalır. İki satırın yeri değiştirildiğinde son satır `Önce atayan sürümde alan: 2` olur.

<!-- OUTPUT_FOR: ch05_kapsulleme_lab_code_001 -->
```text
1 kabul edildi
Alandaki değer: 1
0 reddedildi: Sınıf 1 ile 4 arasında olmalı
Alandaki değer: 1
5 reddedildi: Sınıf 1 ile 4 arasında olmalı
Alandaki değer: 1
Önce atayan sürüm: Sınıf 1 ile 4 arasında olmalı
Önce atayan sürümde alan: 9
```

**B.** Kopyanın hücresine yazmak yalnızca kopya diziyi değiştirir, toplam 7 kalır. Kopyadaki ikinci hücre ise listedeki `MAT201` nesnesinin aynısını gösterir. Bu nesnenin kredisi 9 yapılınca liste toplamı 4 + 9 = 13 olur. Getter her çağrıda yeni bir dizi döndürdüğü için son satır `false` üretir. `DegisenDers` sınıfını değişmez yapmak için `setKredi` metodunu kaldırıp `kredi` alanını `final` yapmak yeterlidir.

<!-- OUTPUT_FOR: ch05_kapsulleme_lab_code_002 -->
```text
Başlangıç toplamı: 7
Hücre değiştikten sonra: 7
Eleman değiştikten sonra: 13
Aynı dizi mi: false
```

**C.** `sinif` alanı `static` olduğu için Ahmet'in kurulumu Hatice'nin sınıfını da 1 yapar. `sayac` ise örnek alanı olduğundan her nesnede sıfırdan başlar ve iki öğrenci aynı numarayı alır. Düzeltmede `sinif` örnek alanı, `sayac` ise `private static int sayac;` olur. Tek öğrenciyle yapılan bir denemede iki hata da görünmez.

<!-- OUTPUT_FOR: ch05_kapsulleme_lab_code_003 -->
```text
Hatice — sınıf: 1, no: 20240001
Ahmet — sınıf: 1, no: 20240001
```

**D.** Denetleyen sürüm, geçersiz kurulumda sayaca hiç ulaşmaz ve numaralar ardışık kalır. Sayan sürüm sayacı denetimden önce artırır. Reddedilen kurulum `20240002` numarasını tüketir ve sonraki öğrenci `20240003` alır. Bölüm 5'teki `Ogrenci` kurucusu denetleyen sürümün sırasını izler.

<!-- OUTPUT_FOR: ch05_kapsulleme_lab_code_004 -->
```text
Denetleyen sürüm reddetti: Sınıf 1 ile 4 arasında olmalı
Önce denetleyen: 20240001, 20240002
Sayan sürüm reddetti: Sınıf 1 ile 4 arasında olmalı
Önce sayan: 20240001, 20240003
```

### Görev 2

Karttaki `dersler` alanı ile `main` içindeki `ekran` değişkeni öbekteki aynı diziye ulaşır. `ekran[0]` ataması bir değişkeni yeniden bağlamaz, dizinin hücresine yeni bir nesne referansı yazar. `toplamKredi` bu hücreyi okuduğu için 8 değeri eski 4'ün yerini alır. `private` alan dışarıdan görünür olmamıştır. Sınıf, alanın değerini kendisi dışarıya vermiştir. Düzeltilmiş getter diziyi vermeden önce bir kopya üretir.

<!-- CODE_META
code_id: ch05_kapsulleme_lab_code_007
file: KorunanKayitKarti.java
validation_mode: runnable
language: java
-->
```java
import java.util.Arrays;

public class KorunanKayitKarti {
    public static void main(String[] args) {
        GuvenliKart kart = new GuvenliKart(new SabitKartDersi(4), new SabitKartDersi(4));
        System.out.println("İlk toplam: " + kart.toplamKredi());

        SabitKartDersi[] ekran = kart.getDersler();
        ekran[0] = new SabitKartDersi(8);
        System.out.println("Ekran kopyasındaki ilk kredi: " + ekran[0].getKredi());
        System.out.println("Korunan ilk kredi: " + kart.getDersler()[0].getKredi());
        System.out.println("Ekran güncellemesinden sonra: " + kart.toplamKredi());
    }
}

final class SabitKartDersi {
    private final int kredi;

    SabitKartDersi(int kredi) {
        if (kredi < 1 || kredi > 10) {
            throw new IllegalArgumentException("Geçersiz kredi");
        }
        this.kredi = kredi;
    }

    int getKredi() {
        return kredi;
    }
}

class GuvenliKart {
    private static final int AZAMI_KREDI = 10;
    private final SabitKartDersi[] dersler;

    GuvenliKart(SabitKartDersi ilk, SabitKartDersi ikinci) {
        if (ilk.getKredi() + ikinci.getKredi() > AZAMI_KREDI) {
            throw new IllegalArgumentException("Kredi sınırı aşıldı");
        }
        dersler = new SabitKartDersi[] {ilk, ikinci};
    }

    SabitKartDersi[] getDersler() {
        return Arrays.copyOf(dersler, dersler.length);
    }

    int toplamKredi() {
        return dersler[0].getKredi() + dersler[1].getKredi();
    }
}
```
<!-- OUTPUT_FOR: ch05_kapsulleme_lab_code_007 -->
```text
İlk toplam: 8
Ekran kopyasındaki ilk kredi: 8
Korunan ilk kredi: 4
Ekran güncellemesinden sonra: 8
```

Ek denemede yalnızca kurucudaki kopya kaldırılırsa çağıranın `FIZ201` ataması iç plana sızar ve `Saklanan plan: FIZ201, MAT201` görünür. Yalnızca getter'daki kopya kaldırılırsa rapora yazılan `BLM202` iç planı değiştirir ve `Saklanan plan: BLM204, BLM202` görünür. Her iki durumda öteki sınırdaki kopya kendi yolunu korumaya devam eder.

### Görev 3

Tamamlanmış program aşağıdadır. `kaydiBirak` içindeki döngü, silinen numaradan sonraki hücreleri sola alır. Son dolu hücrenin `null` yapılması, dolu bölümün dışında eski bir referansın kalmamasını sağlar. `oncekiListe` değişiklikten önce alınmış ayrı bir kopya olduğu için Ahmet'in numarasını göstermeyi sürdürür. Aynı `DersKodu` nesnesi iki şube tarafından paylaşılır, ancak kontenjan ve numaralar her şube örneğine aittir. Boş numara bir argüman hatasıdır. Dolu şubeye geçerli numara gönderilmesi ise çağıranın bekleme listesine yönlendirebileceği olağan bir ret kararıdır.

Durum tablosu için kısa yanıtlar şöyledir. Aynı kod iki şubeye verilse de kontenjan ve numaralar dizisi her şube örneğine aittir, bu yüzden akşam şubesinde bir yer kalır. Bahar'ın ilk denemesi kontenjan dolu olduğu için reddedilir. Aynı numara akşam şubesine gönderilseydi kabul edilirdi. Ahmet son sırada olduğu için onun bırakmasında döngü hiç çalışmaz. Hatice ilk sırada olduğu için onun bırakmasında döngü bir kez çalışır ve Bahar'ı ilk konuma alır. `oncekiListe` Ahmet'in bırakmasından önceki anı taşır.

Şubenin kendi listesini değişmez yapmak da olası bir tasarımdır. Örneğin bir denetim kaydı her kabulde yeni bir anlık görüntü saklayabilir. Buradaki etkileşimli iş akışında ise kayıt ve bırakma talepleri aynı şubeyi etkiler ve çağıran yalnızca işlem sonucunu ve son durumu okur. Davranış metotlarıyla değişen şube ile güvenle paylaşılabilen kod, farklı iş gereksinimlerini karşılar.

<!-- CODE_META
code_id: ch05_kapsulleme_lab_code_008
file: SubeKayitUygulamasi.java
validation_mode: runnable
language: java
-->
```java
import java.util.Arrays;
import java.util.Locale;

public class SubeKayitUygulamasi {
    public static void main(String[] args) {
        DersKodu kod = new DersKodu(" blm204 ");
        DersKaydi sabah = new DersKaydi(kod, 2);
        DersKaydi aksam = new DersKaydi(kod, 1);

        System.out.println("Paylaşılan ders kodu: " + kod.getDeger());
        System.out.println("Hatice, sabah: " + sabah.kaydet("20240001"));
        System.out.println("Hatice, tekrar: " + sabah.kaydet("20240001"));
        System.out.println("Ahmet, sabah: " + sabah.kaydet("20240002"));
        System.out.println("Bahar, dolu şube: " + sabah.kaydet("20240003"));
        System.out.println("Akşam şubesinde boş yer: " + aksam.kalanKontenjan());

        String[] oncekiListe = sabah.getKayitliNumaralar();
        System.out.println("Ahmet, kayıt bırakma: " + sabah.kaydiBirak("20240002"));
        System.out.println("Bahar, yeniden deneme: " + sabah.kaydet("20240003"));
        System.out.println("Önceki liste: " + Arrays.toString(oncekiListe));
        System.out.println("Güncel liste: " + Arrays.toString(sabah.getKayitliNumaralar()));
        System.out.println("Kalan kontenjan: " + sabah.kalanKontenjan());

        System.out.println("Hatice, kayıt bırakma: " + sabah.kaydiBirak("20240001"));
        System.out.println("Kaydırılmış liste: " + Arrays.toString(sabah.getKayitliNumaralar()));
        System.out.println("Hatice, ikinci bırakma: " + sabah.kaydiBirak("20240001"));
        System.out.println("Son kontenjan: " + sabah.kalanKontenjan());
    }
}

final class DersKodu {
    private final String deger;

    DersKodu(String girdi) {
        if (girdi == null) {
            throw new IllegalArgumentException("Ders kodu gerekli");
        }
        String duzenliKod = girdi.strip().toUpperCase(Locale.ROOT);
        if (!duzenliKod.matches("[A-Z]{3}[0-9]{3}")) {
            throw new IllegalArgumentException("Ders kodu üç harf ve üç rakam içermeli");
        }
        this.deger = duzenliKod;
    }

    String getDeger() {
        return deger;
    }
}

final class DersKaydi {
    private final DersKodu kod;
    private final String[] numaralar;
    private int kayitSayisi;

    DersKaydi(DersKodu kod, int kontenjan) {
        if (kod == null || kontenjan < 1) {
            throw new IllegalArgumentException("Ders kodu ve pozitif kontenjan gerekli");
        }
        this.kod = kod;
        this.numaralar = new String[kontenjan];
    }

    DersKodu getKod() {
        return kod;
    }

    boolean kaydet(String numara) {
        String gecerliNumara = numaraDogrula(numara);
        if (kalanKontenjan() == 0 || kayitIndisi(gecerliNumara) >= 0) {
            return false;
        }
        numaralar[kayitSayisi] = gecerliNumara;
        kayitSayisi++;
        return true;
    }

    boolean kaydiBirak(String numara) {
        int indis = kayitIndisi(numaraDogrula(numara));
        if (indis < 0) {
            return false;
        }
        for (int i = indis; i < kayitSayisi - 1; i++) {
            numaralar[i] = numaralar[i + 1];
        }
        kayitSayisi--;
        numaralar[kayitSayisi] = null;
        return true;
    }

    int kalanKontenjan() {
        return numaralar.length - kayitSayisi;
    }

    String[] getKayitliNumaralar() {
        return Arrays.copyOf(numaralar, kayitSayisi);
    }

    private int kayitIndisi(String numara) {
        for (int i = 0; i < kayitSayisi; i++) {
            if (numara.equals(numaralar[i])) {
                return i;
            }
        }
        return -1;
    }

    private static String numaraDogrula(String numara) {
        if (numara == null || numara.isBlank()) {
            throw new IllegalArgumentException("Öğrenci numarası boş olamaz");
        }
        return numara.strip();
    }
}
```
<!-- OUTPUT_FOR: ch05_kapsulleme_lab_code_008 -->
```text
Paylaşılan ders kodu: BLM204
Hatice, sabah: true
Hatice, tekrar: false
Ahmet, sabah: true
Bahar, dolu şube: false
Akşam şubesinde boş yer: 1
Ahmet, kayıt bırakma: true
Bahar, yeniden deneme: true
Önceki liste: [20240001, 20240002]
Güncel liste: [20240001, 20240003]
Kalan kontenjan: 0
Hatice, kayıt bırakma: true
Kaydırılmış liste: [20240003]
Hatice, ikinci bırakma: false
Son kontenjan: 1
```

### Ek görevler

1. Getter çağrısı numarayı yazdırır. Doğrudan atama, alanın `private` olduğunu bildiren bir derleme hatası verir ve program çalışmaz.
2. Toplam 10 iken 1 kredilik ders kredi sınırına takılır. Dört 1 kredilik dersten sonra beşinci ders kapasiteye takılır, toplam düşük kalır. Aynı kodun tekrarı ise iki sınır uygunken ayrıca reddedilir. Başarısız denemeler listeyi ve toplamı değiştirmez.
3. Java'da bir kimlik getter'ı ve doğrulayan `setSinif` yeterlidir. C#'ta yalnızca `get` olan property kurulmuş kimliği gösterir. `private set` sınıf içinde sonradan yazmaya izin verdiği için daha geniş bir sözleşmedir. Ders ekleme kredi, tekrar ve kapasiteyi birlikte sınadığı için ayrı bir davranış metodudur.
4. Çağrı derlenmez. Derleyici, `NumaraKurali` türünün `public` olmadığını ve paket dışından erişilemeyeceğini bildirir. `Ogrenci` kurucusu ise genel olduğu için aynı doğrulamayı dolaylı olarak kullanır.
5. Katalog kodu düzeltmesi yeni bir değer oluşturursa önceki kodu paylaşan kayıtların sonuçları değişmez. Şubede kayıt bırakma, doğrulanan `kaydiBirak` metoduyla aynı nesneyi günceller ve güncel şubeyi izleyen her ekran yeni doluluğu görür.
