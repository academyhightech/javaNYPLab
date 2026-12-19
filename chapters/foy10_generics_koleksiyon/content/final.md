---
title: "Föy 10: Generics ve Koleksiyonlar"
subtitle: "Java ile Nesneye Yönelik Programlama — Laboratuvar Kitabı"
author: "Prof. Dr. İsmail KIRBAŞ"
date: "2027"
lang: tr-TR
documentclass: report
toc: true
toc-depth: 3
numbersections: true
project-alias: java-ile-nesneye-yonelik-programlama-lab
chapter-alias: foy10_generics_koleksiyon
chapter_id: foy10_generics_koleksiyon
chapter_type: core
automation_profile: academic_technical_book_v1
numbering: auto
qr_policy: none
companion-chapter: ch10_generics_koleksiyon
---

# Föy 10: Generics ve Koleksiyonlar

## Bu föyde

Bu föy isteğe bağlıdır. Bölüm 10'u okuduktan sonra bir öğretim elemanı olmadan çalışabilirsiniz. Yaklaşık 75–90 dakika ayırın. İlk görev için 20 dakika, hata ayıklama için 15–20 dakika, seçmeli ders yerleştirmesi için 40–50 dakika planlayabilirsiniz. Tahminleri veya kodu önce kendiniz hazırlayın, ardından sonda verilen çözümlere bakın.

- Generic sınıf ve metotta girdiyle dönüş tipini birlikte izleyin.
- Aynı başvuruların liste, küme ve eşlemde koruduğu bilgileri karşılaştırın.
- Ardışık silmelerde öğe atlayan kodu yineleyiciyle düzeltin.
- Aday önceliği, tercih sırası ve rapor sırasını ayrı yapılarla uygulayın.

**Bölüm Kod Deposu:** Bu föydeki Java programlarının ve çözümlerinin tamamına GitHub üzerinden erişebilirsiniz: [javaNYPKodlar — Föy 10](https://github.com/bmdersleri/javaNYPKodlar/tree/main/lab/foy10_generics_koleksiyon)

![Kod sayfası QR](assets/foy10_generics_koleksiyon_qr_sayfa.png){width=2cm}

## Hazırlık

Terminalde `java -version` ile JDK 25'i doğrulayın. Kurulum için Bölüm 1'e başvurun. Çalışma klasörünüze her örneği verilen dosya adıyla UTF-8 olarak kaydedin. Örneğin `java KutuTahmini.java` o kaynak dosyayı tek başına çalıştırır. Farklı örneklerde aynı adlı yardımcı tipler yer aldığından her programı ayrı çalıştırın. İlk tahminlerinizi kâğıt üzerinde satır satır saklayın. Çalıştırmada farklı sonuç gördüğünüz ilk satırı işaretleyin ve farkı oluşturan çağrıyı bulun.

## Görev 1: Kodu oku, çıktıyı tahmin et

**Temel düzey · 20 dk.**

Her örnekte önce çıktı satırının hangi nesneden ve hangi çağrıdan geldiğini yazın. Bir öğe için yanlış sırayı öngördüyseniz değişkenin liste, küme ya da eşlem olarak mı bildirildiğini kontrol edin. Bir değer görünmüyorsa bu durumun baştan saklanmamış olması ile sonradan silinmesi veya aynı anahtara başka değer yazılması arasında ayrım yapın. Bu dört programın özgün çıktıları çözümlerdedir. Ek denemeleri kaynakların ayrı kopyalarında yapın.

Tahmin kâğıdında her programın yanına bir de “saklanan bilgi” sütunu açın. Örneğin bir kutudan elde edilen nesne, kendisini okuyan kodun beklediği tipte olabilir. Bir eşlemden elde edilen sayı ise dört başvurunun hangi sırayla geldiğini açıklamayabilir. Bu iki doğruluğu ayrı düşünün. Sınıfın doğru derlenmesi, seçtiğiniz koleksiyonun kayıt geçmişini saklama isteğini karşıladığını göstermez.

### Aynı kutu sınıfı, farklı tipler

İlk kutuya hangi iki dersin eklendiğini işaretleyin. İkinci kutuda ne tür bir öğe bulunduğunu yazın. Çıktıda dersin kodunu, ilk kutunun boyutunu ve öğrencinin numarasını ayrı satırlarda tahmin edin. Her iki `al(0)` işlemi aynı imzalı sınıf metoduna gelir. Dönüş tipinin hangi sol taraf bildiriminden çıkarıldığını Bölüm 10, Şekil 10.1 ile karşılaştırın.

Deneme kopyasında ders kutusuna bir öğrenci eklemeye çalışın. Derleyicinin ekleme çağrısının hangi argümanını işaret ettiğini not edin ve yanlış satırı kaldırın. Sonra aynı yanlış nesne kabı `Object` kabul etseydi, sorun onu ders olarak okuyan koda kadar görünür müydü, bir cümleyle açıklayın. Bu denemeyi yaparken özgün çalışan programı değişmeden saklayın.

<!-- CODE_META
code_id: ch10_generics_koleksiyon_lab_code_001
file: KutuTahmini.java
validation_mode: runnable
language: java
-->
```java
import java.util.ArrayList;
import java.util.List;

public class KutuTahmini {
    public static void main(String[] args) {
        KayitKutusu<Ders> kutu = new KayitKutusu<>();
        kutu.ekle(new Ders("NYP101"));
        kutu.ekle(new Ders("NYP102"));
        Ders ilk = kutu.al(0);
        System.out.println("İlk ders: " + ilk.getKod());
        System.out.println("Kutunun boyutu: " + kutu.boyut());
        KayitKutusu<Ogrenci> adaylar = new KayitKutusu<>();
        adaylar.ekle(new Ogrenci("20270001", 342, List.of("NYP301")));
        System.out.println("İlk öğrenci: " + adaylar.al(0).getNumara());
    }
}

final class KayitKutusu<T> {
    private final ArrayList<T> ogeler = new ArrayList<>();

    public void ekle(T oge) { ogeler.add(oge); }

    public T al(int indeks) { return ogeler.get(indeks); }

    public int boyut() { return ogeler.size(); }
}

final class Ders {
    private final String kod;

    Ders(String kod) { this.kod = kod; }

    String getKod() { return kod; }
}

final class Ogrenci {
    private final String numara;
    private final int ortalama;
    private final List<String> tercihler;

    Ogrenci(String numara, int ortalama, List<String> tercihler) {
        this.numara = numara;
        this.ortalama = ortalama;
        this.tercihler = List.copyOf(tercihler);
    }

    String getNumara() {
        return numara;
    }

    int getOrtalama() {
        return ortalama;
    }

    List<String> getTercihler() {
        return tercihler;
    }
}
```

### Son öğenin dönüş tipi

İlk öğeyi okuyan bölüm örneğinden hareketle hazırlanan `sonOge` metodunun dört ayrı çağrısına bakın. Çok öğeli dizge ve kredi listesi, tek öğeli dizge listesi ve boş tamsayı listesini ayrı yazın. `sonOge` dönüş değerinin ilk iki çağrıda hangi değişken tipine atandığını işaretleyin. Boş listenin son indeksi geçerli olmadığında çağrı, `get` işlemine ulaşmadan önce nasıl biter? Programı çalıştırdıktan sonra aynı metodu iki öğeli bir öğrenci listesiyle çağırabilmek için metot bildirimini değiştirmeniz gerekip gerekmediğini açıklayın.

<!-- CODE_META
code_id: ch10_generics_koleksiyon_lab_code_002
file: SonOgeTahmini.java
validation_mode: runnable
language: java
-->
```java
import java.util.List;

public class SonOgeTahmini {
    static <T> T sonOge(List<T> liste) {
        if (liste.isEmpty()) { throw new IllegalArgumentException("Liste boş"); }
        return liste.get(liste.size() - 1);
    }

    public static void main(String[] args) {
        String kod = sonOge(List.of("NYP102", "NYP101", "NYP103"));
        int kredi = sonOge(List.of(4, 2));
        System.out.println("Son kod: " + kod);
        System.out.println("Son kredi: " + kredi);
        System.out.println("Tek kod: " + sonOge(List.of("NYP104")));
        try {
            sonOge(List.<Integer>of());
        } catch (IllegalArgumentException hata) {
            System.out.println(hata.getMessage());
        }
    }
}
```

### Dört başvuru, üç görünüm

Kâğıtta önce başvuruları geliş sırasıyla yazın. İkinci sütunda farklı kodları, üçüncü sütunda her kodun başvuru sayısını gösterin. Çıktıdaki eşlem bir `TreeMap` olduğundan sayılar kod sırasıyla sunulur. Aynı gösterimi `HashMap` ile oluştursanız hangi değerler değişmeden kalır, hangi çıktı varsayımını kaldırmanız gerekir? Sıralanmamış bir kümenin gezinme sırasını tahmin etmeye çalışmayın. Program kümenin boyutunu ölçer.

Sabit lista ekleme denemesinde, hataya rağmen önceki bütün çıktıların neden görünür olduğunu inceleyin. Deneme kopyasında değiştirilebilir bir kopya kurup eklemeyi onun üzerinde yapın. Sabit liste ile kopyanın boyutunun ayrı ayrı nasıl değiştiğini gözleyin.

<!-- CODE_META
code_id: ch10_generics_koleksiyon_lab_code_003
file: BasvuruGorunumleri.java
validation_mode: runnable
language: java
-->
```java
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.TreeMap;
public class BasvuruGorunumleri {
    public static void main(String[] args) {
        List<String> basvurular = new ArrayList<>(List.of("NYP102", "NYP101", "NYP102", "NYP103"));
        Set<String> kodlar = new HashSet<>(basvurular);
        Map<String, Integer> sayilar = new TreeMap<>();
        for (String kod : basvurular) {
            sayilar.put(kod, sayilar.getOrDefault(kod, 0) + 1);
        }
        System.out.println("Başvuru sırası: " + basvurular);
        System.out.println("Farklı kod sayısı: " + kodlar.size());
        System.out.println("Kod başına başvuru: " + sayilar);
        List<String> sabitListe = List.of("NYP101", "NYP102");
        Set<String> sabitKume = Set.of("NYP101", "NYP102");
        Map<String, Integer> sabitEslem = Map.of("NYP101", 30, "NYP102", 20);
        System.out.println("Kod tanımlı mı? " + sabitKume.contains("NYP101"));
        System.out.println("Kontenjan: " + sabitEslem.get("NYP101"));
        try {
            sabitListe.add("NYP103");
        } catch (UnsupportedOperationException hata) {
            System.out.println(hata.getClass().getSimpleName());
        }
    }
}
```

### Krediye göre aynı, koda göre ayrı

İki dersin kodu ve kredisi için birer sütun hazırlayın. Koda göre eşitlik kullanan kümenin kaç üye tutacağını tahmin edin. Sonra kredi karşılaştırmasının işaretini bulun. İkinci ders kredi kümesinde ayrı bir üye olarak kalır mı? Aynı karşılaştırıcıyı alan eşlemde iki `put` çağrısı hangi eşlemeyi oluşturur ve ikinci çağrı hangi önceki değeri döndürür? Bir ekleme başarısızlığı ile bir eşleme değerinin değiştirilmesini aynı olay gibi yorumlamayın.

Deneme kopyasında yalnız ikinci dersin kredisini dört yapın. Küme boyutlarından ve eşlem sonucundan hangilerinin farklılaşacağını düşünün. Özgün örnekteki sonuç, kodların aynı olduğuna değil, karşılaştırıcının kredi eşitliğine sıfır döndürmesine bağlıdır. Tahminlerinizi Bölüm 10, Şekil 10.4 ile karşılaştırabilirsiniz.

<!-- CODE_META
code_id: ch10_generics_koleksiyon_lab_code_004
file: KumeVeAnahtarTahmini.java
validation_mode: runnable
language: java
-->
```java
import java.util.*;
public class KumeVeAnahtarTahmini {
    public static void main(String[] args) {
        Ders ilk = new Ders("NYP101", 3);
        Ders ikinci = new Ders("NYP102", 3);
        Set<Ders> kodKumesi = new HashSet<>(List.of(ilk, ikinci));
        Set<Ders> krediKumesi = new TreeSet<>(new KrediyeGore());
        krediKumesi.add(ilk);
        System.out.println("Farklı kodlu ders eklendi: " + krediKumesi.add(ikinci));
        System.out.println("Kredi kümesi boyutu: " + krediKumesi.size());
        System.out.println("Kod kümesi boyutu: " + kodKumesi.size());
        Map<Ders, String> rapor = new TreeMap<>(new KrediyeGore());
        rapor.put(ilk, "İlk kayıt");
        System.out.println("Önceki değer: " + rapor.put(ikinci, "İkinci kayıt"));
        System.out.println("Anahtar sayısı: " + rapor.size());
    }
}
final class KrediyeGore implements Comparator<Ders> {
    @Override public int compare(Ders sol, Ders sag) { return Integer.compare(sol.getKredi(), sag.getKredi()); }
}
final class Ders {
    private final String kod;
    private final int kredi;
    Ders(String kod, int kredi) {
        this.kod = kod;
        this.kredi = kredi;
    }
    int getKredi() { return kredi; }
    @Override public boolean equals(Object diger) { return diger instanceof Ders && kod.equals(((Ders) diger).kod); }
    @Override public int hashCode() { return kod.hashCode(); }
}
```

## Görev 2: Hata ayıklama

**Orta düzey · 20 dk.**

Bekleme listesindeki dolu dersler kaldırılmalıdır. `NYP101`, `NYP102` ve `NYP104` dolu olduğundan başlangıçtaki dört koddan yalnız `NYP103` kalmalıdır. Hatalı program istisna vermeden biter, ancak `NYP102` çıktıda kalır. Dolu kümesini veya bekleme listesini değiştirerek belirtiyi gizlemeyin. Amacınız, doğru küme üyeliği denetiminin niçin bazı öğelere hiç uygulanmadığını bulmaktır.

<!-- CODE_META
code_id: ch10_generics_koleksiyon_lab_code_005
file: IndeksleSilme.java
validation_mode: runnable
language: java
-->
```java
import java.util.ArrayList;
import java.util.List;
import java.util.Set;

public class IndeksleSilme {
    public static void main(String[] args) {
        List<String> bekleyenler = new ArrayList<>(List.of("NYP101", "NYP102", "NYP103", "NYP104"));
        Set<String> dolu = Set.of("NYP101", "NYP102", "NYP104");
        for (int i = 0; i < bekleyenler.size(); i++) {
            if (dolu.contains(bekleyenler.get(i))) {
                bekleyenler.remove(i);
            }
        }
        System.out.println("Kalan: " + bekleyenler);
        System.out.println("Dolu NYP102 kaldı mı? " + bekleyenler.contains("NYP102"));
    }
}
```
<!-- OUTPUT_FOR: ch10_generics_koleksiyon_lab_code_005 -->
```text
Kalan: [NYP102, NYP103]
Dolu NYP102 kaldı mı? true
```

1. **Birinci ipucu.** İlk yinelemede denetlenen kodu, silmeden sonraki listeyi ve sonraki döngünün indeksini ayrı yazın. İkinci kez bakılan kod, başlangıçtaki ikinci kod mu?
2. **İkinci ipucu.** Sıfırıncı konumdaki öğe silindiğinde arkasındaki öğeler bir konum sola kayar. İndeksin bir artması ile listenin kayması iki ayrı değişikliktir. İlk üç adımı eski listeyle değil her adımdan sonra oluşan listeyle izleyin.
3. **Üçüncü ipucu.** `Iterator<String>` kullanın. Her öğeyi `next()` ile alın. Dolu bulunan öğeyi liste referansından değil aynı yineleyicinin `remove()` çağrısıyla çıkarın. Önce bir öğeyi okuyun, sonra o çağrının döndürdüğü öğeyi gerekirse silin.

Düzeltmeyi ana girdiyle denediğinizde yalnız `[NYP103]` kalmalı. Ayrıca üç ardışık dolu kod ile iki açık kod kullanın. Örneğin `NYP101, NYP102, NYP104, NYP103, NYP105` girişinde son iki kodun başlangıçtaki göreli sırasını koruduğunu denetleyin. Boş listede `next()` çağrısı yapılmamasını, iki açık başvuru aynı kodsa ikisinin de tutulmasını ayrıca sınayın. Bu sonraki denemeler, düzeltmenin bir rastlantı olarak yalnızca ilk girişte çalışmadığını gösterir.

İndeksli denemenin ilk üç adımını bir çizelgede izleyin. İlk satırda silmeden önce 0 konumunda hangi dersin durduğunu ve yeni 0 konumunun ne olduğunu yazın. İkinci satırda programın gerçekte ziyaret ettiği kodu bulun. Son sütuna ise ziyaret edilmesi gerekirken görünmeyen kodu koyun. Aynı çizelgeyi yineleyiciyle doldurduğunuzda hangi indeksin güncellendiğine ilişkin bir değişkeniniz olmayacak. Bunun yerine `next()` ile hangi öğenin alındığını ve `remove()` çağrısının o öğeye uygulandığını not edin.

Bir istisna almamanızın iş kuralının doğru olduğu anlamına gelmediğini bu örnekle gözleyebilirsiniz. İndeksli sürüm, kalan listeyi makul bir çıktı olarak oluşturur. Ancak kümede dolu olduğu bilinen bir ders hiç kontrol edilmediği için sonuç yanlıştır. Geliştirilmiş `for` içinde listeyi doğrudan değiştirmek başka bir belirtidir. Orada yineleyicinin yapısal değişiklik kontrolü devreye girebilir. İki belirtiyi aynı sebeple oluşmuş tek bir hata gibi adlandırmadan, hangi dolaşım yolunun kullanıldığını önce belirleyin.

## Görev 3: Mini uygulama — Seçmeli ders yerleştirme

**İleri düzey · 45 dk.**

Bir dönem için aynı anda gelen beş adayın tercihlerini işleyin. Her aday en çok bir derse yerleşebilir. Öncelik yüksek ortalama, eşitlik hâlinde artan öğrenci numarasıdır. Bir öğrenciye sıra geldiğinde tercih listesi yazıldığı sırayla denenir. Uygun yer bulunursa o dersin kalan sayısı bir azalır ve adayın sıradaki tercihine geçilmez. Raporda ders kodlarının ve yerleşemeyen öğrenci numaralarının sırası farklı sözleşmelerle belirlenir.

### Adım 1 — Girdileri ve iki farklı sırayı kaydedin

`YerlestirmeBaslangici.java` dosyasını çalıştırın. Beş öğrencinin geliş sırasını kâğıda yazın. Ortalama alanı yüzde birimleriyle tutulur. `342` değeri 3,42'yi gösterir. Ayrı bir sütunda adayların sıralama uygulanırsa nasıl dizileceğini tahmin edin. İlk çalıştırmada henüz bu sıralamayı kodlamayın. Başlangıç dosyasını saklayın ve `SecmeliDersYerlestirme.java` adına sahip bir kopya oluşturun. Public sınıf adını da aynı biçimde değiştirin.

<!-- CODE_META
code_id: ch10_generics_koleksiyon_lab_code_006
file: YerlestirmeBaslangici.java
validation_mode: runnable
language: java
-->
```java
import java.util.ArrayList;
import java.util.List;
import java.util.Map;

public class YerlestirmeBaslangici {
    public static void main(String[] args) {
        List<Ogrenci> adaylar = new ArrayList<>(List.of(
                new Ogrenci("20270003", 342, List.of("NYP301", "NYP302")),
                new Ogrenci("20270001", 342, List.of("NYP301")),
                new Ogrenci("20270002", 365, List.of("NYP302", "NYP301")),
                new Ogrenci("20270004", 310, List.of("NYP303", "NYP301")),
                new Ogrenci("20270005", 300, List.of("NYP302"))));
        Map<String, Integer> kontenjan = Map.of("NYP301", 1, "NYP302", 2, "NYP303", 0);
        for (Ogrenci aday : adaylar) {
            System.out.println(aday.getNumara() + " | " + aday.getOrtalama() + " | " + aday.getTercihler());
        }
        System.out.println("NYP301 başlangıç: " + kontenjan.get("NYP301"));
    }
}

final class Ogrenci {
    private final String numara;
    private final int ortalama;
    private final List<String> tercihler;

    Ogrenci(String numara, int ortalama, List<String> tercihler) {
        this.numara = numara;
        this.ortalama = ortalama;
        this.tercihler = List.copyOf(tercihler);
    }

    String getNumara() {
        return numara;
    }

    int getOrtalama() {
        return ortalama;
    }

    List<String> getTercihler() {
        return tercihler;
    }
}
```
<!-- OUTPUT_FOR: ch10_generics_koleksiyon_lab_code_006 -->
```text
20270003 | 342 | [NYP301, NYP302]
20270001 | 342 | [NYP301]
20270002 | 365 | [NYP302, NYP301]
20270004 | 310 | [NYP303, NYP301]
20270005 | 300 | [NYP302]
NYP301 başlangıç: 1
```

**Kendini denetle**

- Geliş sırasının ilk kodu `20270003`, son kodu `20270005` olmalı.
- `20270003` için tercihler `[NYP301, NYP302]` sırasıyla görülmeli.
- Başlangıçtaki `NYP301` kontenjanı 1 olmalı. Diğer dersler için kendi kontrol tablonuza 2 ve 0 yazın.

### Adım 2 — Adayları iki ölçütle sıralayın

`YerlestirmeSirasi` adlı bir `Comparator<Ogrenci>` yazın. `Integer.compare` ile yüksek ortalamayı öne alın. Sonuç sıfırsa öğrenci numaralarını artan düzende karşılaştırın. `adaylar.sort(new YerlestirmeSirasi())` çağrısını yerleştirme başlamadan önce yapın. Listeyi önce ayrı bir yazdırma denemesinde gözleyebilirsiniz. Adayların önceliğini belirlemek, içlerinde taşıdıkları tercih listelerinin sırasını değiştirmez.

**Kendini denetle**

- İlk iki öğrenci `20270002` ve `20270001` olmalı.
- Aynı ortalamadaki `20270001`, `20270003`'ten önce görülmeli.
- Not ortalaması düşüğe doğru sıralanmıyorsa `Integer.compare` argümanlarının sırasına bakın.

Aynı ortalamadaki iki öğrenci için küçük bir karşılaştırma tablosu hazırlayın. Geliş sırasına bakarsanız `20270003` önce görünür. Numara ölçütü kullanılırsa `20270001` önce gelir. Ayrı bir deneme kopyasında yalnız not ölçütüyle sıralayın ve iki adayın geliş sırasını koruduğunu gözleyin. Yerleştirme tamamlanmadan önce bu denemeyi yapmanız, sonraki kontenjan farkının hatalı bir azaltmadan mı yoksa farklı aday önceliğinden mi kaynaklandığını ayırt etmenize yardım eder.

### Adım 3 — Kontenjanı değiştirilebilir bir eşlemde tutun

Başlangıç `Map.of` eşlemesinden yeni bir `HashMap<String, Integer>` kurun. Adayın tercihlerini sırayla gezin. `getOrDefault(kod, 0)` ile o kodun boş yerini bulun. Pozitif sayı görüldüğünde bir azaltın. Ayrı kontrol tablonuzda her adaydan sonra hangi kodun kalan yer sayısının değiştiğini kaydedin. Bir aday yerleştiğinde tercih döngüsünü bitirin. İlk tercih doluysa sıradaki tercih değerlendirilir.

**Kendini denetle**

- İlk aday `NYP302` kontenjanını 2'den 1'e indirmeli.
- İkinci adaydan sonra `NYP301` için boş yer 0 olmalı.
- `UnsupportedOperationException` alırsanız güncellenen nesnenin başlangıç `Map.of` eşlemi mi, yoksa onun değiştirilebilir kopyası mı olduğunu kontrol edin.

### Adım 4 — Sonuçları gruplandırın

`TreeMap<String, List<String>>` içinde ders başına öğrenci numarası listesi saklayın. `listeyeEkle` generic metodunda, bir anahtar ilk kez kullanıldığında boş liste oluşturun ve öğrenciyi o listeye ekleyin. Bir aday bütün tercihlerini tüketirse numarasını `TreeSet<String>` içindeki yerleşemeyenlere ekleyin. Aynı öğrenciyi hem bir ders listesine hem yerleşemeyenler kümesine yazmamak için iç döngünün sonucunu dış döngüde kontrol edin.

**Kendini denetle**

- `NYP301` listesinde yalnız `20270001` olmalı.
- `NYP302` için `20270002` önce, `20270003` sonra görünmeli.
- Yalnız ilk kez karşılaşılan anahtarda yeni liste kurulmalı. Her eklemede yeni liste kurmak önceki öğrenciyi kaybettirir.

### Adım 5 — İki raporu ayırın ve sınırları deneyin

Yerleşenler raporunu `entrySet()` üzerinden kod sırasıyla yazdırın. Yerleşemeyen numaralarını sonda gösterin. Bu raporun amacı en az bir atama yapılmış dersleri göstermektir. Bütün derslerin doluluk raporu istendiğinde başlıkları bununla karıştırmayın. Doluluk raporu için başlangıç kataloğundaki anahtarları kullanın ve her kodun yerleşenler listesini eşlemden ya da boş bir liste olarak alın. Bir dersin hiç atama almaması, kataloğun parçası olmaktan çıkması anlamına gelmez.

**Kendini denetle**

- Rapor `NYP301: [20270001]` ve `NYP302: [20270002, 20270003]` satırlarını bu sırayla üretmeli.
- `Yerleşemeyenler: [20270004, 20270005]` son satır olmalı.
- Yerleşenler raporunda `NYP303` görünmez. Ayrı bir doluluk raporu geliştirirseniz boş da olsa görünmeli.

Son kontrol için bir öğrenci numarası seçin ve raporun her iki bölümünde bu numarayı arayın. Yerleştiyse yalnızca bir ders listesinde görünmeli, yerleşemediyse hiçbir ders listesine girmemelidir. Aynı kontrolü beş aday için yapın. Derslere giden toplam üç öğrenci ve yerleşemeyen iki öğrenci, başlangıçtaki beş girişe karşılık gelmelidir. Bu sayılar doğru olsa bile tercihin doğru işlendiğini görmek için `20270003`'ün ilk seçiminin dolu olduğunda ikinci seçimine geçtiğini ayrıca izleyin. Sıralama, sınır ve tercih kararları ancak birlikte denetlendiğinde raporun neden o biçimde oluştuğu açıklanabilir.

**Takılırsanız üç ipucunu sırayla açın.** Her ipucundan sonra yeniden deneyin.

1. Aynı ortalamada kim önce gelir?
2. İlk ölçütü azalan, ikinciyi artan sırada uygulayın.
3. Şu parçayı kendi değişken adlarınıza uyarlayın — `if (kalan > 0)`

**Çıktı kontrolü.** Kod deposunun tamamını indirdiyseniz föy klasöründe `testler/README.md` yönergelerini izleyin. Denetim seçilmiş çıktı satırlarını karşılaştırır.

**İsteğe bağlı dönem projesi · Hafta 10 — Ders kataloğu.** Kod deposunda `donem/Hafta10.java` dosyasını çalıştırın. Önceki haftaya göre eklenen kuralı ve bunu sınayan bir girdiyi yazın.

## Ek görevler

**İsteğe bağlı · İleri düzey · görev başına 15–25 dk.** Bu süre ana çalışmaya dahil değildir.

1. `DersleriSirala` raporunda önce azalan kredi, eşit kredide artan kod kullanın. Önce `NYP104` gelen iki eşit kredili dersin yalnız kredi ölçütünde hangi sırada kalacağını ayrıca gösterin.
   **İpucu:** İkinci ölçüt sıfır sonucu alınca devreye girer. Liste sıralamasının kararlılığını not edin.
2. İki ayrı `Ders` nesnesini aynı kodla kurup birini `HashMap` anahtarı yapın. Diğeriyle değeri aramadan önce `equals` ve `hashCode` için beklentinizi yazın.
   **İpucu:** `Aa` ve `BB` çakışması, eşit hash ile eşit anahtarı ayıran karşı örnektir.
3. İlk katalogda yalnız `NYP101` için sıfır kontenjan kaydı olsun. `NYP999` için `get`, kutu açma ve `containsKey` ile elde edilecek sonuçları karşılaştırın.
   **İpucu:** Bulunmayan değeri doğrudan `int` değişkene atamadan önce sonucu `Integer` olarak inceleyin.
4. Seçmeli yerleştirmede `NYP301` kontenjanını ikiye çıkarın ve ilk dört adayın kararını elle izleyin. Boş başlayan dersin hangi raporda görünmesi gerektiğini belirtin.
   **İpucu:** Yerleşenler eşlemi ve başlangıç kataloğu farklı anahtar kümeleri üretebilir.
5. `DonemKaydi` için kodla ders çekmeyi tasarlayın. Kod varken ve yokken listenin, kod kümesinin ve toplam kredinin nasıl değiştiğini açıklayın.
   **İpucu:** İlk, son, tek ve bulunmayan ders için ayrı sınama girdisi düşünün.

## Çözümler

### Görev 1

**Aynı kutu sınıfı, farklı tipler.** Ders kutusu iki öğe tutar ve ilk öğenin kodu `NYP101`'dir. Öğrenci kutusunun `al(0)` sonucu `Ogrenci` olarak denetlenir. Ders kutusuna öğrenci eklenmeye çalışıldığında bildirim, argümanın yanlış olduğunu eklemede gösterir. `Object` alan bir yapı bu denetimi vermez.

<!-- OUTPUT_FOR: ch10_generics_koleksiyon_lab_code_001 -->
```text
İlk ders: NYP101
Kutunun boyutu: 2
İlk öğrenci: 20270001
```

**Son öğenin dönüş tipi.** Son indeks `size() - 1` olur. Dizge listesinde son kod, kutulanmış kredilerde son sayı gelir. Tek öğeli durumda indeks sıfırdır. Boş listede yordam kendi önkoşul hatasını fırlatır. Yeni bir öğe tipiyle çağrı yapmak için aynı metodu yeniden yazmak gerekmez.

<!-- OUTPUT_FOR: ch10_generics_koleksiyon_lab_code_002 -->
```text
Son kod: NYP103
Son kredi: 2
Tek kod: NYP104
Liste boş
```

**Dört başvuru, üç görünüm.** Liste dört olay içerir, küme üç farklı kodu tutar. Eşlemde `NYP102` iki, diğer kodlar birer kez sayılır. Kod sırası `TreeMap` gerçekleştiriminden gelir. Değiştirilemez listeye ekleme denemesi son çağrıda yapıldığı için önceki rapor satırları ekranda kalır.

<!-- OUTPUT_FOR: ch10_generics_koleksiyon_lab_code_003 -->
```text
Başvuru sırası: [NYP102, NYP101, NYP102, NYP103]
Farklı kod sayısı: 3
Kod başına başvuru: {NYP101=1, NYP102=2, NYP103=1}
Kod tanımlı mı? true
Kontenjan: 30
UnsupportedOperationException
```

**Krediye göre aynı, koda göre ayrı.** Kodlar farklı olduğu için hash kümesinin boyutu ikidir. Krediyle karşılaştıran ağaç kümesinde ikinci ekleme yeni üye oluşturmaz. Aynı karşılaştırıcıyı kullanan eşlemde ikinci `put`, birinci değeri döndürür ve var olan eşlemeyi günceller. Bu yüzden eşlemin anahtar sayısı artmaz. İkinci kredi dört olursa ağaç yapılarındaki sıfır karşılaştırması ortadan kalkar.

<!-- OUTPUT_FOR: ch10_generics_koleksiyon_lab_code_004 -->
```text
Farklı kodlu ders eklendi: false
Kredi kümesi boyutu: 1
Kod kümesi boyutu: 2
Önceki değer: İlk kayıt
Anahtar sayısı: 1
```

### Görev 2

İlk silmeden sonra `NYP102` sıfırıncı konuma gelir. İndeksli döngü bir sonraki adımında bire yükseldiğinden onu atlar. Düzeltilmiş metot her öğeyi `next()` ile alır ve gerekiyorsa aynı yineleyici üzerinden siler. `sinama`, her girişin kopyasını değiştirdiği için önceki çağrının sonucu bir sonraki çağrının başlangıcını etkilemez. Dolu kodların kümesinin gezinme sırası önemli değildir, çünkü bu kümeden yalnız üyelik bilgisi okunur.

<!-- CODE_META
code_id: ch10_generics_koleksiyon_lab_code_007
file: YineleyiciyleBeklemeListesi.java
validation_mode: runnable
language: java
-->
```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;
import java.util.Set;

public class YineleyiciyleBeklemeListesi {
    public static void main(String[] args) {
        Set<String> dolu = Set.of("NYP101", "NYP102", "NYP104");
        sinama(List.of("NYP101", "NYP102", "NYP103", "NYP104"), dolu);
        sinama(List.of("NYP101", "NYP102"), dolu);
        sinama(List.of("NYP103"), dolu);
        sinama(List.of(), dolu);
        sinama(List.of("NYP103", "NYP101", "NYP103"), dolu);
    }

    static void sinama(List<String> girdi, Set<String> dolu) {
        List<String> bekleyenler = new ArrayList<>(girdi);
        Iterator<String> imlec = bekleyenler.iterator();
        while (imlec.hasNext()) {
            String kod = imlec.next();
            if (dolu.contains(kod)) {
                imlec.remove();
            }
        }
        System.out.println(girdi + " | " + bekleyenler);
    }
}
```
<!-- OUTPUT_FOR: ch10_generics_koleksiyon_lab_code_007 -->
```text
[NYP101, NYP102, NYP103, NYP104] | [NYP103]
[NYP101, NYP102] | []
[NYP103] | [NYP103]
[] | []
[NYP103, NYP101, NYP103] | [NYP103, NYP103]
```

İkinci sınama iki ardışık dolu dersin ikisini de kaldırır. Üçüncü ve dördüncü sınamalar sırasıyla eleme gerekmeyen ve boş listeleri ele alır. Son sınama aynı açık kodun iki başvurusunu korur. Bu ayrıntı önemlidir: Silmeyi düzeltmek adına girdi liste yerine kümeye çevrilseydi ilk sınama doğru görünse bile son sınamada yineleme kaybolurdu.

### Görev 3

Önce 3,65 ortalamalı `20270002` işlenir ve `NYP302` dersinin ilk yerini alır. Ardından aynı ortalamalı iki adaydan küçük numaralı `20270001`, `NYP301` için ayrılan tek yere yerleşir. `20270003` birinci tercihinde artık yer bulamaz ve ikinci tercihi `NYP302`'nin son yerini alır. `20270004` ve `20270005` yerleşemez.

<!-- CODE_META
code_id: ch10_generics_koleksiyon_lab_code_008
file: SecmeliDersYerlestirme.java
validation_mode: runnable
language: java
-->
```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.TreeMap;
import java.util.TreeSet;

public class SecmeliDersYerlestirme {
    public static void main(String[] args) {
        List<Ogrenci> adaylar = new ArrayList<>(List.of(
                new Ogrenci("20270003", 342, List.of("NYP301", "NYP302")),
                new Ogrenci("20270001", 342, List.of("NYP301")),
                new Ogrenci("20270002", 365, List.of("NYP302", "NYP301")),
                new Ogrenci("20270004", 310, List.of("NYP303", "NYP301")),
                new Ogrenci("20270005", 300, List.of("NYP302"))
        ));
        Map<String, Integer> kalan = new HashMap<>(Map.of(
                "NYP301", 1, "NYP302", 2, "NYP303", 0
        ));
        adaylar.sort(new YerlestirmeSirasi());
        Map<String, List<String>> yerlesenler = new TreeMap<>();
        Set<String> yerlesemeyenler = new TreeSet<>();
        for (Ogrenci aday : adaylar) {
            boolean yerlesti = false;
            for (String kod : aday.getTercihler()) {
                int bos = kalan.getOrDefault(kod, 0);
                if (bos > 0) {
                    listeyeEkle(yerlesenler, kod, aday.getNumara());
                    kalan.put(kod, bos - 1);
                    yerlesti = true;
                    break;
                }
            }
            if (!yerlesti) {
                yerlesemeyenler.add(aday.getNumara());
            }
        }

        for (Map.Entry<String, List<String>> sonuc : yerlesenler.entrySet()) {
            System.out.println(sonuc.getKey() + ": " + sonuc.getValue());
        }
        System.out.println("Yerleşemeyenler: " + yerlesemeyenler);
    }

    static <K, V> void listeyeEkle(Map<K, List<V>> harita, K anahtar, V deger) {
        List<V> grup = harita.get(anahtar);
        if (grup == null) {
            grup = new ArrayList<>();
            harita.put(anahtar, grup);
        }
        grup.add(deger);
    }
}

final class Ogrenci {
    private final String numara;
    private final int ortalama;
    private final List<String> tercihler;

    Ogrenci(String numara, int ortalama, List<String> tercihler) {
        this.numara = numara;
        this.ortalama = ortalama;
        this.tercihler = List.copyOf(tercihler);
    }

    String getNumara() {
        return numara;
    }

    int getOrtalama() {
        return ortalama;
    }

    List<String> getTercihler() {
        return tercihler;
    }
}

final class YerlestirmeSirasi implements Comparator<Ogrenci> {
    @Override
    public int compare(Ogrenci sol, Ogrenci sag) {
        int sonuc = Integer.compare(sag.getOrtalama(), sol.getOrtalama());
        if (sonuc != 0) {
            return sonuc;
        }
        return sol.getNumara().compareTo(sag.getNumara());
    }
}
```
<!-- OUTPUT_FOR: ch10_generics_koleksiyon_lab_code_008 -->
```text
NYP301: [20270001]
NYP302: [20270002, 20270003]
Yerleşemeyenler: [20270004, 20270005]
```

`listeyeEkle` metodunda `K` harita anahtarını, `V` her grupta saklanan öğeyi temsil eder. İlk kez karşılaşılan bir anahtar için boş bir liste açılır. Sonraki çağrılar aynı listeye ekler. Bu programda hem kod hem öğrenci numarası dizgedir. `Map<String, List<Integer>>` ile aynı yordam, başka bir örnekte kod başına tamsayı değerler saklayabilir. Kontenjan ve öncelik kuralları bu yordamı çağıran yerleştirme kodunda kalır.

Çıktıdaki iki ders satırı, `TreeMap` anahtar sırasındadır. Bir dersin listesindeki numaralar ise o derse atamanın yapıldığı sırayı taşır. Bu iki sıralama aynı işlev değildir. Örneğin `20270002`, `20270003` öncesinde işlem görür ve ikisi de `NYP302` satırında o sırayla kalır. Raporun ders satırlarını başka bir düzene koymak, öğrenci önceliğini değiştirmemelidir. Ayrı bir kopyada bütün kontenjanları sıfır yaparsanız yerleşenler boş, yerleşemeyenler beş kişilik olmalıdır. Tercih listesi boş bir aday eklerseniz o aday doğrudan yerleşemeyenler kümesine girer. İki deneme de iç döngüde hiç kabul gerçekleşmemesinin nasıl ele alındığını sınar.

Bir yerleştirme kararını geri izlemek gerektiğinde üç bilgiyi aynı satıra yazın: adayın önceki adayı, sıradaki tercihi ve tercih denendiği anda kalan yer. Aday yanlış sıradaysa karşılaştırıcıyı inceleyin. Sırası doğru ama ilk tercih atlanmışsa tercih listesi ve iç döngüyü inceleyin. Doğru ders seçiliyor fakat bir sonraki aday da dolu derse yerleşiyorsa, kalan sayının hangi anahtar altında güncellendiğine dönün. Bu üç inceleme, rapor sıralamasını değiştirmeden yerleştirme hatasını bulmaya yardımcı olur. Sonuç eşlemindeki ilk dersin adı, ilk işlenen adayın hangi derse gittiğini tek başına kanıtlamaz.

### Ek görevler

Eşit kredili `NYP101` ve `NYP104` için artan kod ölçütü `NYP101` kodunu öne alır. Yalnız kredi ölçütünü kullanırken `NYP104` önce gelmişse kararlı sıralama bu sırayı korur. Eşit kodlu iki ayrı `Ders` nesnesi, `equals` ve `hashCode` aynı koda dayanıyorsa aynı eşlem değerine ulaşır. `Aa` ve `BB` aynı hash değerini üretse de farklı anahtarlar olarak kalır.

Aşağıdaki destek örneği hem indeks ve değerle kaldırmayı hem de eksik anahtar ile gerçek sıfırı gösterir. Dışarıdan gelen bir kodu işlerken doğrulama yapılmadan sonucu `int` değişkene atamak, aramanın yokluk sonucunu kutu açma hatasına dönüştürür.

<!-- CODE_META
code_id: ch10_generics_koleksiyon_lab_code_009
file: SilmeVeEksikDeger.java
validation_mode: runnable
language: java
-->
```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class SilmeVeEksikDeger {
    public static void main(String[] args) {
        List<Integer> krediler = new ArrayList<>(List.of(3, 5, 4));
        System.out.println("İndeksten silinen: " + krediler.remove(1));
        System.out.println("Değeri 3 olan silindi mi? " + krediler.remove(Integer.valueOf(3)));
        System.out.println("Kalan: " + krediler);

        Map<String, Integer> kontenjan = new HashMap<>();
        kontenjan.put("NYP101", 0);
        try {
            int bos = kontenjan.get("NYP999");
            System.out.println(bos);
        } catch (NullPointerException hata) {
            System.out.println(hata.getClass().getSimpleName());
        }
        System.out.println("NYP999 tanımlı mı? " + kontenjan.containsKey("NYP999"));
        System.out.println("NYP101 boş yer: " + kontenjan.get("NYP101"));
    }
}
```
<!-- OUTPUT_FOR: ch10_generics_koleksiyon_lab_code_009 -->
```text
İndeksten silinen: 5
Değeri 3 olan silindi mi? true
Kalan: [4]
NullPointerException
NYP999 tanımlı mı? false
NYP101 boş yer: 0
```

`NYP301` kontenjanı ikiye yükselince ilk üç aday sırasıyla `NYP302`, `NYP301` ve `NYP301` derslerine yerleşir. Dördüncü aday `NYP303` ve `NYP301` için yer bulamaz. Beşinci aday `NYP302`'nin açık kalan yerini alır. Yerleşenler raporunda iki ders vardır, gerçek doluluk raporunda `NYP303` de sıfırla gösterilir.

Kodla çekme işleminde kod yoksa üç kayıt parçası da aynı kalır. Kod bulunduğunda listeden ders çıkar, kod kümeden silinir ve dersin kredisi toplamdan düşer. Tek dersin çıkarıldığı sınamada liste ile küme boş ve kredi sıfır olmalıdır. Başta ya da sonda duran bir dersin silindiği sınamada kalan liste özgün göreli sırayı korumalıdır.
