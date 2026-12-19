---
title: "Föy 8: Soyut Sınıflar ve Arayüzler"
subtitle: "Java ile Nesneye Yönelik Programlama — Laboratuvar Kitabı"
author: "Prof. Dr. İsmail KIRBAŞ"
date: "2027"
lang: tr-TR
documentclass: report
toc: true
toc-depth: 3
numbersections: true
project-alias: java-ile-nesneye-yonelik-programlama-lab
chapter-alias: foy08_soyut_arayuz
chapter_id: foy08_soyut_arayuz
chapter_type: core
automation_profile: academic_technical_book_v1
numbering: auto
qr_policy: none
companion-chapter: ch08_soyut_arayuz
---

# Föy 8: Soyut Sınıflar ve Arayüzler

## Bu föyde

Bölüm 8'i okuduysanız bu isteğe bağlı föyü yaklaşık 60–90 dakikada bireysel olarak tamamlayabilirsiniz. Önce elde bir tahmin yazın, sonra programı çalıştırın ve farkın hangi satırdan kaynaklandığını belirleyin. Çözümler föyün sonundadır. Bir denemeyi tekrarlarken başlangıç değerlerini geri yükleyin. Böylece birbirini izleyen iki ayrı düzenleme beklediğiniz değişikliği örtmez.

- Aynı arayüzü kullanan nesnelerin çıktılarını ve varsayılan metotların çağrı sırasını tahmin edin.
- Ders koduna göre karşılaştırma, eşitlik ve kayıt sırası kararlarını ayrı ayrı sınayın.
- Alt sınıfın kuruluşu tamamlanmadan yapılan ücret çağrısını bulun ve güvenli çağrı noktasına taşıyın.
- Yeni tahsilat kalemini var olan rapor dolaşımına ekleyin ve toplamı bağımsız olarak doğrulayın.

**Bölüm Kod Deposu:** Bu föydeki Java programlarının ve çözümlerinin tamamına GitHub üzerinden erişebilirsiniz: [javaNYPKodlar — Föy 8](https://github.com/bmdersleri/javaNYPKodlar/tree/main/lab/foy08_soyut_arayuz)

![Kod sayfası QR](assets/foy08_soyut_arayuz_qr_sayfa.png){width=2cm}

## Hazırlık

Terminalde `java -version` çalıştırıp ana sürümün 25 olduğunu doğrulayın. Kurulum ve terminal kullanımı için Bölüm 1'e başvurun. Bir çalışma klasörü, onun altında her program için ayrı bir alt klasör oluşturun. Programı belirtilen dosya adıyla UTF-8 olarak kaydedin ve kendi klasöründen `java Dosya.java` biçiminde çalıştırın. Örneğin ilk program için `java OrtakPuanRaporu.java` kullanın. Örneklerde yinelenen sınıf adları olduğundan dosyaları tek bir kaynak klasöründe toplamayın. Her deneme için önce tahmininizi, sonra gördüğünüz sonucu yazabileceğiniz iki sütun açın.

## Görev 1: Kodu oku, çıktıyı tahmin et

**Temel düzey · 15 dk.**

### A. Puanı ve harf metnini ayrı ayrı izleyin

Her dizi elemanı için önce ham sayıyı bulun. Ödevin iki bileşenini ayrı yazın ve toplayın. Ekip satırı için harf kuralının hangi gövdede çalıştığını saptayın. Ekip metninin hangi bölümü ortak, hangi bölümü sınıfa özgüdür? Son iki satır için aralığın üst sınırına eşit olan sayı ile sınırı bir aşan sayıyı karşılaştırın.

<!-- CODE_META
code_id: ch08_soyut_arayuz_lab_code_001
file: OrtakPuanRaporu.java
validation_mode: runnable
language: java
-->
```java
import java.util.Arrays;

public class OrtakPuanRaporu {
    public static void main(String[] args) {
        Notlandirilabilir[] ogeler = {
            new YaziliSinav(82),
            new Odev(75, 4),
            new ProjeEkibi(new String[] {"Hatice", "İdil"}, 91)
        };
        for (Notlandirilabilir oge : ogeler) {
            System.out.println(oge.puanHesapla() + " puan | " + oge.harfNotu());
        }
        System.out.println("100 geçerli puan: " + Notlandirilabilir.gecerliPuan(100));
        System.out.println("101 geçerli puan: " + Notlandirilabilir.gecerliPuan(101));
    }
}

interface Notlandirilabilir {
    int AZAMI_PUAN = 100;

    int puanHesapla();

    default String harfNotu() {
        int puan = puanHesapla();
        if (puan >= 85) {
            return "AA";
        }
        return puan >= 70 ? "BB" : "CC veya altı";
    }

    static boolean gecerliPuan(int puan) {
        return puan >= 0 && puan <= AZAMI_PUAN;
    }
}

class Degerlendirme {
    private final int hamPuan;

    protected Degerlendirme(int hamPuan) {
        if (!Notlandirilabilir.gecerliPuan(hamPuan)) {
            throw new IllegalArgumentException("Geçersiz sınav puanı");
        }
        this.hamPuan = hamPuan;
    }

    protected final int getHamPuan() {
        return hamPuan;
    }
}

final class YaziliSinav extends Degerlendirme implements Notlandirilabilir {
    YaziliSinav(int hamPuan) {
        super(hamPuan);
    }

    @Override
    public int puanHesapla() {
        return getHamPuan();
    }
}

final class Odev implements Notlandirilabilir {
    private final int icerik;
    private final int bicim;

    Odev(int icerik, int bicim) {
        if (icerik < 0 || icerik > 90 || bicim < 0 || bicim > 10) {
            throw new IllegalArgumentException("Ödev bileşenleri aralık dışında");
        }
        this.icerik = icerik;
        this.bicim = bicim;
    }

    @Override
    public int puanHesapla() {
        return icerik + bicim;
    }
}

final class ProjeEkibi implements Notlandirilabilir {
    private final String[] uyeler;
    private final int projePuani;

    ProjeEkibi(String[] uyeler, int projePuani) {
        if (uyeler == null || uyeler.length < 2 || !Notlandirilabilir.gecerliPuan(projePuani)) {
            throw new IllegalArgumentException("Geçersiz proje ekibi");
        }
        String[] kopya = Arrays.copyOf(uyeler, uyeler.length);
        for (String uye : kopya) {
            if (uye == null || uye.isBlank()) {
                throw new IllegalArgumentException("Üye adı gerekli");
            }
        }
        this.uyeler = kopya;
        this.projePuani = projePuani;
    }

    @Override
    public int puanHesapla() {
        return projePuani;
    }

    @Override
    public String harfNotu() {
        return Notlandirilabilir.super.harfNotu() + " | ekip: " + uyeler.length + " kişi";
    }
}
```

Programı çalıştırdıktan sonra ekip puanını 70 olarak değiştirin. Yalnızca hangi satırın etkilendiğini kaydedin. Daha sonra sınavla akraba olmayan bir `KisaSinav` türü yazın ve 85 puanlık bir nesneyi diziye ekleyin. Değişiklikten önce rapor döngüsünü ayrı bir yere kopyalayın. Çalıştırma sonunda döngüyü karşılaştırın. Yeni türün nerede bildirildiğini ve nesnenin diziye nereden girdiğini tek cümleyle açıklayın. İlgili akış için Bölüm 8, Şekil 8.2'ye bakabilirsiniz.

### B. Kod karşılaştırmasını iki yönde deneyin

Sıralama başlamadan önce dört mantıksal sonucun ve sıralamadan sonraki iki dersin hangi sırayla yazılacağını tahmin edin. `giris` ve `ayniKod` için farklı başlıklar verilmesine dikkat edin. Başlıklar değişse de hangi alan eşitlik kararını belirliyor? Dizide `ayniKod` değişkeninin gösterdiği nesnenin bulunup bulunmadığını da bir kenara yazın.

<!-- CODE_META
code_id: ch08_soyut_arayuz_lab_code_002
file: KatalogKarsilastirmasi.java
validation_mode: runnable
language: java
-->
```java
import java.util.Arrays;

public class KatalogKarsilastirmasi {
    public static void main(String[] args) {
        Ders ileri = new KatalogDersi("BLM204", "Nesneye Yönelik Programlama");
        Ders giris = new KatalogDersi("BLM101", "Programlama");
        Ders ayniKod = new KatalogDersi("BLM101", "Programlamaya Giriş");
        System.out.println("İleri ders sonra: " + (ileri.compareTo(giris) > 0));
        System.out.println("Giriş dersi önce: " + (giris.compareTo(ileri) < 0));
        System.out.println("Aynı kod için sıfır: " + (giris.compareTo(ayniKod) == 0));
        System.out.println("Aynı kod için eşitlik: " + giris.equals(ayniKod));
        Ders[] dersler = {ileri, giris};
        Arrays.sort(dersler);
        for (Ders ders : dersler) {
            System.out.println(ders);
        }
    }
}

abstract class Ders implements Comparable<Ders> {
    private final String kod;
    private final String ad;

    protected Ders(String kod, String ad) {
        if (kod == null || !kod.matches("[A-Z]{3}[0-9]{3}") || ad == null || ad.isBlank()) {
            throw new IllegalArgumentException("Geçersiz katalog öğesi");
        }
        this.kod = kod;
        this.ad = ad;
    }

    @Override
    public final int compareTo(Ders diger) {
        return kod.compareTo(diger.kod);
    }

    @Override
    public final boolean equals(Object diger) {
        return diger instanceof Ders ders && kod.equals(ders.kod);
    }

    @Override
    public final int hashCode() {
        return kod.hashCode();
    }

    @Override
    public final String toString() {
        return kod + " | " + ad;
    }
}

final class KatalogDersi extends Ders {
    KatalogDersi(String kod, String ad) {
        super(kod, ad);
    }
}
```

Çalıştırdıktan sonra `giris` ile `ileri` karşılaştırmalarının yönlerini tek tek kontrol edin. `compareTo` gövdesinde yanlışlıkla karşılaştırılan nesneleri ters sıraya koyarsanız ilk iki satır ve sıralı görünüm nasıl değişir? Önce çıkarımınızı yazın, ardından bir kopyada yalnızca bu gövdeyi değiştirip deneyin. Sıfır durumunun değişmemesinin aynı hatayı tek başına yakalamaya yetip yetmediğini değerlendirin.

### C. Rolü çıkarıp kişi başvurusunu gözleyin

Programda İdil'in öğrenci ve asistan rolleri vardır. Asistanlık çıkarıldıktan sonra programın hangi satırları yazacağını tahmin edin. `rolCikar` çağrısından önce `Kisi eskiReferans = idil;` eklediğinizi ve son yazdırmada `eskiReferans.satir()` çağrıldığını düşünün. Aynı sonucu bekleyip beklemediğinizi gerekçelendirin.

<!-- CODE_META
code_id: ch08_soyut_arayuz_lab_code_003
file: KompozisyonlaKampusRolu.java
validation_mode: runnable
language: java
-->
```java
public class KompozisyonlaKampusRolu {
    public static void main(String[] args) {
        Kisi hatice = new Kisi("Hatice");
        Kisi idil = new Kisi("İdil");
        Rol asistanlik = new AsistanlikRolu();

        hatice.rolEkle(new OgrenciRolu());
        idil.rolEkle(new OgrenciRolu());
        idil.rolEkle(asistanlik);
        if (!idil.rolCikar(asistanlik) || idil.satir().contains("asistan")) {
            throw new IllegalStateException("Rol çıkarma başarısız");
        }
        for (Kisi kisi : new Kisi[] {hatice, idil}) {
            System.out.println(kisi.satir());
        }
    }
}

interface Rol {
    String etiket();
}

final class OgrenciRolu implements Rol {
    @Override
    public String etiket() {
        return "öğrenci";
    }
}

final class AsistanlikRolu implements Rol {
    @Override
    public String etiket() {
        return "asistan";
    }
}

final class Kisi {
    private final String ad;
    private final Rol[] roller = new Rol[4];
    private int rolSayisi;

    Kisi(String ad) {
        if (ad == null || ad.isBlank()) {
            throw new IllegalArgumentException("Ad gerekli");
        }
        this.ad = ad;
    }

    void rolEkle(Rol rol) {
        if (rol == null || rolSayisi == roller.length) {
            throw new IllegalArgumentException("Rol eklenemedi");
        }
        for (int i = 0; i < rolSayisi; i++) {
            if (roller[i].etiket().equals(rol.etiket())) {
                throw new IllegalArgumentException("Rol zaten atanmış");
            }
        }
        roller[rolSayisi++] = rol;
    }

    boolean rolCikar(Rol rol) {
        for (int i = 0; i < rolSayisi; i++) {
            if (roller[i] == rol) {
                for (int j = i + 1; j < rolSayisi; j++) {
                    roller[j - 1] = roller[j];
                }
                roller[--rolSayisi] = null;
                return true;
            }
        }
        return false;
    }

    String satir() {
        StringBuilder metin = new StringBuilder(ad).append(": ");
        for (int i = 0; i < rolSayisi; i++) {
            if (i > 0) {
                metin.append(", ");
            }
            metin.append(roller[i].etiket());
        }
        return metin.toString();
    }
}
```

İlk çalıştırmadan sonra yukarıdaki ek başvuru denemesini gerçekten yapın. Ardından bir kopyada `rolCikar(asistanlik)` yerine `rolCikar(new AsistanlikRolu())` çağrısı koyun. Programdaki denetimin neden başarısız olduğunu, etiketin eşitliği ile iki başvurunun aynı örneğe gitmesini ayırarak açıklayın. Yeni nesneli deneme bittiğinde ilk çağrıyı geri koyun. Bölüm 8, Şekil 8.4'teki iki gözlemi genişletilmiş rol dizisi üzerinden karşılaştırın.

### D. Varsayılan gövdeleri ters sırada birleştirin

Bu belgede iki arayüz `satir()` bildirir. Önce hangi satırın yazdırılacağını, sonra birleşik metnin hangi sırayı izleyeceğini tahmin edin. İşaretlemenizde `implements` listesini, çağrının yapıldığı değişkeni ve sınıf metodundaki iki nitelikli `super` çağrısını ayrı ayrı gösterin.

<!-- CODE_META
code_id: ch08_soyut_arayuz_lab_code_004
file: VarsayilanCozumu.java
validation_mode: runnable
language: java
-->
```java
public class VarsayilanCozumu {
    public static void main(String[] args) {
        BirlesikBelge belge = new BirlesikBelge();
        KayitGosterimi kayit = belge;
        TahsilatGosterimi tahsilat = belge;
        System.out.println("Kayıt görünümü: " + kayit.satir());
        System.out.println("Tahsilat görünümü: " + tahsilat.satir());
    }
}

interface KayitGosterimi {
    default String satir() {
        return "Kayıt onaylandı";
    }
}

interface TahsilatGosterimi {
    default String satir() {
        return "Borç işlendi";
    }
}

final class BirlesikBelge implements TahsilatGosterimi, KayitGosterimi {
    @Override
    public String satir() {
        return TahsilatGosterimi.super.satir() + " / " + KayitGosterimi.super.satir();
    }
}
```

İlk denemenin ardından yalnızca `implements` listesindeki iki adı yer değiştirin. Metot gövdesini aynı bırakın. Çıktınızı önceki çalıştırmayla karşılaştırın. Son denemede listeyi ilk hâline getirip yalnızca nitelikli çağrıların sırasını değiştirin. Sonucun hangi değişiklikten etkilendiğini not edin. Böylece iki arayüz referansına birden bakan bir testin neden tek örnek çağrısından daha açıklayıcı olduğunu tartışabilirsiniz.

### Tahminleri karşılaştırın

Dört denemenin her biri için değişiklikten önce kaydettiğiniz satırı, değişiklikten sonra elde ettiğiniz satırla yan yana yazın. Puan raporunda harf sınırını geçmek ile ekip üye sayısını değiştirmek farklı metin parçalarına etki eder. Katalog örneğinde karşılaştırma yönünü değiştirmek eşitlik sınamasını tek başına bozmaz. Rol denemesinde etiketi aynı tutmak aynı örneğin kullanıldığı anlamına gelmez. Belge denemesinde ise hangi değişken üzerinden çağrı yaptığınız metin sırasını belirlemez.

Her gözlem için değişimin kaynağı olan bir metot veya alan bulun. Yalnızca zihninizde kalan sonuca bakarsanız bir başka değişikliğin de aynı sonucu üretebileceğini gözden kaçırabilirsiniz. Birden fazla koşulu aynı anda değiştirdiyseniz ilk duruma dönün. Gereken en küçük değişikliği uygulayıp ikinci kez çalıştırın. Örneğin ekip satırının değişimini puan sınırına bağlamak için üye sayısını aynı tutun ve puan olarak önce 69, sonra 70 seçin. Sonra puanı sabit tutup sadece üye sayısını değiştirin.

## Görev 2: Hata ayıklama

**Orta düzey · 20 dk.**

### Belirti

Laboratuvarlı dersin malzeme bedeli 200 TL'dir. Kayıt oluşturulurken yazılan ilk değer ile nesne kurulduktan sonra yazılan değer birbirinden farklıdır. Program sonuna kadar çalışır. İlk satırı toplam hesaplayan bir ekrana göndermiş olsaydınız o ekran eksik ücret gösterecekti. Önce programı olduğu gibi çalıştırın, iki yazdırma noktasını bulun ve her çağrının alıcısını bir kenara yazın.

<!-- CODE_META
code_id: ch08_soyut_arayuz_lab_code_005
file: ErkenUcretCagrisi.java
validation_mode: runnable
language: java
-->
```java
public class ErkenUcretCagrisi {
    public static void main(String[] args) {
        Ders ders = new LaboratuvarliDers("BLM204", 200);
        System.out.println("Kuruluş sonrası ücret: " + ders.ucretHesapla() + " TL");
    }
}

abstract class Ders {
    private final String kod;

    protected Ders(String kod) {
        if (kod == null || kod.isBlank()) {
            throw new IllegalArgumentException("Ders kodu gerekli");
        }
        this.kod = kod;
        System.out.println(this.kod + " ilk ücret: " + ucretHesapla() + " TL");
    }

    public abstract int ucretHesapla();
}

final class LaboratuvarliDers extends Ders {
    private final int malzemeBedeli;

    LaboratuvarliDers(String kod, int malzemeBedeli) {
        super(kod);
        if (malzemeBedeli < 0) {
            throw new IllegalArgumentException("Malzeme bedeli negatif olamaz");
        }
        this.malzemeBedeli = malzemeBedeli;
    }

    @Override
    public int ucretHesapla() {
        return malzemeBedeli;
    }
}
```
<!-- OUTPUT_FOR: ch08_soyut_arayuz_lab_code_005 -->
```text
BLM204 ilk ücret: 0 TL
Kuruluş sonrası ücret: 200 TL
```

### Nereye bakmalı?

1. **Zamanı işaretleyin.** İki çağrının hangisi `new LaboratuvarliDers("BLM204", 200)` ifadesi tamamlanmadan çalışıyor? İlk satırı üreten yöntemin kendisini aramadan önce kuruluş sırasına ilişkin tahmininizi yazın.
2. **Metot ve alanı ayırın.** `Ders` kurucusundaki `ucretHesapla()` çağrısında çalışan gövdeyi bulun. O gövdenin okuduğu alan hangi kurucuda ve hangi satırda değer alıyor? Çağrı anındaki sayının nereden geldiğini açıklayın.
3. **Raporu yerinden çıkarın.** Üst kurucuda ortak kod doğrulamasını bırakın. İlk ücret satırını oluşturulmuş nesne üzerinden çağırılan bir metoda taşıyın. Bu metodu `new` ifadesinden sonra iki kez kullanarak iki satırın uyuşmasını sınayın.

Aynı denemeyi 350 TL ile tekrarlayın. İlk durumda neden eski belirtinin devam ettiğini, düzenlenen durumda iki satırın neden eşit çıktığını ayrı ayrı kaydedin. Bir negatif malzeme bedeli seçip kurucunun reddettiği çağrının sonrasında geçerli rapor satırı yazılmadığını doğrulayın. Bu son kontrol için çözümdeki kontrollü deneme biçimini kullanabilirsiniz. Sorunu ilk yazdırmada 200 TL sabiti kullanarak örterseniz 350 TL denemesi tutarsızlığı ortaya çıkarır. Ücret tutarını tek bir yerde hesaplayan çözüm her iki geçerli tutarla da çalışmalıdır.

Düzeltme bittikten sonra iki sürümü yan yana açın. Birinci sorunuz, yazdırmanın kurucu zincirinden çıktığını gösterecek satırın nerede olduğudur. İkinci sorunuz, çağrının hangi nesnenin ücret gövdesine gittiğidir. İkisinin yanıtı birlikte önemlidir. Sırf metodu başka bir sınıfa taşımak erken çağrıyı ortadan kaldırmaz. Yeni metodu hâlâ üst kurucudan çağırırsanız aynı zamanlama sorununu yeniden üretirsiniz. Önce nesneyi kurun, ardından başvuru üzerinden ilk raporu alın.

Fazladan bir doğrulama için geçerli bedel olan sıfırla da deneyin. Sıfırla hatalı ve düzeltilmiş sürümlerin ilk ücretleri aynı görünebilir. Bu, gözlemin yanlış çağrı sırasını yakalayabilmesi için sıfırdan farklı bir deneme değerinin gerekli olduğunu gösterir. Küçük bir deneme tablosunda 0, 200 ve 350 değerlerini geçerli girdiler olarak, −1 değerini ayrı bir kuruluş reddi olarak izleyin. Yalnızca fark gördüğünüz satırları değil, hangi satırın hiç üretilmediğini de kaydedin.

## Görev 3: Mini uygulama — Kampüs tahsilatı

**İleri düzey · 40 dk.**

Kayıt, konaklama ve kütüphane gecikmesi farklı işlemlerdir. Bir ödeme dökümü her biri için bir açıklama ve tutar gösterir. Sonradan laboratuvar kartı eklenir. Uygulamanın iki dökümü toplamlarıyla birlikte yazması gerekir. İlk dökümden sonra var olan üç kalemin tutarları değişmemelidir. Tüm denemeleri sabit program girdileriyle yapın.

### Adım 1 — İlk kayıt kalemini çalıştırın

`KampusTahsilatiIskelet.java` dosyasını kaydedin ve iskeleti çalıştırın. `DersKayitBedeli`, BLM205 için üç krediyi ve kredi başına 100 TL değerini saklar. İlk satırdaki tutarı çarpımı elle yaparak doğrulayın. Sözleşmeden gelen satır biçimiyle özel ders açıklamasını dosyada ayrı ayrı bulun. Bu aşamada hedefiniz bir kalemin kendi metnini hazırladığını gözlemlemektir.

<!-- CODE_META
code_id: ch08_soyut_arayuz_lab_code_006
file: KampusTahsilatiIskelet.java
validation_mode: runnable
language: java
-->
```java
public class KampusTahsilatiIskelet {
    public static void main(String[] args) {
        Ucretlendirilebilir ders = new DersKayitBedeli("BLM205", 3, 100);
        System.out.println(ders.tahsilatSatiri());
    }
}
interface Ucretlendirilebilir {
    String aciklama();

    int tutarHesapla();

    default String tahsilatSatiri() {
        return aciklama() + " | " + tutarHesapla() + " TL";
    }
}

final class DersKayitBedeli implements Ucretlendirilebilir {
    private final String kod;
    private final int kredi;
    private final int birimBedel;

    DersKayitBedeli(String kod, int kredi, int birimBedel) {
        if (kod == null || !kod.matches("[A-Z]{3}[0-9]{3}")
                || kredi < 1 || kredi > 13 || birimBedel < 0 || birimBedel > 1000) {
            throw new IllegalArgumentException("Geçersiz ders bedeli");
        }
        this.kod = kod;
        this.kredi = kredi;
        this.birimBedel = birimBedel;
    }

    @Override
    public String aciklama() {
        return "Ders kaydı: " + kod;
    }

    @Override
    public int tutarHesapla() {
        return kredi * birimBedel;
    }
}
```
<!-- OUTPUT_FOR: ch08_soyut_arayuz_lab_code_006 -->
```text
Ders kaydı: BLM205 | 300 TL
```

**Kendini denetle**

- İlk çıktı `Ders kaydı: BLM205 | 300 TL` olur.
- `tutarHesapla()` içinde kredi ve birim bedelin ikisi de kullanılır. Değeri ana metoda sabit metin olarak yazarsanız birim bedel değişikliğini sınayamazsınız.
- Kod biçimi `BLM205`, kredi 3 ve birim bedel 100 olmalıdır. Çıktı biçiminde bir fark görürseniz önce `aciklama()` ile `tahsilatSatiri()` dönen metinleri karşılaştırın.

### Adım 2 — Yurt kaydını ekleyin

`YurtKaydi` sınıfını yazıp aynı arayüzü gerçekleştirin. Bir gecenin bedeli 120 TL, geçerli gece sayısı 1 ile 365 arasındadır. Örneği önce beş gece, sonra bir gece için çalıştırın. Varsayılan biçime gece sayısını eklemek için ortak satırı nitelikli `super` çağrısıyla alın. İki gece sayısının çıktısını karşılaştırdıktan sonra ilk örnek değeri geri yükleyin. Yurt sınıfında değişiklik yaparken ders kaydının çalışmayı sürdürdüğünü de kontrol edin.

**Kendini denetle**

- Beş gece için `Yurt kaydı | 600 TL (5 gece)` satırı oluşur.
- Bir gecelik geçici denemede hesaplanan tutar 120 TL'dir. 0 gece girişini denerseniz kuruluş reddedilir.
- Ek bilgi iki kez görünüyorsa `tahsilatSatiri()` metodunun ortak metni yalnızca bir kez çağırdığını doğrulayın.

### Adım 3 — Gecikme bedelini ve üst sınırı ekleyin

`GecikmeCezasi` arayüzü gerçekleştirir, açıklaması kütüphane gecikmesidir. Günlük tutar 10 TL, toplam ceza tavanı 100 TL'dir. Geçerli gün sayısı 0 ile 365 arasındadır. Tutarı elle 0, 9, 10 ve 12 gün için hesaplayın. Sınırdaki 10. gün ile onun üstündeki 12. günün tutarlarının neden birbirine eşit olması gerektiğini belirleyin. Her denemeye aynı sınıf üzerinden ulaşın ve en sonda 12 günü geri yükleyin.

**Kendini denetle**

- 12 günlük sonuç `Kütüphane gecikmesi | 100 TL` olur.
- 9 günlük tutar 90 TL, 10 günlük tutar 100 TL, 0 günlük tutar 0 TL olur.
- 12 günde 120 TL görüyorsanız `Math.min` karşılaştırmasının iki girdisine bakın. Gün sayısı doğrulamasını geçmek, ücret tavanını uygulamakla aynı işlem değildir.

### Adım 4 — Döküm dolaşımını oluşturun

Üç kalemi `Ucretlendirilebilir[]` dizisine ders, yurt ve kütüphane sırasıyla koyun. `tahsilatYaz` metoduna başlığı ve diziyi verin. Metot önce başlığı, sonra her kalemin satırını ve sonunda toplamı yazsın. Toplam değişkenini metodun içinde sıfırlayın. Aynı diziyi art arda iki kez vererek her çağrının kendi toplamını ürettiğini gözlemleyebilirsiniz.

**Kendini denetle**

- Başlık `İlk döküm`, son satır `Tahsilat toplamı: 1000 TL` olur.
- Ara toplamlar sırasıyla 300, 900 ve 1000 TL'dir. Sapma varsa önce döngünün her elemana kaç kez gittiğine bakın.
- Rapor metodu için gerekli iki işlem satırı hazırlama ve tutarı okumadır. Yurt ya da ders türünü ayırt eden bir koşul eklediyseniz çağrı noktalarını yeniden inceleyin.

### Adım 5 — Kart ekleyip iki dökümü karşılaştırın

`LaboratuvarKarti` sınıfını ekleyin. Sabit örnek bedeli 80 TL, geçerli bedel aralığı 0 ile 1000 TL'dir. Kartlı diziye ilk üç kalemi aynı sırada ekledikten sonra kartı sona yerleştirin. Aynı `tahsilatYaz` metodunu iki ayrı başlıkla çağırın. Birinci ve ikinci dökümdeki ders, yurt ve gecikme satırlarını eşleyin. Tutar artışının tam olarak kart bedeline eşit olduğunu elle doğrulayın.

**Kendini denetle**

- İlk döküm 1000 TL, kartlı döküm 1080 TL ile kapanır.
- Ek satır `Laboratuvar kartı | 80 TL` biçimindedir ve kartlı toplamdan hemen önce görünür.
- İlk dökümde de kart varsa iki ayrı dizinin hangi elemanları içerdiğini inceleyin. Kartı tanıtmak için rapor gövdesine yeni bir tür dalı eklemeniz gerekmez.

### Son denemeleri kaydedin

Aşağıdaki koşulları aynı çalıştırmada birbirine karıştırmadan sınayın. İlk olarak son programı özgün değerlerle çalıştırın. Ardından yalnızca gece sayısını bir azaltıp aradaki 120 TL farkı her iki dökümde kontrol edin. Sonra gece sayısını geri alın ve gecikme gününü 12'den 9'a indirin. Bu adımda iki toplam da 10 TL azalır. Ceza üst sınırını doğru kullandığınızı görmek için 10 gün değerini de deneyin. Onunla 12 günlük tutarın aynı çıktığını doğrulayın.

Kart bedelini sıfıra alarak iki dökümün toplamları eşitlense de ikinci dökümde ayrı bir kart satırının yer aldığını gözlemleyin. Bir kalemin bulunması ile o kalemin ödeme yaratması iki farklı bilgidir. Kart satırının kaybolduğunu görürseniz çıktı döngüsü içinde tutara göre filtre uygulayıp uygulamadığınızı kontrol edin. Yurt sayısında ya da kart tutarında geçersiz değer denediğinizde hatanın kuruluş sırasında gerçekleştiğini, yanlış değerle hazırlanmış bir döküm çıkmadığını belirleyin.

Son olarak kaynak dosyanızda `new LaboratuvarKarti(80)` satırını ve rapor döngüsünü işaretleyin. İlkini çıkardığınızda ilk üç kalemin değişmediğini sınayın. Dökümün genişleyebilmesi yeni nesnenin raporun aradığı iki işlemi uygulamasına bağlıdır. Dizinin hangi nesneleri içerdiğini hazırlayan kod ise iki rapor arasında farklı seçim yapar. Bu sınırı kendi cümlelerinizle yazıp daha sonra eklenecek beşinci tür için hangi sınıfın değiştirilmesi gerektiğine karar verin.

**Takılırsanız üç ipucunu sırayla açın.** Her ipucundan sonra yeniden deneyin.

1. Yeni ücret türü döngüyü değiştirmeli mi?
2. Ortak sözleşmeyi kullanıp sınırı gecikme sınıfında tutun.
3. Şu parçayı kendi değişken adlarınıza uyarlayın — `Math.min(tutar, ustSinir)`

**Çıktı kontrolü.** Kod deposunun tamamını indirdiyseniz föy klasöründe `testler/README.md` yönergelerini izleyin. Denetim seçilmiş çıktı satırlarını karşılaştırır.

**İsteğe bağlı dönem projesi · Hafta 8 — Kayıt sözleşmesi.** Kod deposunda `donem/Hafta08.java` dosyasını çalıştırın. Önceki haftaya göre eklenen kuralı ve bunu sınayan bir girdiyi yazın.

## Ek görevler

**İsteğe bağlı · İleri düzey · görev başına 15–25 dk.** Bu süre ana çalışmaya dahil değildir.

1. **İki derleme güvencesini ayırın.** Bölüm 8'deki `SoyutDersKurulumu.java` ve `EksikUcretKurali.java` dosyalarını ayrı ayrı derleyin. İkinci dosyaya 150 TL'lik gövdeyi ekleyip iki denemenin sonucunu karşılaştırın.
   İpucu: Üst türün soyutluğu ile somut türdeki gövde eksikliğini ayrı tanı satırlarında arayın.
2. **Erişim ve üye sahipliğini sınayın.** Görev 1A'nın bir kopyasında `Odev.puanHesapla()` metodundan `public` kelimesini kaldırın. Geri ekledikten sonra `harfNotu()` ve `gecerliPuan(int)` çağrıları için kullanılan iki farklı alıcıyı işaretleyin.
   İpucu: Paket erişimi arayüzün sağladığı genel erişimden daha dardır.
3. **Rolü kalıtımla karşılaştırın.** Bir `Ogrenci` ve onu genişleten `AsistanOgrenci` ile aynı İdil satırını önce kalıtımla modelleyin. Görev 1C'deki rol çıkarma sonrasında elinizdeki eski başvurunun sınıfını ve gördüğü içeriği iki tasarımda karşılaştırın.
   İpucu: Geçici rolü çıkarabilen alanın hangi nesneye ait olduğunu çizin.
4. **Kayıt sınırlarını birbirinden ayırın.** Bölüm 8'deki `SoyutDonemKaydi.java` dosyasında toplam 7 iken 3 ve 4 kredilik adayları ayrı çalıştırmalarda deneyin. Ardından kredi tavanını yükseltin, üç hücreyi doldurup dördüncü adayı gönderin.
   İpucu: Her koşuldan önceki doluluk ve kredi toplamını yazıp ret kararını veren satırı bulun.
5. **Model seçiminizi gerekçelendirin.** Ortak kimlik doğrulaması gerektiren üç ders türüyle puan veren konferans afişi, proje ekibi ve sınavı karşılaştırın. Her senaryo için tercih ettiğiniz tür ilişkisini ve ortaklaştırdığınız sorumluluğu birer cümleyle açıklayın.
   İpucu: Bir ortak kurucu gereksinimi ile ortak metot gereksinimini ayrı yazın.

## Çözümler

### Görev 1

**A.** Yazılı sınav ham puanı döndürür ve ödev iki bileşeni toplar. Ekip, varsayılan harf metnini alıp üye sayısını ekler. 70 puan değişikliğinde ekip harfi BB olur. `KisaSinav` 85 puanla AA üretir ve dizi dolaşımı var olan üç türde olduğu gibi yeni nesneye de aynı iki metodu çağırır.

<!-- OUTPUT_FOR: ch08_soyut_arayuz_lab_code_001 -->
```text
82 puan | BB
79 puan | BB
91 puan | AA | ekip: 2 kişi
100 geçerli puan: true
101 geçerli puan: false
```

**B.** BLM204, BLM101 sonrasına gelir. Ters yönde işaret negatiftir. Aynı kodlu iki ders sıfır karşılaştırma sonucu verir ve eşittir. Dizinin iki elemanından sıralamada önce gelen `giris` nesnesidir. Karşılaştırma yönü ters çevrilse iki sıfır/eşitlik gözlemi doğru kalabilir, bu yüzden sıfır dışındaki denemeleri de saklayın.

<!-- OUTPUT_FOR: ch08_soyut_arayuz_lab_code_002 -->
```text
İleri ders sonra: true
Giriş dersi önce: true
Aynı kod için sıfır: true
Aynı kod için eşitlik: true
BLM101 | Programlama
BLM204 | Nesneye Yönelik Programlama
```

**C.** Asistanlık örneği bulununca dizi içindeki bağlantı kaldırılır. Önceden alınan İdil başvurusu aynı kişiyi görür. Yeni `AsistanlikRolu` nesnesi aynı etiketi verir ancak çıkarma metodu kimlik karşılaştırması yaptığından eski örnek yerinde kalır.

<!-- OUTPUT_FOR: ch08_soyut_arayuz_lab_code_003 -->
```text
Hatice: öğrenci
İdil: öğrenci
```

**D.** Sınıf gövdesi önce tahsilat metnini alır. Referansların türleri iki farklı arayüz olsa da aynı belge ve aynı gövde kullanılır. Liste sırası seçimi değiştirmez. Çıktı sırası, gövde içindeki iki çağrının sırası tersine çevrildiğinde değişir.

<!-- OUTPUT_FOR: ch08_soyut_arayuz_lab_code_004 -->
```text
Kayıt görünümü: Borç işlendi / Kayıt onaylandı
Tahsilat görünümü: Borç işlendi / Kayıt onaylandı
```

Bir denemeyi yeniden yaparken yalnızca o soruyla ilgili satırı değiştirin. Örneğin metin sırasını sınamak için önce arayüz listesini, sonra gövdeyi değiştirin. Sonuçları iki ayrı çalıştırmadan alırsanız hangi kararın görünümü etkilediğini kod üzerinden savunabilirsiniz.

### Görev 2

`super(kod)` çalışırken alt türe ait malzeme alanına atama henüz ulaşmamıştır. Ezilmiş gövde yine seçilir ve henüz varsayılan sıfır değerini taşıyan alanı okur. Üst kurucudan yazdırmayı çıkarıp `kayitSatiri()` aracılığıyla çağırmak iki okumanın da kuruluş sonrasında olmasını sağlar. Aşağıdaki çözüm son satırda kurucunun geçersiz negatif girdiyi reddettiğini de gözletir. 350 TL'lik tekrarda iki geçerli satırda da 350 TL görülür. Negatif giriş için kuruluş tamamlanmadığından o derse ait bir ücret satırı oluşturulmaz.

<!-- CODE_META
code_id: ch08_soyut_arayuz_lab_code_007
file: HazirDerstenUcret.java
validation_mode: runnable
language: java
-->
```java
public class HazirDerstenUcret {
    public static void main(String[] args) {
        Ders ders = new LaboratuvarliDers("BLM204", 200);
        System.out.println("İlk rapor: " + ders.kayitSatiri());
        System.out.println("Sonraki rapor: " + ders.kayitSatiri());
        try {
            new LaboratuvarliDers("BLM205", -1);
        } catch (IllegalArgumentException hata) {
            System.out.println("Kuruluş reddedildi: " + hata.getMessage());
        }
    }
}

abstract class Ders {
    private final String kod;

    protected Ders(String kod) {
        if (kod == null || kod.isBlank()) {
            throw new IllegalArgumentException("Ders kodu gerekli");
        }
        this.kod = kod;
    }

    public final String kayitSatiri() {
        return kod + " | " + ucretHesapla() + " TL";
    }

    public abstract int ucretHesapla();
}

final class LaboratuvarliDers extends Ders {
    private final int malzemeBedeli;

    LaboratuvarliDers(String kod, int malzemeBedeli) {
        super(kod);
        if (malzemeBedeli < 0) {
            throw new IllegalArgumentException("Malzeme bedeli negatif olamaz");
        }
        this.malzemeBedeli = malzemeBedeli;
    }

    @Override
    public int ucretHesapla() {
        return malzemeBedeli;
    }
}
```
<!-- OUTPUT_FOR: ch08_soyut_arayuz_lab_code_007 -->
```text
İlk rapor: BLM204 | 200 TL
Sonraki rapor: BLM204 | 200 TL
Kuruluş reddedildi: Malzeme bedeli negatif olamaz
```

### Görev 3

İlk döküm, 300 TL ders bedelinden, 600 TL yurt kaydından ve 100 TL tavanlı gecikme cezasından oluşur. İkinci dizinin ilk üç öğesi önceki dizideki nesnelerin kendisidir. Kartın 80 TL bedeli farkı açıklar. `tahsilatYaz` iki kez de kendi sayaç toplamını oluşturur ve kalemin tutar politikasına arayüz üzerinden ulaşır. İki sonucun farkı başka bir sayıysa önce dört satırın tekil tutarlarını denetleyin, sonra işlemin iki döküm için aynı döngüyü izlediğini kontrol edin.

<!-- CODE_META
code_id: ch08_soyut_arayuz_lab_code_008
file: KampusTahsilati.java
validation_mode: runnable
language: java
-->
```java
public class KampusTahsilati {
    static void tahsilatYaz(String baslik, Ucretlendirilebilir[] kalemler) {
        System.out.println(baslik);
        int toplam = 0;
        for (Ucretlendirilebilir kalem : kalemler) {
            System.out.println(kalem.tahsilatSatiri());
            toplam += kalem.tutarHesapla();
        }
        System.out.println("Tahsilat toplamı: " + toplam + " TL");
    }

    public static void main(String[] args) {
        Ucretlendirilebilir ders = new DersKayitBedeli("BLM205", 3, 100);
        Ucretlendirilebilir yurt = new YurtKaydi(5);
        Ucretlendirilebilir kutuphane = new GecikmeCezasi(12);
        Ucretlendirilebilir[] ilk = {ders, yurt, kutuphane};
        Ucretlendirilebilir[] kartli = {ders, yurt, kutuphane, new LaboratuvarKarti(80)};

        tahsilatYaz("İlk döküm", ilk);
        tahsilatYaz("Kartlı döküm", kartli);
    }
}

interface Ucretlendirilebilir {
    String aciklama();

    int tutarHesapla();

    default String tahsilatSatiri() {
        return aciklama() + " | " + tutarHesapla() + " TL";
    }
}

final class DersKayitBedeli implements Ucretlendirilebilir {
    private final String kod;
    private final int kredi;
    private final int birimBedel;

    DersKayitBedeli(String kod, int kredi, int birimBedel) {
        if (kod == null || !kod.matches("[A-Z]{3}[0-9]{3}")
                || kredi < 1 || kredi > 13 || birimBedel < 0 || birimBedel > 1000) {
            throw new IllegalArgumentException("Geçersiz ders bedeli");
        }
        this.kod = kod;
        this.kredi = kredi;
        this.birimBedel = birimBedel;
    }

    @Override
    public String aciklama() {
        return "Ders kaydı: " + kod;
    }

    @Override
    public int tutarHesapla() {
        return kredi * birimBedel;
    }
}

final class YurtKaydi implements Ucretlendirilebilir {
    private static final int GECELIK = 120;
    private final int gece;

    YurtKaydi(int gece) {
        if (gece < 1 || gece > 365) {
            throw new IllegalArgumentException("Gece sayısı aralık dışında");
        }
        this.gece = gece;
    }

    @Override
    public String aciklama() {
        return "Yurt kaydı";
    }

    @Override
    public int tutarHesapla() {
        return gece * GECELIK;
    }

    @Override
    public String tahsilatSatiri() {
        return Ucretlendirilebilir.super.tahsilatSatiri() + " (" + gece + " gece)";
    }
}

final class GecikmeCezasi implements Ucretlendirilebilir {
    private final int gun;

    GecikmeCezasi(int gun) {
        if (gun < 0 || gun > 365) {
            throw new IllegalArgumentException("Gecikme günü aralık dışında");
        }
        this.gun = gun;
    }

    @Override
    public String aciklama() {
        return "Kütüphane gecikmesi";
    }

    @Override
    public int tutarHesapla() {
        return Math.min(gun * 10, 100);
    }
}

final class LaboratuvarKarti implements Ucretlendirilebilir {
    private final int bedel;

    LaboratuvarKarti(int bedel) {
        if (bedel < 0 || bedel > 1000) {
            throw new IllegalArgumentException("Kart bedeli aralık dışında");
        }
        this.bedel = bedel;
    }

    @Override
    public String aciklama() {
        return "Laboratuvar kartı";
    }

    @Override
    public int tutarHesapla() {
        return bedel;
    }
}
```
<!-- OUTPUT_FOR: ch08_soyut_arayuz_lab_code_008 -->
```text
İlk döküm
Ders kaydı: BLM205 | 300 TL
Yurt kaydı | 600 TL (5 gece)
Kütüphane gecikmesi | 100 TL
Tahsilat toplamı: 1000 TL
Kartlı döküm
Ders kaydı: BLM205 | 300 TL
Yurt kaydı | 600 TL (5 gece)
Kütüphane gecikmesi | 100 TL
Laboratuvar kartı | 80 TL
Tahsilat toplamı: 1080 TL
```

### Ek görevler

1. 150 TL'lik gövde somut staj türünü tamamlar. `Ders` için doğrudan kuruluş yasağı sürer.
2. `harfNotu()` çağrısının alıcısı nesnedir. `gecerliPuan(int)` çağrısında arayüz adı kullanılır. Genel erişim kaldırıldığında derleyici uygulamanın erişimi daralttığını bildirir.
3. Kalıtımdaki nesne çalışma zamanında kendi sınıfında kalır. Kompozisyonda aynı kişi nesnesinin rol alanı düzenlenir. Önceden alınan başvuru üzerinden yapılan gözlem bu değişikliğe ulaşır.
4. 7 + 3 kredi kabul edilir, 7 + 4 kredi sınırı aşar. Yükseltilmiş kredi tavanı dördüncü hücre açmaz. Çağıranın kullanıcıya yararlı bir işlem sunabilmesi için ret nedenine gereksinimi vardır.
5. Derslerde ortak durum ve kurucu soyut sınıfa, bir puan işlemini üstlenen bağımsız nesneler arayüze uygundur. Bir ders türü, kendi ortak üst sınıfını korurken başka bir davranış için arayüz de gerçekleştirebilir.
