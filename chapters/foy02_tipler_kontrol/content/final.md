---
title: "Föy 2: Tipler, Operatörler ve Kontrol Yapıları"
subtitle: "Java ile Nesneye Yönelik Programlama — Laboratuvar Kitabı"
author: "Prof. Dr. İsmail KIRBAŞ"
date: "2027"
lang: tr-TR
documentclass: report
toc: true
toc-depth: 3
numbersections: true
project-alias: java-ile-nesneye-yonelik-programlama-lab
chapter-alias: foy02_tipler_kontrol
chapter_id: foy02_tipler_kontrol
chapter_type: core
automation_profile: academic_technical_book_v1
numbering: auto
qr_policy: none
companion-chapter: ch02_tipler_kontrol
---

# Föy 2: Tipler, Operatörler ve Kontrol Yapıları

## Bu föyde

Bölüm 2'yi okuduktan sonra bu isteğe bağlı föyü kendi başınıza 60–90 dakikada tamamlayabilirsiniz. Föy not verilmek için değil, bölümdeki ayrıntıları ellerinizle sınamanız için hazırlanmıştır. Her programda önce çıktıyı kâğıda yazın, sonra çalıştırıp karşılaştırın. Çözümler föyün sonunda yer alır. Bir tahmin yanlış çıktığında yalnızca sonucu düzeltmeyin, hangi kuralı gözden kaçırdığınızı da bir cümleyle not edin.

- Taşma, tamsayı bölmesi, bileşik atama ve `char` aritmetiğinin ürettiği değerleri çalıştırmadan tahmin edin.
- `String` ve `Integer` karşılaştırmalarında `==` ile `equals` arasındaki farkı çıktı üzerinden gösterin.
- Derleyiciden geçen ama yanlış sonuç veren bir not hesabını kademeli ipuçlarıyla düzeltin.
- Paralel dizileri, `switch` ifadelerini, sarmalayıcıyı ve metin bloğunu kullanan bir transkript özetini adım adım kurun.

**Bölüm Kod Deposu:** Bu föydeki Java programlarının ve çözümlerinin tamamına GitHub üzerinden erişebilirsiniz: [javaNYPKodlar — Föy 2](https://github.com/bmdersleri/javaNYPKodlar/tree/main/lab/foy02_tipler_kontrol)

![Kod sayfası QR](assets/foy02_tipler_kontrol_qr_sayfa.png){width=2cm}

## Hazırlık

`java -version` komutunu çalıştırın ve ana sürümün 25 olduğunu doğrulayın. Kurulum adımları için Bölüm 1'e başvurun. Föy için bir çalışma klasörü açın ve her programı kendi alt klasörüne, dosya adı `public class` adıyla aynı olacak biçimde UTF-8 olarak kaydedin. Programları derlemeden `java Dosya.java` komutuyla çalıştırabilirsiniz. Görev 2'de iki ayrı sürümün dosya adı aynı olduğu için onları farklı alt klasörlerde tutun. Tahminlerinizi dosya adıyla birlikte bir kâğıda yazarsanız çözümlerle karşılaştırmak kolaylaşır. Türkçe karakterli çıktılar konsolda bozuk görünürse terminalinizin UTF-8 kullandığını denetleyin. Derleme hatası beklediğiniz denemelerde `javac Dosya.java` komutu iletiyi daha açık gösterir.

## Görev 1: Kodu oku, çıktıyı tahmin et

**Temel düzey · 15 dk.**

Bu görevdeki dört programın çıktıları burada verilmez. Her program için önce satır satır tahmininizi yazın, sonra programı çalıştırın. Çıktılar `## Çözümler` bölümünde aynı kod numarasıyla yer alır. Tahmin yaparken her satırın yanına dayandığınız kuralı kısaca yazın: "tamsayı bölmesi", "kısa devre", "önbellek" ya da "değişmezlik" gibi. Yanlış çıkan tahminlerde bu notlar, aynı kuralı birden fazla satırda gözden kaçırıp kaçırmadığınızı gösterir. Bir satırı tahmin edemiyorsanız boş bırakmayın, en olası iki sonucu yazıp gerekçelerini karşılaştırın.

### A. Dört sık hata yan yana

Program dört sık hatayı yanlış ve doğru hâliyle art arda çalıştırır. Her `YANLIŞ` satırı için derleyicinin neden uyarı vermediğini, her `DOĞRU` satırı için ise farkı yaratan tek değişikliği işaretleyin. Dördüncü karşılaştırmada öğrenci numarası, dilin `Integer` kutuları için referans eşitliğini garanti ettiği −128…127 aralığının dışındadır. Bu satırın sonucunu varsayılan ortamın bir gözlemi olarak okuyun.

<!-- CODE_META
code_id: ch02_tipler_kontrol_lab_code_001
file: YanlisVeDogru.java
validation_mode: runnable
language: java
-->
```java
public class YanlisVeDogru {
    public static void main(String[] args) {
        // Hata 1: içerik karşılaştırmasında == kullanmak
        String girilenKod = new String("BM201");
        String kayitliKod = "BM201";
        System.out.println("YANLIŞ == : " + (girilenKod == kayitliKod));
        System.out.println("DOĞRU equals : " + kayitliKod.equals(girilenKod));

        // Hata 2: String metodunun sonucunu atmak
        String dersKodu = "bm201";
        dersKodu.toUpperCase();
        System.out.println("YANLIŞ: " + dersKodu);
        dersKodu = dersKodu.toUpperCase();
        System.out.println("DOĞRU: " + dersKodu);

        // Hata 3: yüzdeyi tamsayı bölmesiyle hesaplamak
        int gecenOgrenci = 45;
        int toplamOgrenci = 60;
        double yanlisOran = gecenOgrenci / toplamOgrenci * 100;
        double dogruOran = 100.0 * gecenOgrenci / toplamOgrenci;
        System.out.println("YANLIŞ: " + yanlisOran + " DOĞRU: " + dogruOran);

        // Hata 4: Integer değerlerini == ile karşılaştırmak
        Integer ilkNumara = 20250001;
        Integer ikinciNumara = 20250001;
        System.out.println("YANLIŞ == : " + (ilkNumara == ikinciNumara)
                + " DOĞRU equals : " + ilkNumara.equals(ikinciNumara));
    }
}
```

Programı çalıştırdıktan sonra dördüncü karşılaştırmadaki numaraları 100 yapın ve yeniden çalıştırın. `==` satırının neden değiştiğini Bölüm 2, Şekil 2.2 üzerinden açıklayın. Ardından numarayı yeniden 20250001 yapın. Bu küçük deney, testlerde yalnızca küçük sabit değerler kullanmanın neden yetmediğini gösterir. İkinci hatada `dersKodu.toUpperCase();` satırının hiçbir şey yapmadığını değil, bu girdide büyük harfli sonucu döndürüp bu sonucun atılmasına yol açtığını not edin.

### B. Dönüşüm ve bölme

Bu programdaki her satır bir tip kuralına dayanır. `char` toplamada `int`'e yükseltilir, bölmenin tipi işlenenlerin tipine bağlıdır ve `+` soldan sağa değerlendirilir. Tahmininizi yazarken her ifadenin ara sonucunu ve o ara sonucun tipini de not edin. Örneğin `5 / 2 * 2.0` ifadesinde ilk işlemin tipi nedir?

<!-- CODE_META
code_id: ch02_tipler_kontrol_lab_code_002
file: DonusumTahmini.java
validation_mode: runnable
language: java
-->
```java
public class DonusumTahmini {
    public static void main(String[] args) {
        // char toplamada int'e yükseltilir
        char harf = 'A';
        int harfKodu = harf + 1;
        char sonrakiHarf = (char) (harf + 1);
        int rakamDegeri = '7' - '0';
        System.out.println(harfKodu + " " + sonrakiHarf + " " + rakamDegeri);

        // Bölmenin tipi işlenenlerin tipine bağlıdır
        System.out.println(5 / 2 * 2.0);
        System.out.println((double) (7 / 2) + " " + (double) 7 / 2);
        int toplamPuan = 235;
        System.out.println(toplamPuan / 3 + " " + toplamPuan % 3 + " " + toplamPuan / 3.0);

        // Çarpım long'a atanmadan önce int olarak hesaplanır
        long otuzGunMilisaniye = 30 * 24 * 60 * 60 * 1000;
        System.out.println(otuzGunMilisaniye);

        // + soldan sağa değerlendirilir: önce sayı toplamı, sonra metin birleştirme
        System.out.println(1 + 2 + "3" + 4 + 5);
    }
}
```

Çalıştırdıktan sonra `otuzGunMilisaniye` satırını iki biçimde düzeltin. Birincisinde ilk sayıya `L` ekini koyun, ikincisinde `Math.multiplyExact` ile taşmayı istisnaya çevirin. İki düzeltmenin farklı sonuç verip vermediğini yazın. `(double) (7 / 2)` ile `(double) 7 / 2` arasındaki farkı da dönüşümün hangi değere uygulandığı üzerinden açıklayın.

### C. Metin karşılaştırma ve metotlar

`String` metotları asıl metni değiştirmez, sonucu döndürür. `==` ise referansı karşılaştırır. Bu programda bir metot sonucunun atılması, iki farklı karşılaştırma, sözlük sırası ve dil ayarına bağlı büyük harfe çevirme bir arada yer alır. `compareTo` sonucunu tahmin ederken ilk farklı karakterin kodunu, karakterlerden biri bitmişse uzunluk farkını düşünün.

<!-- CODE_META
code_id: ch02_tipler_kontrol_lab_code_003
file: MetinTahmini.java
validation_mode: runnable
language: java
-->
```java
import java.util.Locale;

public class MetinTahmini {
    public static void main(String[] args) {
        String ad = "ali";
        ad.toUpperCase();
        System.out.println(ad);

        String kod = "BM201";
        String girilen = new String("BM201");
        System.out.println((kod == girilen) + " " + kod.equals(girilen) + " " + "bm201".equalsIgnoreCase(kod));
        System.out.println("Elif".compareTo("Rıfat") + " " + "BM".compareTo("BM201"));
        System.out.println("Programlama".substring(3, 7) + " " + "a,b,,c".split(",").length);

        StringBuilder ters = new StringBuilder("BM204").reverse();
        System.out.println(ters + " " + ters.length());

        // Büyük harfe çevirme dil ayarına bağlıdır
        System.out.println("title".toUpperCase(Locale.ROOT) + " " + "title".toUpperCase(Locale.forLanguageTag("tr")));
    }
}
```

Programı çalıştırdıktan sonra son satırda neden iki farklı büyük harf dizisi oluştuğunu açıklayın. Türkçe ayarlı bir makinede ders kodlarını karşılaştırmak için `toUpperCase()` yerine hangi çağrının güvenli olduğunu yazın. `"a,b,,c".split(",")` sonucunda boş bir parça bulunup bulunmadığını ve dizinin kaç eleman taşıdığını da kontrol edin.

### D. Switch ifadesi, döngüler ve metin bloğu

Bu program `yield` ile değer üreten bir `switch` bloğunu, koşulu gövdeden önce ve sonra denetleyen iki döngüyü, `continue` ile `break` kullanan bir `for` döngüsünü ve satır sonu bastırılmış bir metin bloğunu içerir. Her döngü için gövdenin kaç kez çalıştığını ayrıca yazın.

<!-- CODE_META
code_id: ch02_tipler_kontrol_lab_code_004
file: AkisTahmini.java
validation_mode: runnable
language: java
-->
```java
public class AkisTahmini {
    public static void main(String[] args) {
        // Blok gövdeli durumda yield, switch ifadesinin değerini verir
        int notDegeri = 64;
        String yorum = switch (notDegeri / 10) {
            case 10, 9, 8 -> "Başarılı";
            case 7, 6, 5 -> {
                String ek = notDegeri >= 60 ? "orta" : "sınırda";
                yield "Geçer (" + ek + ")";
            }
            default -> "Kaldı";
        };
        System.out.println(yorum);

        // while koşulu önce, do-while koşulu sonra denetler
        int sayac = 0;
        while (sayac > 0) {
            sayac--;
        }
        do {
            sayac++;
        } while (sayac > 5);
        System.out.println("sayac=" + sayac);

        // continue turu atlar, break döngüyü bitirir
        String izlenen = "";
        for (int sira = 0; sira < 5; sira++) {
            if (sira == 1) {
                continue;
            }
            if (sira == 3) {
                break;
            }
            izlenen += sira + ";";
        }
        System.out.println(izlenen);

        // Satır sonundaki ters bölü satır sonunu bastırır
        String tekSatir = """
                Nesneye Yönelik \
                Programlama""";
        System.out.println(tekSatir + " | " + tekSatir.lines().count() + " satır");
    }
}
```

Çalıştırdıktan sonra `notDegeri` değerini 55 ve 100 yaparak iki deneme daha yapın. Her denemede hangi `case` satırının seçildiğini ve `yield` satırının çalışıp çalışmadığını not edin. Metin bloğundaki ters bölü işaretini silerseniz satır sayısının nasıl değişeceğini önce tahmin edin, sonra deneyin.

### E. Kısa ifadeler

Aşağıdaki ifadelerin her biri yanlıştır. Hatayı bulun ve doğrusunu bir cümleyle yazın. Emin olamadığınız ifadeyi küçük bir programla ya da `jshell` ile deneyin.

1. "`Integer a = 500; Integer b = 500;` olduğundan `a == b` her zaman `true` döner, çünkü iki değer de 500'dür."
2. "`var` kullanan Java kodu Python gibi dinamik tiplidir, bu yüzden `var sayi = 5;` satırından sonra `sayi = "beş";` geçerlidir."
3. "`double ortalama = 7 / 2;` satırı 3,5 değerini üretir."
4. "Ok sözdizimli `switch` ifadesinde `break` unutulursa bir sonraki duruma düşülür."
5. "`(int) 3.99` ifadesi 4'e yuvarlar."
6. "`String.replace` çağrısı orijinal nesnenin içeriğini değiştirir."

## Görev 2: Hata ayıklama

**Orta düzey · 20 dk.**

### Belirti

Öğrenci işleri bir öğrencinin üç sınav notunu 60, 59 ve 60 olarak girer. Kurala göre ortalama tam sayıya yuvarlanır ve 60 ile üzeri geçer. Ortalama 59,67 olduğuna göre öğrenci 60 ile geçmelidir. Program ise derlenip hatasız çalıştığı hâlde öğrencinin kaldığını yazar. Önce programı çalıştırıp aşağıdaki yanlış çıktıyı aynen üretin. Derleyici bu programda hiçbir uyarı vermez. Hata yalnızca çıktıyı elle hesapladığınız değerle karşılaştırdığınızda görünür. Bu nedenle ipuçlarına geçmeden önce üç notun toplamını, ortalamasını ve yuvarlanmış değerini kâğıt üzerinde hesaplayın.

<!-- CODE_META
code_id: ch02_tipler_kontrol_lab_code_005
file: NotHesaplayici.java
validation_mode: runnable
language: java
-->
```java
public class NotHesaplayici {
    public static void main(String[] args) {
        // Üç sınav notundan ortalama ve geçme durumu hesaplanır
        // Kural: ortalama tam sayıya yuvarlanır, 60 ve üzeri geçer
        int[] sinavNotlari = {60, 59, 60};
        int toplamNot = 0;
        for (int sira = 0; sira < sinavNotlari.length; sira++) {
            toplamNot += sinavNotlari[sira];
        }
        double ortalama = toplamNot / sinavNotlari.length;
        int tamOrtalama = (int) ortalama;
        var dersKredisi = 6;
        String durum;
        if (tamOrtalama > 60) {
            durum = "Geçti";
        } else {
            durum = "Kaldı";
        }
        System.out.println("Toplam: " + toplamNot + ", ortalama: " + ortalama + ", tam: " + tamOrtalama);
        System.out.println(durum + " (" + dersKredisi + " kredi)");
    }
}
```
<!-- OUTPUT_FOR: ch02_tipler_kontrol_lab_code_005 -->
```text
Toplam: 179, ortalama: 59.0, tam: 59
Kaldı (6 kredi)
```

### Nereye bakmalı?

1. **Ara değerleri karşılaştırın.** Çıktının ilk satırındaki üç sayıyı elle hesapladığınız değerlerle yan yana yazın. Toplam doğruysa sorun toplamadan sonra başlar. Ortalamanın tam 59,0 çıkması size hangi işlemin kesirsiz yapıldığını gösterir?
2. **Bölme ve dönüşüm satırlarına bakın.** `toplamNot / sinavNotlari.length` ifadesinde iki işlenenin tipini yazın. Sonucu `double` değişkene atamak kesri geri getirir mi? Ardından `(int) ortalama` dönüşümünün yuvarlama mı yoksa kesme mi yaptığını Bölüm 2, Şekil 2.4 üzerinden kontrol edin.
3. **Koşulu kuralla karşılaştırın.** Kural "60 ve üzeri geçer" diyor. Koşuldaki karşılaştırma operatörü 60 değerini kapsıyor mu? Yalnızca bu satırı düzeltip ilk iki hatayı bırakırsanız sonuç değişir mi?

Üç hatayı tek tek düzeltin ve her düzeltmeden sonra programı yeniden çalıştırın. Yalnızca bölmeyi düzelttiğinizde ortalama kesirli hâle gelir, fakat `(int)` dönüşümü onu yine 59'a keser. Yuvarlamayı da düzelttiğinizde tam ortalama 60 olur, ancak koşul 60'ı dışarıda bıraktığı için öğrenci hâlâ kalır. Bu sıra, birbirini gizleyen hataların neden tek tek sınanması gerektiğini gösterir. Her adımda yalnızca bir satırı değiştirin ve beklediğiniz çıktıyı çalıştırmadan önce yazın. Düzeltmeyi bitirdiğinizde programı farklı girdilerle de sınayın. Notları 60, 60 ve 59 sırasıyla girerseniz sonuç değişmemelidir, çünkü toplam aynıdır. Notları 59, 59 ve 60 yaparsanız ortalama 59,33 olur ve öğrenci kalmalıdır. Bu iki deneme, düzeltmenin yalnızca tek bir örneğe uydurulmadığını gösterir.

Bu programın ilk sürümünde derleyicinin yakaladığı hatalar da vardı. Düzeltilmiş programın bir kopyasında aşağıdaki değişiklikleri birer birer yapın, her birinde derleyici iletisini okuyun ve sonra değişikliği geri alın:

- `durum = "Geçti";` satırındaki noktalı virgülü silin.
- `var dersKredisi = 6;` satırını `var dersKredisi;` ve altına `dersKredisi = 6;` biçiminde ikiye bölün.
- `int tamOrtalama = (int) Math.round(ortalama);` satırını `int tamOrtalama = ortalama;` yapın.
- Koşulu `if (tamOrtalama = 60)` biçiminde yazın.
- Döngü koşulunu `sira <= sinavNotlari.length` yapın ve derlemenin geçtiğini, hatanın ancak çalışma anında ortaya çıktığını gözleyin.

Her değişiklik için hatanın sözdizimi, tip ya da mantık hatası olduğunu yazın. Derleyici ilk dördünü program çalışmadan reddeder. Beşincisi ise derlenir ve dizinin sınırı aşıldığında `ArrayIndexOutOfBoundsException` ile durur. Dizi dolaşırken bu hatayı imkânsız kılan döngü biçimini de bir cümleyle belirtin.

## Görev 3: Mini uygulama — Transkript özeti

**İleri düzey · 40 dk.**

Bu görevde bir öğrencinin dönem transkriptini özetleyen programı beş adımda kurarsınız. Program Bölüm 2'deki `KontrolYapilari` örneğine benzer, ancak kayıt yerine notları işler ve sonucu tek bir rapor metninde toplar. Program dört dersin kodunu, kredisini ve başarı puanını paralel dizilerde tutar. Her ders için harf notu ve katsayı üretir, kredi toplamını taşmaya karşı korur, en yüksek notu ve kalan dersleri bulur, sonucu bir metin bloğuyla raporlar. Harf notu eşikleri ve katsayılar örnek amaçlıdır ve üniversite mevzuatı iddiası taşımaz. Her adımın sonunda "Kendini denetle" listesine bakın ve bir sonraki adıma ancak beklenen satırları gördüğünüzde geçin.

### Adım 1 — İskeleti çalıştırın

Aşağıdaki iskeleti `TranskriptIskelet.java` adıyla kaydedip çalıştırın. Program her ders için puanın onluk dilimini bir `switch` ifadesiyle harf notuna çevirir. Çalıştırdıktan sonra kalan adımlar için dosyanın bir kopyasını `BolumUygulamasi.java` adıyla oluşturun ve sınıf adını da buna göre değiştirin.

<!-- CODE_META
code_id: ch02_tipler_kontrol_lab_code_006
file: TranskriptIskelet.java
validation_mode: runnable
language: java
-->
```java
public class TranskriptIskelet {
    public static void main(String[] args) {
        // Girdi verisi: paralel ilkel tip dizileri ve var ile çıkarım
        var ogrenciAdi = "Elif Çifci";
        String[] dersKodlari = {"BM201", "BM203", "MAT101", "FIZ102"};
        int[] krediler = {6, 5, 4, 4};
        int[] basariPuanlari = {72, 88, 45, 91};

        System.out.println("Öğrenci: " + ogrenciAdi);
        for (int sira = 0; sira < dersKodlari.length; sira++) {
            int puan = basariPuanlari[sira];
            String harfNotu = switch (puan / 10) {
                case 10, 9 -> "AA";
                case 8 -> "BA";
                case 7 -> "BB";
                case 6 -> "CB";
                default -> "FF";
            };
            System.out.println(dersKodlari[sira] + " (" + krediler[sira] + " kredi): " + puan + " -> " + harfNotu);
        }
    }
}
```
<!-- OUTPUT_FOR: ch02_tipler_kontrol_lab_code_006 -->
```text
Öğrenci: Elif Çifci
BM201 (6 kredi): 72 -> BB
BM203 (5 kredi): 88 -> BA
MAT101 (4 kredi): 45 -> FF
FIZ102 (4 kredi): 91 -> AA
```

**Kendini denetle**

- Dört ders satırı görünür ve MAT101 için harf notu `FF` olur.
- Puanı 100 olan bir ders `AA` almalıdır, çünkü `100 / 10` ifadesi 10 verir. Bir puanı geçici olarak 100 yapıp deneyin.
- `default` satırını silerseniz derleyici `switch` ifadesinin tüm değerleri kapsamadığını bildirir. Silmeyi deneyip geri alın.

### Adım 2 — Katsayı ve kredi toplamı

Döngünün içinde harf notunu ikinci bir `switch` ifadesiyle katsayıya çevirin: AA 4,0, BA 3,5, BB 3,0, CB 2,5 ve diğerleri 0,0. Döngüden önce `int toplamKredi = 0;` ve `double agirlikliPuan = 0.0;` tanımlayın. Her derste krediyi `Math.addExact(toplamKredi, krediler[sira])` ile ekleyin ve `katsayi * krediler[sira]` çarpımını `agirlikliPuan` değerine katın. Döngüden sonra `agirlikliPuan / toplamKredi` bölümünü GANO olarak hesaplayıp yazdırın.

**Kendini denetle**

- Toplam kredi 19, ağırlıklı puan 51,5 olmalıdır.
- GANO yaklaşık 2,71'dir. İki basamağa yuvarlamak için `Math.round(gano * 100) / 100.0` kullanın. `100` ile bölerseniz sonuç tamsayı bölmesine dönüşür ve 2 çıkar.
- `toplamKredi` değişkenini `int` yerine `double` yaptıysanız `Math.addExact` derlenmez. Kredi sayısı tamsayıdır.

### Adım 3 — En yüksek not ve boş değer

En yüksek notu tutmak için `Integer enYuksekNot = null;` tanımlayın. `null` burada "henüz hiç not görülmedi" anlamını taşır. Döngüde `if (enYuksekNot == null || puan > enYuksekNot)` koşuluyla değeri güncelleyin. Koşuldaki sıra kısa devreye dayanır. İlk turda sol taraf `true` olduğu için sağ taraftaki kutu açma hiç denenmez.

**Kendini denetle**

- En yüksek not 91 olmalıdır.
- Koşulun iki tarafını yer değiştirirseniz ilk turda boş kutu açılmaya çalışılır ve program `NullPointerException` ile durur. Bunu bir kez deneyip geri alın ve nedenini Bölüm 2, Şekil 2.2 ile eşleştirin.
- `enYuksekNot` için `int` kullanmak isterseniz başlangıç değerini ne seçmeniz gerektiğini düşünün. `Integer.MIN_VALUE` bir seçenektir, ancak "henüz yok" bilgisini taşımaz.

### Adım 4 — Kalan dersler ve not çizelgesi

Katsayısı 0,0 olan dersleri bir `List<String> kalanDersler` listesinde toplayın. Ayrıca `var notCizelgesi = new StringBuilder();` ile her ders için `BM201=BB` biçiminde bir parça ekleyin ve son ders dışında parçaların arasına virgül ve boşluk koyun. Kalan derslerin oranını `(int) (100.0 * kalanDersler.size() / dersKodlari.length)` ile hesaplayın.

**Kendini denetle**

- Not çizelgesi `BM201=BB, BM203=BA, MAT101=FF, FIZ102=AA` olmalı ve sonda fazladan virgül bulunmamalıdır.
- Kalan ders yalnızca MAT101'dir ve oran 25'tir.
- Oranı `kalanDersler.size() / dersKodlari.length * 100` biçiminde yazarsanız sonuç 0 çıkar. Önce bölme yapıldığı için tamsayı bölmesi kesri atar.

### Adım 5 — Metin bloğuyla rapor

Raporu bir metin bloğu şablonuyla kurun ve `formatted` ile doldurun. Beş satır sırasıyla öğrenci adını, not çizelgesini, kalan dersleri ve oranı, en yüksek notu ve GANO ile durumu göstersin. Durum, GANO 2,0 ve üzerindeyse "Başarılı", değilse "Koşullu" olsun. Kalan ders yoksa liste yerine "yok" yazılsın. Oranın önündeki yüzde işareti için şablonda `%%` kullanın.

**Kendini denetle**

- Rapor beş satırdır ve `Kalan     : MAT101 (%25)` satırı bu biçimde görünür.
- Şablonda yüzde işaretini tek `%` olarak yazarsanız `formatted` çalışma anında bir biçim istisnası fırlatır.
- Kapanış `"""` satırının girintisi içerik satırlarıyla aynı değilse rapordaki satırlar istemeden sağa kayabilir.

Beş adımı bitirdiğinizde programınızın çıktısını çözümdeki beş satırla karakter karakter karşılaştırın. Boşluk sayısı ya da yüzde işareti farklıysa önce metin bloğunu, sayılar farklıysa önce katsayı ve kredi satırlarını inceleyin. Tamamlanmış program `## Çözümler` bölümündedir. İsterseniz programı iki yönde genişletin. Birincisinde puanları dizi yerine `Scanner` ile okuyun ve geçersiz bir puan girildiğinde `do-while` döngüsüyle yeniden isteyin. Bu sürüm giriş beklediği için otomatik olarak doğrulanamaz, elle denenir. İkincisinde birden fazla öğrenci için dışta bir `for-each` döngüsü kurun ve her öğrencinin raporunu art arda yazdırın.

**Takılırsanız üç ipucunu sırayla açın.** Her ipucundan sonra yeniden deneyin.

1. Her dersin katkısı aynı mı?
2. Kredi toplamıyla ağırlıklı puanı ayrı biriktirin.
3. Şu parçayı kendi değişken adlarınıza uyarlayın — `toplamKredi += krediler[i];`

**Çıktı kontrolü.** Kod deposunun tamamını indirdiyseniz föy klasöründe `testler/README.md` yönergelerini izleyin. Denetim seçilmiş çıktı satırlarını karşılaştırır.

**İsteğe bağlı dönem projesi · Hafta 2 — Girdi denetimi.** Kod deposunda `donem/Hafta02.java` dosyasını çalıştırın. Önceki haftaya göre eklenen kuralı ve bunu sınayan bir girdiyi yazın.

## Ek görevler

**İsteğe bağlı · İleri düzey · görev başına 15–25 dk.** Bu süre ana çalışmaya dahil değildir.

1. **`OrtalamaHesapla.java`.** Üç `int` vize notundan (70, 85, 92) ortalamayı `double` olarak hesaplayın ve iki basamağa yuvarlayarak `Ortalama: 82.33` satırını üretin.
   İpucu: Toplamı 3 yerine `3.0` ile bölün ya da toplamı önce `double`'a çevirin.
2. **`DersKoduAyristir.java`.** `"  bm204  "` metnini `strip` ve `toUpperCase` ile düzeltin. `substring` ile bölüm kodunu, `Integer.parseInt` ile numarayı ayırıp `BM204 | bölüm: BM | numara: 204` satırını yazdırın.
   İpucu: Bölüm kodu ilk iki karakterdir ve `substring(0, 2)` ikinci indeksi dışarıda bırakır.
3. **`HarfNotuDonusturucu.java`.** 0–100 arası puanı `switch` ifadesiyle harf notuna çevirin ve `85 -> BA` biçiminde yazdırın. Eşlemeye `CC`, `DC` ve `DD` notlarını ekleyin, 50–59 aralığını ayrı bir kuralla ayırmak için blok gövdeli bir durumda `yield` kullanın.
   İpucu: 100 puanı ve 90'lı dilimi `case 10, 9` ile birleştirin.
4. **`NotIstatistikleri.java`.** `int[] notlar = {72, 45, 88, 91, 60}` dizisi üzerinde `for-each` ile en yüksek, en düşük, ortalama ve 50 ve üzeri not sayısını bulun. Beklenen satır `En yüksek: 91, en düşük: 45, ortalama: 71.2, geçen: 4` olmalıdır.
   İpucu: En yüksek ve en düşük değere dizinin ilk elemanıyla başlayın.
5. **`KayitDogrulayici.java`.** Ders kodları `{"BM201", "BM203", "MAT101", "FIZ102"}` ve kredileri `{6, 5, 4, 4}` olan listeyi 18 kredilik sınırla doğrulayın. Toplamı `Math.addExact` ile hesaplayın, sınırı aşan dersi reddedip döngüyü bitirin ve sonucu bir metin bloğuyla raporlayın.
   İpucu: Yeni toplamı önce ayrı bir değişkende hesaplayın, sınırı aşmıyorsa asıl toplama atayın.

## Çözümler

### Görev 1

**A.** `==` iki ayrı nesne için `false` verir, `equals` içeriği karşılaştırır. Sonucu atanmayan `toUpperCase` çağrısı `dersKodu` değişkenini değiştirmez. `45 / 60` tamsayı bölmesiyle 0 olduğu için çarpım da 0 kalır. Varsayılan HotSpot ayarlarında 20250001 için iki ayrı `Integer` görülür. Dil belirtimi bu sayı için referans kimliğini garanti etmez. Numaralar 100 yapıldığında bu kutulanan tamsayı sabitleri için `==` sonucu `true` olur. Değer eşitliğini `equals` ile sınayın.

<!-- OUTPUT_FOR: ch02_tipler_kontrol_lab_code_001 -->
```text
YANLIŞ == : false
DOĞRU equals : true
YANLIŞ: bm201
DOĞRU: BM201
YANLIŞ: 0.0 DOĞRU: 75.0
YANLIŞ == : false DOĞRU equals : true
```

**B.** `'A' + 1` ifadesi 66'dır, `(char)` dönüşümü bunu `B` yapar ve `'7' - '0'` rakamın değeri olan 7'yi verir. `5 / 2` önce 2 olur, `2 * 2.0` ise 4,0 verir. `(double) (7 / 2)` kesri kaybedilmiş 3 değerini dönüştürür, `(double) 7 / 2` ise bölmeden önce dönüştürür. 235 için bölüm 78, kalan 1'dir. Otuz günün milisaniye karşılığı `int` aralığını aştığı için çarpım taşar. Son satırda önce `1 + 2` toplanır, sonra metin birleştirmesi başlar. `L` eki ile çarpım 2592000000 verir, `Math.multiplyExact` ise `ArithmeticException` fırlatır.

<!-- OUTPUT_FOR: ch02_tipler_kontrol_lab_code_002 -->
```text
66 B 7
4.0
3.0 3.5
78 1 78.33333333333333
-1702967296
3345
```

**C.** `ad` değişmez, çünkü yeni nesne atanmamıştır. `new String` ayrı nesne oluşturur, `equals` ve `equalsIgnoreCase` içeriğe bakar. `'E' - 'R'` -13'tür. `"BM"` metni `"BM201"`in önekidir ve sonuç uzunluk farkı olan -3'tür. `substring(3, 7)` dört karakter alır. `split` ortadaki boş parçayı korur. `StringBuilder` ise yerinde ters çevrilir. Türkçe dil ayarında `i` harfi `İ` olur, bu yüzden kod karşılaştırmasında `Locale.ROOT` kullanılır.

<!-- OUTPUT_FOR: ch02_tipler_kontrol_lab_code_003 -->
```text
ali
false true true
-13 -3
gram 4
402MB 5
TITLE TİTLE
```

**D.** 64 için `64 / 10` 6'dır ve blok gövdeli durum seçilir. `while` koşulu başta yanlış olduğundan gövde hiç çalışmaz, `do-while` gövdesi ise bir kez çalışır. `for` döngüsünde 1 atlanır, 3'te döngü biter. Ters bölü satır sonunu bastırdığı için metin tek satırdır. 55 için durum "Geçer (sınırda)", 100 için "Başarılı" olur.

<!-- OUTPUT_FOR: ch02_tipler_kontrol_lab_code_004 -->
```text
Geçer (orta)
sayac=1
0;2;
Nesneye Yönelik Programlama | 1 satır
```

**E.** (1) 500 dilin referans eşitliğini garanti ettiği aralığın dışındadır. Varsayılan HotSpot ayarlarında `==` sonucu `false` olur, doğru karşılaştırma `equals`'tır. (2) `var` ile bildirilen değişkenin tipi `int` olarak sabitlenir ve metin ataması derlenmez. (3) `7 / 2` tamsayı bölmesiyle 3 olur ve `double`'a 3,0 olarak atanır. (4) Ok sözdiziminde düşme yoktur, `break` gerekmez. (5) `(int)` dönüşümü keser ve 3 verir, yuvarlamak için `Math.round` kullanılır. (6) `String` değişmezdir. `replace` sonucu döndürür. Örneğin aranan karakter metinde yoksa `replace(char, char)` aynı referansı döndürür.

### Görev 2

Üç düzeltme birlikte gerekir: bölmeden önce `double`'a dönüştürmek, `(int)` kesmesi yerine `Math.round` kullanmak ve koşulu `>= 60` yapmak. Ortalama 59,67 olur, 60'a yuvarlanır ve öğrenci geçer. Derleyici deneylerinde ilk dört değişiklik derleme hatası verir. Noktalı virgülün silinmesi sözdizimi hatası, diğer üçü tip hatasıdır. `<=` ise mantık hatasıdır ve `for-each` döngüsü bu sınır hatasını imkânsız kılar.

<!-- CODE_META
code_id: ch02_tipler_kontrol_lab_code_007
file: NotHesaplayici.java
validation_mode: runnable
language: java
-->
```java
public class NotHesaplayici {
    public static void main(String[] args) {
        // Üç sınav notundan ortalama ve geçme durumu hesaplanır
        // Düzeltme: kesirli bölme, yuvarlama ve sınırı da kapsayan koşul
        int[] sinavNotlari = {60, 59, 60};
        int toplamNot = 0;
        for (int sira = 0; sira < sinavNotlari.length; sira++) {
            toplamNot += sinavNotlari[sira];
        }
        double ortalama = (double) toplamNot / sinavNotlari.length;
        int tamOrtalama = (int) Math.round(ortalama);
        var dersKredisi = 6;
        String durum;
        if (tamOrtalama >= 60) {
            durum = "Geçti";
        } else {
            durum = "Kaldı";
        }
        System.out.println("Toplam: " + toplamNot + ", ortalama: " + ortalama + ", tam: " + tamOrtalama);
        System.out.println(durum + " (" + dersKredisi + " kredi)");
    }
}
```
<!-- OUTPUT_FOR: ch02_tipler_kontrol_lab_code_007 -->
```text
Toplam: 179, ortalama: 59.666666666666664, tam: 60
Geçti (6 kredi)
```

### Görev 3

Tamamlanmış programda `for` döngüsü her derse bir harf notu, ikinci `switch` ifadesi de bir katsayı atar. `Math.addExact` kredi toplamını korur. `enYuksekNot` başlangıçta `null`'dır ve `||` kısa devresi sayesinde ilk turda açılmaya çalışılmaz. `agirlikliPuan / toplamKredi` bölümünde `int` kendiliğinden `double`'a genişler. `(int) (100.0 * kalanDersler.size() / dersKodlari.length)` ise bilerek yapılan bir daraltmadır. Metin bloğu raporu şablonlar ve `%%` biçim belirleyicisinde yüzde işaretini ifade eder. GANO, 51,5 ağırlıklı puanın 19 krediye bölünüp iki basamağa yuvarlanmasıyla 2,71 olur. Çizelgedeki virgüller yalnızca son ders dışındaki parçalardan sonra eklenir. Programınız aynı satırları farklı bir yoldan üretiyorsa, örneğin çizelgeyi `String.join` ile kuruyorsa bu da geçerli bir çözümdür.

<!-- CODE_META
code_id: ch02_tipler_kontrol_lab_code_008
file: BolumUygulamasi.java
validation_mode: runnable
language: java
-->
```java
import java.util.ArrayList;
import java.util.List;

public class BolumUygulamasi {
    public static void main(String[] args) {
        // Girdi verisi: ilkel dizileri ve var ile çıkarım
        var ogrenciAdi = "Elif Çifci";
        String[] dersKodlari = {"BM201", "BM203", "MAT101", "FIZ102"};
        int[] krediler = {6, 5, 4, 4};
        int[] basariPuanlari = {72, 88, 45, 91};

        int toplamKredi = 0;
        double agirlikliPuan = 0.0;
        Integer enYuksekNot = null;
        List<String> kalanDersler = new ArrayList<>();
        var notCizelgesi = new StringBuilder();

        // for döngüsü: her ders için harf notu ve katsayı üretilir
        for (int sira = 0; sira < dersKodlari.length; sira++) {
            int puan = basariPuanlari[sira];

            // switch ifadesi: 60 altı FF kabul edilir
            String harfNotu = switch (puan / 10) {
                case 10, 9 -> "AA";
                case 8 -> "BA";
                case 7 -> "BB";
                case 6 -> "CB";
                default -> "FF";
            };
            double katsayi = switch (harfNotu) {
                case "AA" -> 4.0;
                case "BA" -> 3.5;
                case "BB" -> 3.0;
                case "CB" -> 2.5;
                default -> 0.0;
            };

            // Math.addExact toplamda sessiz taşmayı önler
            toplamKredi = Math.addExact(toplamKredi, krediler[sira]);
            agirlikliPuan += katsayi * krediler[sira];

            // Kısa devre: null olan sarmalayıcı açılmadan önce denetlenir
            if (enYuksekNot == null || puan > enYuksekNot) {
                enYuksekNot = puan;
            }
            if (katsayi == 0.0) {
                kalanDersler.add(dersKodlari[sira]);
            }
            notCizelgesi.append(dersKodlari[sira]).append('=').append(harfNotu);
            if (sira < dersKodlari.length - 1) {
                notCizelgesi.append(", ");
            }
        }

        // Genişletme (int -> double) ve daraltma ((int) dönüşümü)
        double gano = agirlikliPuan / toplamKredi;
        double yuvarlanmisGano = Math.round(gano * 100) / 100.0;
        int kalanOran = (int) (100.0 * kalanDersler.size() / dersKodlari.length);
        String durum = yuvarlanmisGano >= 2.0 ? "Başarılı" : "Koşullu";
        String kalanMetni = kalanDersler.isEmpty() ? "yok" : String.join(", ", kalanDersler);

        // Metin bloğu: çok satırlı rapor şablonu
        String rapor = """
                Öğrenci   : %s
                Dersler   : %s
                Kalan     : %s (%%%d)
                En yüksek : %d
                GANO      : %s (%s)
                """.formatted(ogrenciAdi, notCizelgesi, kalanMetni, kalanOran,
                enYuksekNot, yuvarlanmisGano, durum);
        System.out.print(rapor);
    }
}
```
<!-- OUTPUT_FOR: ch02_tipler_kontrol_lab_code_008 -->
```text
Öğrenci   : Elif Çifci
Dersler   : BM201=BB, BM203=BA, MAT101=FF, FIZ102=AA
Kalan     : MAT101 (%25)
En yüksek : 91
GANO      : 2.71 (Başarılı)
```

### Ek görevler

İlk dört görevin beklenen satırları görev metinlerinde verilmiştir. Birinci görevde 247'nin 3,0'a bölümü 82,333 olur ve iki basamağa yuvarlanır. İkinci görevde numara `substring(2)` ile alınıp `Integer.parseInt` ile sayıya çevrilir. Üçüncü görevde 100 ve 90'lı puanlar aynı etiketi paylaşır. Dördüncü görevde ortalama için toplam 356, `double`'a çevrilerek 5'e bölünür. Beşinci görevin bir çözümü aşağıdadır. BM201, BM203 ve MAT101 toplam 15 kredi getirir. FIZ102 eklenince toplam 19 olacağı için ders reddedilir ve döngü biter.

<!-- CODE_META
code_id: ch02_tipler_kontrol_lab_code_009
file: KayitDogrulayici.java
validation_mode: runnable
language: java
-->
```java
public class KayitDogrulayici {
    public static void main(String[] args) {
        String[] dersKodlari = {"BM201", "BM203", "MAT101", "FIZ102"};
        int[] krediler = {6, 5, 4, 4};
        int krediSiniri = 18;
        int toplamKredi = 0;
        StringBuilder eklenenler = new StringBuilder();
        String reddedilen = "yok";

        for (int sira = 0; sira < dersKodlari.length; sira++) {
            // Math.addExact taşmayı sessizce geçirmez
            int yeniToplam = Math.addExact(toplamKredi, krediler[sira]);
            if (yeniToplam > krediSiniri) {
                reddedilen = dersKodlari[sira];
                break;
            }
            toplamKredi = yeniToplam;
            if (eklenenler.length() > 0) {
                eklenenler.append(", ");
            }
            eklenenler.append(dersKodlari[sira]);
        }

        String rapor = """
                Kayıt raporu
                Eklenen: %s
                Reddedilen: %s
                Toplam kredi: %d / %d
                """.formatted(eklenenler, reddedilen, toplamKredi, krediSiniri);
        System.out.print(rapor);
    }
}
```
<!-- OUTPUT_FOR: ch02_tipler_kontrol_lab_code_009 -->
```text
Kayıt raporu
Eklenen: BM201, BM203, MAT101
Reddedilen: FIZ102
Toplam kredi: 15 / 18
```
