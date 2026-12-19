---
title: "Föy 9: İstisna Yönetimi"
subtitle: "Java ile Nesneye Yönelik Programlama — Laboratuvar Kitabı"
author: "Prof. Dr. İsmail KIRBAŞ"
date: "2027"
lang: tr-TR
documentclass: report
toc: true
toc-depth: 3
numbersections: true
project-alias: java-ile-nesneye-yonelik-programlama-lab
chapter-alias: foy09_istisna
chapter_id: foy09_istisna
chapter_type: core
automation_profile: academic_technical_book_v1
numbering: auto
qr_policy: none
companion-chapter: ch09_istisna
---

# Föy 9: İstisna Yönetimi

## Bu föyde

Ön koşul Bölüm 9'u okumaktır. Bu föy isteğe bağlıdır ve yaklaşık 75–90 dakika sürer. İlk göreve 20, hata ayıklamaya 15–20, not aktarımına yaklaşık 40 dakika ayırabilirsiniz. Görevleri tek başınıza deneyin ve çözümleri sonda açarak kendi çıktınızla karşılaştırın.

- Çağrı yığınında hangi deyimlerin atlandığını ve hangi işleyicinin çalıştığını izleyin.
- Sessizce sıfır döndüren bir ayrıştırıcıyı, satır numarası ve hata nedeni taşıyan bir çözümle düzeltin.
- Satır satır doğrulama yapan bellek içi not aktarımını oluşturun.
- Kaynak kapanış sırasını, asıl ve bastırılmış istisnaları ayrı ayrı gözleyin.

**Bölüm Kod Deposu:** Bu föydeki Java programlarının ve çözümlerinin tamamına GitHub üzerinden erişebilirsiniz: [javaNYPKodlar — Föy 9](https://github.com/bmdersleri/javaNYPKodlar/tree/main/lab/foy09_istisna)

![Kod sayfası QR](assets/foy09_istisna_qr_sayfa.png){width=2cm}

## Hazırlık

Terminalde `java -version` ile JDK 25'i doğrulayın. Sürüm veya yol ayarı için Bölüm 1'e dönün. Bir çalışma klasörü açın. Her programı gösterilen dosya adıyla ve UTF-8 olarak kaydedin. Örneğin `java YayilimTahmini.java` o dosyayı tek başına çalıştırır. Ayrı örneklerde aynı sınıf adları bulunabildiğinden dosyaları tek tek başlatın. Girdiler kodda tanımlı olduğundan konsoldan veri girmeniz veya bir veri dosyası hazırlamanız gerekmez.

## Görev 1: Kodu oku, çıktıyı tahmin et

**Temel düzey · 20 dk.**

Önce her çıktı satırını kâğıda yazın ve yanına satırı üreten metodu ekleyin. Yazılmayacağını düşündüğünüz bir başarı iletisini de ayrı işaretleyin. Kodu çalıştırdıktan sonra ilk farkı bulun. Bir sayı yanlışsa hesap ifadesini, satır eksikse çağrı akışını, iki satırın yeri değişmişse kapanış ya da yakalama sırasını yeniden okuyun. Çözümlerdeki metin, örneklerin ilk hâline aittir. İlave denemeleri ayrı bir kopyada yapın.

Her örnekte programın önceki bir çalıştırmasından kalan sonucu tahmin olarak kullanmamak için önce verileri yeniden okuyun. Deneme tablonuzda “çağrı başladı”, “değer döndü” ve “hata yakalandı” gibi kısa işaretler kullanabilirsiniz. Özellikle çağrı tamamlanmadan istisna oluştuğunda o çağrının dönüş değerini aramayın. Normal yol ile hata yolunun hangi noktada yeniden bir araya geldiğini yazmanız, görünürde aynı çıktı üreten alternatif akışları ayırt etmeye yardım eder.

### Ret değeriyle yanlış toplam

Eski özel dönüş değeri sorusundaki yinelenen `BLM101` başvurusunu inceleyin. İlk satırda başarı sayısı yerine hangi değerin döndüğünü yazın. İkinci satırda bu değerin başka bir masanın üç dersine eklenmesinin sonucunu tahmin edin. Ekranda bir sayı görülmesinin neden başvurunun kabul edildiğini göstermediğini bir cümleyle açıklayın.

Ana bölümdeki `EskiDonemKaydi.dersBul` için ayrı bir karar tablosu hazırlayın. Bir sütuna arama sonucu bulunan nesneyi, ötekine `null` durumunu yazın. Kredinin ne zaman okunabileceğini ve yokluk denetiminin hangi satırdan önce yapılması gerektiğini belirtin. Bu ikinci işlem, negatif ret sayısını test etmekle aynı değildir. Biri bir sayının sözleşme anlamıyla, diğeri bir nesne başvurusunun bulunmasıyla ilgilidir.

<!-- CODE_META
code_id: ch09_istisna_lab_code_001
file: DonusDegeriTahmini.java
validation_mode: runnable
language: java
-->
```java
public class DonusDegeriTahmini {
    static int dersEkle(String kod) { return "BLM101".equals(kod) ? -2 : 1; }
    public static void main(String[] args) {
        int sonuc = dersEkle("BLM101");
        System.out.println(sonuc);
        System.out.println(3 + sonuc);
    }
}
```

### Üç çerçevede yeniden fırlatma

Bölüm 9, Şekil 9.1'deki üç çağrıyı içten dışa yazın. Bu sürüm orta katmana bir `catch` ekler. Önce hangi satırın orta işleyiciden geldiğini bulun. Aynı nesne yeniden fırlatıldıktan sonra en dıştaki işleyicinin yine çalışıp çalışmayacağını ve aradaki başarı satırlarının durumunu tahmin edin. Ekranda hem ara tanı hem dış tanı görmek iki ayrı istisna nesnesinin oluşturulduğu anlamına gelmez.

Deneme kopyasında yalnız `throw hata;` satırını çıkarın. Ortadaki işleyici normal bittiğinde, daha önce atlanan hangi iletilerin çalışacağını kâğıtta gösterin. Bu yeni çıktıda “başarı” yazıyorsa, problemin düzeldiğine ilişkin kanıtın nereden geleceğini tartışın. Ardından yeniden fırlatma satırını geri yükleyin.

<!-- CODE_META
code_id: ch09_istisna_lab_code_002
file: YayilimTahmini.java
validation_mode: runnable
language: java
-->
```java
public class YayilimTahmini {
    public static void main(String[] args) {
        try {
            KayitMasasi.basvuruIsle();
            System.out.println("Başvuru sonucu yazıldı.");
        } catch (IllegalStateException hata) {
            System.out.println("Dış işleyici: " + hata.getMessage());
        }
        System.out.println("Sonraki başvuruya hazır.");
    }
}

final class KayitMasasi {
    static void basvuruIsle() {
        System.out.println("Başvuru alındı.");
        try {
            new DonemKaydi().dersEkle();
        } catch (IllegalStateException hata) {
            System.out.println("Ara işleyici: " + hata.getClass().getSimpleName());
            throw hata;
        }
        System.out.println("Başvuru başarıyla tamamlandı.");
    }
}

final class DonemKaydi {
    void dersEkle() {
        System.out.println("Kontenjan denetleniyor.");
        throw new IllegalStateException("Örnek kayıt oturumu dolu");
    }
}
```

### İki yakalayıcı ve ortak kapanış

İlk deneme sayı biçimini, ikincisi boş argümanı, üçüncüsü geçerli bir sayıyı kullanır. Her çağrı için hangi `catch` bloğunun çalıştığını ayrı yazın. `finally` satırının üç denemede de bulunup bulunmadığını kontrol edin. İkinci çağrıdan sonra üçüncü çağrıya geçiliyorsa bunun nedeni önceki okuyucunun hatayı karşılayıp normal tamamlanmasıdır. Başarılı üçüncü çağrı için önce yazılan krediyle ardından gelen genel kapanış satırını birbirine karıştırmayın.

Ek denemede iki `catch` bloğunun yerini ayrı kopyada değiştirin. Derleyicinin hangi türü erişilemez gördüğünü Bölüm 9'daki derleme örneğiyle karşılaştırın. İkinci bir denemede iki türü çoklu yakalamada yazmayı düşünün. Bunların üst-alt ilişkisini çizmeden, bir cümleyle neden aynı alternatif kümesine giremeyeceğini belirtin.

<!-- CODE_META
code_id: ch09_istisna_lab_code_003
file: OzelYakalayici.java
validation_mode: runnable
language: java
-->
```java
public class OzelYakalayici {
    static void oku(String metin) {
        try {
            if (metin.isEmpty()) { throw new IllegalArgumentException("Metin boş"); }
            System.out.println("Kredi: " + Integer.parseInt(metin));
        } catch (NumberFormatException hata) {
            System.out.println("Sayı biçimi: " + hata.getClass().getSimpleName());
        } catch (IllegalArgumentException hata) {
            System.out.println("Argüman: " + hata.getMessage());
        } finally {
            System.out.println("Deneme tamamlandı.");
        }
    }
    public static void main(String[] args) {
        oku("üç");
        oku("");
        oku("4");
    }
}
```

### İlk kurulan kaynak en son kapanır

`KapanisTahmini`, ana bölümdeki oturuma göre bildirim sırasını ters çevirir. Önce `Rapor`, sonra `Kayıt` kurulur. Gövde hata verdiğinde kullanım satırlarından sonra hangi kapanış iletisinin çıkacağını yazın. Kapanış hatası çıkaran kaynak, bu sürümde ilk bildirilen kaynaktır. Asıl istisnanın hangi mesajı taşıdığını ve bastırılmış dizide ne kalacağını ayrı kaydedin. Son olarak kaynakların yalnızca adlarının değişmesini ve gerçek bildirim sırasının değişmesini birbirinden ayırın. Kapanış düzenini belirleyen kaynak adları değil, kurulum sırasıdır.

<!-- CODE_META
code_id: ch09_istisna_lab_code_004
file: KapanisTahmini.java
validation_mode: runnable
language: java
-->
```java
public class KapanisTahmini {
    static void dene(String baslik, boolean govdeHatasi, boolean kapanisHatasi) {
        System.out.println(baslik);
        try (KayitOturumu rapor = new KayitOturumu("Rapor", kapanisHatasi);
             KayitOturumu kayit = new KayitOturumu("Kayıt", false)) {
            kayit.kontrolEt();
            rapor.kontrolEt();
            if (govdeHatasi) {
                throw new IllegalStateException("Kayıt gövdesi başarısız");
            }
            System.out.println("Gövde tamamlandı.");
        } catch (IllegalStateException hata) {
            System.out.println("Asıl: " + hata.getClass().getSimpleName() + " — " + hata.getMessage());
            for (Throwable ikincil : hata.getSuppressed()) {
                System.out.println("Bastırılmış: " + ikincil.getClass().getSimpleName()
                        + " — " + ikincil.getMessage());
            }
        }
    }

    public static void main(String[] args) {
        dene("Gövde ve kapanış hatası", true, true);
    }
}

final class KayitOturumu implements AutoCloseable {
    private final String ad;
    private final boolean kapanisHatasi;

    KayitOturumu(String ad, boolean kapanisHatasi) {
        this.ad = ad;
        this.kapanisHatasi = kapanisHatasi;
        System.out.println("Açıldı: " + ad);
    }

    void kontrolEt() {
        System.out.println("Kullanımda: " + ad);
    }

    @Override
    public void close() {
        System.out.println("Kapatılıyor: " + ad);
        if (kapanisHatasi) {
            throw new IllegalStateException("Kapanış başarısız: " + ad);
        }
    }
}
```

## Görev 2: Hata ayıklama

**Orta düzey · 20 dk.**

Danışman raporu “4, üç, 2” biçiminde üç ayrı girdi alır. İkinci girdi bir sayı olmadığı için satır reddedilmelidir. Program toplam krediyi altı yazıyor, ancak kabul edilen satır sayısı üç görünüyor. İki geçerli sayının toplamı zaten altıdır. Bu nedenle doğru toplam tek başına doğru kabul sayısını göstermez. Önce programı olduğu gibi çalıştırın ve yanlış sayının ilk ne zaman arttığını kâğıtta izleyin.

<!-- CODE_META
code_id: ch09_istisna_lab_code_005
file: SessizKrediHatasi.java
validation_mode: runnable
language: java
-->
```java
public class SessizKrediHatasi {
    static int krediOku(String metin) {
        try {
            return Integer.parseInt(metin);
        } catch (Exception hata) {
        }
        return 0;
    }

    public static void main(String[] args) {
        int toplam = 0;
        int islenen = 0;
        for (String metin : new String[] {"4", "üç", "2"}) {
            toplam += krediOku(metin);
            islenen++;
        }
        System.out.println("Kabul edilen satır: " + islenen);
        System.out.println("Kredi toplamı: " + toplam);
    }
}
```
<!-- OUTPUT_FOR: ch09_istisna_lab_code_005 -->
```text
Kabul edilen satır: 3
Kredi toplamı: 6
```

1. **Birinci ipucu.** İkinci girişten sonra `krediOku` çağrısının dışarı ne verdiğini bulun. Ana döngü bu dönüşün bir kabul mü bir ret mi olduğunu hangi satırda sınayabiliyor, buna bakın.
2. **İkinci ipucu.** `Integer.parseInt`, “üç” metninde `NumberFormatException` oluşturur. Yardımcıda yakalanan geniş tür ile gerçekten oluşan türü ayırın. Boş `catch` bloğunu izleyen sıfır, çağıran için geçerli bir sayı gibi görünür.
3. **Üçüncü ipucu.** Dar yakalayıcıdan satır numarası ve neden taşıyan `GecersizKrediException` fırlatın. Döngü yalnız geçerli durumda toplamı ve sayaç değerini değiştirsin. Ret için bağlam ile neden türünü yazdırıp bir sonraki satıra geçin.

Düzeltmede yalnızca ikinci satır reddedilmelidir. Geçerli ilk ve üçüncü satırlar, toplama yine dört ve iki katkı verir. Sonuç iki kabul ve altı kredisidir. Yakalanan özgün nedenin türünü okumak, dış iletiyi üretmek için JDK'nin metnine güvenmeyi gerektirmez. Çözüme bakmadan önce ikinci girdi ile üçüncü girdinin ikisinin de neden toplamın ve kabul sayısının aynı kısmına etki etmediğini yazın.

Düzeltmeden sonra ayrı bir kopyada `"4,5"` girdisiyle ek bir deneme yapın. Nokta veya virgül düzeltmesi eklemeyin, çünkü alan sözleşmesi tamsayı bekler. Dış iletide bir satır numarası ve içte `NumberFormatException` kalmasını sağlayın. Ardından geçerli dizge `"0"` için ayrı bir deneme yapın. Bu özgün alıştırma ayrıştırma seviyesinde sıfırı kabul eder. Kredi için ayrıca bir aralık kuralı istenirse o kuralın sayı okuma hatasından ayrı bir tanı vermesi gerekir.

Hatanın hangi düzeyde ele alındığını görmek için ayrı kopyada tüm döngüyü tek bir `try` içine almayı düşünün. Yakalama döngünün dışında kalırsa ikinci girdi ret yoluna girince üçüncü girdi işlenmez. Aynı üç girdiyle iki çözümü karşılaştırdığınızda, ikisinin de hatayı bildirmesi yeterli değildir. Bu raporun amacı geçerli satırları korumak olduğu için belli bir satır reddedildiğinde döngünün devam etmesi de bir sınama sonucudur. Bu ilkeyi mini uygulamanın ret sınırına aktarın.

## Görev 3: Mini uygulama — Bellekteki not dökümünü kabul etmek

**İleri düzey · 40 dk.**

Bir bölüm sekreterliği `ogrenciNo;dersKodu;puan` biçimindeki satırları alıyor. Dizinin tamamını işlemden kaldırmadan tek tek hatalı satırları reddeden bir uygulama kurun. Bölüm 9'daki neden zinciriyle ilgili örneğe dönüp kullanıcıya gösterilen bilgi ile tanı için saklanan nedeni ayrı planlayın. Başlangıç iskeletini ayrı kaydedin. İlerleyen adımlarda aynı üç alanı kullanacaksınız. Tam sürümde altı girdi vardır ve kapanıştan sonra yalnız kabul edilen notlar görünür.

Adımları izlerken her başarısızlık için bir satır numarası, bir alan adı ve varsa alt neden yazın. Örneğin “puan” alanı hiç bulunmayabilir, boş olabilir veya sayıya dönüşüp aralık dışında kalabilir. Bu üç durumun hangi kontrolle ortaya çıktığını baştan ayırmak, formülü veya sayaçları gereksiz yere değiştirmenizi önler. Altı satırlık örneği bir defada yazmak yerine önce iki sağlam ve bir hatalı satırla döngüyü kurabilirsiniz. Sonraki adımda özgün altı satırı geri koyduğunuzda çalışma tablonuzu gerçek çıktıyla karşılaştırın.

### Adım 1 — Üç alanı ayırın

Başlangıç iskeletini `NotDokumuBaslangic.java` olarak kaydedip çalıştırın. Sonraki eklemeler için dosyanın bir kopyasını `NotDokumuAktarimi.java` adıyla oluşturup public sınıf adını değiştirin. İlk aşamada amaç alanların sayısını gözlemlemektir. Geçerli iki satırın ve eksik bir satırın kaç alan taşıdığını not edin. Ek kopyada son alanı boş bir metin yazıp onun dizi uzunluğunu karşılaştırın. Sonra özgün girdi listesine dönün.

<!-- CODE_META
code_id: ch09_istisna_lab_code_006
file: NotDokumuBaslangic.java
validation_mode: runnable
language: java
-->
```java
public class NotDokumuBaslangic {
    public static void main(String[] args) {
        String[] satirlar = {"20240001;BLM101;84", "20240002;BLM101", "20240006;BLM204;0"};
        for (String metin : satirlar) {
            String[] alanlar = metin.split(";", -1);
            System.out.println(metin + " | " + alanlar.length + " alan");
        }
    }
}
```
<!-- OUTPUT_FOR: ch09_istisna_lab_code_006 -->
```text
20240001;BLM101;84 | 3 alan
20240002;BLM101 | 2 alan
20240006;BLM204;0 | 3 alan
```

**Kendini denetle**

- İlk satır `20240001;BLM101;84 | 3 alan` olmalı.
- İkinci satır `20240002;BLM101 | 2 alan` olmalı.
- Sondaki ayırıcıdan sonra boş alanı korumak için `split(";", -1)` kullanıldığını kontrol edin.

### Adım 2 — Kimlik ve katalog denetimlerini ekleyin

`satirOku(String metin, int satir)` adlı bir yardımcı kurun. Üç alan yoksa satır numarası taşıyan `GecersizNotSatiriException` fırlatın. Öğrenci numarasını ve ders kodunu dış boşluklardan arındırın. Numarada sekiz rakam, katalogda yalnız `BLM101` ve `BLM204` kabul edilir. İlk başarısız denetimin hangi tanıyı ürettiğini kâğıda yazın. Örneğin hem ders kodu bilinmiyor hem puan eksikse denetim sırası raporda görünecek ilk sorunu belirler.

**Kendini denetle**

- `20240002;BLM101` için `Üç alan bekleniyor` iletisi oluşmalı.
- `20240005;MAT999;90` için bilinmeyen ders kodu görünmeli.
- Dış boşluklar alındıktan sonra kimliğin uzunluğu ve rakamlardan oluşması birlikte sınanmalı.

### Adım 3 — Puanı doğrulayın ve nedeni taşıyın

Puanı `Integer.parseInt` ile okuyun. Sayıya çevrilemeyen girdiyi `GecersizNotSatiriException` içine sarın. Üst kurucuya ileti ve önceki istisna birlikte gitmeli. Puan okunduktan sonra 0 ile 100 arasındaysa `NotKaydi` kurun. Başarı nesnesi, alanların tamamı doğrulanmadan oluşturulmamalıdır. Aralık dışındaki bir sayının biçimi geçerli olduğu için o rette ayrıştırıcı nedeni bulunmaz.

**Kendini denetle**

- `seksen` için tanı, puanın tamsayı olması gerektiğini söylemeli ve nedeni `NumberFormatException` olmalı.
- `101` aynı neden zincirini oluşturmamalı. Puan aralık kontrolü tarafından reddedilmeli.
- `0` geçerli kayıtta aynen kalmalı. Bu sıfır, Görev 2'deki sessiz varsayılan değerle karıştırılmamalı.

Aralık kuralının iki sınırını ayrı düşünün. `0` ve `100` metne başarıyla dönüşmeli ve kabul edilmelidir. `-1` ile `101` yine tamsayıdır ancak aralık denetimine takılır. “seksen” ise aralık karşılaştırmasına hiç ulaşmaz. Bu girişleri geçici bir kopyada aynı öğrenci numarası ve bilinen ders koduyla deneyin. Kimlik veya katalog denetimi daha önce başarısız olursa puan denetiminin sonucu hakkında çıkarım yapamazsınız.

### Adım 4 — Ret sınırını döngünün içine alın

Tam sürümdeki altı satırı giriş dizisine koyun. Her döngü adımında `satirOku` çağrısını kendi `try` bloğu içinde deneyin. Başarıyla dönen kayıt oturuma gönderilsin. Checked istisna oluşursa satır numarası ve alan iletisi yazdırılsın, ret sayacı artarak bir sonraki girdi alınsın. Sadece nedeni mevcutsa sınıf adını ayrıca yazdırın. Yakalamayı tüm döngünün etrafına almak, ilk ret sonrasında sonraki geçerli girdileri işlemenizi engeller.

**Kendini denetle**

- Reddedilen satırlar sırasıyla 2, 3, 4 ve 5 olmalı.
- Son satırdaki `20240006` kaydı işlenmeli.
- İlk hata görüldüğünde bütün aktarım duruyorsa yakalamanın yeri ile döngünün sınırını karşılaştırın.

### Adım 5 — Oturumun kapanışını ve raporu ayırın

`NotOturumu` arayüz olarak `AutoCloseable` gerçekleştirsin. Kurucuda satır sayısı kadar yer ayırın. Her girdi en çok bir kabul üreteceği için bu kapasite yeterlidir. `close()` oturumu kapalıya çevirsin ve bir ileti yazsın. `ekle` kapalı oturumda geçerli bir kayıt alsa bile işlemi reddetsin. Dolan hücrelerin kopyasını kaynakla try tamamlanmadan alın. Kabul raporunu kopya üzerinden blok sonrasında yazın. Bu sırayla rapor, artık açık olmayan oturuma erişmeye gerek duymadan çalışır.

**Kendini denetle**

- Açılış ve kapanış iletileri birer kez görünmeli.
- `Not oturumu kapandı.` satırı, `İçe aktarıldı:` satırlarından önce olmalı.
- `İçe aktarılan: 2, reddedilen: 4` sonucunu ve ilk ile son kaydın korunduğunu kontrol edin.

Son doğrulamada önce ret mesajlarını sayın, sonra kabul raporunu okuyun. Altı giriş, dört açık ret ve iki kabul varsa sayaçların toplamı girdi sayısına eşittir. Buna ek olarak kabul edilenlerin hangi iki öğrenciye ait olduğunu denetleyin. Yalnız sayaçların doğru olması, yanlış iki kaydın saklanmadığını kanıtlamaz. Oturum kapandıktan sonra ekrana yazılan kopyayla kabul beklediğiniz ilk ve son satırları yan yana koyun.

**Takılırsanız üç ipucunu sırayla açın.** Her ipucundan sonra yeniden deneyin.

1. Hangi bilgi kaybolursa hata izlenemez?
2. Satır numarasını ve dönüştürme hatasının nedenini koruyun.
3. Şu parçayı kendi değişken adlarınıza uyarlayın — `catch (NumberFormatException neden)`

**Çıktı kontrolü.** Kod deposunun tamamını indirdiyseniz föy klasöründe `testler/README.md` yönergelerini izleyin. Denetim seçilmiş çıktı satırlarını karşılaştırır.

**İsteğe bağlı dönem projesi · Hafta 9 — Kontenjan istisnası.** Kod deposunda `donem/Hafta09.java` dosyasını çalıştırın. Önceki haftaya göre eklenen kuralı ve bunu sınayan bir girdiyi yazın.

## Ek görevler

**İsteğe bağlı · İleri düzey · görev başına 15–25 dk.** Bu süre ana çalışmaya dahil değildir.

1. Kontenjan dolması, boş ders argümanı, yanlış katalog kodu ve bozuk dış not satırı için checked, unchecked veya açık sonuç seçeneklerinden birini önerin. Her kararın yanında çağıranın hangi eylemi yapabileceğini yazın.
   **İpucu:** Dışarıdan gelen ham değer ile doğrulandığı varsayılan iç çağrı aynı sorumluluğu taşımaz.
2. Ayrıntılı dönem kaydı sürümünde kredi sınırını 10'dan 11'e çıkarın. Kimin kabul edileceğini, kimin bekleyeceğini ve yinelenen kodun kayıt durumunu değiştirip değiştirmediğini tahmin edin.
   **İpucu:** Önce kapasite, sonra yinelenen kod, ardından kredi sınırı kontrol edilir.
3. Dolu kontenjan çağrısını Java ve C# için yan yana açıklayın. Yakalama, yeniden fırlatma ve kaynak kapatma satırlarının rollerini ayırın.
   **İpucu:** Java'da `throws` ve kaynakla `try`, C#'ta API belge etiketi ve `using` kullanımına bakın.
4. Not aktarımına bir geçerli 100 puanlı satır, bir son alanı boş satır ve bir kısa kimlikli satır ekleyin. Yeni kabul, ret ve kapanış sayılarını çalıştırmadan önce yazın.
   **İpucu:** Son alan boş olduğunda `split(";", -1)` üç sütunu da korur.

## Çözümler

### Görev 1

**Ret değeriyle yanlış toplam.** Yinelenen kod `-2` verir. Bu sayı diğer masanın üç dersine eklenince bir görünür. Dönüş bir ret işaretidir. Boş arama sonucu ise nesneden bir üye okunmadan önce, çağrıdan hemen sonra denetlenebilir.

<!-- OUTPUT_FOR: ch09_istisna_lab_code_001 -->
```text
-2
1
```

**Üç çerçevede yeniden fırlatma.** İçten dışa sıra `DonemKaydi.dersEkle`, `KayitMasasi.basvuruIsle`, `YayilimTahmini.main` şeklindedir. Ara işleyici hakkındaki satır, dış işleyiciden önce görünür. Yeniden fırlatmadan sonra ara metodun ve dıştaki `try` gövdesinin başarı satırlarına dönülmez. Deneme kopyasında fırlatma kaldırılırsa ara ve dış başarı iletileri, gerçek kayıt sonucu olmadan görünür.

<!-- OUTPUT_FOR: ch09_istisna_lab_code_002 -->
```text
Başvuru alındı.
Kontenjan denetleniyor.
Ara işleyici: IllegalStateException
Dış işleyici: Örnek kayıt oturumu dolu
Sonraki başvuruya hazır.
```

**İki yakalayıcı ve ortak kapanış.** “üç” metni özel sayı dalına gider. Boş dize programın kendi geçersiz argüman hatasını üretir. “4” geçerlidir. Üçünün de ardından aynı `finally` satırı gelir. Üst türü önceye alan değişiklik, ikinci yakalayıcının hiçbir girdide seçilmemesine yol açacağı için derlenmez.

<!-- OUTPUT_FOR: ch09_istisna_lab_code_003 -->
```text
Sayı biçimi: NumberFormatException
Deneme tamamlandı.
Argüman: Metin boş
Deneme tamamlandı.
Kredi: 4
Deneme tamamlandı.
```

**İlk kurulan kaynak en son kapanır.** `Rapor` önce kurulduğu için en son kapanır. Gövde hatası asıl hatadır ve kapanış hatası asıl nesnenin bastırılmış listesine gider. `Kayıt` kaynağının kapanış satırı, dış işleyicinin iki hata iletisinden de önce gelir.

<!-- OUTPUT_FOR: ch09_istisna_lab_code_004 -->
```text
Gövde ve kapanış hatası
Açıldı: Rapor
Açıldı: Kayıt
Kullanımda: Kayıt
Kullanımda: Rapor
Kapatılıyor: Kayıt
Kapatılıyor: Rapor
Asıl: IllegalStateException — Kayıt gövdesi başarısız
Bastırılmış: IllegalStateException — Kapanış başarısız: Rapor
```

### Görev 2

Düzeltme, `NumberFormatException` nesnesini satır numarası içeren `GecersizKrediException` içine alır. Döngüde toplam ve işlenen sayısı, `krediOku` normal tamamlandığında değişir. İkinci girdide çağrı bitmeden istisna fırladığından iki güncelleme de o girdi için gerçekleşmez. Ret mesajından sonra üçüncü satır işlenebilir.

<!-- CODE_META
code_id: ch09_istisna_lab_code_007
file: AcikKrediReddi.java
validation_mode: runnable
language: java
-->
```java
public class AcikKrediReddi {
    static int krediOku(String metin, int satir) throws GecersizKrediException {
        try {
            return Integer.parseInt(metin);
        } catch (NumberFormatException neden) {
            throw new GecersizKrediException("Geçersiz kredi, satır " + satir, neden);
        }
    }

    public static void main(String[] args) {
        int toplam = 0;
        int islenen = 0;
        String[] satirlar = {"4", "üç", "2"};
        for (int i = 0; i < satirlar.length; i++) {
            try {
                toplam += krediOku(satirlar[i], i + 1);
                islenen++;
            } catch (GecersizKrediException hata) {
                System.out.println(hata.getMessage());
                Throwable neden = hata.getCause();
                System.out.println("Neden: " + neden.getClass().getSimpleName());
            }
        }
        System.out.println("Kabul edilen satır: " + islenen);
        System.out.println("Kredi toplamı: " + toplam);
    }
}

final class GecersizKrediException extends Exception {
    private static final long serialVersionUID = 1L;

    GecersizKrediException(String ileti, Throwable neden) {
        super(ileti, neden);
    }
}
```
<!-- OUTPUT_FOR: ch09_istisna_lab_code_007 -->
```text
Geçersiz kredi, satır 2
Neden: NumberFormatException
Kabul edilen satır: 2
Kredi toplamı: 6
```

İki çözüm de altı yazdırır, fakat yalnız düzeltilen çözüm bunun iki geçerli girişten geldiğini gösterir. Kabul sayısını veya satır tanısını incelemediğinizde kusurlu sürüm kolayca doğru sanılır. Ekleyeceğiniz “4,5” denemesinde sayı biçimi hatası aynı şekilde durur, 0 ise bu ayrıştırma sınaması için geçerli bir sayıdır. Sayı okunmuş ama uygulamanın izin verdiği aralığın dışında kalmışsa, o durumu ayrı bir denetim olarak ifade edin.

### Görev 3

Aşağıdaki tam sürüm, başlangıç iskeletinin alan sayısı sayımını gerçek kayıt dönüşümüne taşır. Kimlik, katalog ve puan doğrulanmadan oturuma ekleme çağrılmaz. Birinci ve altıncı satırlar kabul edilir. İkinci alan sayısına, üçüncü sayı biçimine, dördüncü puan aralığına ve beşinci katalog uyumuna takılır. `kayitlariKopyala()` iç dizinin dolu bölümünü verir. Kaynak kapandıktan sonra bu kopya raporu üretmek için yeterlidir.

<!-- CODE_META
code_id: ch09_istisna_lab_code_008
file: NotDokumuAktarimi.java
validation_mode: runnable
language: java
-->
```java
import java.util.Arrays;

public class NotDokumuAktarimi {
    static NotKaydi satirOku(String metin, int satir) throws GecersizNotSatiriException {
        String[] alanlar = metin.split(";", -1);
        if (alanlar.length != 3) {
            throw new GecersizNotSatiriException(satir, "Üç alan bekleniyor");
        }
        String ogrenciNo = alanlar[0].strip();
        String dersKodu = alanlar[1].strip();
        if (!ogrenciNo.matches("[0-9]{8}")) {
            throw new GecersizNotSatiriException(satir, "Öğrenci numarası sekiz rakam olmalı");
        }
        if (!dersKodu.equals("BLM101") && !dersKodu.equals("BLM204")) {
            throw new GecersizNotSatiriException(satir, "Bilinmeyen ders kodu: " + dersKodu);
        }

        int puan;
        try {
            puan = Integer.parseInt(alanlar[2].strip());
        } catch (NumberFormatException neden) {
            throw new GecersizNotSatiriException(satir, "Puan tamsayı olmalı", neden);
        }
        if (puan < 0 || puan > 100) {
            throw new GecersizNotSatiriException(satir, "Puan 0 ile 100 arasında olmalı");
        }
        return new NotKaydi(ogrenciNo, dersKodu, puan);
    }

    public static void main(String[] args) {
        String[] satirlar = {
            "20240001;BLM101;84",
            "20240002;BLM101",
            "20240003;BLM204;seksen",
            "20240004;BLM204;101",
            "20240005;MAT999;90",
            "20240006;BLM204;0"
        };
        int reddedilen = 0;
        NotKaydi[] kaydedilenler;
        try (NotOturumu oturum = new NotOturumu(satirlar.length)) {
            for (int i = 0; i < satirlar.length; i++) {
                try {
                    oturum.ekle(satirOku(satirlar[i], i + 1));
                } catch (GecersizNotSatiriException hata) {
                    reddedilen++;
                    System.out.println("Satır " + hata.getSatir() + " reddedildi: " + hata.getMessage());
                    Throwable neden = hata.getCause();
                    if (neden != null) {
                        System.out.println("Neden: " + neden.getClass().getSimpleName());
                    }
                }
            }
            kaydedilenler = oturum.kayitlariKopyala();
        }

        for (NotKaydi kayit : kaydedilenler) {
            System.out.println("İçe aktarıldı: " + kayit.satir());
        }
        System.out.println("İçe aktarılan: " + kaydedilenler.length + ", reddedilen: " + reddedilen);
    }
}

final class NotKaydi {
    private final String ogrenciNo;
    private final String dersKodu;
    private final int puan;

    NotKaydi(String ogrenciNo, String dersKodu, int puan) {
        this.ogrenciNo = ogrenciNo;
        this.dersKodu = dersKodu;
        this.puan = puan;
    }

    String satir() {
        return ogrenciNo + " — " + dersKodu + ": " + puan;
    }
}

final class NotOturumu implements AutoCloseable {
    private final NotKaydi[] kayitlar;
    private int sayi;
    private boolean acik = true;

    NotOturumu(int kapasite) {
        this.kayitlar = new NotKaydi[kapasite];
        System.out.println("Not oturumu açıldı.");
    }

    void ekle(NotKaydi kayit) {
        if (!acik) {
            throw new IllegalStateException("Not oturumu kapalı");
        }
        kayitlar[sayi++] = kayit;
    }

    NotKaydi[] kayitlariKopyala() {
        return Arrays.copyOf(kayitlar, sayi);
    }

    @Override
    public void close() {
        if (acik) {
            acik = false;
            System.out.println("Not oturumu kapandı.");
        }
    }
}

final class GecersizNotSatiriException extends Exception {
    private static final long serialVersionUID = 1L;
    private final int satir;

    GecersizNotSatiriException(int satir, String ileti) {
        this(satir, ileti, null);
    }

    GecersizNotSatiriException(int satir, String ileti, Throwable neden) {
        super(ileti, neden);
        this.satir = satir;
    }

    int getSatir() {
        return satir;
    }
}
```
<!-- OUTPUT_FOR: ch09_istisna_lab_code_008 -->
```text
Not oturumu açıldı.
Satır 2 reddedildi: Üç alan bekleniyor
Satır 3 reddedildi: Puan tamsayı olmalı
Neden: NumberFormatException
Satır 4 reddedildi: Puan 0 ile 100 arasında olmalı
Satır 5 reddedildi: Bilinmeyen ders kodu: MAT999
Not oturumu kapandı.
İçe aktarıldı: 20240001 — BLM101: 84
İçe aktarıldı: 20240006 — BLM204: 0
İçe aktarılan: 2, reddedilen: 4
```

Her denetimde numaranın fiziksel satırı gösterdiğine bakın. Satır sayacını reddedilenleri hariç tutarak ilerletseydiniz, dördüncü girdinin rapor numarası farklı olurdu. Bunun yerine dizideki `i + 1` konumu kullanılır. Ret sayacı ayrı bir bilgidir ve önceki yanlış varsayılan değer sorununu tekrar üretmemesi için yalnız yakalama yolunda artırılır. Bir ret sonda olsa bile kapanış bir kez gerçekleşir. Bir geçerli kayıt sonda olsa bile rapor onu içermelidir.

Çalışma kopyasında kapanış satırını rapor satırlarıyla birlikte numaralandırın. `Not oturumu kapandı.` satırından önce alınan kopya, rapor oluşurken oturum üzerinde yeniden bir işlem yapılmasını önler. Bir deneme olarak tüm raporlamayı kaynak bloğunun içine alırsanız kabul sayıları değişmeyebilir, fakat kapanış satırı yer değiştirir. Bu küçük deney, aynı sayıların yaşam döngüsünün doğru izlendiğini tek başına kanıtlamadığını gösterir. Deneme bitince raporu yeniden blok dışına alın.

### Ek görevler

**Checked ve unchecked.** Dolu kontenjanda ekran beklemeye yönlendirebilir. Boş ders argümanı ile doğrulanmış katalog nesnesinin yanlış kodu çağrı önkoşulunun ihlalidir. Ham dış not satırı için checked alan reddi anlamlıdır çünkü sıradaki satıra geçilebilir. Yanıtınız yalnızca tür adını içeriyorsa, çağıranın kullanabileceği bilgiyi ve hangi işi sürdürebileceğini de ekleyin.

**Kayıt durumu.** Ana bölümdeki kısa uygulama iş akışını gösterir. Aşağıdaki ayrıntılı sürüm her kabul veya retten sonra durumu yazdırır ve alt ret türlerinin bağlam alanlarını ayrı okur. Önce verilen 10 kredi sınırı ile çalıştırın. Ardından kopyada sınırı 11 yapın. `MAT201` üçüncü kayıt olur, sonraki `BLM204` ve `BLM110` kontenjan nedeniyle bekler. Yinelenen `BLM101` ilk iki ders kabul edildikten sonra reddedildiğinden bu ret sıralamayı değiştirmez.

<!-- CODE_META
code_id: ch09_istisna_lab_code_009
file: IstisnaliDonemKaydiLab.java
validation_mode: runnable
language: java
-->
```java
import java.util.Arrays;

public class IstisnaliDonemKaydiLab {
    public static void main(String[] args) {
        DonemKaydi kayit = new DonemKaydi("20240001", 3, 10);
        KayitMasasi masa = new KayitMasasi(kayit);
        Ders[] adaylar = {
            new KatalogDersi("BLM205", 3),
            new KatalogDersi("BLM101", 4),
            new KatalogDersi("BLM101", 4),
            new KatalogDersi("MAT201", 4),
            new LaboratuvarliDers("BLM204", 2),
            new KatalogDersi("BLM110", 1)
        };
        for (Ders aday : adaylar) {
            masa.basvuruIsle(aday);
        }
        System.out.println("Bekleme listesi: " + masa.bekleyenleriYaz());
        System.out.println("Son kayıt: " + kayit.durum());
    }
}

final class KayitMasasi {
    private final DonemKaydi kayit;
    private final String[] bekleyenler = new String[4];
    private int bekleyenSayisi;

    KayitMasasi(DonemKaydi kayit) {
        this.kayit = kayit;
    }

    void basvuruIsle(Ders aday) {
        String onceki = kayit.durum();
        boolean kabul = false;
        try {
            kayit.dersEkle(aday);
            kabul = true;
            System.out.println(aday.getKod() + " kabul edildi.");
        } catch (KontenjanDoluException hata) {
            if (bekleyenSayisi < bekleyenler.length) {
                bekleyenler[bekleyenSayisi++] = hata.getDersKodu();
                System.out.println(hata.getDersKodu() + ": " + hata.getKontenjan()
                        + " derslik kontenjan dolu, bekleme listesine alındı.");
            } else {
                System.out.println(hata.getDersKodu() + ": Bekleme listesi de dolu.");
            }
        } catch (KrediSiniriAsildiException hata) {
            int kalan = hata.getSinir() - hata.getMevcutKredi();
            System.out.println(hata.getDersKodu() + ": " + hata.getIstenenKredi()
                    + " kredi isteniyor, " + kalan + " kredi kaldı. Aday dersten vazgeçilebilir.");
        } catch (YinelenenDersException hata) {
            System.out.println(hata.getDersKodu() + ": Zaten kayıtlı, istek yok sayıldı.");
        } catch (KayitReddiException hata) {
            System.out.println("Diğer kayıt reddi: " + hata.getMessage());
        }
        if (!kabul) {
            System.out.println("Ret sonrası kayıt aynı: " + onceki.equals(kayit.durum()));
        }
        System.out.println("Kayıt durumu: " + kayit.durum());
    }

    String bekleyenleriYaz() {
        return Arrays.toString(Arrays.copyOf(bekleyenler, bekleyenSayisi));
    }
}

final class DonemKaydi {
    private final String ogrenciNo;
    private final Ders[] dersler;
    private final int krediSiniri;
    private int dersSayisi;

    DonemKaydi(String ogrenciNo, int kontenjan, int krediSiniri) {
        if (ogrenciNo == null || !ogrenciNo.matches("[0-9]{8}")
                || kontenjan < 1 || krediSiniri < 1) {
            throw new IllegalArgumentException("Geçersiz dönem kaydı");
        }
        this.ogrenciNo = ogrenciNo;
        this.dersler = new Ders[kontenjan];
        this.krediSiniri = krediSiniri;
    }

    void dersEkle(Ders ders) throws KayitReddiException {
        if (ders == null) {
            throw new IllegalArgumentException("Eklenecek ders gerekli");
        }
        if (dersSayisi == dersler.length) {
            throw new KontenjanDoluException(ders.getKod(), dersler.length);
        }
        for (int i = 0; i < dersSayisi; i++) {
            if (dersler[i].getKod().equals(ders.getKod())) {
                throw new YinelenenDersException(ders.getKod());
            }
        }
        int mevcut = toplamKredi();
        int istenen = ders.krediHesapla();
        if (istenen > krediSiniri - mevcut) {
            throw new KrediSiniriAsildiException(ders.getKod(), mevcut, istenen, krediSiniri);
        }
        dersler[dersSayisi++] = ders;
    }

    private int toplamKredi() {
        int toplam = 0;
        for (int i = 0; i < dersSayisi; i++) {
            toplam += dersler[i].krediHesapla();
        }
        return toplam;
    }

    String durum() {
        String[] kodlar = new String[dersSayisi];
        for (int i = 0; i < dersSayisi; i++) {
            kodlar[i] = dersler[i].getKod();
        }
        return ogrenciNo + " — " + Arrays.toString(kodlar) + ", " + toplamKredi() + " kredi";
    }
}

abstract class Ders {
    private final String kod;
    private final int kredi;

    protected Ders(String kod, int kredi) {
        if (kod == null || !kod.matches("[A-Z]{3}[0-9]{3}") || kredi < 1 || kredi > 12) {
            throw new IllegalArgumentException("Geçersiz ders kodu veya kredi");
        }
        this.kod = kod;
        this.kredi = kredi;
    }

    public final String getKod() {
        return kod;
    }

    public int krediHesapla() {
        return kredi;
    }
}

final class KatalogDersi extends Ders {
    KatalogDersi(String kod, int kredi) {
        super(kod, kredi);
    }
}

final class LaboratuvarliDers extends Ders {
    LaboratuvarliDers(String kod, int kredi) {
        super(kod, kredi);
    }

    @Override
    public int krediHesapla() {
        return super.krediHesapla() + 1;
    }
}

class KayitReddiException extends Exception {
    private static final long serialVersionUID = 1L;
    private final String dersKodu;

    protected KayitReddiException(String dersKodu, String ileti) {
        super(ileti);
        this.dersKodu = dersKodu;
    }

    public final String getDersKodu() {
        return dersKodu;
    }
}

final class KontenjanDoluException extends KayitReddiException {
    private static final long serialVersionUID = 1L;
    private final int kontenjan;

    KontenjanDoluException(String kod, int kontenjan) {
        super(kod, "Kontenjan dolu");
        this.kontenjan = kontenjan;
    }

    public int getKontenjan() {
        return kontenjan;
    }
}

final class KrediSiniriAsildiException extends KayitReddiException {
    private static final long serialVersionUID = 1L;
    private final int mevcutKredi;
    private final int istenenKredi;
    private final int sinir;

    KrediSiniriAsildiException(String kod, int mevcutKredi, int istenenKredi, int sinir) {
        super(kod, "Kredi sınırı aşıldı");
        this.mevcutKredi = mevcutKredi;
        this.istenenKredi = istenenKredi;
        this.sinir = sinir;
    }

    public int getMevcutKredi() {
        return mevcutKredi;
    }

    public int getIstenenKredi() {
        return istenenKredi;
    }

    public int getSinir() {
        return sinir;
    }
}

final class YinelenenDersException extends KayitReddiException {
    private static final long serialVersionUID = 1L;

    YinelenenDersException(String kod) {
        super(kod, "Ders zaten kayıtlı");
    }
}
```
<!-- OUTPUT_FOR: ch09_istisna_lab_code_009 -->
```text
BLM205 kabul edildi.
Kayıt durumu: 20240001 — [BLM205], 3 kredi
BLM101 kabul edildi.
Kayıt durumu: 20240001 — [BLM205, BLM101], 7 kredi
BLM101: Zaten kayıtlı, istek yok sayıldı.
Ret sonrası kayıt aynı: true
Kayıt durumu: 20240001 — [BLM205, BLM101], 7 kredi
MAT201: 4 kredi isteniyor, 3 kredi kaldı. Aday dersten vazgeçilebilir.
Ret sonrası kayıt aynı: true
Kayıt durumu: 20240001 — [BLM205, BLM101], 7 kredi
BLM204 kabul edildi.
Kayıt durumu: 20240001 — [BLM205, BLM101, BLM204], 10 kredi
BLM110: 3 derslik kontenjan dolu, bekleme listesine alındı.
Ret sonrası kayıt aynı: true
Kayıt durumu: 20240001 — [BLM205, BLM101, BLM204], 10 kredi
Bekleme listesi: [BLM110]
Son kayıt: 20240001 — [BLM205, BLM101, BLM204], 10 kredi
```

**Dil karşılaştırması.** Java checked türü işleyicide karşılar veya bildirir. C# yöntem belgesi hangi koşulda hangi istisnanın oluşabileceğini belirtir. Aynı derleme zorunluluğu yoktur. Yeniden fırlatmada Java mevcut nesneye `throw hata;`, C# yakalama bloğunda `throw;` kullanır. Kaynaklar sırasıyla kaynakla try ve `using` ile kapanır.

**Ek not satırları.** Önceki iki kabul ve dört redde bir kabul ile iki ret eklenir. Yeni geçerli puan 100 kabul edilir. Boş üçüncü alan sayı biçimi, kısa öğrenci numarası kimlik denetimi nedeniyle reddedilir. Oturum bir kez açılır ve bir kez kapanır. İsterseniz bilinmeyen ders koduyla hatalı puanı aynı satıra koyun. Önce katalog denetimi çalıştığı için o satırda bir tek katalog tanısı görülmelidir.
