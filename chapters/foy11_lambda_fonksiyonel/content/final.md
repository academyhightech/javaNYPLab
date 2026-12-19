---
title: "Föy 11: Lambda İfadeleri ve Fonksiyonel Arayüzler"
subtitle: "Java ile Nesneye Yönelik Programlama — Laboratuvar Kitabı"
author: "Prof. Dr. İsmail KIRBAŞ"
date: "2027"
lang: tr-TR
documentclass: report
toc: true
toc-depth: 3
numbersections: true
project-alias: java-ile-nesneye-yonelik-programlama-lab
chapter-alias: foy11_lambda_fonksiyonel
chapter_id: foy11_lambda_fonksiyonel
chapter_type: core
automation_profile: academic_technical_book_v1
numbering: auto
qr_policy: none
companion-chapter: ch11_lambda_fonksiyonel
---

# Föy 11: Lambda İfadeleri ve Fonksiyonel Arayüzler

## Bu föyde

Bu föy isteğe bağlıdır. Bölüm 11'i okuduktan sonra tek başınıza, bir öğretim elemanı eşliğine gerek duymadan çalışabilirsiniz. Tahmini süre **60–90 dakika**. Görevler notlandırılmaz. Önce tahmininizi veya kodunuzu yazın, ardından föyün sonundaki çözümlerle karşılaştırın. İlk görevde amaç, doğru sonucu bulmanın yanında hangi bildirimden ve hangi işlemden yola çıktığınızı anlatabilmektir. Hata ayıklama görevinde örnek derlenir, bu yüzden programın başarılı çıkış kodu gözlenen sıranın doğru olduğunu kanıtlamaz.

- Bir lambda ifadesinin hedef tipini ve çağrılan soyut metodu belirleyebilirsiniz.
- Birden çok koşulu ve sıralama ölçütünü birleştirebilirsiniz.
- Bir Stream hattının ne zaman çalıştığını ve her adımda hangi tipte öğe taşıdığını izleyebilirsiniz.
- Bir seçmeli ders öneri listesini süzüp sıralayabilir ve sonuçlarını metin raporuna dönüştürebilirsiniz.

**Bölüm Kod Deposu:** Bu föydeki Java programlarının ve çözümlerinin tamamına GitHub üzerinden erişebilirsiniz: [javaNYPKodlar — Föy 11](https://github.com/bmdersleri/javaNYPKodlar/tree/main/lab/foy11_lambda_fonksiyonel)

![Kod sayfası QR](assets/foy11_lambda_fonksiyonel_qr_sayfa.png){width=2cm}

## Hazırlık

Terminalde `java -version` çalıştırın ve ana sürümün 25 olduğunu kontrol edin. Kurulum için Bölüm 1'e başvurun. Örneği public sınıfın adıyla aynı dosyaya kaydedin. Örneğin ilk programı `LabHedefTip.java` olarak kaydedip `java LabHedefTip.java` ile çalıştırın. Föydeki tek dosyalı programlarda başka örneklerle aynı adlı yardımcı türler bulunur. Bu yüzden çalışma klasörünüzün altında her örnek için ayrı bir alt klasör açın ve komutu ilgili klasörde çalıştırın.

Tahminlerinizi bir metin dosyasında veya kâğıtta, her örneğin dosya adıyla birlikte saklayın. Program çalışınca ilk tahmininizi silmeden, beklemediğiniz ilk satırı işaretleyin. Ardından makinede gördüğünüz çıktı ile kodun adımlarını eşleştirin. Böylece sonraki görevlerde aynı hata yeniden oluştuğunda önceki notlara dönebilirsiniz.

## Görev 1: Kodu oku, çıktıyı tahmin et

**Temel düzey · 15 dk.**

Aşağıdaki dört programı ayrı ayrı inceleyin. Her program için giriş değerini, yürütülen işlemi ve çıktı satırını defterinize yazın. Listenin ekranda görülecek sırasını virgüllerle belirtin. Üçüncü örnekte karşılaştırıcıyı, dördüncüde ise hattın hangi satırda çalıştırıldığını işaretleyin. Tahmini bitirmeden kodu çalıştırırsanız, aynı yapıya iki farklı giriş değeri verip bu kez sonucu önce kağıt üzerinde izleyin.

### Görev 1.1 — Aynı gövde, iki sözleşme

Bölüm 11'deki Şekil 11.2'ye dönün. `kredi` parametresinin tipini ve `kredi >= 4` ifadesinin ürettiği değeri her iki bildirim için ayrı ayrı not edin. İki satırın çıktısı farklıysa bunun arayüzlerden mi, çağrılardaki `3` ve `4` değerlerinden mi kaynaklandığını açıklayın. İki yönteme de aynı değer verilseydi konsol metninde bir fark gözlenip gözlenmeyeceğini de tahmin edin.

<!-- CODE_META
code_id: ch11_lambda_fonksiyonel_lab_code_001
file: LabHedefTip.java
validation_mode: runnable
language: java
-->
```java
import java.util.function.Function;
import java.util.function.Predicate;

public class LabHedefTip {
    public static void main(String[] args) {
        Predicate<Integer> kosul = kredi -> kredi >= 4;
        Function<Integer, Boolean> deger = kredi -> kredi >= 4;
        System.out.println(kosul.test(3));
        System.out.println(deger.apply(4));
    }
}
```

### Görev 1.2 — Koşulları birlikte çalıştırma

Bu kez kaynak liste aynı anda iki koşuldan geçer. Her sayı için `enAzUc`, `cift` ve `cift.negate()` sonuçlarını yan yana yazın. Sonra `and` birleşiminin hangi değerleri ileteceğini belirleyin. Özellikle `2` değerinde ilk koşulun sonucuna bakın. Birleşimin sonucunu bilmek için ikinci koşulun çağrılmasının gerekip gerekmediğini söyleyin. Çıktı sırası ile kaynak sırası arasında beklenen ilişkiyi not edin.

<!-- CODE_META
code_id: ch11_lambda_fonksiyonel_lab_code_002
file: LabKosullariBirlestir.java
validation_mode: runnable
language: java
-->
```java
import java.util.List;
import java.util.function.Predicate;

public class LabKosullariBirlestir {
    public static void main(String[] args) {
        Predicate<Integer> enAzUc = kredi -> kredi >= 3;
        Predicate<Integer> cift = kredi -> kredi % 2 == 0;
        List<Integer> krediler = List.of(2, 3, 4, 5, 6);
        System.out.println(krediler.stream().filter(enAzUc.and(cift.negate())).toList());
    }
}
```

### Görev 1.3 — Eşit krediye sahip dersler

Üç dersin giriş sırasını yazın. Sonra hangi karşılaştırmanın sıfır döndüreceğini işaretleyin. `sorted` sıralamasından sonra beş kredilik dersin konumu açıktır. Aynı krediye sahip iki dersin hangi sırada görüneceğini belirlemek için kod sırasına bakmak yerine giriş listesini yeniden okuyun. Eğer eşitlik grubunda kodların artması istenirse eksik olan sıralama ölçütünü bir cümleyle ifade edin.

<!-- CODE_META
code_id: ch11_lambda_fonksiyonel_lab_code_003
file: LabEsitKredi.java
validation_mode: runnable
language: java
-->
```java
import java.util.Comparator;
import java.util.List;

public class LabEsitKredi {
    public static void main(String[] args) {
        List<Ders> dersler = List.of(new Ders("NYP103", 4),
                new Ders("NYP101", 4), new Ders("NYP102", 5));
        Comparator<Ders> siralama = Comparator.comparing(Ders::getKredi).reversed();
        System.out.println(dersler.stream().sorted(siralama).map(Ders::getKod).toList());
    }
}

final class Ders {
    private final String kod;
    private final int kredi;
    Ders(String kod, int kredi) { this.kod = kod; this.kredi = kredi; }
    String getKod() { return kod; }
    int getKredi() { return kredi; }
}
```

### Görev 1.4 — Ekrana önce ne yazılır?

Şekil 11.6'da tanı satırlarının son işlemle nasıl başladığına bakın. Aşağıdaki programın çalışması için bir çizelge hazırlayın. Çizelgede önce `Başlangıç` satırını, ardından her sayının süzmeden geçip geçmediğini ve görünürse `Görülen` satırını işaretleyin. `peek` içindeki eylem dönüşümden önce mi, sonra mı çalışır? Filtreyi geçemeyen bir öğe yerinde kalmayan bir sayı gibi görünse de kaynak listenin değişmediğini açıklayın.

<!-- CODE_META
code_id: ch11_lambda_fonksiyonel_lab_code_004
file: LabTembelGezinme.java
validation_mode: runnable
language: java
-->
```java
import java.util.List;
import java.util.stream.Stream;

public class LabTembelGezinme {
    public static void main(String[] args) {
        Stream<Integer> hat = List.of(2, 3, 5).stream()
                .filter(kredi -> kredi > 2)
                .peek(kredi -> System.out.println("Görülen: " + kredi))
                .map(kredi -> kredi * 10);
        System.out.println("Başlangıç");
        System.out.println(hat.toList());
    }
}
```

Dört program bittiğinde çalışma notlarınızı üç sütuna ayırın. İlk sütunda değer veya kod, ikinci sütunda davranışı açıklayan ifade, üçüncü sütunda beklenen sonuç olsun. Farklı iki programda aynı görünen çıktılar için aynı işlemlerin yapıldığı sonucuna hemen varmayın. Örneğin yan yana iki doğru değerin elde edilmesi, iki çağrının sonuç tiplerinin aynı olmasını gerektirmez. Benzer biçimde iki liste aynı sayıları taşısa bile görevin istediği sıra değişirse sonuç yanlış olabilir. Tahmininizde bir hata varsa ilk yanlış veri dönüşümünü belirleyin ve doğru çözüme geçmeden tek bir örnek öğe üzerinde adımı yeniden izleyin.

Kendi çıktınızda özellikle son satırın hangi değerleri taşıdığını kontrol edin. `peek` satırı ile toplu sonuç aynı tipi taşır ama aynı sayıları taşımak zorunda değildir. Bu örnekte hangi adımın değeri değiştirdiğini işaretleyin. Tanı yazdırmasının bulunduğu satırı kaldırıp programı yeniden okuduğunuzda beklenen liste sonucunun nasıl değişeceğini tahmin edin.

## Görev 2: Hata ayıklama

**Orta düzey · 20 dk.**

Bir danışman, krediye göre azalan ve eşit kredilerde koda göre artan bir öneri listesi istiyor. Aşağıdaki programda beş kredili `NYP102` doğru yerde görünür. Dört kredili `NYP101` ile `NYP104` ise beklenenin tersi sıradadır. Doğru çıktı `[NYP102, NYP101, NYP104]` olmalıdır. Veri listesini değiştirmeden hatanın hangi işlemin kapsamında olduğunu bulun.

<!-- CODE_META
code_id: ch11_lambda_fonksiyonel_lab_code_005
file: LabTersZincir.java
validation_mode: runnable
language: java
-->
```java
import java.util.Comparator;
import java.util.List;

public class LabTersZincir {
    public static void main(String[] args) {
        List<Ders> katalog = List.of(new Ders("NYP104", 4),
                new Ders("NYP101", 4), new Ders("NYP102", 5));
        Comparator<Ders> sira = Comparator.comparing(Ders::getKredi)
                .thenComparing(Ders::getKod).reversed();
        System.out.println(katalog.stream().sorted(sira).map(Ders::getKod).toList());
    }
}

final class Ders {
    private final String kod;
    private final int kredi;
    Ders(String kod, int kredi) { this.kod = kod; this.kredi = kredi; }
    String getKod() { return kod; }
    int getKredi() { return kredi; }
}
```
<!-- OUTPUT_FOR: ch11_lambda_fonksiyonel_lab_code_005 -->
```text
[NYP102, NYP104, NYP101]
```

İlk denemede dosyaya dokunmadan üç giriş kartı çizin. Her kartta kodu ve krediyi ayrı hücrelere yazın. Kod sırasıyla kredi sırasını karıştırmamak için önce eşit krediye sahip iki kartı ayırın. İkisinin giriş sırasını belirleyin ve doğru kod sırasının bundan farklı olup olmadığını yazın. Beş kredili dersin doğru konumu, karşılaştırıcının tüm zincir boyunca doğru çalıştığını kanıtlamaz.

**İpucu 1.** Hata bütün derslerin sırasını aynı biçimde etkilemiyor. Hangi iki ders karşılaştırılırken ikinci ölçüt devreye giriyor?

**İpucu 2.** Önce `reversed()` satırını uygulamadan karşılaştırıcının hangi sırayı üreteceğini yazın. Bu zincirin sonucu ters çevrildiğinde eşit kredili grubun iç sırasını da yeniden hesaplayın.

**İpucu 3.** `reversed()` çağrısının aldığı nesne, o ana kadar kurulan karşılaştırıcıdır. Yalnızca kredi ölçütünü ters çevirecek bir zincir kurun ve adım sırasını çözümlerle karşılaştırın.

Kodu düzenlediğinizde önceki dosyayı saklayın ve düzeltilen sürümü farklı bir alt klasörde çalıştırın. İki dosya için `kredi eşitliği` ve `kod eşitliği` olmak üzere ayrı gözlem satırları oluşturun. İlkinde iki farklı koda aynı krediyi verin. İkincisinde aynı kodu iki geçici test nesnesinde kullanıp kredileri farklı tutun. Bu ikinci girdi gerçek bir katalog kuralını temsil etmez. Karşılaştırıcının önce krediye baktığını görmek için hazırlanmış bir deneydir. İki ölçütün ne zaman kullanıldığını not edin.

Düzelttiğiniz sürümü aynı veriyle çalıştırın. Sonra giriş sırasını değiştirip tekrar deneyin. Kodlar farklı olduğu ve ikinci ölçüt kodu karşılaştırdığı sürece eşit kredililerin rapordaki sırası aynı kalmalıdır. Bütün derslerin kredisi eşit olsa ne olacağını da önceden yazın. Bu ek deneme, ilk ölçütün doğru görünmesi nedeniyle eşitlik durumunun denetlenmeden geçmesini engeller.

## Görev 3: Mini uygulama — Seçmeli ders öneri listesi

**İleri düzey · 40 dk.**

Katalog, öğrencinin tamamladığı ders kodlarından bağımsız olarak bütün seçmeli dersleri içerir. Hedef, öğrencinin önkoşullarını karşıladığı ve daha önce almadığı derslerin kodlarını bir satırda göstermektir. Kredisi yüksek ders önce önerilir. Eşit kredide kod sırası kullanılır. Uygulama kendiliğinden yeni bir ders kaydı yapmaz. Bir öneri raporu üretirken girdi kümeleri ve liste aynı içeriği korur.

### Adım 1 — Başlangıç verisini doğrulayın

Aşağıdaki programın çıktısını kontrol edin. Alınan derslerin `TreeSet` içinde bölüme göre değil, kodun doğal sırasıyla gösterildiğine dikkat edin. Katalog, raporun beklenen sırasından farklı bir sırayla verilmiştir. Bu fark, sıralamanın programda gerçekten yapıldığını görmeyi sağlar. Başlangıç programını çalıştırdıktan sonra çözüm dosyanız için ayrı bir klasör ve kendi public sınıf adınızı seçin.

<!-- CODE_META
code_id: ch11_lambda_fonksiyonel_lab_code_006
file: LabOneriBaslangic.java
validation_mode: runnable
language: java
-->
```java
import java.util.List;
import java.util.Set;
import java.util.TreeSet;

public class LabOneriBaslangic {
    public static void main(String[] args) {
        Set<String> alinan = new TreeSet<>(List.of("NYP101", "NYP203"));
        List<Ders> katalog = List.of(
                new Ders("NYP204", 4, Set.of("NYP101")),
                new Ders("NYP201", 4, Set.of()),
                new Ders("NYP202", 5, Set.of("NYP110")),
                new Ders("NYP203", 3, Set.of("NYP101")),
                new Ders("NYP205", 5, Set.of("NYP101", "NYP203")));
        System.out.println("Alınan: " + alinan);
        System.out.println("Katalog: " + katalog.size());
    }
}

final class Ders {
    private final String kod;
    private final int kredi;
    private final Set<String> onkosullar;

    Ders(String kod, int kredi, Set<String> onkosullar) {
        this.kod = kod;
        this.kredi = kredi;
        this.onkosullar = Set.copyOf(onkosullar);
    }

    String getKod() { return kod; }
    int getKredi() { return kredi; }
    Set<String> getOnkosullar() { return onkosullar; }
}
```
<!-- OUTPUT_FOR: ch11_lambda_fonksiyonel_lab_code_006 -->
```text
Alınan: [NYP101, NYP203]
Katalog: 5
```

Önkoşullar boş bir küme olabileceği gibi birden çok kod da içerebilir. `Ders` kurucusundaki `Set.copyOf`, ona verilen kümeyi ders nesnesinin içinde değiştirilemez biçimde saklar. Bir dersin önkoşullarını tek tek ekrana dökmek bu görev için gerekli değildir. Şimdilik alınan kodların ve katalog boyutunun doğru olduğunu kontrol edin. Sonraki adımın sonucu yanlış çıkarsa bu iki satırdan başlayarak girdi ile hesaplama hatasını ayırabilirsiniz.

### Adım 2 — İki koşul yazın

Bir `Predicate<Ders>` ile öğrencinin tüm önkoşulları tamamlayıp tamamlamadığını denetleyin. `alinan.containsAll(ders.getOnkosullar())` ifadesini öğe düzeyindeki kural olarak okuyun. Boş önkoşul kümesinde bu sonuç doğru olur. İkinci `Predicate<Ders>`, ders kodunun alınanlar kümesinde bulunmadığını denetlemelidir. Koşulun doğru döndüğü durumda derse devam edileceğini düşünerek olumsuzlama işaretinin hangi ifadeye uygulanacağını seçin.

İki koşulu `and` ile birleştirin. Her birinin neden ayrı olduğunu göstermek için `NYP202` ile `NYP203` kodlarını karşılaştırın. İlk derste önkoşul eksiktir, ikincisi ise daha önce alınmıştır. İkisi de elenir ancak elenme gerekçeleri farklıdır. Yeni bir koşul eklenecek olsaydı önce hangi sorunun karşılandığını yazmak, birleşimin içine birbiriyle ilgisiz denetimlerin gizlenmesini önlerdi.

### Adım 3 — Öncelik sırasını kurun

Önerilebilir üç ders için kod ve kredi tablosu hazırlayın. Önce krediyi azalan sırayla karşılaştırın. Ardından eşitlikte artan kod ölçütünü ekleyin. Görev 2'deki karşılaştırıcı hatasını yeniden üretmemek için zincirin “yalnızca kredi ters çevrilmiş” ve “kod ölçütü eklenmiş” biçimlerini iki ayrı satırda okuyun. Veri listesinin ilk gelen öğesini raporun ilk öğesi sanmamak için, adayların kredilerini sıralama çağrısından önce de karşılaştırın.

Kredi bakımından ilk sırada yer alan kodu not edin. Sonra dört kredili grubun kendi iç sırasını yazın. Bu grupta doğal kod sırası ile giriş sırasının farklı olması, ikinci ölçütün etkisini görünür kılar. İki ölçüt birbirinden bağımsız birer işlem olarak düşünülürse ters çevirmenin hangi parçaya uygulandığı daha kolay izlenir.

### Adım 4 — Akışla raporu oluşturun

Katalogdan yeni bir akış açın. `filter` ile iki koşulu sağlayan dersleri alın. Akış henüz `Ders` öğeleri taşıyorken `sorted` uygulayın. Kredi bilgisini kaybetmemek için kod dönüşümünü sıralamanın arkasına yerleştirin. `map(Ders::getKod)` sonrasında hat yalnızca kodları taşır. Son işlemi `Collectors.joining(", ")` ile yazın. Bu işlem ayırıcıyı yalnızca iki kod arasına koyar ve dizgenin sonuna gereksiz virgül eklemez.

Ders sayısını yazmak için aynı kataloğu yeniden akışa bağlayın. Bu rapor yalnızca `filter` ve `count` gerektirir. Sıralama ve kod dönüşümü sayıyı etkilemez. İki rapor için aynı koşul nesnesi kullanıldığı için, öneri listesindeki kod sayısı ile sayı raporu uyumlu olmalıdır. Program ilk raporu üretip daha sonra aynı Stream nesnesini tüketmeye çalışırsa iki raporu ayrı kaynak çağrılarından kurduğunuzu kontrol edin.

### Adım 5 — Kendini denetle

- `Alınan: [NYP101, NYP203]` satırında ikinci kodun kaybolmadığını kontrol edin.
- `Katalog: 5` yazmalıdır. Katalogdan herhangi bir dersi silmek bu görevde gereksizdir.
- Öneri satırı `Öneriler: NYP205, NYP201, NYP204` biçiminde olmalıdır. Eşit dört kredi grubunda `NYP201` önce gelir.
- `Öneri sayısı: 3`, satırdaki kod sayısıyla eşleşmelidir.
- `NYP202` görünüyorsa tüm önkoşulların denetlendiği `containsAll` çağrısına bakın. `NYP203` görünüyorsa üyelik denetiminin tersine çevrildiğini kontrol edin.
- Sıralama satırında tip uyuşmazlığı varsa `map` çağrısının sırasını inceleyin. Henüz ders olan öğelerin karşılaştırıcısı, kod dizgelerine uygulanamaz.

Sonucun yalnızca verilen veride çalışıp çalışmadığını görmek için alınan dersler kümesine `NYP110` kodunu ekleyerek ayrı bir sınama yapın. Bu durumda `NYP202` öneri koşullarını sağlamaya başlar. İki beş kredili dersin sırasının kod ölçütüne göre ne olacağını yazın. Sonra başlangıç verisine geri dönün ve `NYP101` kodunu çıkararak farklı bir eleme durumunu sınayın. Boş önkoşullu dersin bu değişikliklerden etkilenip etkilenmediğini kontrol edin.

Sınırları görmek için iki yeni katalog hazırlayın. İlkinde yalnızca daha önce alınmış dersler bulunsun. Öneri satırının ayırıcısız boş kalmasını ve sayının sıfır olmasını bekleyin. İkincisinde tek bir uygun ders olsun. Bu kez birleşik rapor yalnızca bir kod gösterir, virgül bulunmaz. Bu sınamalar yalnız süzme koşulunu değil, son işlemin boş ve tek öğeli girişe davranışını da denetler. Sınama verilerini asıl katalogdan ayrı tutun. Yanlışlıkla asıl listeyi daraltan bir çözüm, bir sonraki raporda uyuşmayan katalog boyutuyla kendini gösterebilir.

Bütün sınamalardan sonra çalışma notlarına hangi durumu hangi girdiyle sınadığınızı ekleyin. Bir satırı değiştirip aynı çıktıyı almak her zaman hata olduğu anlamına gelmez. Örneğin bir önkoşul kodunu eklediğiniz hâlde o kodu isteyen ders zaten alınmışsa sonuç aynı kalır. Önce iki koşulun ayrı ayrı sonuçlarını not edin, ardından birleşimin doğru çalışıp çalışmadığına karar verin. Beklenen örnek çıktılardan sapma olduğunda ilk olarak koşul, sonra sıra, ardından biriktirme adımlarından hangisinin değiştiğini işaretleyin.

**Takılırsanız üç ipucunu sırayla açın.** Her ipucundan sonra yeniden deneyin.

1. Önce sıralamak mı yoksa elemek mi daha ucuz olabilir?
2. Alınan dersleri sıralamadan önce dışarıda bırakın.
3. Şu parçayı kendi değişken adlarınıza uyarlayın — `filter(d -> !alinan.contains(d.kod()))`

**Çıktı kontrolü.** Kod deposunun tamamını indirdiyseniz föy klasöründe `testler/README.md` yönergelerini izleyin. Denetim seçilmiş çıktı satırlarını karşılaştırır.

**İsteğe bağlı dönem projesi · Hafta 11 — Akışla raporlama.** Kod deposunda `donem/Hafta11.java` dosyasını çalıştırın. Önceki haftaya göre eklenen kuralı ve bunu sınayan bir girdiyi yazın.

## Ek görevler

**İsteğe bağlı · İleri düzey · görev başına 15–25 dk.** Bu süre ana çalışmaya dahil değildir.

1. Önerileri iki farklı raporda gösterin. İlk rapor bütün uygun kodları, ikincisi en az beş kredili uygun kodları yazsın. İkinci raporun başlangıç verisinde kaç ders göstermesi gerektiğini hesaplayın.

   İpucu: Mevcut birleşik koşula kredi alt sınırı ekleyip ikinci bir `Predicate<Ders>` oluşturun.

2. Katalogdaki dersleri kod sırasına göre yazdıran bir rapor hazırlayın. Kaynak listeyi yerinde sıralamadan önce ve sonra katalog sırasının korunduğunu doğrulayın.

   İpucu: `map(Ders::getKod)` sonrasında `sorted` yeterlidir. `toList` ile iki farklı görünüm oluşturabilirsiniz.

3. Uygun derslerin kredi toplamını ve aynı listede kredi değerlerinin iki katından oluşan görünümü hesaplayın. Bu iki sonucun neden aynı tipte olmadığını açıklayın.

   İpucu: Toplamda `mapToInt(Ders::getKredi).sum()` kullanın. Liste için bir dönüşümden sonra `toList()` çağırın.

4. Katalogda kredi başına kaç ders bulunduğunu kod dizgelerini çıkarmadan raporlayın. Raporun anahtarları artan kredi düzeninde olmalıdır. Katalogdaki tüm dersleri saydığınızı, yalnızca önerilenleri saymadığınızı kontrol edin.

   İpucu: `Collectors.groupingBy(Ders::getKredi, TreeMap::new, Collectors.counting())` ile önce krediyi anahtar çıkarıp sonra her gruptaki öğeleri sayın.

## Çözümler

### Görev 1 — Beklenen çıktılar

**1.1 Hedef tip.** İlk çağrı `3` için koşulu sınar ve ilkel `boolean` üretir. İkinci çağrı `4` için aynı gövdeyi kullanır ve kutulanmış `Boolean` döndürür. Görülen yanlış ve doğru değerleri, arayüzün seçiminden değil iki girişin eşiğin farklı taraflarında bulunmasından kaynaklanır. Aynı giriş değerinde çıktıların metni de aynı olurdu.

<!-- OUTPUT_FOR: ch11_lambda_fonksiyonel_lab_code_001 -->
```text
false
true
```

**1.2 Koşul birleşimi.** `2` ilk koşulda elenir. `4` ile `6` çift oldukları için olumsuzlanan ikinci koşulu karşılamaz. `3` ve `5` geçer ve kaynakta geldikleri sırada görünür. `and` kullanıldığında ikinci koşul, birincisi yanlışsa değerlendirilmeyebilir. Bu özellik, ikinci denetimin güvenle çalışabilmesi için bir önkoşul gerektiğinde de işe yarar.

<!-- OUTPUT_FOR: ch11_lambda_fonksiyonel_lab_code_002 -->
```text
[3, 5]
```

**1.3 Eşit kredi.** Beş kredili ders başa gelir. Dört kredili dersler karşılaştırıcıya göre eşittir. Sıralı bir kaynaktan gelen Stream için bu sıralama kararlıdır ve onların göreli sırası korunur. İkinci bir kod ölçütü eklenirse `NYP101`, eşit kredi grubunda `NYP103` kodunun önüne geçer. Bu değişiklik, yalnız krediye göre sıralayan ilk örneğin hatalı olduğu anlamına gelmez. Raporun gereksinimi değişmiştir.

<!-- OUTPUT_FOR: ch11_lambda_fonksiyonel_lab_code_003 -->
```text
[NYP102, NYP103, NYP101]
```

**1.4 Tembel değerlendirme.** `Başlangıç` satırı hattın tüketilmesinden önce yazılır. `2` süzmede elendiği için onun adına `Görülen` satırı yoktur. Geçen değerlerin tanı satırları `map` çalışmadan önceki sayıları, son satır ise onla çarpılmış değerlerin listesini gösterir. `peek` kaldırıldığında `Başlangıç` ve sonuç listesi görünmeye devam eder.

<!-- OUTPUT_FOR: ch11_lambda_fonksiyonel_lab_code_004 -->
```text
Başlangıç
Görülen: 3
Görülen: 5
[30, 50]
```

### Görev 2 — Ölçütlerin kapsamı

Yanlış program, kredi ve kod zincirinin tamamını tersine çevirir. Düzeltilen biçimde önce kredi karşılaştırıcısının yönü değiştirilir. `thenComparing` ancak kredi karşılaştırması sıfır döndüğünde kodu artan sırayla uygular. Beş kredilik dersin konumu iki sürümde aynıdır. Bu yüzden doğru sürümü bulmak için yalnızca ilk çıktı öğesini kontrol etmek yeterli olmaz.

<!-- CODE_META
code_id: ch11_lambda_fonksiyonel_lab_code_007
file: LabDuzeltilenZincir.java
validation_mode: runnable
language: java
-->
```java
import java.util.Comparator;
import java.util.List;

public class LabDuzeltilenZincir {
    public static void main(String[] args) {
        List<Ders> katalog = List.of(new Ders("NYP104", 4),
                new Ders("NYP101", 4), new Ders("NYP102", 5));
        Comparator<Ders> sira = Comparator.comparing(Ders::getKredi)
                .reversed().thenComparing(Ders::getKod);
        System.out.println(katalog.stream().sorted(sira).map(Ders::getKod).toList());
    }
}

final class Ders {
    private final String kod;
    private final int kredi;
    Ders(String kod, int kredi) { this.kod = kod; this.kredi = kredi; }
    String getKod() { return kod; }
    int getKredi() { return kredi; }
}
```
<!-- OUTPUT_FOR: ch11_lambda_fonksiyonel_lab_code_007 -->
```text
[NYP102, NYP101, NYP104]
```

`NYP104` ve `NYP101` girişte yer değiştirirse dört kredili grupta ikinci ölçüt yine `NYP101` kodunu önce getirir. Bütün derslerin kredisi eşit yapıldığında düzeltilmiş sürüm tamamen artan kod sırasına geçer. Bu tür bir sınama, ilk ölçütün iş görmediği bir durumda ikinci ölçütü tek başına gözlemlemeye imkân verir.

### Görev 3 — Öneri raporunun tamamı

`containsAll` öğrencinin gerekli her kodu almış olması koşulunu temsil eder. Alınmamış olma denetimi dersin kendi koduna bakar. Boş önkoşul kümesi ile daha önce alınmamış olmak birbirinden ayrı koşullardır. `NYP201` için iki koşul da doğrudur. `NYP203` için önkoşul sağlanır ama ders daha önce alınmıştır. `NYP202` için öğrencinin almadığı bir önkoşul bulunur. Bu iki kod, farklı nedenlerle sonuçtan çıkar.

<!-- CODE_META
code_id: ch11_lambda_fonksiyonel_lab_code_008
file: LabSecmeliDersOnerisi.java
validation_mode: runnable
language: java
-->
```java
import java.util.Comparator;
import java.util.List;
import java.util.Set;
import java.util.TreeSet;
import java.util.function.Predicate;
import java.util.stream.Collectors;

public class LabSecmeliDersOnerisi {
    public static void main(String[] args) {
        Set<String> alinan = new TreeSet<>(List.of("NYP101", "NYP203"));
        List<Ders> katalog = List.of(
                new Ders("NYP204", 4, Set.of("NYP101")),
                new Ders("NYP201", 4, Set.of()),
                new Ders("NYP202", 5, Set.of("NYP110")),
                new Ders("NYP203", 3, Set.of("NYP101")),
                new Ders("NYP205", 5, Set.of("NYP101", "NYP203")));
        Predicate<Ders> onkosullariTamam =
                ders -> alinan.containsAll(ders.getOnkosullar());
        Predicate<Ders> alinmamis = ders -> !alinan.contains(ders.getKod());
        Predicate<Ders> onerilebilir = onkosullariTamam.and(alinmamis);
        Comparator<Ders> oncelik = Comparator.comparing(Ders::getKredi)
                .reversed()
                .thenComparing(Ders::getKod);
        String rapor = katalog.stream()
                .filter(onerilebilir)
                .sorted(oncelik)
                .map(Ders::getKod)
                .collect(Collectors.joining(", "));
        long sayi = katalog.stream().filter(onerilebilir).count();
        System.out.println("Alınan: " + alinan);
        System.out.println("Katalog: " + katalog.size());
        System.out.println("Öneriler: " + rapor);
        System.out.println("Öneri sayısı: " + sayi);
    }
}

final class Ders {
    private final String kod;
    private final int kredi;
    private final Set<String> onkosullar;

    Ders(String kod, int kredi, Set<String> onkosullar) {
        this.kod = kod;
        this.kredi = kredi;
        this.onkosullar = Set.copyOf(onkosullar);
    }

    String getKod() { return kod; }
    int getKredi() { return kredi; }
    Set<String> getOnkosullar() { return onkosullar; }
}
```
<!-- OUTPUT_FOR: ch11_lambda_fonksiyonel_lab_code_008 -->
```text
Alınan: [NYP101, NYP203]
Katalog: 5
Öneriler: NYP205, NYP201, NYP204
Öneri sayısı: 3
```

Önerilerin sırası önce beş kredilik `NYP205` ile başlar. `NYP201` ve `NYP204` aynı kredidedir. Kod sırası `NYP201` öğesini önce getirir. Son işlem raporu tek bir dizgede toplar. Sayma raporu aynı koşulu kullanır ve sonuç üçtür. Bir hata olduğunda öncelikle üyelik ve önkoşul sonuçlarını ayrı gözlemleyin. Üç aday doğru geçiyorsa sırayı denetleyin. Bu sıra da doğruysa son işlemdeki ayırıcıya ve yazdırılan dizgenin hangi değişkenden geldiğine bakın.

`NYP110` alınanlara eklendiğinde beklenen sıra `NYP202, NYP205, NYP201, NYP204` olur. Başlangıç verisine dönüp `NYP101` çıkarılırsa `NYP204` ve `NYP205` önkoşuldaki kayıp nedeniyle elenir. `NYP201` boş önkoşul kümesine sahip olduğundan önerilmeye devam eder. Her iki sınamada da `NYP203` daha önce alınmış olduğu için önerilmez. Bu iki küçük veri değişikliği, önkoşul ile alınmış olma denetimlerinin ayrı ayrı çalıştığını gösterir.

### Ek görevlerin denetimi

1. İlk rapor üç kodu, ikinci rapor yalnızca `NYP205` kodunu verir. İkinci raporu oluştururken ilk raporun tüketilmiş akışını yeniden kullanmak yerine katalogdan yeni bir akış açın.
2. Kaynak sıra `NYP204, NYP201, NYP202, NYP203, NYP205` olarak kalır. Kod raporu `NYP201, NYP202, NYP203, NYP204, NYP205` sırasındadır. Her iki görünümü aynı çıktı satırında bir araya getirmek yerine ayrı satırlarda gözlemlemek farkı görünür kılar.
3. Toplam `13` olur. Dönüşüm mevcut öneri sıralamasıyla yapılırsa liste `[10, 8, 8]` olur. Katalog sırasındaki süzülmüş sonuçlardan başlarsanız `[8, 8, 10]` elde edersiniz. İki liste aynı sayıların farklı sırasını gösterir. Toplam her iki durumda da sıralamadan bağımsızdır.
4. Artan kredi sırasındaki gruplar `{3=1, 4=2, 5=2}` olur. `TreeMap` anahtarların artan şekilde gezilmesini sağlar. Sonuç değerleri `Long` olarak elde edilir. Değerlerin toplamı katalog boyutuna eşittir ve bu denetim yanlışlıkla öneri kümesinin gruplanması durumunu ortaya çıkarır.
