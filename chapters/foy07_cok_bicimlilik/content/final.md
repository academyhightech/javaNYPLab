---
title: "Föy 7: Çok Biçimlilik ve Object Sınıfı"
subtitle: "Java ile Nesneye Yönelik Programlama — Laboratuvar Kitabı"
author: "Prof. Dr. İsmail KIRBAŞ"
date: "2027"
lang: tr-TR
documentclass: report
toc: true
toc-depth: 3
numbersections: true
project-alias: java-ile-nesneye-yonelik-programlama-lab
chapter-alias: foy07_cok_bicimlilik
chapter_id: foy07_cok_bicimlilik
chapter_type: core
automation_profile: academic_technical_book_v1
numbering: auto
qr_policy: none
companion-chapter: ch07_cok_bicimlilik
---

# Föy 7: Çok Biçimlilik ve Object Sınıfı

## Bu föyde

Bölüm 7'yi okuduktan sonra bu isteğe bağlı föyü kendi başınıza 60–90 dakikada tamamlayabilirsiniz. Her deneyde, önce sonucu tahmin edin ve tahmininize neden olan çağrıyı işaretleyin. Daha sonra programı çalıştırıp tahmininizle karşılaştırın. Çözümler sonda yer alır. Bir tahmin yanlış çıktığında sadece sonucu düzeltmek yerine hangi aşamada yanlış üye, tür veya değer seçtiğinizi yazın.

- Bildirilen türle seçilen üyeyi, çalışma sırasında çağrılan örnek metodu gövdesinden ayırın.
- Uygun ve uygunsuz tür dönüşümlerini ayrı girdilerle sınayın.
- Bir kayıt tekrarının yanlış eşitlik imzasından kaynaklandığını gösterip iki metodu birlikte düzeltin.
- Farklı değerlendirme türlerini tek plan hesabına alıp ağırlık ve kod doğrulamasını sınayın.

**Bölüm Kod Deposu:** Bu föydeki Java programlarının ve çözümlerinin tamamına GitHub üzerinden erişebilirsiniz: [javaNYPKodlar — Föy 7](https://github.com/bmdersleri/javaNYPKodlar/tree/main/lab/foy07_cok_bicimlilik)

![Kod sayfası QR](assets/foy07_cok_bicimlilik_qr_sayfa.png){width=2cm}

## Hazırlık

`java -version` komutunu çalıştırın ve ana sürümün 25 olduğunu doğrulayın. Ortamı kurmak için Bölüm 1'e başvurun. Föy için bir çalışma klasörü açın ve her kaynak dosyayı kendi alt klasörüne UTF-8 olarak kaydedin. Örnekler aynı sınıf adlarını farklı amaçlarla kullanabildiğinden tüm kaynakları birlikte derlemeyin. Her programı `java Dosya.java` biçiminde kendi klasöründe çalıştırın. Tahminlerinizi dosya adlarıyla eşleştirirseniz sonraki denemelerde doğru çıktıyla kolayca karşılaştırabilirsiniz.

## Görev 1: Kodu oku, çıktıyı tahmin et

**Temel düzey · 15 dk.**

### A. Aynı nesneye giden iki başvuru

İlk çalıştırmadan önce sekiz çıktı satırı için çağrının yapıldığı ifadeyi ve tanımın hangi sınıfta bulunduğunu yazın. İlk satırda `kisi` ile `hatice` aynı öğrenci nesnesine gider. Son satıra gelmeden önce bu eşitliğin bozulduğu yeri işaretleyin. `rol` okunurken `tanitim` çağrısına benzeyen veya ondan ayrılan hangi seçim yapılır? Aşırı yükleme satırlarında ise iki argümanın çalışma anındaki sınıfından önce, çağrı noktasında görülen türü kaydedin.

<!-- CODE_META
code_id: ch07_cok_bicimlilik_lab_code_001
file: BaglamaDeneyi.java
validation_mode: runnable
language: java
-->
```java
public class BaglamaDeneyi {
    static String raporSinifi(Kisi kisi) {
        return "Genel kişi raporu";
    }

    static String raporSinifi(Ogrenci ogrenci) {
        return "Öğrenci raporu";
    }

    public static void main(String[] args) {
        Ogrenci hatice = new Ogrenci("Hatice");
        Kisi kisi = hatice;
        System.out.println("Örnek metodu: " + kisi.tanitim());
        System.out.println("Alan, kişi türü: " + kisi.rol);
        System.out.println("Alan, öğrenci türü: " + hatice.rol);
        System.out.println("Sınıf metodu, kişi: " + Kisi.raporBasligi());
        System.out.println("Sınıf metodu, öğrenci: " + Ogrenci.raporBasligi());
        System.out.println("Aşırı yükleme, kişi: " + raporSinifi(kisi));
        System.out.println("Aşırı yükleme, öğrenci: " + raporSinifi(hatice));

        kisi = new OgretimUyesi("Elif");
        System.out.println("Yeni alıcı: " + kisi.tanitim());
    }
}

class Kisi {
    private final String ad;
    final String rol = "Kişi";

    Kisi(String ad) {
        this.ad = ad;
    }

    public String tanitim() {
        return ad;
    }

    static String raporBasligi() {
        return "Kişi bilgisi";
    }
}

final class Ogrenci extends Kisi {
    final String rol = "Öğrenci";

    Ogrenci(String ad) {
        super(ad);
    }

    @Override
    public String tanitim() {
        return super.tanitim() + " | öğrenci";
    }

    static String raporBasligi() {
        return "Öğrenci bilgisi";
    }
}

final class OgretimUyesi extends Kisi {
    OgretimUyesi(String ad) {
        super(ad);
    }

    @Override
    public String tanitim() {
        return super.tanitim() + " | öğretim üyesi";
    }
}
```

Programı çalıştırdıktan sonra öğretim üyesi atamasını ilk tanıtımdan önce taşıyın. Ardından son satırda yine aynı nesnenin tanıtılmasını sağlayın. İlk tanıtım değişir mi? `kisi.rol` ve `raporSinifi(kisi)` ifadelerinin sonucunu yeni çalıştırmada tekrar işaretleyin. İki koşunun farkı, hangi satırların alıcının kimliğine bağlı olduğunu çıkarmanıza yardım eder. Karıştırdığınız satırlar için Bölüm 7, Şekil 7.2'deki iki aşamaya dönün.

Ek denemede `Kisi kisi = hatice` atamasıyla `kisi = new OgretimUyesi("Elif")` atamasını ayrı satırlarda izleyin. Hangi başvuruların hâlâ Hatice'yi gösterdiğine karar verin. Yapacağınız tabloda bir sütuna değişkenin bildirimini, ikinci sütuna o anda gösterdiği nesneyi, üçüncüye çağrılan üyeyi yazın. Bir atama başka bir değişkeni değiştirmiş gibi görünüyorsa her değişken için ayrı ok çizin. Özellikle Elif atandıktan sonra `hatice.tanitim()` çağrısını ekleyip sonucun ilk öğrenci satırıyla uyuştuğunu sınayın. Bu denemede referansın değişmesi, daha önce oluşturulmuş öğrencinin alanlarına yazma işlemi değildir. Bu çıkarımı programın iki tanıtım çıktısıyla gerekçelendirin.

### B. Öğrenci, öğretim üyesi ve boş referans

Kart örneğinde öğrencinin bir kez açık dönüşümle, bir kez de koşullu dönüşümle işlendiğini fark edin. Her denemede bir kart, bir ret satırı veya bir hata sınıfı görmeyi bekleyip beklemediğinizi yazın. Koşullu denetime giren üç değer için nesnenin gerçek türünü de hesaba katın. `null` değerini bir öğretim üyesiyle aynı gruba koyup koymadığınızı sonuçtan sonra gerekçelendirin.

<!-- CODE_META
code_id: ch07_cok_bicimlilik_lab_code_002
file: KartIcinTurDenetimi.java
validation_mode: runnable
language: java
-->
```java
public class KartIcinTurDenetimi {
    static void kartYaz(Kisi kisi) {
        if (kisi instanceof Ogrenci ogrenci) {
            System.out.println("Öğrenci kartı: " + ogrenci.getOgrenciNo());
        } else {
            System.out.println("Öğrenci kartı düzenlenmedi.");
        }
    }

    public static void main(String[] args) {
        Kisi kisi = new Ogrenci("20240001");
        Ogrenci ogrenci = (Ogrenci) kisi;
        System.out.println("Açık dönüşüm: " + ogrenci.getOgrenciNo());
        kartYaz(kisi);

        Kisi uye = new OgretimUyesi();
        kartYaz(uye);
        try {
            Ogrenci yanlis = (Ogrenci) uye;
            System.out.println(yanlis.getOgrenciNo());
        } catch (ClassCastException hata) {
            System.out.println("Geçersiz dönüşüm: " + hata.getClass().getSimpleName());
        }
        kartYaz(null);
    }
}

class Kisi {
}

final class Ogrenci extends Kisi {
    private final String ogrenciNo;

    Ogrenci(String ogrenciNo) {
        this.ogrenciNo = ogrenciNo;
    }

    String getOgrenciNo() {
        return ogrenciNo;
    }
}

final class OgretimUyesi extends Kisi {
}
```

Kodu çalıştırdıktan sonra son `kartYaz(null)` çağrısını kaldırıp onun yerine aynı yöntemi bir öğrenciyle çağırın. Kaç satırın değiştiğini sayın. Daha sonra öğretim üyesi için açık dönüşümü koşullu sınamadan ayrı olarak okuyun. Denetim önce yapılmış olsa bile daha sonra aynı öğretim üyesi nesnesine uygulanan açık dönüşümün neden güvenli hâle gelmediğini yazın. Bu denemeyi genel kişi tanıtımıyla karşılaştırın. Tanıtımın her kişi için anlamlı olması, öğrenci kartının ise öğrenci numarası gerektirmesi tasarım seçimini etkiler.

Kart denemesinin bir kopyasında öğretim üyesi ve boş referans için ayrı satır üretmek üzere `kartYaz` metodunu düzenleyin. Başta `kisi == null` koşulunu sınayın, sonra öğrenciye uygun rol denetimini bırakın. Her üç dal için elle yazdığınız beklentiyi gerçek çıktı ile karşılaştırın. Boş istekle öğretim üyesinin aynı ret satırına düşmesi ilk örnekte bir gösterim kararıdır. Dışarıdaki açık dönüşüm satırının davranışını bu gösterim değişikliğinin etkilemediğini ayrıca izleyin. Program bitmeye devam ettiği hâlde `ClassCastException` adının gözlenmesi, istisnanın deneyin içinde yakalandığına işaret eder.

### C. Ücret zinciri ile ortak metot

Üç ders türü için iki ücret sütunu hazırlayın. İlk sütunda tür denetimi zincirinin, ikincide ortak metot çağrısının sonucunu tahmin edin. Staj, bu denemenin yeni türüdür. Hangi yöntemin staj gövdesini seçtiğini, hangi yöntemin yalnızca kendi bildiği dalları değerlendirdiğini işaretleyin. Çıktıdaki tür adını bir eşitlik anahtarı gibi kullanmayın. Bu ad sadece gözleme yardımcı olur.

<!-- CODE_META
code_id: ch07_cok_bicimlilik_lab_code_003
file: TurZinciriKarsilastirma.java
validation_mode: runnable
language: java
-->
```java
public class TurZinciriKarsilastirma {
    static int zincirle(Ders ders) {
        if (ders instanceof LaboratuvarliDers) {
            return 200;
        } else if (ders instanceof SecmeliDers) {
            return 100 * ders.getKredi();
        }
        return 0;
    }

    static int ortakHesapla(Ders ders) {
        return ders.ucretHesapla();
    }

    public static void main(String[] args) {
        Ders[] dersler = {new LaboratuvarliDers(), new SecmeliDers(3), new StajDersi()};
        for (Ders ders : dersler) {
            System.out.println(ders.getClass().getSimpleName() + " | zincir: "
                    + zincirle(ders) + " TL, ders hesabı: " + ortakHesapla(ders) + " TL");
        }
    }
}

class Ders {
    private final int kredi;

    Ders(int kredi) {
        this.kredi = kredi;
    }

    int getKredi() {
        return kredi;
    }

    int ucretHesapla() {
        return 0;
    }
}

final class LaboratuvarliDers extends Ders {
    LaboratuvarliDers() {
        super(2);
    }

    @Override
    int ucretHesapla() {
        return 200;
    }
}

final class SecmeliDers extends Ders {
    SecmeliDers(int kredi) {
        super(kredi);
    }

    @Override
    int ucretHesapla() {
        return 100 * getKredi();
    }
}

final class StajDersi extends Ders {
    StajDersi() {
        super(6);
    }

    @Override
    int ucretHesapla() {
        return 150;
    }
}
```

Çalıştırdıktan sonra geçici bir kopyada `zincirle` metoduna staj dalını ekleyin. Tekrar çalıştırıp ayrışan satırın düzeldiğini doğrulayın. Daha sonra bu dalı kaldırın ve stajın kendi ücretini 175 TL yapın. İki raporun hangi değerleri gösterdiğini karşılaştırın. İki rapor ekranı aynı zinciri kopyalamış olsaydı, yeni ücret politikası geldiğinde kaç yere bakmanız gerektiğini not edin. Kart örneğinde bu kadar geniş bir davranış sözleşmesinin neden gerekli olmadığını bir cümleyle savunun.

Önceki bölümdeki kredi örneğine geri dönüp aynı denetimi bir tasarım kararı olarak da yapın. Bitirme projesinin daha fazla kredi taşıdığını varsayarsanız değişiklik `toplamKredi` döngüsünde mi, yoksa nesnenin kuruluşunda ve sınıf gövdesinde mi olmalıdır? Tahmininizi iki kısa kod işaretiyle açıklayın. Türü kuran noktanın yeni nesnenin adını bilmesi gerekir. Ortak dolaşımın ise aynı işleme cevap veren nesnenin sınıfını ayrıca ayırt etmeye ihtiyacı yoktur. Görev C'deki staj satırıyla bu kararı karşılaştırın. Biri kurumun rapor akışını, diğeri yeni türün kendi davranışını nasıl etkiler?

## Görev 2: Hata ayıklama

**Orta düzey · 20 dk.**

### Belirti

Öğrenci işleri BLM101'i iki kez ekler. İlk ders örneği ile ikinci ders örneği aynı koda sahiptir. Programın doğrudan karşılaştırması eşitlik bildirir, ancak liste ikinci örneğin dışarıda olduğunu söyleyip onu da ekler. Böylece tek ders beklenen yerde iki kayıt görünür. Önce çıktıyı aynen üretin. Kayıt sayısının arttığı satır ile eşitliğin sınandığı yerin farklı kod parçaları olduğunu işaretleyin.

<!-- CODE_META
code_id: ch07_cok_bicimlilik_lab_code_004
file: YanlisEqualsKaydi.java
validation_mode: runnable
language: java
-->
```java
import java.util.ArrayList;

public class YanlisEqualsKaydi {
    public static void main(String[] args) {
        Ders ilk = new Ders("BLM101");
        Ders aday = new Ders("BLM101");
        ArrayList<Ders> kayitListesi = new ArrayList<>();
        kayitListesi.add(ilk);
        System.out.println("Doğrudan karşılaştırma: " + ilk.equals(aday));
        System.out.println("Liste dışında mı: " + !kayitListesi.contains(aday));
        if (!kayitListesi.contains(aday)) {
            kayitListesi.add(aday);
        }
        System.out.println("Kayıt sayısı: " + kayitListesi.size());
    }
}

final class Ders {
    private final String kod;

    Ders(String kod) {
        this.kod = kod;
    }

    public boolean equals(Ders diger) {
        return diger != null && kod.equals(diger.kod);
    }
}
```
<!-- OUTPUT_FOR: ch07_cok_bicimlilik_lab_code_004 -->
```text
Doğrudan karşılaştırma: true
Liste dışında mı: true
Kayıt sayısı: 2
```

### Nereye bakmalı?

1. **Belirtiyi daraltın.** İlk doğrudan çağrı ile listenin arama çağrısını iki satır hâlinde yazın. Hangisi doğrudan bir ders değişkenini argüman olarak alır, hangisi genel eşitlik sözleşmesini kullanır? Henüz sınıfın alanlarını değiştirmeyin.
2. **İmzayı sınayın.** İkinci ders örneğini bir `Object` değişkenine atayıp ilk nesnenin `equals` metoduna bu değişkeni verin. Doğrudan ders argümanıyla yaptığınız çağrıyı da bırakın. İki sonucun neden ayrıştığını bulun. Bölüm 7'deki `YanlisEqualsImzasi.java` denemesini ayrıca derleyerek `@Override` bildiriminin verdiği tanıyı okuyun.
3. **İki metodu aynı koda bağlayın.** Parametreyi `Object` yapın ve gelen değerin doğru türde olup olmadığını denetleyin. Aynı kodlu nesneler için `hashCode()` gövdesini de katalog koduna bağlayın. Farklı bir kod ve `null` ekleyerek her şeyin yanlışlıkla eşit kabul edilmediğini gösterin.

Sonucu bir liste üzerinden iki kez sınayın. İlkinde eşit kodlu ayrı bir nesne, ikincisinde farklı kodlu ayrı bir nesne arayın. Ardından aynı kodu taşıyan nesnelerin karma değerlerinin eşitliğini sınayın, ancak sayıların kendisini yazdırmayın. Liste denetimi doğru görünürken karma sözleşmesi eksik kalabilir. Bu nedenle çözümün sonundaki ek deneyde hem liste hem küme sonuçlarını karşılaştırın. Çözümünüz yalnızca kayıt sayısını 1'e sabitliyorsa farklı kod kontrolü gerçek hatanın giderilmediğini gösterecektir.

İki çağrının çıktısını yan yana yazarken argümanın bildirilen türünü de not edin. Nesnenin kendisini yeniden oluşturmadan yalnızca başvurunun türünü değiştirdiğinizde, gözlenen farkın kod değerinden gelmediğini denetleyebilirsiniz. Böylece aşırı yükleme seçimini eşitliği hesaplayan gövdeden ayırırsınız.

Bir de tanı sırasını kaydedin. Önce yanlış davranışı çalıştırarak görünür hâle getirdiniz. Sonra tek bir çağrının görünen parametre türünü değiştirdiniz. Derleyici deneyi yanlış imzayı bağımsız olarak doğruladı. Son olarak iki metodu aynı katalog alanına bağlayıp baştaki belirtiyi yeniden sınadınız. Bu sırayı korumak, davranış değişikliğinin başka bir düzenlemeden gelmediğini kontrol etmenizi sağlar.

Son olarak bir nesne çiftini iki yönde karşılaştırın ve sonuç işaretlerini yazın. İlk nesne BLM101, ikinci nesne yine BLM101, üçüncü nesne ise BLM204 olsun. Eşitliği değiştirdikten sonra aynı kodlu nesneleri birbirinin yerine kullanan liste sorgusunun sonuçları uyuşmalıdır. Buna karşılık BLM204 sorgusunda sonuç olumsuz olmalıdır. Yanlış imza denemesine geri dönüp `@Override` işaretini eklemenin neden tek başına bir düzeltme olmadığını gözleyin. Derleyici hatası, hangi bildirimin değiştirilmesi gerektiğini gösterir. Tam düzeltme, imzanın ve alan seçiminin birlikte sınanmasını gerektirir.

## Görev 3: Mini uygulama — Dönem sonu not planı

**İleri düzey · 40 dk.**

Dönem sonunda yazılı sınav, proje ve laboratuvar raporu aynı metotla işlenecek. Daha sonra sunum içeren bir plan eklenecek. Her kayıt kendi katkısını hesaplar. Plan, değerlendirme kodunun tekrar etmediğini ve ağırlıkların yüzde 100'e ulaştığını denetler. Her adım için değerleri elle hesaplayın. İki farklı kuralı aynı denemede bozarsanız ilk ret öbür sorunu gizleyebilir.

### Adım 1 — Sınavın katkısını çalıştırın

İskeleti `DonemSonuNotuIskelet.java` dosyasına kaydedip çalıştırın. İlk sınav 78 puan ve yüzde 50 ağırlıkla oluşturulur. Dışarıdaki değişkeni `Degerlendirme` türünde bırakın. Çalıştırdıktan sonra sınav puanını 80 yapıp katkının ne kadar arttığını kontrol edin. Sonraki adımlar için 78 değerini geri koyun.

<!-- CODE_META
code_id: ch07_cok_bicimlilik_lab_code_005
file: DonemSonuNotuIskelet.java
validation_mode: runnable
language: java
-->
```java
public class DonemSonuNotuIskelet {
    public static void main(String[] args) {
        Degerlendirme sinav = new YaziliSinav("SINAV", 78, 50);
        System.out.println(sinav.getKod() + " katkısı: " + sinav.agirlikliPuan());
    }
}

class Degerlendirme {
    private final String kod;
    private final int puan;
    private final int agirlik;

    Degerlendirme(String kod, int puan, int agirlik) {
        if (kod == null || kod.isBlank() || puan < 0 || puan > 100
                || agirlik < 1 || agirlik > 100) {
            throw new IllegalArgumentException("Geçersiz değerlendirme");
        }
        this.kod = kod;
        this.puan = puan;
        this.agirlik = agirlik;
    }

    public final String getKod() {
        return kod;
    }

    public final int getAgirlik() {
        return agirlik;
    }

    protected final int getPuan() {
        return puan;
    }

    public int agirlikliPuan() {
        return puan * agirlik;
    }

    @Override
    public final boolean equals(Object diger) {
        return diger instanceof Degerlendirme kayit && kod.equals(kayit.kod);
    }

    @Override
    public final int hashCode() {
        return kod.hashCode();
    }
}

final class YaziliSinav extends Degerlendirme {
    YaziliSinav(String kod, int puan, int agirlik) {
        super(kod, puan, agirlik);
    }

    @Override
    public int agirlikliPuan() {
        return super.agirlikliPuan();
    }
}
```
<!-- OUTPUT_FOR: ch07_cok_bicimlilik_lab_code_005 -->
```text
SINAV katkısı: 3900
```

**Kendini denetle**

- İlk satır `SINAV katkısı: 3900` olur.
- Puanı 80'e çıkardığınızda katkı 4000 olur. Katkıyı hesaplayıp her adımda 100'e bölüyorsanız sonradan biriktirilen toplam beklenen değerle uyuşmaz.
- Ana metotta `sinav.agirlikliPuan()` çağrısı kullanılır. Puan ile ağırlığın çarpıldığı satırı sınıfın içinde bulun.

### Adım 2 — Proje ve laboratuvar kurallarını ekleyin

`ProjeDegerlendirmesi` zamanında teslimde puana beş ekler ve sonucu 100'le sınırlar. `LaboratuvarRaporu` puandan iki düşer ve sonucu sıfırın altında bırakmaz. Ardından her tür kendi düzeltilmiş sayısını ağırlığıyla çarpar. İlk örnekleri proje için 86 puan ve yüzde 30, rapor için 76 puan ve yüzde 20 ile kurun. Geçici olarak zamanında teslimi kapatın ve projenin katkısının nasıl değiştiğini görün.

**Kendini denetle**

- Zamanında proje 2730, laboratuvar 1480 katkı verir.
- Zamanında bayrağı kaldırılırsa proje katkısı 2580 olur. Bu değişiklik yazılı sınavın ve raporun katkılarını etkilemez.
- Ek puanı ağırlıklı sayıya eklediyseniz 2730 sonucunu alamazsınız. Önce 86'nın 91'e çıktığına, sonra çarpımın yapıldığına bakın.

### Adım 3 — Ortak planı yürütün

Sınavı, projeyi ve raporu bir `Degerlendirme[]` dizisine koyun. `donemPuani` içinde katkıları ve kullanılan ağırlıkları ayrı biriktirin. Ağırlık toplamı tam yüzde 100 olduğunda biriktirilen puanı yalnızca bir kez, `(agirlikliToplam + 50) / 100` ile yuvarlayın. `harfNotu` için 85, 70 ve 55 eşiklerini büyükten küçüğe uygulayın. İlk planın puanıyla harfini aynı satırda yazdırın.

**Kendini denetle**

- İlk planın katkı toplamı 8110, ağırlık toplamı 100'dür.
- Beklenen satır `İlk plan | 81 puan, harf notu BB` olur.
- Ağırlık toplamını tek bir alt türün ağırlığıyla karşılaştırmayın. Döngüde birikimin her kayıt için bir kez arttığını kontrol edin.

### Adım 4 — Sunumlu planı sınayın

`Sunum`, süre aşıldığında ham puandan dört düşer ve sıfırın altına inmez. 92 puan ve yüzde 10 ağırlıkla yeni bir sunum oluşturun. İkinci planda sınavı yüzde 40 yaparak toplam ağırlığı koruyun. Proje ve laboratuvar ağırlıklarını değiştirmeyin. Birinci ve ikinci planı aynı `donemPuani` çağrısıyla çalıştırın. Sonra sunum yerine 80 puanlık kısa sınavın aynı yüzde 10 ağırlığı taşıdığı bir senaryo hazırlayın.

**Kendini denetle**

- Süre aşılmış sunum 880, ikinci planın sınavı 3120 birim katkı verir.
- Beklenen satır `Sunumlu plan | 82 puan, harf notu BB` olur. Yüzde 10 ağırlıklı kısa sınavla ara toplam 8130 ve sonuç 81 olur.
- `donemPuani` gövdesinde yeni tür adı aranmamalıdır. Yeni tür, planın oluşturulduğu giriş noktasında seçilir.

### Adım 5 — İki ret koşulunu ayırın

Plan metodu her değerlendirme kodunu bir kez kabul etsin. Çözümdeki küme kullanımını örnek alarak, aynı kodla ikinci öğe geldiğinde biriktirmeden önce ret üretilmesini sağlayın. İlk denemede proje kodunu tekrar edin ve toplam ağırlığı 100 tutun. İkinci denemede tüm kodları benzersiz yapın ve ağırlıkları toplam 99 olacak şekilde değiştirin. İki denemeden hangisinin hangi sonuç satırını üretmesi gerektiğini baştan yazın.

**Kendini denetle**

- Tekrarlı planda `Plan reddedildi: Yinelenen değerlendirme: PROJE` beklenir.
- Benzersiz kodlarla ağırlık toplamı 99 olduğunda `Toplam ağırlık yüzde 100 olmalı` iletisi beklenir.
- Aynı anda iki koşulu bozduysanız önce kod denetimi çalışabilir. İkinci denemede kodları yeniden kontrol edin.

### Denemeleri kayıt altına alın

Plan değişikliklerinden önce dosyanın çalışan sürümünü bir kopyada saklayın. Sonra her yeni denemede tek bir girdiyi değiştirin. Bir hata bekliyorsanız ilk olarak iletinin hangi denetime ait olduğunu belirtin. Ekranda hem eski başarılı satırlar hem de yeni bir ret satırı varsa, hangi plan çağrısının bunu ürettiğini başlık üzerinden ayırın.

Planın geçerli ve geçersiz koşularını bir tabloya yazın. İlk iki satır geçerli planlara ait olsun. Sonra kısa sınavlı planı ve iki farklı reddi ayrı satırlara ekleyin. Her geçerli plan için girilen ham puanı, türe özgü düzeltmeden sonraki puanı, uygulanan ağırlığı ve katkıyı belirtin. Ret satırlarında hangi denetimin önce çalıştığını ve rapor satırının üretilip üretilmediğini not edin. Bu kayıt, aynı BB harf notunun farklı puanlarla üretilebileceğini de görünür kılar.

Bir sınır denemesi için zamanında teslim edilmiş bir projenin puanını 98 yapın. Yüzde 30 ağırlığı koruyun. Artışın 103'e çıkmaması gerektiğini gözleyin ve 3000 katkıyı elle doğrulayın. İkinci sınırda laboratuvar puanını 1 yapıp eksi katkı oluşmadığını görün. Bu iki denemeyi aynı anda yaparsanız toplam değişimin hangi kuraldan kaynaklandığını ayırmak zorlaşır. Her denemenin sonunda özgün puanı geri koyun. İlk ve sunumlu planın önceki sonuçlara dönmesi hem giriş verilerini hem ortak hesabı kontrol etmenizi sağlar.

Son denemede `planYaz` metodundan önce iki ayrı plan için yalnızca dizileri hazırladığınız satırları işaretleyin. Ağırlık ve tekrar denetiminin hangi metotta çalıştığını ayrı bir işaretle belirtin. Kısa sınav türünü oluşturduğunuz hâlde ortak döngüde bir `instanceof` dalı yazmanız gerekiyorsa, yeni türün `agirlikliPuan()` uygulamasını ve planın üst tip parametresini yeniden okuyun.

**Takılırsanız üç ipucunu sırayla açın.** Her ipucundan sonra yeniden deneyin.

1. Katkıyı plan mı, değerlendirme mi biliyor?
2. Her nesneden kendi katkısını isteyin.
3. Şu parçayı kendi değişken adlarınıza uyarlayın — `toplam += kayit.agirlikliPuan();`

**Çıktı kontrolü.** Kod deposunun tamamını indirdiyseniz föy klasöründe `testler/README.md` yönergelerini izleyin. Denetim seçilmiş çıktı satırlarını karşılaştırır.

**İsteğe bağlı dönem projesi · Hafta 7 — Dinamik kredi hesabı.** Kod deposunda `donem/Hafta07.java` dosyasını çalıştırın. Önceki haftaya göre eklenen kuralı ve bunu sınayan bir girdiyi yazın.

## Ek görevler

**İsteğe bağlı · İleri düzey · görev başına 15–25 dk.** Bu süre ana çalışmaya dahil değildir.

1. **Yeni bir ders türüyle toplamı sınayın.** Bölüm 7'deki stajı sekiz kredilik bir bitirme projesiyle değiştirin. İki dizinin toplamını ve ortak metodun hangi satırına dokunulmadığını yazın.
   İpucu: Türü oluşturduğunuz yer ile krediyi topladığınız yeri ayırın.
2. **Eşitlik yönlerini deneyin.** Aynı kodlu üç nesne ve farklı kodlu bir dördüncü nesne kullanın. Yansıma, simetri, geçişlilik ve tutarlılık için ifadeler yazıp `null` ve farklı türle tamamlayın.
   İpucu: Bir eşit çiftin ters yönünü ve aynı çağrının tekrarını ayrı çalıştırın.
3. **Listeyi kümeyle karşılaştırın.** Eşitlikte aynı kodu kullanan iki nesnenin karma değerlerinin farklı üretildiğini varsayın. Aynı ikinci nesneyi liste aramasında ve küme eklemesinde sınayın.
   İpucu: Çağrıya hangi sözleşme aşamasının katıldığını belirleyin.
4. **Kredi sınırını ayırın.** Bölüm 7'deki kayıt örneğinde ilk üç ders kabul edildikten sonra benzersiz kodlu dördüncü dersi önce 9, ayrı denemede 8 krediyle gönderin. Her kez kredi ve kapasite kararını ayrı açıklayın.
   İpucu: İlk üç kayıttan toplam 10 kredi gelir ve dördüncü hücre boştur.

## Çözümler

### Görev 1

**A.** İlk örnek metodu öğrenciye, son örnek metodu öğretim üyesine gider. Alan okuması referansın bildirilen türüne, sınıf metodu ilgili sınıfa, aşırı yükleme argümanın görünen türüne bağlıdır. Öğretim üyesi ataması öne alınırsa ilk tanıtım satırı değişir, `kisi.rol` ve `raporSinifi(kisi)` aynı sonucu verir.

<!-- OUTPUT_FOR: ch07_cok_bicimlilik_lab_code_001 -->
```text
Örnek metodu: Hatice | öğrenci
Alan, kişi türü: Kişi
Alan, öğrenci türü: Öğrenci
Sınıf metodu, kişi: Kişi bilgisi
Sınıf metodu, öğrenci: Öğrenci bilgisi
Aşırı yükleme, kişi: Genel kişi raporu
Aşırı yükleme, öğrenci: Öğrenci raporu
Yeni alıcı: Elif | öğretim üyesi
```

**B.** Başarılı sınamadan öğrenci başvurusu çıkar. Öğretim üyesi ve boş referans kart alamaz. Öğretim üyesini öğrenciye açıkça dönüştüren ayrı satır çalışma sırasında hata verir.

<!-- OUTPUT_FOR: ch07_cok_bicimlilik_lab_code_002 -->
```text
Açık dönüşüm: 20240001
Öğrenci kartı: 20240001
Öğrenci kartı düzenlenmedi.
Geçersiz dönüşüm: ClassCastException
Öğrenci kartı düzenlenmedi.
```

**C.** İlk iki tür için sonuçlar uyuşur. Staj, zincirde özel dal bulmadığı için orada sıfır verir. Staj nesnesinin örnek metodu ise 150 TL'lik gövdeyi çalıştırır. Kart yazdırma tek bir özel alana ihtiyaç duyar. Ücret döngüsü bütün dersler için geçerli bir davranışı çağırır.

<!-- OUTPUT_FOR: ch07_cok_bicimlilik_lab_code_003 -->
```text
LaboratuvarliDers | zincir: 200 TL, ders hesabı: 200 TL
SecmeliDers | zincir: 300 TL, ders hesabı: 300 TL
StajDersi | zincir: 0 TL, ders hesabı: 150 TL
```

### Görev 2

Liste `equals(Object)` sözleşmesine başvurur. Hatalı programdaki `equals(Ders)` ayrı bir aşırı yüklemedir. Argüman `Object` olarak verildiğinde iki farklı nesne için kalıtılan kimlik karşılaştırması devreye girer. Aşağıdaki sürümde `equals(Object)` ve `hashCode()` aynı katalog koduna dayanır. Böylece liste aramasında ikinci nesne bulunur ve tekrar eklenmez.

<!-- CODE_META
code_id: ch07_cok_bicimlilik_lab_code_006
file: DogruEqualsKaydi.java
validation_mode: runnable
language: java
-->
```java
import java.util.ArrayList;
import java.util.Objects;

public class DogruEqualsKaydi {
    public static void main(String[] args) {
        Ders ilk = new Ders("BLM101");
        Ders aday = new Ders("BLM101");
        ArrayList<Ders> kayitListesi = new ArrayList<>();
        kayitListesi.add(ilk);
        System.out.println("Doğrudan karşılaştırma: " + ilk.equals(aday));
        System.out.println("Liste dışında mı: " + !kayitListesi.contains(aday));
        if (!kayitListesi.contains(aday)) {
            kayitListesi.add(aday);
        }
        System.out.println("Kayıt sayısı: " + kayitListesi.size());
        System.out.println("Farklı kod içeriliyor: " + kayitListesi.contains(new Ders("BLM102")));
        System.out.println("Karma değerleri eşit: " + (ilk.hashCode() == aday.hashCode()));
    }
}

final class Ders {
    private final String kod;

    Ders(String kod) {
        this.kod = Objects.requireNonNull(kod, "Ders kodu gerekli");
    }

    @Override
    public boolean equals(Object diger) {
        return diger instanceof Ders ders && kod.equals(ders.kod);
    }

    @Override
    public int hashCode() {
        return kod.hashCode();
    }
}
```
<!-- OUTPUT_FOR: ch07_cok_bicimlilik_lab_code_006 -->
```text
Doğrudan karşılaştırma: true
Liste dışında mı: false
Kayıt sayısı: 1
Farklı kod içeriliyor: false
Karma değerleri eşit: true
```

### Görev 3

İlk plan `3900 + 2730 + 1480 = 8110` katkı birimi verir. Sunumlu plan `3120 + 2730 + 1480 + 880 = 8210` üretir. Yuvarlama sonunda puanlar 81 ve 82 olur. İki sonuç da BB aralığındadır. Tekrarlı örnekte ikinci PROJE kaydı toplamı etkilemeden reddedilir. Eksik ağırlığı ayrıca sınamak için ilk plandaki sınavı yüzde 49 yapın. Diğer kodlar benzersiz kaldığı için bu kez ağırlık kuralı çalışır.

<!-- CODE_META
code_id: ch07_cok_bicimlilik_lab_code_007
file: DonemSonuNotu.java
validation_mode: runnable
language: java
-->
```java
import java.util.HashSet;

public class DonemSonuNotu {
    static int donemPuani(Degerlendirme[] plan) {
        HashSet<Degerlendirme> gorulenler = new HashSet<>();
        int toplamAgirlik = 0;
        int agirlikliToplam = 0;

        for (Degerlendirme kayit : plan) {
            if (!gorulenler.add(kayit)) {
                throw new IllegalArgumentException("Yinelenen değerlendirme: " + kayit.getKod());
            }
            toplamAgirlik += kayit.getAgirlik();
            agirlikliToplam += kayit.agirlikliPuan();
        }
        if (toplamAgirlik != 100) {
            throw new IllegalArgumentException("Toplam ağırlık yüzde 100 olmalı");
        }
        return (agirlikliToplam + 50) / 100;
    }

    static String harfNotu(int puan) {
        if (puan >= 85) {
            return "AA";
        }
        if (puan >= 70) {
            return "BB";
        }
        if (puan >= 55) {
            return "CC";
        }
        return "FF";
    }

    static void planYaz(String baslik, Degerlendirme[] plan) {
        int puan = donemPuani(plan);
        System.out.println(baslik + " | " + puan + " puan, harf notu " + harfNotu(puan));
    }

    public static void main(String[] args) {
        Degerlendirme proje = new ProjeDegerlendirmesi("PROJE", 86, 30, true);
        Degerlendirme rapor = new LaboratuvarRaporu("LAB", 76, 20);
        Degerlendirme[] ilkPlan = {new YaziliSinav("SINAV", 78, 50), proje, rapor};
        Degerlendirme[] sunumluPlan = {
            new YaziliSinav("SINAV", 78, 40), proje, rapor, new Sunum("SUNUM", 92, 10, true)
        };
        planYaz("İlk plan", ilkPlan);
        planYaz("Sunumlu plan", sunumluPlan);

        Degerlendirme[] tekrarliPlan = {
            new YaziliSinav("SINAV", 78, 50), proje,
            new ProjeDegerlendirmesi("PROJE", 82, 20, false)
        };
        try {
            planYaz("Yinelenen plan", tekrarliPlan);
        } catch (IllegalArgumentException hata) {
            System.out.println("Plan reddedildi: " + hata.getMessage());
        }
    }
}

class Degerlendirme {
    private final String kod;
    private final int puan;
    private final int agirlik;

    Degerlendirme(String kod, int puan, int agirlik) {
        if (kod == null || kod.isBlank() || puan < 0 || puan > 100
                || agirlik < 1 || agirlik > 100) {
            throw new IllegalArgumentException("Geçersiz değerlendirme");
        }
        this.kod = kod;
        this.puan = puan;
        this.agirlik = agirlik;
    }

    public final String getKod() {
        return kod;
    }

    public final int getAgirlik() {
        return agirlik;
    }

    protected final int getPuan() {
        return puan;
    }

    public int agirlikliPuan() {
        return puan * agirlik;
    }

    @Override
    public final boolean equals(Object diger) {
        return diger instanceof Degerlendirme kayit && kod.equals(kayit.kod);
    }

    @Override
    public final int hashCode() {
        return kod.hashCode();
    }
}

final class YaziliSinav extends Degerlendirme {
    YaziliSinav(String kod, int puan, int agirlik) {
        super(kod, puan, agirlik);
    }

    @Override
    public int agirlikliPuan() {
        return super.agirlikliPuan();
    }
}

final class ProjeDegerlendirmesi extends Degerlendirme {
    private final boolean zamaninda;

    ProjeDegerlendirmesi(String kod, int puan, int agirlik, boolean zamaninda) {
        super(kod, puan, agirlik);
        this.zamaninda = zamaninda;
    }

    @Override
    public int agirlikliPuan() {
        int katkiliPuan = zamaninda ? Math.min(100, getPuan() + 5) : getPuan();
        return katkiliPuan * getAgirlik();
    }
}

final class LaboratuvarRaporu extends Degerlendirme {
    LaboratuvarRaporu(String kod, int puan, int agirlik) {
        super(kod, puan, agirlik);
    }

    @Override
    public int agirlikliPuan() {
        return Math.max(0, getPuan() - 2) * getAgirlik();
    }
}

final class Sunum extends Degerlendirme {
    private final boolean suresiAsildi;

    Sunum(String kod, int puan, int agirlik, boolean suresiAsildi) {
        super(kod, puan, agirlik);
        this.suresiAsildi = suresiAsildi;
    }

    @Override
    public int agirlikliPuan() {
        int gecerliPuan = suresiAsildi ? Math.max(0, getPuan() - 4) : getPuan();
        return gecerliPuan * getAgirlik();
    }
}
```
<!-- OUTPUT_FOR: ch07_cok_bicimlilik_lab_code_007 -->
```text
İlk plan | 81 puan, harf notu BB
Sunumlu plan | 82 puan, harf notu BB
Plan reddedildi: Yinelenen değerlendirme: PROJE
```

Başka bir denemede ikinci proje kodunu geçici olarak `PROJE2` yapın. Yüzdeler hâlâ 100 ise tekrar denetiminin çalışmayı durdurmaması gerekir. Bu senaryo, kod denetiminin proje türünün birden fazla kez kullanılmasını önlemek için yazılmadığını gösterir. Aynı türde iki farklı değerlendirme kodu geçerli olabilir. Bir denemede farklı sınıfa aynı PROJE kodunu verirseniz ortak kimlik kuralı nedeniyle ret beklenir. Geçerli planda puanlar tutmadığında önce bu kod değişikliklerinin hangi diziye uygulandığını kontrol edin.

### Ek görevler

İlk toplam 10'da kalır ve ikinci toplam sekiz kredilik proje ile 18 olur. Dördüncü dersin eklenmesinde 10 + 9 = 19 olduğunda kredi tavanı aşılır. 10 + 8 = 18 olduğunda boş olan son hücre kullanılabilir. İki denemeden önce kodun benzersiz ve dizinin bir hücresinin boş olduğunu doğrulayın.

Aşağıdaki ek deney, eşitlik yönlerini ve karma çakışmasını gözlemletir. `Aa` ile `BB` farklı kodlardır ancak aynı karma değerini üretir. `EksikDers`, hatayı tekrarlanabilir kılmak için aynı kodlu iki nesneye farklı karma değerleri verir. Bu sınıfta yapay olarak verilen değer, yalnızca deneyin gözlem noktasıdır. Düzgün uygulamada karma, nesnenin eşitliğinde kullanılan katalog alanından hesaplanır. Liste araması aynı kodu bulurken hatalı küme eklemesi iki nesneyi tutar.

<!-- CODE_META
code_id: ch07_cok_bicimlilik_lab_code_008
file: EsitlikDenetimi.java
validation_mode: runnable
language: java
-->
```java
import java.util.HashSet;
import java.util.List;

public class EsitlikDenetimi {
    public static void main(String[] args) {
        Ders ilk = new Ders("BLM101"), ikinci = new Ders("BLM101");
        Ders ucuncu = new Ders("BLM101"), farkli = new Ders("BLM204");
        System.out.println("Yansıma: " + ilk.equals(ilk));
        System.out.println("Simetri: " + (ilk.equals(ikinci) && ikinci.equals(ilk)));
        System.out.println("Geçişlilik: " + (ilk.equals(ikinci) && ikinci.equals(ucuncu) && ilk.equals(ucuncu)));
        System.out.println("Tekrar: " + ilk.equals(ikinci));
        System.out.println("Farklı kod: " + ilk.equals(farkli));
        System.out.println("Boş referans: " + ilk.equals(null));
        System.out.println("Farklı tür: " + ilk.equals("BLM101"));
        Ders a = new Ders("Aa"), b = new Ders("BB");
        System.out.println("Aynı karma, eşitlik: " + (a.hashCode() == b.hashCode()) + ", " + a.equals(b));
        EksikDers x = new EksikDers("BLM101", 1), y = new EksikDers("BLM101", 2);
        HashSet<EksikDers> kume = new HashSet<>();
        kume.add(x);
        kume.add(y);
        System.out.println("Hatalı politika, listede var: " + List.of(x).contains(y));
        System.out.println("Hatalı politika, küme boyutu: " + kume.size());
    }
}
final class Ders {
    private final String kod;
    Ders(String kod) { this.kod = kod; }
    @Override public boolean equals(Object diger) {
        return diger instanceof Ders ders && kod.equals(ders.kod);
    }
    @Override public int hashCode() { return kod.hashCode(); }
}
final class EksikDers {
    private final String kod;
    private final int sinamaKarmasi;
    EksikDers(String kod, int sinamaKarmasi) {
        this.kod = kod;
        this.sinamaKarmasi = sinamaKarmasi;
    }
    @Override public boolean equals(Object diger) {
        return diger instanceof EksikDers ders && kod.equals(ders.kod);
    }
    @Override public int hashCode() { return sinamaKarmasi; }
}
```
<!-- OUTPUT_FOR: ch07_cok_bicimlilik_lab_code_008 -->
```text
Yansıma: true
Simetri: true
Geçişlilik: true
Tekrar: true
Farklı kod: false
Boş referans: false
Farklı tür: false
Aynı karma, eşitlik: true, false
Hatalı politika, listede var: true
Hatalı politika, küme boyutu: 2
```
