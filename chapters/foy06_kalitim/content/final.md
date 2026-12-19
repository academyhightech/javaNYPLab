---
title: "Föy 6: Kalıtım"
subtitle: "Java ile Nesneye Yönelik Programlama — Laboratuvar Kitabı"
author: "Prof. Dr. İsmail KIRBAŞ"
date: "2027"
lang: tr-TR
documentclass: report
toc: true
toc-depth: 3
numbersections: true
project-alias: java-ile-nesneye-yonelik-programlama-lab
chapter-alias: foy06_kalitim
chapter_id: foy06_kalitim
chapter_type: core
automation_profile: academic_technical_book_v1
numbering: auto
qr_policy: none
companion-chapter: ch06_kalitim
---

# Föy 6: Kalıtım

## Bu föyde

Bu föy isteğe bağlıdır. Bölüm 6'yı okuduktan sonra tek başınıza, bir öğretim elemanına gerek duymadan çalışabilirsiniz. Tahmini süre **60–90 dakika**. Görevler notlandırılmaz. Önce tahmininizi veya kodunuzu yazın, ardından föyün sonundaki **Çözümler** bölümüyle karşılaştırın. Bir tahmin yanlış çıktığında yalnızca sonucu düzeltmeyin. Hangi kurucuyu, hangi metot gövdesini ya da hangi alanı yanlış seçtiğinizi de not edin.

- Kurucu zincirinde çağrı yönünü ve gövdelerin tamamlanma sırasını çıktı üzerinden izleyebilirsiniz.
- Bir metot bildiriminin ezme mi, aşırı yükleme mi olduğunu imzaya bakarak ayırabilir ve `@Override` ile sınayabilirsiniz.
- Üst sınıfta toplanan ortak doğrulamayı ve `super.metot()` ile genişletilen hesabı üç düzeyli bir hiyerarşide kurabilirsiniz.
- Bir ilişkinin kalıtıma mı, alan ilişkisine mi uygun olduğunu gerekçesiyle savunabilirsiniz.

**Bölüm Kod Deposu:** Bu föydeki Java programlarının ve çözümlerinin tamamına GitHub üzerinden erişebilirsiniz: [javaNYPKodlar — Föy 6](https://github.com/bmdersleri/javaNYPKodlar/tree/main/lab/foy06_kalitim)

![Kod sayfası QR](assets/foy06_kalitim_qr_sayfa.png){width=2cm}

## Hazırlık

Terminalde `java -version` komutunu çalıştırın ve ana sürümün 25 olduğunu doğrulayın. Kurulum için Bölüm 1'e başvurun. Föy için bir çalışma klasörü açın. Örneklerin bazıları aynı yardımcı sınıf adlarını (`Kisi`, `Ogrenci`, `Ders`) farklı biçimlerde kullanır. Bu yüzden her programı kendi alt klasörüne, public sınıfın adıyla aynı dosya adıyla ve UTF-8 olarak kaydedin. Programı o klasörde `java Dosya.java` biçiminde çalıştırın. Örneğin ilk program `LabSayacKaydi.java` dosyasına kaydedilir ve `java LabSayacKaydi.java` ile çalıştırılır. Tahminlerinizi dosya adıyla birlikte bir metin dosyasında saklayın.

## Görev 1: Kodu oku, çıktıyı tahmin et

**Temel düzey · 15 dk.**

Aşağıdaki dört programı önce yalnızca okuyun. Her program için çıktının tamamını satır satır kâğıda yazın. Kurucu içeren örneklerde her satırın yanına onu yazdıran kurucunun sınıfını ekleyin. Tahmininizi bitirdikten sonra programı çalıştırın ve beklemediğiniz ilk satırı işaretleyin. Çıktılar burada verilmez. Aynı `code_id` ile föyün sonundaki **Çözümler** bölümünde bulunur.

### A. Başarısız öğrenci kaydı ve sayaç

Bölüm 6'daki çalışan örnekte geçersiz e-posta, öğrenci sayacının artmasını engelliyordu. Bu kez kişi bilgisi geçerli, fakat sınıf düzeyi 0 olan bir öğrenci iki geçerli öğrencinin arasına konmuştur. Hatanın hangi sınıfın kurucusunda doğacağını belirleyin. “Kişi doğrulandı” satırının bu öğrenci için görünüp görünmeyeceğini ve Ahmet'in alacağı numarayı tahmin edin.

<!-- CODE_META
code_id: ch06_kalitim_lab_code_001
file: LabSayacKaydi.java
validation_mode: runnable
language: java
-->
```java
public class LabSayacKaydi {
    public static void main(String[] args) {
        new Ogrenci("K101", 2);
        try {
            new Ogrenci("K104", 0);
        } catch (IllegalArgumentException hata) {
            System.out.println("Reddedildi: " + hata.getMessage());
        }
        Ogrenci ahmet = new Ogrenci("K102", 1);
        System.out.println("Son numara: " + ahmet.getOgrenciNo());
    }
}

class Kisi {
    protected Kisi(String kimlikKodu) {
        if (kimlikKodu == null || !kimlikKodu.matches("K[0-9]{3}")) {
            throw new IllegalArgumentException("Geçersiz kimlik kodu: " + kimlikKodu);
        }
        System.out.println("Kişi doğrulandı: " + kimlikKodu);
    }
}

final class Ogrenci extends Kisi {
    private static int sayac;
    private final String ogrenciNo;

    Ogrenci(String kimlikKodu, int sinif) {
        super(kimlikKodu);
        if (sinif < 1 || sinif > 4) {
            throw new IllegalArgumentException("Sınıf 1 ile 4 arasında olmalı");
        }
        this.ogrenciNo = Integer.toString(20240000 + ++sayac);
        System.out.println("Öğrenci kaydı tamamlandı: " + ogrenciNo);
    }

    String getOgrenciNo() {
        return ogrenciNo;
    }
}
```

### B. Aynı adı taşıyan iki alan

Alt sınıf, üst sınıftaki görünür `ad` alanıyla aynı adı taşıyan yeni bir alan bildirmiştir. Kurucu, üst alana bir değer, alt alana başka bir değer verir. `kisiAdi()` ve `raporAdi()` çağrılarının hangi alanı okuduğunu yazın. Son satırda `super.ad` ve `this.ad` ifadelerinin aynı değeri verip vermeyeceğini tahmin edin. Bölüm 6, Şekil 6.1'deki iki alan grubunu düşünün.

<!-- CODE_META
code_id: ch06_kalitim_lab_code_002
file: LabGolgeAlan.java
validation_mode: runnable
language: java
-->
```java
public class LabGolgeAlan {
    public static void main(String[] args) {
        Ogrenci hatice = new Ogrenci("Hatice Kırbaş", "Hatice Y.");
        System.out.println("Üst metot: " + hatice.kisiAdi());
        System.out.println("Alt metot: " + hatice.raporAdi());
        System.out.println("İki alan: " + hatice.ikiAlan());
    }
}

class Kisi {
    protected String ad;

    Kisi(String ad) {
        this.ad = ad;
    }

    String kisiAdi() {
        return ad;
    }
}

final class Ogrenci extends Kisi {
    private String ad;

    Ogrenci(String kisiAdi, String raporAdi) {
        super(kisiAdi);
        this.ad = raporAdi;
    }

    String raporAdi() {
        return ad;
    }

    String ikiAlan() {
        return super.ad + " / " + this.ad;
    }
}
```

### C. `this` ile başlayan kurucu zinciri

`GeciciKart` sınıfına süreyi 7 kabul eden iki parametreli bir kurucu eklenmiştir. Bu kurucu aynı sınıftaki üç parametreli kurucuyu `this(ad, ogrenciNo, 7)` ile çağırır. Çağrı sırasını ve çıktı sırasını iki ayrı sütunda yazın. Dört numaralı satırın ekrandaki yerini özellikle işaretleyin. Ardından şu iddiayı değerlendirin: “İki parametreli kurucunun gövdesine `this` çağrısından sonra bir de `super(ad)` eklenebilir.”

<!-- CODE_META
code_id: ch06_kalitim_lab_code_003
file: LabThisZinciri.java
validation_mode: runnable
language: java
-->
```java
public class LabThisZinciri {
    public static void main(String[] args) {
        GeciciKart kart = new GeciciKart("Hatice", "20240001");
        System.out.println("Kartın süresi: " + kart.getGun() + " gün");
    }
}

class KartKaydi {
    KartKaydi(String ad) {
        System.out.println("1. Kart sahibinin adı: " + ad);
    }
}

class OgrenciKarti extends KartKaydi {
    OgrenciKarti(String ad, String ogrenciNo) {
        super(ad);
        System.out.println("2. Öğrenci numarası: " + ogrenciNo);
    }
}

final class GeciciKart extends OgrenciKarti {
    private final int gun;

    GeciciKart(String ad, String ogrenciNo) {
        this(ad, ogrenciNo, 7);
        System.out.println("4. Varsayılan süre kullanıldı.");
    }

    GeciciKart(String ad, String ogrenciNo, int gun) {
        super(ad, ogrenciNo);
        this.gun = gun;
        System.out.println("3. Geçici kart süresi: " + this.gun);
    }

    int getGun() {
        return gun;
    }
}
```

### D. `super` hangi gövdeye gider?

Üç düzeyli bu zincirde ortadaki `OgrenciSatiri` sınıfı `tanitim()` metodunu ezmez. En alttaki `BursluSatir` ise ezer ve `super.tanitim()` çağrısı yapar. Her satır için çalışan gövdeyi ve `super` çağrısının ulaştığı sınıfı yazın. Ortadaki sınıfın kendi `tanitim()` bildirimi olmamasının `super` çağrısını engelleyip engellemediğini açıklayın.

<!-- CODE_META
code_id: ch06_kalitim_lab_code_004
file: LabSuperHedefi.java
validation_mode: runnable
language: java
-->
```java
public class LabSuperHedefi {
    public static void main(String[] args) {
        System.out.println(new KisiSatiri("Hatice").tanitim());
        System.out.println(new OgrenciSatiri("Ahmet").tanitim());
        System.out.println(new BursluSatir("Elif").tanitim());
    }
}

class KisiSatiri {
    private final String ad;

    KisiSatiri(String ad) {
        this.ad = ad;
    }

    public String tanitim() {
        return "Ad: " + ad;
    }
}

class OgrenciSatiri extends KisiSatiri {
    OgrenciSatiri(String ad) {
        super(ad);
    }
}

final class BursluSatir extends OgrenciSatiri {
    BursluSatir(String ad) {
        super(ad);
    }

    @Override
    public String tanitim() {
        return super.tanitim() + " — burslu";
    }
}
```

Dört program bittiğinde notlarınızı üç sütunlu bir tabloya aktarın: ilk sütunda çıktı satırı, ikincide onu yazdıran sınıf, üçüncüde o satırın yazıldığı anda nesnenin hangi alanlarının hazır olduğu. Bu tablo özellikle A ve C programlarında çağrı sırası ile tamamlanma sırasını birbirinden ayırmanıza yardım eder. Bir satırı yanlış tahmin ettiyseniz önce kurucunun ilk deyimine bakın: açık `super` ya da `this` çağrısı, o gövdenin geri kalanından önce başka bir gövdeyi tamamlar.

Çözümlerle karşılaştırdıktan sonra her programda tek bir değeri değiştirip yeniden tahmin yapın. A programında ikinci öğrencinin kimlik kodunu `K10` yapın ve “Kişi doğrulandı” satırının bu kez görünüp görünmeyeceğini yazın. B programında alt sınıftaki `private String ad;` satırını silip `this.ad = raporAdi;` atamasının hangi alana yazacağını tahmin edin. C programında `main` içinde üç parametreli kurucuyu doğrudan çağırın ve dört numaralı satırın neden kaybolduğunu açıklayın. D programında `OgrenciSatiri` sınıfına `" — öğrenci"` ekleyen bir `tanitim()` ezmesi koyun ve Elif'in satırının nasıl değişeceğini yazın. Her değişiklikten sonra özgün dosyaya dönün.

## Görev 2: Hata ayıklama

**Orta düzey · 20 dk.**

Danışman ekranı, öğrenciyi tanıtırken sınıf düzeyini de göstermek ister. Eski çağrı `tanitim()` biçimindedir ve birçok raporda kullanılır. Geliştirici alt sınıfa ekran adını parametre olarak alan bir metot yazmış ve bu metot üst kimlik satırına sınıf düzeyini eklemiştir. Yeni parametreli çağrı doğru görünür. Fakat mevcut ekranın parametresiz çağrısı hâlâ sınıfı göstermez. Program derlenir ve hata vermeden çalışır. Aşağıdaki program iki çağrıyı aynı öğrenci nesnesinde yan yana çalıştırır.

<!-- CODE_META
code_id: ch06_kalitim_lab_code_005
file: KayipSinifBilgisi.java
validation_mode: runnable
language: java
-->
```java
public class KayipSinifBilgisi {
    public static void main(String[] args) {
        HataOgrencisi hatice = new HataOgrencisi("Hatice", 2);
        System.out.println("Mevcut ekran: " + hatice.tanitim());
        System.out.println("Yeni deneme: " + hatice.tanitim("Danışman"));
    }
}

class HataKisisi {
    private final String ad;

    HataKisisi(String ad) {
        this.ad = ad;
    }

    public String tanitim() {
        return "Kişi: " + ad;
    }
}

final class HataOgrencisi extends HataKisisi {
    private final int sinif;

    HataOgrencisi(String ad, int sinif) {
        super(ad);
        this.sinif = sinif;
    }

    public String tanitim(String ekran) {
        return ekran + " — " + super.tanitim() + " — sınıf: " + sinif;
    }
}
```
<!-- OUTPUT_FOR: ch06_kalitim_lab_code_005 -->
```text
Mevcut ekran: Kişi: Hatice
Yeni deneme: Danışman — Kişi: Hatice — sınıf: 2
```

**Belirti.** İlk satırda sınıf düzeyi yoktur, ikinci satırda vardır. Her iki çağrı aynı `hatice` nesnesine gider. Kodu değiştirmeden önce ilk satırın neden yalnızca genel tanıtımı verdiğini bir cümleyle yazın.

**İpucu 1.** Eksik bilgi, `sinif` alanının atanmadığını göstermez. İkinci çağrı aynı nesnedeki bu alanı okuyabildiğine göre sorun alanda değil, hangi gövdenin çağrıldığındadır.

**İpucu 2.** Üst sınıftaki `tanitim()` ile alt sınıftaki `tanitim(String)` imzalarını yan yana yazın. Parametre listeleri aynı mı? Bölüm 6'daki ezme ve aşırı yükleme tablosuna bakın.

**İpucu 3.** Alt sınıftaki metodu değiştirmeden yalnızca başına `@Override` ekleyin ve derleyin. Derleyicinin tanısını Bölüm 6'daki `YanlisOverride.java` örneğinin tanısıyla karşılaştırın (bkz. Bölüm 6, Şekil 6.3). Sonra parametresiz `tanitim()` metodunu alt sınıfta ezin ve ekran adı isteyen sürümü bu düzeltilmiş metoda dayandırın.

Düzeltmeyi yaptıktan sonra programı aynı veriyle yeniden çalıştırın. Başarıyı gösteren satır, mevcut ekranın ürettiği ilk satırdır. Yalnızca parametreli çağrıyı sınamak ilk hatayı yeniden gözden kaçırmanıza yol açar. Ad bilgisinin her iki yolda üst metottan geldiğini, sınıf düzeyinin ise yalnızca bir yerde eklendiğini kontrol edin. Sınıf düzeyini hem parametresiz hem parametreli metotta ayrı ayrı eklerseniz ikinci satırda sınıf bilgisi iki kez görünebilir. Bu da iki ekranın biçim bakımından yeniden ayrışacağının işaretidir.

Bir ek deneme olarak düzeltilmiş sınıfın parametresiz metodundaki `@Override` satırını silin ve yeniden çalıştırın. Çıktı değişmez, çünkü imza doğru olduğu sürece ezme ek açıklama olmadan da gerçekleşir. Sonra ek açıklamayı geri koyun. Ek açıklamanın asıl değeri, ileride biri imzayı yanlışlıkla değiştirdiğinde hatayı derleme sırasında göstermesidir.

## Görev 3: Mini uygulama — Ders türlerinin haftalık saati

**İleri düzey · 40 dk.**

Bölüm kurulu açılacak derslerin haftalık çalışma saatini ve örnek kredi değerini hesaplamak istiyor. Kuramsal bir dersin yalnızca kuram saati vardır. Laboratuvarlı ders kuram saatini korur ve laboratuvar saati ekler. Projeli laboratuvar dersi aynı hesabın üzerine proje saati ekler. Örnek kredi kuralı her başlayan üç saat için bir kredidir. Bu kural örnek amaçlıdır ve üniversite mevzuatı iddiası taşımaz. Hedef, ders türü genişletildiğinde aynı saat hesabının nasıl güncellendiğini görmek ve tek bir doğrulama sözleşmesini bütün türlerde sabit tutmaktır. Bölüm 6, Şekil 6.4'teki `super.haftalikSaat()` zinciri bu görevin özetidir. Bu kez her türün kurucusu ayrıca saat değerini doğrular.

### Adım 1 — Başlangıç iskeletini çalıştırın

Aşağıdaki iskeleti `DersPlaniBaslangic.java` dosyasına kaydedip çalıştırın. `Ders` kurucusu ders kodunu üç büyük harf ve üç rakam biçiminde denetler, kuram saatini `saatiDogrula` ile sınar. `saatiDogrula` metodu `protected final` bildirilmiştir: alt sınıflar onu kullanabilir, fakat kabul edilen aralığı ezerek değiştiremez. `krediHesapla()` ise `(haftalikSaat() + 2) / 3` ifadesiyle tamsayı bölmesinde yukarı yuvarlama yapar.

<!-- CODE_META
code_id: ch06_kalitim_lab_code_006
file: DersPlaniBaslangic.java
validation_mode: runnable
language: java
-->
```java
public class DersPlaniBaslangic {
    public static void main(String[] args) {
        Ders kuram = new Ders("MAT201", 3);
        System.out.println(kuram.getKod() + " — " + kuram.haftalikSaat() + " saat, " + kuram.krediHesapla() + " kredi");
        try {
            new Ders("MAT202", 0);
        } catch (IllegalArgumentException hata) {
            System.out.println("Ders kurulamadı: " + hata.getMessage());
        }
    }
}

class Ders {
    private final String kod;
    private final int kuramSaati;

    Ders(String kod, int kuramSaati) {
        if (kod == null || !kod.matches("[A-Z]{3}[0-9]{3}")) {
            throw new IllegalArgumentException("Geçersiz ders kodu");
        }
        this.kod = kod;
        this.kuramSaati = saatiDogrula(kuramSaati, "Kuram");
        System.out.println("Ders kuramı hazır: " + kod);
    }

    public final String getKod() {
        return kod;
    }

    protected final int saatiDogrula(int saat, String tur) {
        if (saat < 1 || saat > 12) {
            throw new IllegalArgumentException(tur + " saati 1 ile 12 arasında olmalı");
        }
        return saat;
    }

    public int haftalikSaat() {
        return kuramSaati;
    }

    public int krediHesapla() {
        return (haftalikSaat() + 2) / 3;
    }
}
```
<!-- OUTPUT_FOR: ch06_kalitim_lab_code_006 -->
```text
Ders kuramı hazır: MAT201
MAT201 — 3 saat, 1 kredi
Ders kurulamadı: Kuram saati 1 ile 12 arasında olmalı
```

**Kendini denetle**

- Çıktıda `Ders kuramı hazır: MAT201` ve `MAT201 — 3 saat, 1 kredi` satırları görünmelidir.
- `MAT202` için “Ders kuramı hazır” satırı görünmemelidir. Görünüyorsa doğrulamanın, yazdırma satırından önce yapıldığını kontrol edin.
- Kuram saatini geçici olarak 4, 6 ve 7 yapıp kredinin 2, 2 ve 3 olduğunu doğrulayın. Farklı sonuç alıyorsanız `+ 2` ekinin bölmeden önce yapıldığına bakın.

### Adım 2 — Laboratuvarlı dersi ekleyin

`LaboratuvarliDers` adında, `Ders` sınıfını genişleten bir sınıf yazın. Kurucusu kod, kuram saati ve laboratuvar saatini alsın. İlk deyim olarak kod ile kuram saatini `super(kod, kuramSaati)` ile üst kurucuya iletin. Ardından laboratuvar saatini kalıtılan `saatiDogrula(laboratuvarSaati, "Laboratuvar")` çağrısıyla sınayıp kendi `private final` alanına atayın ve `Laboratuvar hazır: ` ile kodu yazdırın. Kodu üst sınıftan `getKod()` ile ya da kurucu parametresinden alabilirsiniz. `haftalikSaat()` metodunu `@Override` ile ezin ve `super.haftalikSaat()` sonucuna laboratuvar saatini ekleyin. `main` içinde `BLM204` kodlu, 3 kuram ve 2 laboratuvar saatli bir ders kurun.

**Kendini denetle**

- Kurulum sırasında önce `Ders kuramı hazır: BLM204`, sonra `Laboratuvar hazır: BLM204` görünmelidir.
- Rapor satırı `BLM204 — 5 saat, 2 kredi` olmalıdır.
- Derleyici kuram saati alanının özel erişimli olduğunu bildiriyorsa üst sınıfın `private` alanını doğrudan okumaya çalışıyorsunuz. Kuram saatine `super.haftalikSaat()` ile ulaşın.
- `krediHesapla()` metodunu alt sınıfa kopyalamadığınızı kontrol edin. Kredi kuralı yalnızca `Ders` içinde kalmalıdır.

### Adım 3 — Projeli laboratuvar dersini ekleyin

`ProjeliLaboratuvarDersi` adında, `LaboratuvarliDers` sınıfını genişleten ve kendisi `final` olan bir sınıf yazın. Kurucusu dört değer alsın ve ilk üçünü üst kurucuya iletsin. Proje saatini `"Proje"` türüyle doğrulayıp `Proje hazır: ` satırını yazdırsın. `haftalikSaat()` metodunu yine `super.haftalikSaat()` üzerine proje saatini ekleyerek ezin. `BLM303` kodlu, 3 kuram, 2 laboratuvar ve 4 proje saatli bir ders kurun.

**Kendini denetle**

- Bu dersin kurulumu üç satır üretir: kuram, laboratuvar ve proje hazır satırları bu sırayla.
- Rapor satırı `BLM303 — 9 saat, 3 kredi` olmalıdır.
- 13 saat görüyorsanız proje sınıfı `super.haftalikSaat()` yerine kuram ve laboratuvar saatini ayrıca topluyor olabilir. Her sınıf toplama yalnızca kendi katkısını bir kez eklemelidir.
- 5 saat görüyorsanız proje sınıfında `haftalikSaat()` ezilmemiştir. İmzanın `public int haftalikSaat()` olduğunu ve `@Override` satırının derlendiğini kontrol edin.

### Adım 4 — Üç türü tek raporda yazdırın

`main` metodunda `MAT201`, `BLM204` ve `BLM303` derslerini sırayla kurun. Kurulum bittikten sonra üç rapor satırını aynı biçimde yazdırın. Değişkenleri kendi türleriyle bildirin. Üst türden bir değişkenle çalışmak sonraki bölümün konusudur.

**Kendini denetle**

- İlk altı satır kurulum satırlarıdır: `MAT201` için bir, `BLM204` için iki, `BLM303` için üç satır.
- Ardından `MAT201 — 3 saat, 1 kredi`, `BLM204 — 5 saat, 2 kredi` ve `BLM303 — 9 saat, 3 kredi` gelir.
- Rapor satırları kurulum satırlarının arasına karışıyorsa yazdırma çağrılarını bütün nesneler kurulduktan sonraya taşıyın.

### Adım 5 — Hatalı girdileri ve uç değerleri sınayın

Önce geçersiz bir proje saatini deneyin: `new ProjeliLaboratuvarDersi("BLM304", 3, 2, 0)` çağrısını bir `try` bloğuna alın ve `IllegalArgumentException` yakalandığında `Ders kurulamadı: ` ile iletiyi yazdırın. Ardından aynı biçimde laboratuvar saati 13 olan `BLM305` dersini deneyin. Her iki denemede hangi kurulum satırlarının görüneceğini çalıştırmadan önce yazın.

**Kendini denetle**

- `BLM304` için kuram ve laboratuvar hazır satırları görünür, ardından `Ders kurulamadı: Proje saati 1 ile 12 arasında olmalı` gelir. “Proje hazır” satırı ve kullanılabilir bir ders nesnesi oluşmaz.
- `BLM305` için yalnızca kuram satırı görünür, ardından `Ders kurulamadı: Laboratuvar saati 1 ile 12 arasında olmalı` gelir. Proje kurucusu kendi saatini sınamaya hiç ulaşmaz.
- Ayrı bir denemede laboratuvar saatini 12 yapın. Toplam 19 saat ve 7 kredi olmalıdır. Bu, geçerli uç değerin kabul edildiğini gösterir.
- Kuramı 4, laboratuvarı 2 ve projeyi 4 saat seçin. Kuram gövdesi 4, laboratuvar gövdesi 6, proje gövdesi 10 döndürmeli, kredi `(10 + 2) / 3` ile 4 olmalıdır.

Denemelerinizin sonunda konsoldaki satırları kurucu düzeylerine göre gruplayın. Bir ret iletisinden önce hangi “hazır” satırlarının göründüğü, hatanın zincirin hangi düzeyinde oluştuğunu doğrudan gösterir. Kurucuların verdiği ilerleme ile bütün kurulumun başarısı farklı şeylerdir: bir üst kurucunun satırını görmek, nesnenin kullanılabilir olduğu anlamına gelmez.

**Takılırsanız üç ipucunu sırayla açın.** Her ipucundan sonra yeniden deneyin.

1. Laboratuvar saati hangi türe ait?
2. Temel dersin saatini üst sınıftan alıp yalnız ek süreyi katın.
3. Şu parçayı kendi değişken adlarınıza uyarlayın — `int toplam = temelSaat + labSaati;`

**Çıktı kontrolü.** Kod deposunun tamamını indirdiyseniz föy klasöründe `testler/README.md` yönergelerini izleyin. Denetim seçilmiş çıktı satırlarını karşılaştırır.

**İsteğe bağlı dönem projesi · Hafta 6 — Ders türleri.** Kod deposunda `donem/Hafta06.java` dosyasını çalıştırın. Önceki haftaya göre eklenen kuralı ve bunu sınayan bir girdiyi yazın.

## Ek görevler

**İsteğe bağlı · İleri düzey · görev başına 15–25 dk.** Bu süre ana çalışmaya dahil değildir.

1. **Ortak sözleşmeyi çıkarın.** Öğrenci, öğretim üyesi ve ders için ad, e-posta, kişi kodu, unvan, kredi ve kayıt listesinden hangilerinin ortak olduğunu yazın. Üç sınıfı bir UML kesitinde gösterin ve benzer adlı alanların aynı sorumluluğu taşıyıp taşımadığını gerekçelendirin.

   İpucu: Bölüm 6, Şekil 6.5'teki genelleme ve ilişki oklarını karşılaştırın; “aynı ad” ile “aynı kural” ayrı sorulardır.

2. **Özel erişimi düzeltin.** Bölüm 6'daki `UstAlanErisimi.java` örneğini derleyin ve tanıyı okuyun. Üst sınıfa yalnızca okuma amaçlı bir metot ekleyip alt sınıfta onu kullanın. Alanın sınıf dışından değiştirilebilir olup olmadığını karşılaştırın.

   İpucu: Alanı `protected` ya da `public` yapmak yerine `getEposta()` gibi bir okuma metodu ekleyin.

3. **Paket sınırını sınayın.** Bölüm 6'daki `KorumaliEtiket.java` örneğini üç pakete bölün: `Kisi` için `tr.edu.universite.kayit.model`, `KartOgrencisi` için `tr.edu.universite.kayit.kart`, ekran sınıfı için `tr.edu.universite.kayit.uygulama`. Sonra ekran sınıfından `kimlikEtiketi()` metodunu doğrudan çağırmayı deneyin.

   İpucu: Erişim kararını hem çağrının yazıldığı sınıf hem de alıcı ifadesinin türü üzerinden açıklayın.

4. **Genişletmenin sınırını tasarlayın.** `Kisi` içindeki `kimlikEtiketi()` ve `tanitim()` bildirimlerine bakın. Bir alt sınıfta önce `tanitim()`, sonra `kimlikEtiketi()` metodunu ezmeyi deneyin. Ardından `final` bir `Ogrenci` sınıfından yeni bir alt sınıf türetmeyi deneyin ve iki derleyici tanısını karşılaştırın.

   İpucu: Biri yalnızca tek bir işlemin ezilmesini, öteki bütün türetme yolunu kapatır.

5. **Yanlış ilişkiyi değiştirin.** Bir katalogda `Ders extends OgretimUyesi` bildirimi önerildiğini varsayın. Dersin kimlik ve e-posta edinmesinin sakıncasını, atanmamış ders durumuyla savunun. Daha uygun alan ilişkisini ve UML gösterimini çizin.

   İpucu: Bölüm 6'nın çalışan örneğindeki `dersiVeren` alanı ve `null` olabilen öğretim üyesi değerine bakın.

## Çözümler

### Görev 1 — Beklenen çıktılar

**A. Başarısız öğrenci kaydı.** İkinci öğrencinin kimlik kodu geçerli olduğu için `Kisi` kurucusu tamamlanır ve “Kişi doğrulandı: K104” satırı görünür. Sınıf denetimi `Ogrenci` gövdesinde başarısız olur. İstisna, sayaç artışından önce fırlatıldığı için numara üretilmez. Ahmet bu yüzden `20240002` numarasını alır. Ortak kural başarıyla bitmiş olsa da nesne kullanılabilir hâle gelmemiştir.

<!-- OUTPUT_FOR: ch06_kalitim_lab_code_001 -->
```text
Kişi doğrulandı: K101
Öğrenci kaydı tamamlandı: 20240001
Kişi doğrulandı: K104
Reddedildi: Sınıf 1 ile 4 arasında olmalı
Kişi doğrulandı: K102
Öğrenci kaydı tamamlandı: 20240002
Son numara: 20240002
```

**B. Alan gölgeleme.** Nesnede iki ayrı `ad` alanı vardır. `kisiAdi()` üst sınıfta bildirildiği için üst alanı, `raporAdi()` alt sınıfta bildirildiği için alt alanı okur. `super.ad` ile `this.ad` farklı değerler verir. Alan bildirimi metot ezme gibi işlemez: alt sınıftaki alan üst alanın yerine geçmez, onun yanına eklenir. Raporlarda iki farklı adın görülmesi bu yüzdendir. Çözüm, alt sınıfta ikinci bir `ad` alanı açmamaktır.

<!-- OUTPUT_FOR: ch06_kalitim_lab_code_002 -->
```text
Üst metot: Hatice Kırbaş
Alt metot: Hatice Y.
İki alan: Hatice Kırbaş / Hatice Y.
```

**C. `this` zinciri.** Dış çağrı iki parametreli kurucudan başlar. `this(ad, ogrenciNo, 7)` aynı sınıftaki üç parametreli kurucuya, o da `super(ad, ogrenciNo)` ile iki üst sınıfa gider. İlk yazan kart kaydı, ikinci yazan öğrenci kartı, üçüncü yazan üç parametreli geçici kart gövdesidir. İki parametreli kurucunun kendi satırı bütün zincir döndükten sonra, dördüncü sırada görülür. Bir kurucu gövdesinde yalnızca bir açık kurucu çağrısı bulunabilir. Bu nedenle `this` çağrısından sonra `super(ad)` eklenemez.

<!-- OUTPUT_FOR: ch06_kalitim_lab_code_003 -->
```text
1. Kart sahibinin adı: Hatice
2. Öğrenci numarası: 20240001
3. Geçici kart süresi: 7
4. Varsayılan süre kullanıldı.
Kartın süresi: 7 gün
```

**D. `super` hedefi.** `OgrenciSatiri`, `tanitim()` metodunu kalıtır ve kendi gövdesini yazmaz. Bu yüzden Ahmet'in satırı `KisiSatiri` gövdesinden gelir. `BursluSatir` içindeki `super.tanitim()` çağrısı doğrudan üst sınıf olan `OgrenciSatiri` üzerinden aranır. Orada bir bildirim bulunmadığı için kalıtılan `KisiSatiri` uygulaması çalışır. Ortadaki sınıfın bildirimi olmaması çağrıyı engellemez.

<!-- OUTPUT_FOR: ch06_kalitim_lab_code_004 -->
```text
Ad: Hatice
Ad: Ahmet
Ad: Elif — burslu
```

**Değişiklik denemeleri.** A programında `K10` kodu `Kisi` kurucusunda reddedilir: “Kişi doğrulandı” satırı görünmez ve ileti `Reddedildi: Geçersiz kimlik kodu: K10` olur. Ahmet yine `20240002` alır. B programında alt alan silinince `this.ad` kalıtılan üst alanı gösterir. Kurucudaki ikinci atama ilk değerin üzerine yazar ve üç satırda da `Hatice Y.` görünür. C programında dört numaralı satır kaybolur, çünkü iki parametreli kurucu hiç çağrılmaz. D programında Ahmet'in satırı `Ad: Ahmet — öğrenci`, Elif'in satırı `Ad: Elif — öğrenci — burslu` olur: `super.tanitim()` artık ortadaki sınıfın yeni gövdesini bulur.

### Görev 2 — Düzeltilmiş program

Alt sınıfta parametresiz `tanitim()` metodu `@Override` ile ezilir ve sınıf düzeyi orada eklenir. Ad bilgisi `super.tanitim()` ile üst metottan okunur. Ekran adı isteyen sürüm, düzeltilmiş parametresiz metoda başvurur. Böylece iki çağrı yine vardır: biri üst sözleşmeye özel uygulama verir, öteki ek bir girdi kabul eder. Hatalı sürüme yalnızca `@Override` eklediğinizde aldığınız tanı, Bölüm 6'daki `YanlisOverride.java` örneğindekiyle aynı biçimdedir: bildirim bir üst metodu ezmiyor.

<!-- CODE_META
code_id: ch06_kalitim_lab_code_007
file: DuzeltilmisTanitim.java
validation_mode: runnable
language: java
-->
```java
public class DuzeltilmisTanitim {
    public static void main(String[] args) {
        TamOgrenci hatice = new TamOgrenci("Hatice", 2);
        System.out.println("Mevcut ekran: " + hatice.tanitim());
        System.out.println("Yeni deneme: " + hatice.tanitim("Danışman"));
    }
}

class TemelTanitim {
    private final String ad;

    TemelTanitim(String ad) {
        this.ad = ad;
    }

    public String tanitim() {
        return "Kişi: " + ad;
    }
}

final class TamOgrenci extends TemelTanitim {
    private final int sinif;

    TamOgrenci(String ad, int sinif) {
        super(ad);
        this.sinif = sinif;
    }

    @Override
    public String tanitim() {
        return super.tanitim() + " — sınıf: " + sinif;
    }

    public String tanitim(String ekran) {
        return ekran + " — " + tanitim();
    }
}
```
<!-- OUTPUT_FOR: ch06_kalitim_lab_code_007 -->
```text
Mevcut ekran: Kişi: Hatice — sınıf: 2
Yeni deneme: Danışman — Kişi: Hatice — sınıf: 2
```

İki satırda da sınıf düzeyi bir kez görünür ve ekran ön eki yalnızca ikinci satıra eklenir. Sınıf düzeyini parametreli metotta ayrıca eklediyseniz ikinci satırda `sınıf: 2` iki kez görünür. Bu durumda parametreli metodu `ekran + " — " + tanitim()` biçimine sadeleştirin.

### Görev 3 — Tam program

Program üç ders türünü kurar, raporlar ve iki hatalı girdiyi sınar. Laboratuvarlı dersin `haftalikSaat()` bildirimi önce üst hesabı çağırır ve 2 ekler. Projeli dersin `super.haftalikSaat()` çağrısı laboratuvar hesabına gittiği için 3 ve 2 hazır gelir, proje gövdesi 4 ekleyerek 9'a ulaşır. Kredi kuralı yalnızca `Ders.krediHesapla()` içindedir. Kurumun hesap kuralı değişirse tek metot, bir ders türünün saat bileşeni değişirse yalnızca ilgili saat metodu güncellenir.

<!-- CODE_META
code_id: ch06_kalitim_lab_code_008
file: DersPlaniHiyerarsisi.java
validation_mode: runnable
language: java
-->
```java
public class DersPlaniHiyerarsisi {
    public static void main(String[] args) {
        Ders kuram = new Ders("MAT201", 3);
        LaboratuvarliDers lab = new LaboratuvarliDers("BLM204", 3, 2);
        ProjeliLaboratuvarDersi proje = new ProjeliLaboratuvarDersi("BLM303", 3, 2, 4);

        System.out.println(kuram.getKod() + " — " + kuram.haftalikSaat() + " saat, " + kuram.krediHesapla() + " kredi");
        System.out.println(lab.getKod() + " — " + lab.haftalikSaat() + " saat, " + lab.krediHesapla() + " kredi");
        System.out.println(proje.getKod() + " — " + proje.haftalikSaat() + " saat, " + proje.krediHesapla() + " kredi");

        try {
            new ProjeliLaboratuvarDersi("BLM304", 3, 2, 0);
        } catch (IllegalArgumentException hata) {
            System.out.println("Ders kurulamadı: " + hata.getMessage());
        }
        try {
            new ProjeliLaboratuvarDersi("BLM305", 3, 13, 4);
        } catch (IllegalArgumentException hata) {
            System.out.println("Ders kurulamadı: " + hata.getMessage());
        }
    }
}

class Ders {
    private final String kod;
    private final int kuramSaati;

    Ders(String kod, int kuramSaati) {
        if (kod == null || !kod.matches("[A-Z]{3}[0-9]{3}")) {
            throw new IllegalArgumentException("Geçersiz ders kodu");
        }
        this.kod = kod;
        this.kuramSaati = saatiDogrula(kuramSaati, "Kuram");
        System.out.println("Ders kuramı hazır: " + kod);
    }

    public final String getKod() {
        return kod;
    }

    protected final int saatiDogrula(int saat, String tur) {
        if (saat < 1 || saat > 12) {
            throw new IllegalArgumentException(tur + " saati 1 ile 12 arasında olmalı");
        }
        return saat;
    }

    public int haftalikSaat() {
        return kuramSaati;
    }

    public int krediHesapla() {
        return (haftalikSaat() + 2) / 3;
    }
}

class LaboratuvarliDers extends Ders {
    private final int laboratuvarSaati;

    LaboratuvarliDers(String kod, int kuramSaati, int laboratuvarSaati) {
        super(kod, kuramSaati);
        this.laboratuvarSaati = saatiDogrula(laboratuvarSaati, "Laboratuvar");
        System.out.println("Laboratuvar hazır: " + kod);
    }

    @Override
    public int haftalikSaat() {
        return super.haftalikSaat() + laboratuvarSaati;
    }
}

final class ProjeliLaboratuvarDersi extends LaboratuvarliDers {
    private final int projeSaati;

    ProjeliLaboratuvarDersi(String kod, int kuramSaati, int laboratuvarSaati, int projeSaati) {
        super(kod, kuramSaati, laboratuvarSaati);
        this.projeSaati = saatiDogrula(projeSaati, "Proje");
        System.out.println("Proje hazır: " + kod);
    }

    @Override
    public int haftalikSaat() {
        return super.haftalikSaat() + projeSaati;
    }
}
```
<!-- OUTPUT_FOR: ch06_kalitim_lab_code_008 -->
```text
Ders kuramı hazır: MAT201
Ders kuramı hazır: BLM204
Laboratuvar hazır: BLM204
Ders kuramı hazır: BLM303
Laboratuvar hazır: BLM303
Proje hazır: BLM303
MAT201 — 3 saat, 1 kredi
BLM204 — 5 saat, 2 kredi
BLM303 — 9 saat, 3 kredi
Ders kuramı hazır: BLM304
Laboratuvar hazır: BLM304
Ders kurulamadı: Proje saati 1 ile 12 arasında olmalı
Ders kuramı hazır: BLM305
Ders kurulamadı: Laboratuvar saati 1 ile 12 arasında olmalı
```

`saatiDogrula` ekrana çıktı yazmaz ve henüz kurulmayan alt alanlara bağlı değildir. Bu iki özellik, doğrulama çağrısını kurucularda güvenle kullanmayı sağlar. `BLM304` denemesinde ilk iki kurulum satırı görülür, proje adımı reddedildiği için “Proje hazır” satırı ve kullanılabilir bir nesne ortaya çıkmaz. `BLM305` denemesinde ret laboratuvar düzeyinde gerçekleşir ve proje kurucusunun gövdesine hiç geçilmez. Daha ileride bir ders türünün saat sınırı farklı olacaksa önce iş kuralının gerçekten bütün dersleri bağlayıp bağlamadığı yeniden değerlendirilmelidir.

### Ek görevlerin denetimi

1. Ad, e-posta ve kişi kodu öğrenci ile öğretim üyesinde aynı kimlik anlamına gelir ve `Kisi` içinde toplanır. Unvan ve verilen dersler öğretim üyesinde, alınan dersler ve kredi sınırı öğrencide kalır. Dersin adı ortak kişi özelliği sayılmaz. İki kişi rolünden `Kisi` sınıfına içi boş üçgen ok, ders ile öğretim üyesi arasında ayrı bir ilişki çizilir.
2. Üst sınıf `getEposta()` metodunu sunar ve alt sınıf e-postayı bu çağrıyla okur. Alan hâlâ özeldir ve setter eklenmediğinden dışarıdan yeniden atanamaz. Denetim alan adına değil, açılan okuma sözleşmesine dayanır.
3. Ekran başka pakette bağımsız bir sınıftır ve korumalı üyeye erişemez. Öğrenci kartını oluşturabilmesi ona bu yetkiyi vermez. `KartOgrencisi` içindeki `diger.kimlikEtiketi()` çağrısı geçerlidir, çünkü alıcı aynı alt türdendir. Alıcı yalnızca `Kisi` türünde bildirilseydi aynı çağrı reddedilirdi. Derlerken üç dosyayı birlikte `javac -d out` ile derleyip `java -cp out` ile ekran sınıfının tam adını çalıştırın.
4. `tanitim()` ezilebilir, çünkü role özgü ayrıntı eklemek için açık bırakılmış bir örnek metodudur. `kimlikEtiketi()` `final` olduğu için ezilemez ve derleyici ezilen metodun `final` olduğunu bildirir. `final` sınıftan türetme girişimi ise sınıf bildiriminde reddedilir. Biri tek bir işlemi, öteki bütün genişletme yolunu kapatır.
5. Ders bir kişinin kimlik sözleşmesine uymaz ve öğretim üyesi atanmadan da geçerli olabilir. `dersiVeren` alanı öğretim üyesine başvurabilir ya da `null` taşıyabilir. UML'de ders ile öğretim üyesi arasında `0..1` çokluklu bir ilişki çizilir, genelleme üçgeni kullanılmaz.
