---
title: "Föy 13: Tasarım İlkeleri ve Tasarım Kalıplarına Giriş"
subtitle: "Java ile Nesneye Yönelik Programlama — Laboratuvar Kitabı"
author: "Prof. Dr. İsmail KIRBAŞ"
date: "2027"
lang: tr-TR
documentclass: report
toc: true
toc-depth: 3
numbersections: true
project-alias: java-ile-nesneye-yonelik-programlama-lab
chapter-alias: foy13_tasarim_ilkeleri
chapter_id: foy13_tasarim_ilkeleri
chapter_type: core
automation_profile: academic_technical_book_v1
numbering: auto
qr_policy: none
companion-chapter: ch13_tasarim_ilkeleri
---

# Föy 13: Tasarım İlkeleri ve Tasarım Kalıplarına Giriş

## Bu föyde

Bu isteğe bağlı föy, Bölüm 13'ü okumuş öğrenciler için hazırlanmıştır. Yaklaşık 75–90 dakika ayırın. İlk göreve 20 dakika, hata ayıklamaya 15–20 dakika, mini uygulamaya 40–50 dakika ayırabilirsiniz. Her görevi kendi başınıza deneyin, ardından sonda yer alan çözümle çıktınızı karşılaştırın.

- Farklı hesap yöntemlerinin aynı girdiye verdiği sonuçları tahmin edin.
- Bir kayıt olayı için çağrılan dinleyicileri ve çağrı sıralarını izleyin.
- Başarısız bir başvurunun neden kabul olarak bildirildiğini bulun ve düzeltin.
- Bir not raporunu küçük adımlarla yeniden düzenleyip sınıf ilişkilerini UML ile gösterin.

**Bölüm Kod Deposu:** Bu föydeki Java programlarının ve çözümlerinin tamamına GitHub üzerinden erişebilirsiniz: [javaNYPKodlar — Föy 13](https://github.com/bmdersleri/javaNYPKodlar/tree/main/lab/foy13_tasarim_ilkeleri)

![Kod sayfası QR](assets/foy13_tasarim_ilkeleri_qr_sayfa.png){width=2cm}

## Hazırlık

`java -version` komutuyla JDK 25'i doğrulayın. Başka bir sürüm görürseniz kurulum ve terminal yolu için Bölüm 1'e dönün. Ayrı bir çalışma klasörü açın. Her programı gösterilen dosya adıyla ve UTF-8 olarak kaydedin. Örneğin `java SinavPuaniTahmini.java` komutu yalnızca o dosyayı çalıştırır. Bazı programlarda üst düzey tip adları tekrarlandığı için örnekleri tek tek çalıştırın. UML görevi için kâğıt ve kalem hazırlayın.

## Görev 1: Kodu oku, çıktıyı tahmin et

**Temel düzey · 20 dk.**

Programları çalıştırmadan önce beklediğiniz çıktıyı satır satır yazın. Her satırın yanında sonucun hangi ifadeden geldiğini belirtin. Bir satır hiç yazılmayacaksa hangi noktada akışın durduğunu veya başka kola geçtiğini işaretleyin. İlk turda kaynak dosyaları değiştirmeyin. Çözümlerdeki satırlar başlangıç sürümlerine aittir. Sonra her alt görevdeki ek denemeyi ayrı bir kopyada yapın.

Notlarınızda her örnek için “değişen girdi”, “değişen davranış” ve “aynı kalan çağrı” başlıklı üç sütun kullanabilirsiniz. Bir örnekte hiç girdi değişmemişse o sütunu boş bırakın. Yanlış tahmin yaptığınız satırı silmek yerine yanına nedenini yazın. Örneğin yöntemi doğru bulup satır sırasını karıştırdıysanız, sonucu düzelten bilgi formülde değil `main` içindeki çağrı sırasında bulunur. İlk görevin sonunda bu ayrımı kontrol etmek, ikinci görevde yanlış davranışın nerede başladığını daha hızlı bulmanızı sağlar.

### Üç hesap, aynı iki puan

Vize ve final değerlerini bir kâğıda yazın. Her `NotRaporu` nesnesinin hangi hesap yöntemini aldığını kendi satırında gösterin. Sonucun iki basamakla yazdırıldığını dikkate alarak önce ağırlıklı hesabı, sonra yalnız finali, son olarak eşit ağırlığı hesaplayın. Hesap değerlerini büyükten küçüğe sıralamak yerine ekrana hangi sırayla gönderildiklerine bakın. Bölüm 13, Şekil 13.3 ile karşılaştırıldığında veri değişmiştir. Çağrının gittiği türler ise aynıdır.

Programı çalıştırdıktan sonra ayrı kopyada yalnızca üçüncü çağrıdaki vizeyi 80 yapın. Hangi sonucun değişmesini beklediğinizi yazın. İlk iki rapor, başka bir bağlama verilen argümanı kendiliğinden paylaşmamalıdır. Bu deneme, değişen sonucun bir sınıfın ortak durumundan mı yoksa çağrının kendi girdisinden mi geldiğini kontrol eder.

<!-- CODE_META
code_id: ch13_tasarim_ilkeleri_lab_code_001
file: SinavPuaniTahmini.java
validation_mode: runnable
language: java
-->
```java
import java.util.Locale;

interface NotHesaplama {
    double ortalama(int vize, int finalPuani);
}

final class AgirlikliSinav implements NotHesaplama {
    public double ortalama(int vize, int finalPuani) {
        return 0.4 * vize + 0.6 * finalPuani;
    }
}
final class YalnizFinal implements NotHesaplama {
    public double ortalama(int vize, int finalPuani) { return finalPuani; }
}

final class NotRaporu {
    private final NotHesaplama hesaplama;

    NotRaporu(NotHesaplama hesaplama) { this.hesaplama = hesaplama; }

    double puan(int vize, int finalPuani) { return hesaplama.ortalama(vize, finalPuani); }
}

public class SinavPuaniTahmini {
    public static void main(String[] args) {
        NotRaporu agirlikli = new NotRaporu(new AgirlikliSinav());
        NotRaporu finalRaporu = new NotRaporu(new YalnizFinal());
        NotRaporu esit = new NotRaporu((vize, finalPuani) -> (vize + finalPuani) / 2.0);
        System.out.printf(Locale.ROOT, "%.2f%n", agirlikli.puan(50, 80));
        System.out.printf(Locale.ROOT, "%.2f%n", finalRaporu.puan(50, 80));
        System.out.printf(Locale.ROOT, "%.2f%n", esit.puan(50, 80));
    }
}
```

### Dinleyicileri sırayla izle

Üç dinleyicinin her biri için eklenme sırasını, kullandığı veriyi ve beklenen mesajı ayrı yazın. İlk başvurudan önce toplam kredi henüz sıfırdır. İkinci başvuru yapılmadan önce kabul edilmiş kredi sayısını bulun. İkinci başvuru hangi koşulda döngüye ulaşmadan tamamlanır? Dinleyicilerin davranışları ile ret satırını yazan metodun yerini birbirinden ayırın. Çalıştırdıktan sonra ayrı kopyada ilk iki dinleyicinin eklenme sırasını değiştirin. Hangi satırların yer değiştireceğini ve kabul edilen toplamın değişip değişmeyeceğini yeniden tahmin edin.

<!-- CODE_META
code_id: ch13_tasarim_ilkeleri_lab_code_002
file: UcDinleyici.java
validation_mode: runnable
language: java
-->
```java
import java.util.ArrayList;
import java.util.List;
interface KayitDinleyicisi {
    void kayitDegisti(String kod, int kredi);
}
final class KrediSayaci implements KayitDinleyicisi {
    private int toplam;
    public void kayitDegisti(String kod, int kredi) {
        toplam += kredi;
        System.out.println("Sayaç: " + toplam);
    }
}
public class UcDinleyici {
    private final List<KayitDinleyicisi> dinleyiciler = new ArrayList<>();
    private int toplam;
    void basvur(String kod, int kredi) {
        if (toplam + kredi > 6) {
            System.out.println("Ret: " + kod);
            return;
        }
        toplam += kredi;
        for (KayitDinleyicisi dinleyici : dinleyiciler) {
            dinleyici.kayitDegisti(kod, kredi);
        }
    }
    public static void main(String[] args) {
        UcDinleyici masa = new UcDinleyici();
        masa.dinleyiciler.add((kod, kredi) -> System.out.println("Kabul: " + kod));
        masa.dinleyiciler.add(new KrediSayaci());
        masa.dinleyiciler.add((kod, kredi) -> System.out.println("Özet: " + kod + " | " + kredi));
        masa.basvur("NYP101", 4);
        masa.basvur("NYP103", 5);
    }
}
```

### Fabrikada bilinmeyen tür

Fabrikaya gönderilen ilk argümanla switch etiketlerini karşılaştırın. `try` gövdesinde hangi satıra kadar gelindiğini ve sonraki yazdırmanın hangi yolu izlediğini işaretleyin. Görevdeki hata iletisi fabrika kodunda tanımlanmıştır. Sonucu tahmin ederken iletinin sonuna hangi tür kodunun eklendiğini yazın. Daha sonra deneme kopyasında yalnızca `X` değerini `S` yapın. Elde edilen nesnenin kodunu geçici olarak erişimciden okuyabilirsiniz. Hata yakalama dalının açık kaldığı hâlde çağrılmaması, geçerli girdinin başarılı yola ulaştığını gösterir.

<!-- CODE_META
code_id: ch13_tasarim_ilkeleri_lab_code_003
file: BilinmeyenDers.java
validation_mode: runnable
language: java
-->
```java
sealed interface Ders permits ZorunluDers, SecmeliDers {
    String kod();
    String ad();
    int kredi();
}
record ZorunluDers(String kod, String ad, int kredi) implements Ders {}
record SecmeliDers(String kod, String ad, int kredi, String alan) implements Ders {}

final class DersFabrikasi {
    private DersFabrikasi() {}

    static Ders olustur(String tur, String kod, String ad, int kredi, String alan) {
        return switch (tur) {
            case "Z" -> new ZorunluDers(kod, ad, kredi);
            case "S" -> new SecmeliDers(kod, ad, kredi, alan);
            default -> throw new IllegalArgumentException("Bilinmeyen ders türü: " + tur);
        };
    }
}

public class BilinmeyenDers {
    public static void main(String[] args) {
        try {
            DersFabrikasi.olustur("X", "NYP104", "Tasarım", 4, "Tasarım");
            System.out.println("Ders oluşturuldu.");
        } catch (IllegalArgumentException hata) {
            System.out.println(hata.getMessage());
        }
        System.out.println("Başvuru incelemesi bitti.");
    }
}
```

### Döngüde ulaşılamayan satır

Listenin ilk, ikinci ve üçüncü öğesini sırayla kâğıda yazın. Her çağrıda `puanHesapla()` metodunun bir değer döndürüp döndürmediğini işaretleyin. İstisnanın yakalandığı yerin döngünün içinde mi dışında mı olduğuna bakarak üçüncü nesneye ulaşılıp ulaşılmadığını belirleyin. Ortalama satırının kaynakta yazılmış olması, her yürütmede o satıra gelindiği anlamına gelmez. Programdan sonra Bölüm 13, Şekil 13.4'teki ikinci paneli inceleyin. Kayıt listesinde stajı tutup puan döngüsünün girdisini nasıl değiştirebileceğinizi bir cümleyle yazın.

<!-- CODE_META
code_id: ch13_tasarim_ilkeleri_lab_code_004
file: KesilenDongu.java
validation_mode: runnable
language: java
-->
```java
import java.util.List;

interface Notlandirilabilir {
    int puanHesapla();
}

final class SinavDersi implements Notlandirilabilir {
    public int puanHesapla() { return 80; }
}

final class StajDersi implements Notlandirilabilir {
    public int puanHesapla() { throw new UnsupportedOperationException(); }
}

public class KesilenDongu {
    public static void main(String[] args) {
        List<Notlandirilabilir> dersler = List.of(new SinavDersi(), new StajDersi(), new SinavDersi());
        int toplam = 0;
        try {
            for (Notlandirilabilir ders : dersler) {
                int puan = ders.puanHesapla();
                toplam += puan;
                System.out.println("Puan: " + puan);
            }
            System.out.println("Ortalama: " + toplam / dersler.size());
        } catch (UnsupportedOperationException hata) {
            System.out.println(hata.getClass().getSimpleName());
        }
    }
}
```

## Görev 2: Hata ayıklama

**Orta düzey · 20 dk.**

Kayıt masası, dört kredili Yazılım başvurusunu kabul ediyor. Beş kredili Veri Yapıları başvurusu, altı kredilik sınırı aşacağı için reddediliyor. Yine de ekrandaki mesajlar ikinci dersin önce kabul edildiğini, sonra reddedildiğini söylüyor. Dinleyici sayacı 9 kredi raporlarken kayıt nesnesi 4 kredi tutuyor. Başvuruları ve kredi sınırını olduğu gibi bırakın. Amaç yeni bir kayıt kuralı koymak yerine, dinleyicinin ne zaman çağrıldığını düzeltmektir.

<!-- CODE_META
code_id: ch13_tasarim_ilkeleri_lab_code_005
file: ErkenBildirim.java
validation_mode: runnable
language: java
-->
```java
import java.util.List;

record Ders(String kod, String ad, int kredi) {}
interface KayitDinleyicisi { void kayitDegisti(Ders ders); }

final class DonemKaydi {
    private int toplam;
    boolean dersEkle(Ders ders) {
        if (ders.kredi() > 6 - toplam) { return false; }
        toplam += ders.kredi();
        return true;
    }
    int toplamKredi() { return toplam; }
}
final class KrediSayaci implements KayitDinleyicisi {
    private int toplam;
    public void kayitDegisti(Ders ders) { toplam += ders.kredi(); }
    int toplamKredi() { return toplam; }
}
final class KayitMasasi {
    private final DonemKaydi kayit;
    private final List<KayitDinleyicisi> dinleyiciler;

    KayitMasasi(DonemKaydi kayit, List<KayitDinleyicisi> dinleyiciler) {
        this.kayit = kayit;
        this.dinleyiciler = List.copyOf(dinleyiciler);
    }

    void basvur(Ders ders) {
        bildir(ders);
        if (!kayit.dersEkle(ders)) {
            System.out.println("Ret: " + ders.kod());
            return;
        }
    }

    private void bildir(Ders ders) {
        for (KayitDinleyicisi d : dinleyiciler) { d.kayitDegisti(ders); }
    }
}

public class ErkenBildirim {
    public static void main(String[] args) {
        DonemKaydi kayit = new DonemKaydi();
        KrediSayaci sayac = new KrediSayaci();
        KayitMasasi masa = new KayitMasasi(kayit, List.of(
                ders -> System.out.println("Kabul: " + ders.kod()), sayac));
        masa.basvur(new Ders("NYP101", "Yazılım", 4));
        masa.basvur(new Ders("NYP103", "Veri Yapıları", 5));
        System.out.println("Kayıt kredisi: " + kayit.toplamKredi());
        System.out.println("Sayaç kredisi: " + sayac.toplamKredi());
    }
}
```
<!-- OUTPUT_FOR: ch13_tasarim_ilkeleri_lab_code_005 -->
```text
Kabul: NYP101
Kabul: NYP103
Ret: NYP103
Kayıt kredisi: 4
Sayaç kredisi: 9
```

1. **Birinci ipucu.** Çıktının ilk yanlış satırını işaretleyin. Kayıt kredisi doğruysa, hata listenin hangi dersleri kabul ettiğinde değil, kabul bilgisinin hangi aşamada duyurulduğunda aranmalıdır.
2. **İkinci ipucu.** `basvur` metodunda `bildir` çağrısını ve `dersEkle` çağrısını bulun. Ret koşulu çalıştığında hangi çağrının önceden yapılmış olduğunu kâğıt üzerinde izleyin. İkinci ders için sayaçtaki beş kredinin hangi satırdan geldiğini gösterin.
3. **Üçüncü ipucu.** Kabul bildirimini başarısız yolun dönüşünden sonraya taşıyın. Sayaçtan kredi geri çıkarmak yerine henüz kabul edilmemiş bir ders için dinleyicinin hiç çağrılmadığını kontrol edin.

Düzeltmeden sonra `Kabul: NYP101` ve `Ret: NYP103` satırları birer kez görülmeli. Kayıt ve sayaç kredileri 4 olmalı. Bir de çağrı sırasını deneme kopyasında ters çevirin. Beş kredili ders önce kabul edilir, dört kredili ders daha sonra sınıra takılır. Bu durumda iki toplam da beş olmalıdır. Böylece düzeltmenin yalnız ilk dersin koduna veya kredi değerine bağlı olmadığı görülür. Deneme sonunda başlangıç sırasını yeniden kurun ve çözümle karşılaştırın.

İsterseniz düzeltmeyi bir de hiç kabul olmayan bir girişle sınayın. Çalışma kopyasında sadece `NYP103` satırını gönderin ve kredi sınırını geçici olarak dörde indirin. Kayıt ve sayaç sıfır olmalı, tek başvuru bir ret satırı üretmelidir. Ardından sınırı altıya döndürün. Bu deneme, önceki kabulün yarattığı duruma ihtiyaç olmadan bir ret yolunu izlemeyi sağlar. Geçici sınırı asıl çözümün bir parçası yapmayın. Karşılaştırma çıktısı, başlangıçtaki sınır ve iki dersle üretilir.

Konsol çıktısı düzeldiği hâlde sayaç hâlâ dokuz gösteriyorsa iki dinleyiciye ayrı yollarla bildirim gönderilip gönderilmediğini bulun. `bildir` metoduna gelen çağrı sayısını başvuru sayısıyla değil, kabul sayısıyla karşılaştırın. Bir kabulün iki dinleyiciye ulaşması iki kabul anlamına gelmez. Beklenen, ilk başvuru için bir yayın ve bu yayının içinde ayrı iki çağrıdır.

## Görev 3: Mini uygulama — Not raporunu adım adım ayırmak

**İleri düzey · 45 dk.**

Tek dosyada iki dersin vize ve final puanlarını raporlayan programı hazırlayın. Ardından hesabı, sonuç bildirimini ve yöntem seçimini farklı adımlarda ayırın. Her adımın önceki çıktısını kaydedin. Yalnızca ilgili adım yeni bir satır istiyorsa çıktı karşılaştırmasında o satırı fark olarak kabul edin. Sınıfları ilk adımda topluca eklemeyin. Birlikte yapılan değişiklikler, beklenmedik bir çıktı farkının kaynağını belirsizleştirir.

Kısa bir çalışma çizelgesi tutun. Her adımda hangi tipin eklendiğini, hangi metodun değiştiğini ve beklenen satır farkını yazın. Adım 2'de biçimlendirmeyi erkenden dinleyiciye taşıdıysanız, oluşabilecek bir farkın formül değişikliğinden mi yoksa çıktı başlığından mı kaynaklandığı zor anlaşılır. Bu nedenle önce hesap çağrısını ayırın. Bir sonraki adımda yöntem çokluğu, daha sonra da bildirim çokluğu sınanır. Bir adımı geri almanız gerekirse önce son iyi çıktıyı üreten dosya kopyasına dönün. Aynı iki puan çifti bütün adımlarda karşılaştırma verisi olarak kalır.

### Adım 1 — Başlangıç sonucunu kaydedin

`NotRaporuBaslangic.java` dosyasını doğrudan çalıştırın. `NYP101` için 70 ve 90, `NYP103` için 60 ve 80 girdilerine dokunmayın. Çıktıyı kâğıda olduğu gibi alın. Sonraki adımlar için dosyanın `NotRaporuSon.java` adlı bir kopyasını oluşturun ve public sınıf bildirimini buna göre düzenleyin. Yeni dosyanın çalıştığını gördükten sonra yeniden düzenlemeye başlayın.

<!-- CODE_META
code_id: ch13_tasarim_ilkeleri_lab_code_006
file: NotRaporuBaslangic.java
validation_mode: runnable
language: java
-->
```java
import java.util.Locale;

public class NotRaporuBaslangic {
    static void raporla(String kod, int vize, int finalPuani) {
        double puan = 0.4 * vize + 0.6 * finalPuani;
        System.out.printf(Locale.ROOT, "%s | %.2f%n", kod, puan);
    }

    public static void main(String[] args) {
        raporla("NYP101", 70, 90);
        raporla("NYP103", 60, 80);
    }
}
```
<!-- OUTPUT_FOR: ch13_tasarim_ilkeleri_lab_code_006 -->
```text
NYP101 | 82.00
NYP103 | 72.00
```

**Kendini denetle**

- İlk satır `NYP101 | 82.00`, ikinci satır `NYP103 | 72.00` olmalı.
- Harfler veya ayırıcılar farklı görünüyorsa dosyanın UTF-8 olmasını ve `Locale.ROOT` kullanımını kontrol edin.
- İki dersin kodu ile puan çiftlerini çalıştırmadan önce birbirine bağlamış olun.

### Adım 2 — Hesabı bir stratejiye taşıyın

`NotHesaplama` arayüzünde `double ortalama(int vize, int finalPuani)` metodunu bildirin. `AgirlikliSinav` bu sözleşmeyi gerçekleştirsin ve mevcut ağırlıkları aynen kullansın. Ayrı `NotRaporu` sınıfına, kurucudan verilen stratejiyi tutan `private final` bir alan ekleyin. İlk aşamada raporu ekrana yazan ifade `raporla` içinde kalabilir. Puan formülünü buradan çıkarıp `hesaplama.ortalama(vize, finalPuani)` çağrısından değer alın. `main` bu sınıfı kullanarak önceki iki satırı üretsin.

**Kendini denetle**

- 82.00 ve 72.00 sonuçları aynı sırada kalmalı.
- Formül yalnızca `AgirlikliSinav` içindeki metotta bulunmalı.
- Derleyici sözleşme metodunu işaret ederse dönüş tipini, parametreleri ve `public` erişimini karşılaştırın.

Ağırlıklı sınıfı tek başına çağırarak 70 ve 90 için 82 ürettiğini ayrıca gözleyebilirsiniz. Bunu `main` içinde geçici bir satırla denediyseniz, biçim karşılaştırmasından önce o satırı kaldırın. Önceki programda sonuç bir ders koduyla birlikte yazılıyordu. Geçici tanı satırı ise yalnız sayıyı yazabilir. Sayı aynı görünse bile raporun fazladan satır üretmesi, çıktı korunumu açısından bir farktır.

### Adım 3 — İkinci yöntemi bağlama dokunmadan ekleyin

`YalnizFinal` adında ikinci bir gerçekleştirme ekleyin. `ortalama` metodu bu kez yalnızca final değerini döndürsün. `main` içinde ikinci `NotRaporu` nesnesini kurun ve ilk iki çağrıdan sonra `NYP101` için yeni bir çağrı yapın. `NotRaporu.raporla` içine yöntem adına göre bir koşul eklemeyin. Üçüncü satırın ilk iki satırı değiştirmediğini denetlemek, stratejinin nesne kurulurken seçildiğini anlamayı kolaylaştırır.

**Kendini denetle**

- Önceki iki satır yerinde kalmalı.
- Eklenen tek satır `NYP101 | 90.00` olmalı.
- İki rapor nesnesinin de aynı arayüz tipinde alanı doldurduğunu kontrol edin.

### Adım 4 — Sonucu iki dinleyiciye gönderin

`SinavSonucu` record'unda `String kod` ve `double puan` bileşenlerini taşıyın. `RaporDinleyicisi` arayüzünde bu değeri alan `raporlandi` metodunu bildirin. `NotRaporu` kurucusunda bir `List<RaporDinleyicisi>` alın. `raporla` sonucu bir kez oluştursun ve sırayla listeye iletsin. Birinci dinleyici lambda olarak önceki konsol biçimini kullansın. İkinci dinleyici `RaporSayaci` olup sonucu kaç kez aldığını tutsun. Her iki rapor bağlamına da aynı sayaç nesnesini verin. Üç çağrı tamamlanınca `main` içinde sayacı bir kez yazdırın.

**Kendini denetle**

- İlk üç çıktı satırı önceki adımla aynı olmalı.
- Dördüncü satır `Rapor sayısı: 3` olmalı.
- Sayaç 1 veya 2 gösteriyorsa iki bağlamın aynı sayaç nesnesini kullanıp kullanmadığına bakın.

Dinleyici sırasını gözlemek için ayrı bir kopyada `RaporSayaci.raporlandi` metoduna geçici olarak bir sayaç yazdırması ekleyin. Konsol lambda'sı listede ilk sıradaysa aynı olayın puan satırı önce, geçici sayı satırı sonra görünür. Sırayı değiştirip yeniden deneyin. Toplam çağrı adedi aynı kalır fakat her olay için iki satırın yeri değişir. Son çözümde sayaç dinleyicisi her olayda kendi durumunu günceller ve yalnızca `main` en sonda sayıyı yazar. Gözlem denemesini tamamlayınca geçici yazdırmayı kaldırın.

### Adım 5 — Yöntem seçimini tek noktada toplayın

Bir `NotFabrikasi` sınıfına `static NotHesaplama olustur(String yontem)` metodunu ekleyin. `ağırlıklı` ve `final` seçeneklerinde uygun nesneyi döndürün. Bilinmeyen seçim için açıklayıcı bir `IllegalArgumentException` kurun. `main` içindeki iki doğrudan kurucu çağrısını fabrika çağrılarıyla değiştirin. Böylece `NotRaporu` hangi seçim metninin gönderildiğini bilmez. Deneme kopyasında geçersiz bir yöntem adı için istisnayı çağıran yerde yakalayın. Bu deneme çıktısını aldıktan sonra iki geçerli yöntemle özgün akışı geri yükleyin.

**Kendini denetle**

- Dört çıktı satırı, Adım 4'teki sırayı ve değerleri korumalı.
- Fabrikanın dönüş tipi `NotHesaplama` olmalı.
- Yöntem metinlerinin rapor sınıfında tekrarlanmadığını ve üç hesap çağrısının `main` içinde görülebildiğini doğrulayın.

Yeni bir yöntemi denemek isterseniz ağırlıklı ve final seçeneklerinin yanına kendi çalışma kopyanızda eşit ağırlıklı bir seçenek tanımlayın. `NotHesaplama` arayüzü tek metotlu olduğu için bu dal bir lambda döndürebilir. Sonra yalnız kurulum kodunda yöntemi seçin. Bağlamın ve dinleyicilerin kaynaklarına dokunmadan üçüncü hesap için yeni puanı görebilmelisiniz. Bu denemenin beklenen yan etkisini önceden belirleyin: mevcut bir çağrının yöntemini değiştirirseniz sayaç aynı kalır, yeni bir rapor çağrısı eklerseniz sayaç bir artar. Son çözümdeki iki yöntemle tekrar çalıştırdıktan sonra sonuçları karşılaştırın.

Son kontrolde fabrikayı çağıran iki konumu işaretleyin ve rapor sınıfına dönüp bu iki seçim adını orada arayın. Bir etiketi yazım hatasıyla değiştirince hata oluşuyorsa, bu hatanın rapor yayımlandıktan sonra değil, rapor nesnesi kurulmadan önce göründüğünü doğrulayın. Son olarak iki yöntemden birinin ağırlıkları değişseydi hangi dosya bölümüne bakacağınızı yazın. Sadece başlatma etiketinin değişmesi ile formülün değişmesi aynı işe karşılık gelmez.

**Takılırsanız üç ipucunu sırayla açın.** Her ipucundan sonra yeniden deneyin.

1. Puan kuralı rapor biçimini etkilemeli mi?
2. Hesabı stratejiye, sunumu ayrı metoda verin.
3. Şu parçayı kendi değişken adlarınıza uyarlayın — `double sonuc = strateji.hesapla(notlar);`

**Çıktı kontrolü.** Kod deposunun tamamını indirdiyseniz föy klasöründe `testler/README.md` yönergelerini izleyin. Denetim seçilmiş çıktı satırlarını karşılaştırır.

**İsteğe bağlı dönem projesi · Hafta 13 — Bağımlılıkların ayrılması.** Kod deposunda `donem/Hafta13.java` dosyasını çalıştırın. Önceki haftaya göre eklenen kuralı ve bunu sınayan bir girdiyi yazın.

## Ek görevler

**İsteğe bağlı · İleri düzey · görev başına 15–25 dk.** Bu süre ana çalışmaya dahil değildir.

1. Gözlemci örneğine, her kabulde ders kodunu yazan ikinci bir lambda ekleyin. Kabul ve ret satırlarını önce kâğıtta sıralayıp ardından çıktıyı karşılaştırın.
   **İpucu:** Yeni çağrının yeri, dinleyicinin listedeki yerine bağlıdır.
2. `String kod()`, `int puanHesapla()` ve `String gorunumMetni()` metotlarını taşıyan bir arayüz düşünün. Kayıt, ortalama ve sunum istemcileri için hangi metotların gerçekten gerekli olduğunu bir çizelgeye yazın ve arayüzü buna göre ayırın.
   **İpucu:** Staj türü için puan üretme zorunluluğunu kaldırın.
3. Mini uygulamanın son durumunun UML sınıf diyagramını kâğıda çizin. `NotRaporu` ile sakladığı arayüz tiplerini, gerçekleştirmeleri ve fabrika metodunun kullanım ilişkisini ayrı oklarla işaretleyin.
   **İpucu:** Bölüm 13, Şekil 13.2'deki çizgi ve ok uçlarına bakın.

## Çözümler

### Görev 1

**Üç hesap, aynı iki puan.** Ağırlıklı hesap 50'nin yüzde kırkını ve 80'in yüzde altmışını toplar. Yalnız final değeri 80'dir. Lambda 50 ile 80'i eşit ağırlıklandırır. Ek denemede son çağrıdaki vize 80 olursa yalnızca üçüncü satır `80.00` olur.

<!-- OUTPUT_FOR: ch13_tasarim_ilkeleri_lab_code_001 -->
```text
68.00
80.00
65.00
```

**Dinleyicileri sırayla izle.** İlk başvuruda önce konsol kabulü duyurur, sonra sayaç dört krediyi yazar, son dinleyici kod ve krediyi yan yana yazdırır. İkinci ders, 4 ve 5 toplamı altıdan büyük olduğu için reddedilir. Ek denemede önce sayaç, sonra konsol yazdırır. Kayıt toplamı aynı kalır.

<!-- OUTPUT_FOR: ch13_tasarim_ilkeleri_lab_code_002 -->
```text
Kabul: NYP101
Sayaç: 4
Özet: NYP101 | 4
Ret: NYP103
```

**Fabrikada bilinmeyen tür.** `olustur` geçerli bir türle eşleşmediği için istisna fırlatır. `Ders oluşturuldu.` satırına ulaşılmaz. Yakalama kolundaki bildirimden sonra `try`/ `catch` yapısının dışındaki satır yazılır.

<!-- OUTPUT_FOR: ch13_tasarim_ilkeleri_lab_code_003 -->
```text
Bilinmeyen ders türü: X
Başvuru incelemesi bitti.
```

**Döngüde ulaşılamayan satır.** Döngü ilk puanı yazdırır. Ardından staj nesnesi istisna fırlatınca son sınav nesnesi ziyaret edilmeden yakalama koluna geçilir. Bölümdeki arayüz ayrımı, puan listesine yalnızca gerçekten puan veren nesneleri koyarak bu kırılmayı önler.

<!-- OUTPUT_FOR: ch13_tasarim_ilkeleri_lab_code_004 -->
```text
Puan: 80
UnsupportedOperationException
```

### Görev 2

`DonemKaydi.dersEkle` önce çalışır. Başarısız başvuru ret mesajıyla sonlanır. Başarılı başvuru bildirim döngüsüne ulaşır. Bu düzeltmede kredi sınırı hesabının gövdesi ve sayaç metodu aynı kalır. Hata, sayaç hesabından önceki olay zamanlamasındaydı. Ret çağrısının bir kabul olarak duyurulmasını engellemek, iki ayrı yerde toplamları denkleştirmeye çalışmaktan daha doğrudan bir çözümdür.

<!-- CODE_META
code_id: ch13_tasarim_ilkeleri_lab_code_007
file: ZamanindaBildirim.java
validation_mode: runnable
language: java
-->
```java
import java.util.List;

record Ders(String kod, String ad, int kredi) {}
interface KayitDinleyicisi { void kayitDegisti(Ders ders); }

final class DonemKaydi {
    private int toplam;
    boolean dersEkle(Ders ders) {
        if (ders.kredi() > 6 - toplam) { return false; }
        toplam += ders.kredi();
        return true;
    }
    int toplamKredi() { return toplam; }
}
final class KrediSayaci implements KayitDinleyicisi {
    private int toplam;
    public void kayitDegisti(Ders ders) { toplam += ders.kredi(); }
    int toplamKredi() { return toplam; }
}
final class KayitMasasi {
    private final DonemKaydi kayit;
    private final List<KayitDinleyicisi> dinleyiciler;

    KayitMasasi(DonemKaydi kayit, List<KayitDinleyicisi> dinleyiciler) {
        this.kayit = kayit;
        this.dinleyiciler = List.copyOf(dinleyiciler);
    }

    void basvur(Ders ders) {
        if (!kayit.dersEkle(ders)) {
            System.out.println("Ret: " + ders.kod());
            return;
        }
        bildir(ders);
    }

    private void bildir(Ders ders) {
        for (KayitDinleyicisi d : dinleyiciler) { d.kayitDegisti(ders); }
    }
}

public class ZamanindaBildirim {
    public static void main(String[] args) {
        DonemKaydi kayit = new DonemKaydi();
        KrediSayaci sayac = new KrediSayaci();
        KayitMasasi masa = new KayitMasasi(kayit, List.of(
                ders -> System.out.println("Kabul: " + ders.kod()), sayac));
        masa.basvur(new Ders("NYP101", "Yazılım", 4));
        masa.basvur(new Ders("NYP103", "Veri Yapıları", 5));
        System.out.println("Kayıt kredisi: " + kayit.toplamKredi());
        System.out.println("Sayaç kredisi: " + sayac.toplamKredi());
    }
}
```
<!-- OUTPUT_FOR: ch13_tasarim_ilkeleri_lab_code_007 -->
```text
Kabul: NYP101
Ret: NYP103
Kayıt kredisi: 4
Sayaç kredisi: 4
```

### Görev 3

Program iki stratejiyi de `NotFabrikasi` üzerinden alır. `NotRaporu` her çağrıda tek sonuç oluşturur. İlk dinleyici o sonucu biçimlendirir. İkinci dinleyici ise olay sayısını artırır. Yalnız final yöntemi üçüncü raporda etkin olduğu için ilk iki satır, başlangıç programındaki çıktıyı aynen korur. Sayaç hem ağırlıklı hem de yalnız final bağlamından bildirim alır.

<!-- CODE_META
code_id: ch13_tasarim_ilkeleri_lab_code_008
file: NotRaporuSon.java
validation_mode: runnable
language: java
-->
```java
import java.util.List;
import java.util.Locale;

interface NotHesaplama {
    double ortalama(int vize, int finalPuani);
}

final class AgirlikliSinav implements NotHesaplama {
    public double ortalama(int vize, int finalPuani) {
        return 0.4 * vize + 0.6 * finalPuani;
    }
}
final class YalnizFinal implements NotHesaplama {
    public double ortalama(int vize, int finalPuani) { return finalPuani; }
}

record SinavSonucu(String kod, double puan) {}

interface RaporDinleyicisi {
    void raporlandi(SinavSonucu sonuc);
}

final class RaporSayaci implements RaporDinleyicisi {
    private int adet;
    public void raporlandi(SinavSonucu sonuc) { adet++; }
    int adet() { return adet; }
}

final class NotRaporu {
    private final NotHesaplama hesaplama;
    private final List<RaporDinleyicisi> dinleyiciler;

    NotRaporu(NotHesaplama hesaplama, List<RaporDinleyicisi> dinleyiciler) {
        this.hesaplama = hesaplama;
        this.dinleyiciler = List.copyOf(dinleyiciler);
    }

    void raporla(String kod, int vize, int finalPuani) {
        SinavSonucu sonuc = new SinavSonucu(kod, hesaplama.ortalama(vize, finalPuani));
        for (RaporDinleyicisi d : dinleyiciler) { d.raporlandi(sonuc); }
    }
}

final class NotFabrikasi {
    static NotHesaplama olustur(String yontem) {
        return switch (yontem) {
            case "ağırlıklı" -> new AgirlikliSinav();
            case "final" -> new YalnizFinal();
            default -> throw new IllegalArgumentException("Bilinmeyen yöntem: " + yontem);
        };
    }
}

public class NotRaporuSon {
    public static void main(String[] args) {
        RaporSayaci sayac = new RaporSayaci();
        List<RaporDinleyicisi> dinleyiciler = List.of(
                sonuc -> System.out.printf(Locale.ROOT, "%s | %.2f%n", sonuc.kod(), sonuc.puan()),
                sayac);
        NotRaporu agirlikli = new NotRaporu(NotFabrikasi.olustur("ağırlıklı"), dinleyiciler);
        NotRaporu finalRaporu = new NotRaporu(NotFabrikasi.olustur("final"), dinleyiciler);
        agirlikli.raporla("NYP101", 70, 90);
        agirlikli.raporla("NYP103", 60, 80);
        finalRaporu.raporla("NYP101", 70, 90);
        System.out.println("Rapor sayısı: " + sayac.adet());
    }
}
```
<!-- OUTPUT_FOR: ch13_tasarim_ilkeleri_lab_code_008 -->
```text
NYP101 | 82.00
NYP103 | 72.00
NYP101 | 90.00
Rapor sayısı: 3
```

Çıktınızda üç puan satırı doğru, sayaç satırı yanlışsa yöntemi yeniden hesaplamadan önce kurulum koduna dönün. İki bağlama ayrı `RaporSayaci` nesneleri vermek, her sayacın yalnız kendi bağlamındaki çağrıları görmesine neden olur. Tersine sayaç doğru ama bir puan yanlışsa önce fabrikada yöntem etiketinin hangi sınıfa bağlandığına bakın. Ardından ilgili formülü bir kâğıtta hesaplayarak dinleyicinin aldığı puan değerini kontrol edin. Çıktıdaki bu iki tür farkın farklı sınıflara işaret edebilmesi, yeniden düzenlenen kodun gözlenebilir sonuçlarından biridir.

Bir karşılaştırma tablosu hazırladıysanız ilk üç adımın beklenen farkları şöyle okunur. İlk refaktörde iki satır aynı kalır. İkinci yöntemin eklendiği adımda üçüncü puan satırı gelir. Dinleyiciler eklendiğinde yalnızca sayaç özeti ilave edilir. Son adımda aynı yöntemler bu kez fabrikadan alındığı için satır sayısı veya sayılar değişmez. Liste değişmeden yalnız nesneleri kurduğunuz yer değiştiyse, bu son karşılaştırmada ekrana bakarak bir fark bulmamanız beklenir.

### Ek görevler

Yeni bir dinleyicinin yeri listeye eklenme sırasını izler. Üçüncü sıraya eklenmişse kabul için o sırada çağrılır, ret durumunda çağrılmaz. Aynı dinleyiciyi iki kez eklemek iki ayrı çağrı üretir. Bu denemede yeni davranışın yalnız bir kez eklendiğini önce listeyi kuran satırlardan, sonra kabul çıktısından kontrol edin.

Kayıt istemcisi yalnız `kod()` metodunu isteyen bir arayüzle, ortalama istemcisi yalnız `puanHesapla()` metodunu isteyen bir arayüzle çalışabilir. Sunum için `gorunumMetni()` ayrı bir sözleşme yapılabilir. Sınav türü birden çok sözleşmeyi karşılayabilir, staj türü kod ve görünüm sağlayabilir. Bu durumda puan vermek zorunda kalmaz. Bir istemci her iki işi gerçekten yapıyorsa iki arayüzü birlikte kullanabilir.

| Kutu | Alanlar ve metotlar | İlişki ve yön |
|---|---|---|
| `NotRaporu` | `- hesaplama: NotHesaplama`, `- dinleyiciler: List<RaporDinleyicisi>`, `~ raporla(kod: String, vize: int, finalPuani: int): void` | `NotHesaplama` ve `RaporDinleyicisi` tiplerine ilişki, `SinavSonucu` tipine oluşturma bağımlılığı |
| `«interface» NotHesaplama` | `+ ortalama(vize: int, finalPuani: int): double` | `AgirlikliSinav` ve `YalnizFinal` kutularından gelen gerçekleştirme okları |
| `AgirlikliSinav` ve `YalnizFinal` | Her iki kutuda `+ ortalama(vize: int, finalPuani: int): double` | Her kutudan `NotHesaplama` hedefine gerçekleştirme |
| `«interface» RaporDinleyicisi` | `+ raporlandi(sonuc: SinavSonucu): void` | `SinavSonucu` tipine parametre bağımlılığı |
| `RaporSayaci` | `- adet: int`, `+ raporlandi(sonuc: SinavSonucu): void`, `~ adet(): int` | `RaporDinleyicisi` hedefine gerçekleştirme |
| `SinavSonucu` | `- kod: String`, `- puan: double`, `+ kod(): String`, `+ puan(): double` | Sonucu taşıyan değer tipi |
| `NotFabrikasi` | `~ olustur(yontem: String): NotHesaplama` statik | İki somut stratejiye oluşturma bağımlılığı, arayüze dönüş tipi bağımlılığı |

Kâğıttaki çizimi denetlemek için `NotRaporu` kutusundan başlayın. Kutunun `AgirlikliSinav` ya da `YalnizFinal` adını bir alan olarak içermediğine bakın. Somut stratejileri oluşturan oklar fabrika kutusundan çıkar. Dinleyici listesi ve strateji alanı ise `NotRaporu` içinde saklandığı için yapısal ilişkiyi gösterir. Lambda için ayrı bir sınıf kutusu çizmek gerekmez. Kurucu çağrısında arayüze uygun bir davranış verilmiş olması, bu tasarımın anlaşılması için yeterlidir.
