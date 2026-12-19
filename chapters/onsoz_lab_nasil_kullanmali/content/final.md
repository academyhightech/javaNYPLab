---
title: "Bu Laboratuvar Kitabını Nasıl Kullanmalı?"
subtitle: "Java ile Nesneye Yönelik Programlama — Laboratuvar Kitabı"
author: "Prof. Dr. İsmail KIRBAŞ"
date: "2027"
lang: tr-TR
documentclass: report
toc: true
toc-depth: 3
numbersections: true
project-alias: java-ile-nesneye-yonelik-programlama-lab
chapter-alias: onsoz_lab_nasil_kullanmali
chapter_id: onsoz_lab_nasil_kullanmali
chapter_type: core
automation_profile: academic_technical_book_v1
numbering: auto
qr_policy: none
---

# Bu Laboratuvar Kitabını Nasıl Kullanmalı?

Bu kitap, **Java ile Nesneye Yönelik Programlama** ders kitabının uygulama yarısıdır. Kendi başına bir Java kitabı olarak değil, ana kitapla yan yana açık tutulmak üzere yazılmıştır. Bu bölüm, iki kitabın nasıl birlikte kullanılacağını, bir föyün hangi sırayla ve hangi tutumla çalışılacağını, çalışma ortamının nasıl hazırlanacağını ve föylerin ana kitaptaki bölümlerle nasıl eşleştiğini açıklar. Burada bir kez yapılan açıklamalar, föylerde tekrarlanmaz.

**Çalışma süresi.** Görev başlarındaki süreler örnek bir çalışma planıdır. İlk kurulum ve ek görevler bu sürelere dahil değildir.


**İsteğe bağlı proje yolu.** [javaNYPKodlar](https://github.com/bmdersleri/javaNYPKodlar) deposunun `donem` klasöründe her hafta için çalıştırılabilir bir aşama bulacaksınız. Klasörün içinde `java Hafta01.java` ile başlayın. Önce çıktıyı tahmin edin, sonra bir kuralı değiştirip tekrar çalıştırın. Son hafta tasarımınızı ana kitabın Ek A bölümündeki tam uygulamayla karşılaştırın. Föyleri bağımsız çalışmaya devam edebilirsiniz.

## Hata ayıklama günlüğü

Her föyün ikinci görevinde bu tabloyu defterinize kopyalayın. İlk iki satırı doldurmadan kodu değiştirmeyin.

| Kayıt | Denemeniz |
|---|---|
| Beklediğim sonuç | … |
| Gözlediğim sonuç | … |
| İlk açıklamam | … |
| İlk farklılığın görüldüğü satır | … |
| Temel neden | … |
| Yaptığım tek değişiklik | … |
| Tekrarı önleyen sınama ve sonucu | … |

## İki Kitap, Tek Ders: Bölüm N ve Föy N

İki kitap birbirini bütünler ve birlikte kullanılmak üzere tasarlanmıştır. Ana kitaptaki her **Bölüm N** için bu kitapta bir **Föy N** vardır ve föy, bölümle aynı başlığı taşır. Bölüm kavramı kurar ve gerekçelendirir: konuyu somut bir sorunla açar, kavramları kod çerçevesi şekilleriyle anlatır ve hepsini tek bir Çalışan Örnek programında bir araya getirir. Föy ise aynı kavramı elle denemenin, yanılmanın ve düzeltmenin yerini sağlar. Okur bir programın çıktısını önce tahmin eder, sonra çalıştırıp karşılaştırır. Ardından hatalı bir programın kaynağını adım adım daraltır, küçük bir uygulamayı parça parça kurar ve sonunda kendi sonucunu tam çözümle sınar.

Ana kitabın bölümlerinde alıştırma listesi ya da ödev yer almaz. Her bölümün Kendini Değerlendirme kısmı, okuru ilgili föye yönlendiren tek bir cümleyle biter. Uygulamalı çalışmanın tamamı bu kitaba bırakılmıştır. Bu nedenle bir bölümü föyü yapmadan bitirmek mümkündür, ancak kavram o zaman yalnızca okunmuş olur.

Föyler şekil içermez. Bir görev bir kavramın görsel anlatımına dayandığında, ana kitaptaki şekle "Bölüm N, Şekil N.M" biçiminde atıf yapılır. Örneğin Föy 7'de alıcının kimliğine bağlı çağrıları karıştıran okur Bölüm 7, Şekil 7.2'deki derleme ve çalıştırma aşamalarına; Föy 14'te kaynağın hangi anda kapandığını izleyen okur Bölüm 14, Şekil 14.2'ye yönlendirilir. Föy çalışılırken ana kitabın açık durması bu yüzden önerilir.

## Bu Kitap Kimin İçin?

Kitap, ana kitabın okuru için yazılmıştır: bilgisayar mühendisliği ikinci sınıf bahar döneminde (4. yarıyıl) Nesneye Yönelik Programlama dersini alan, algoritma ve programlamayı C# ile prosedürel olarak öğrenmiş, Python'u da en azından temel düzeyde görmüş öğrenci. Nesneye yönelik programlamayla ilk kez karşılaşmak bir eksiklik sayılmaz; föyler, ilgili bölümün okunmuş olduğunu varsayar ve o bölümün ötesinde bir ön bilgi istemez.

Kitap, dersin yalnızca kuramsal işlendiği ve haftalık bir laboratuvar saatinin bulunmadığı durum düşünülerek hazırlanmıştır. Kodu kendi makinesinde çalıştırarak öğrenmek isteyen, derleyicinin iletilerini okumaya alışmak isteyen ya da bir kavramı anladığından emin olmak isteyen her okur için uygundur. Dersi veren öğretim elemanı föyleri önerebilir, ancak föyler bir öğretim elemanının yönlendirmesine dayanmaz.

## Föylerin Çalışma Koşulları

Föylerin dört temel özelliği vardır. Bu özellikler, ana kitabın "Bu Kitabı Nasıl Kullanmalı?" kısmındaki tanımla aynıdır:

- **İsteğe bağlıdır.** Föyler bir ders yükümlülüğü değildir; öğrenmeyi derinleştirmek isteyen okur için hazırlanmıştır.
- **Kendi başına çalışılır.** Bir öğretim elemanının eşliğine ya da laboratuvar saatine gerek yoktur. Okur kendi hızında ilerler ve bir föyü birkaç oturuma bölebilir.
- **Notlandırılmaz.** Teslim, puan ya da değerlendirme yoktur. Föyün tek amacı okurun kendi anlayışını sınamasıdır.
- **Çözümlüdür.** Her föyün sonunda bütün görevlerin çözümleri, tam programları ve beklenen çıktıları verilir.

Bir föy ortalama 60–90 dakikada tamamlanacak biçimde planlanmıştır. Süre, föyün başındaki **Bu föyde** kısmında belirtilir; bazı föyler görevler arasında önerilen bir zaman dağılımı da verir. Notlandırma olmaması, föylerin özensiz yapılabileceği anlamına gelmez. Tersine, değerlendirmeyi okurun kendisi yapar; bu yüzden dürüstlük, föyden alınan yararın ön koşuludur.

## Önerilen Haftalık Akış

Her hafta için önerilen çalışma akışı dört adımdan oluşur ve ana kitapta önerilen akışla aynıdır:

1. **Bölüm N'yi okuyun.** Kavramsal Anlatım'daki ve Çalışan Örnek'teki kodları çalıştırarak ilerleyin.
2. **Kendini Değerlendirme sorularını yanıtlayın.** Cevaplarınızı yazdıktan sonra Yanıtlar kısmıyla karşılaştırın. Yanlış ya da emin olmadığınız sorular, föyde özellikle dikkat edeceğiniz noktaları gösterir.
3. **Föy N'yi yapın.** Görevleri sırayla, önce tahmin edip sonra çalıştırarak tamamlayın.
4. **Çözümlerle karşılaştırın.** Yalnızca sonucun doğru olup olmadığına değil, farklılığın hangi adımda başladığına bakın. Bir tahmin yanlış çıktığında ilgili bölümün şekline ya da alt başlığına geri dönün.

Sıra önemlidir. Föyler bölümün kavramlarını ve çoğu zaman Çalışan Örnek'teki programı bilinen kabul eder; Föy 1'deki mini uygulama, örneğin, Bölüm 1'deki `BolumUygulamasi` programının küçük bir kardeşidir. Bölümü okumadan föye başlamak, görevleri deneme yanılmaya dönüştürür.

## Bir Föyün Bölümleri ve Kullanımı

On dört föyün tamamı aynı iç düzeni izler. Her kısmın kendine özgü bir amacı ve kullanım biçimi vardır.

**Bu föyde.** Föyün süresini, ön koşulunu ve hedeflerini verir. Hedefler, föyün sonunda yapabilir olmanız gerekenleri somut fiillerle sıralar. Föyü bitirdiğinizde bu listeye dönüp her maddeyi kendi adınıza denetleyin.

**Hazırlık.** Java sürümünün denetlenmesini, çalışma klasörünün düzenlenmesini ve föye özgü uyarıları içerir. Kısa olsa da atlanmamalıdır; aynı sınıf adlarının farklı görevlerde kullanılması gibi ad çakışması tuzakları burada belirtilir.

**Görev 1: Kodu oku, çıktıyı tahmin et.** Kitabın temel yöntemi olan *tahmin et, çalıştır, karşılaştır* döngüsü bu görevde uygulanır. Programı çalıştırmadan önce ekrana yazılacak satırları sırasıyla kâğıda yazın ve her satırın yanına onu üreten ifadeyi not edin. Sonra programı çalıştırın ve ilk yanlış satırı işaretleyin. Asıl kazanım doğru çıktıyı bulmak değil, tahminin hangi noktada ayrıldığını açıklayabilmektir: yanlış bir çalışma sırası mı varsaydınız, yoksa bir değerin tipini mi karıştırdınız? Bu görevdeki programların çıktıları görev metninde verilmez, yalnızca Çözümler kısmında bulunur.

**Görev 2: Hata ayıklama.** Derlenen ama yanlış sonuç veren ya da çalışma sırasında beklenmedik biçimde davranan bir program verilir. Görev önce belirtiyi tanımlar, ardından kademeli ipuçları ya da "Nereye bakmalı?" başlığı altında daraltma adımları sunar. İpuçlarını tek tek okuyun; her ipucundan sonra kendiniz bir adım ilerlemeyi deneyin. Hatayı yalnızca belirtiyi gizleyerek değil, kaynağında düzeltin ve düzeltmeden sonra baştaki belirtiyi yeniden sınayın.

**Görev 3: Mini uygulama.** Ders kayıt bağlamında küçük bir program, bir başlangıç iskeletinden yola çıkarak adım adım kurulur. Her adımın sonundaki **Kendini denetle** maddeleri, o adımın beklenen çıktısını ve sık yapılan hataların verdiği iletileri gösterir. Bir adımın çıktısını doğrulamadan sonrakine geçmeyin; birikmiş iki hata, birbirinin belirtisini gizleyebilir. Her adımda yalnızca bir şeyi değiştirmek ve çalışan sürümün bir kopyasını saklamak, bu görevin yerleşik alışkanlıklarıdır.

**Ek görevler.** Konuyu genişletmek isteyenler içindir; her görevin altında kısa bir ipucu bulunur. Föyün ana hedefleri için zorunlu değildir. Zamanınız sınırlıysa önce üç görevi bitirin.

**Çözümler.** Görev 1'in beklenen çıktıları gerekçeleriyle, Görev 2'nin düzeltilmiş programı ve Görev 3'ün tam programı çıktısıyla birlikte verilir. Ek görevler için ise denetim notları ya da örnek çözümler yer alır.

## Çözümlere Ne Zaman Bakılmalı?

Çözümlerin föyün içinde verilmesi bir kolaylık değil, bir sorumluluktur. Çözüme görevi denemeden bakmak, föyü okunmuş bir metne dönüştürür ve kazanımı büyük ölçüde ortadan kaldırır. Bir çözüm okunduğunda anlaşılır görünür; bu anlaşılırlık, aynı programı kendiniz yazabileceğiniz anlamına gelmez.

Dürüst bir kullanım için şu sıra önerilir:

1. Görev 1'de tahminlerinizi tamamen yazmadan ne programı çalıştırın ne de çözüme bakın. Yanlış bir tahmin, doğru ama kopyalanmış bir sonuçtan daha öğreticidir.
2. Görev 2'de takıldığınızda önce sıradaki ipucunu okuyun. İpuçları bittiğinde ilgili bölümün alt başlığına ya da şekline dönün. Çözüme ancak ondan sonra bakın.
3. Görev 3'te Kendini denetle maddeleri tutuyorsa çözüme bakmadan ilerleyin. Tam programı föyün sonunda, kendi programınız çalıştıktan sonra karşılaştırma için okuyun. Kodunuzun yerleşimi farklı olabilir; önemli olan çıktının ve kuralın aynı olmasıdır.
4. Bir çözüme erken baktığınızı fark ettiğinizde dosyayı kapatın, aynı görevi birkaç gün sonra boş bir dosyadan yeniden yapın.

## Çalışma Ortamı

Föylerdeki bütün programlar **Java 25** için yazılmıştır ve JDK 25 gerektirir; derleyici yalnızca JDK ile gelir. Windows, macOS ve Linux için kurulum adımları, `PATH` ayarı, IDE seçimi ve JUnit 5'in projeye eklenmesi ana kitabın **Ek B: Kurulum Kılavuzu (JDK 25, IDE, JShell, JUnit)** kısmında anlatılır. Kurulumun Föy 1'den önce tamamlanması önerilir; Föy 1'in Hazırlık kısmı kurulumu doğrulamayı ve `PATH` sorunlarını tanımayı ayrıca ele alır.

Föy programlarının neredeyse tamamı tek dosyalıktır ve `java Dosya.java` komutuyla, ayrı bir derleme adımı olmadan çalıştırılır. Bu komut kaynağı bellekte derler ve diske `.class` dosyası yazmaz. Bir görev `.class` dosyası üretmenizi ya da bayt koduna bakmanızı istediğinde `javac` ve `javap` kullanılır.

<!-- CODE_META
code_id: onsoz_lab_nasil_kullanmali_code_001
file: onsoz_lab_nasil_kullanmali_code_001.sh
validation_mode: review_only
language: bash
intentional_mismatch: true
-->
```bash
# Sürümü denetleyin: iki komut da 25 bildirmelidir
javac -version
java -version

# Her program kendi klasöründe, tek adımda çalıştırılır
java KayitOzeti.java Hatice

# Bir görev .class dosyası istediğinde iki adımda çalıştırılır
javac KayitOzeti.java
java KayitOzeti Hatice
```

Çalışma düzeni için üç kural yeterlidir:

- **Her programa ayrı bir klasör.** Föyler aynı sınıf adlarını (`Ders`, `Kisi`, `Ogrenci`) farklı görevlerde farklı amaçlarla kullanır. Her programı kendi alt klasörüne kaydetmek ad çakışmalarını önler.
- **Dosya adı `// File:` yorumundan alınır.** Kod bloklarının ilk satırındaki yorum, dosyanın hangi adla kaydedileceğini gösterir. Dosyada `public` bir sınıf varsa dosya adı o sınıfın adıyla aynı olmalıdır.
- **Kaynaklar UTF-8 olarak kaydedilir.** Örneklerdeki metinler ve çıktılar Türkçe karakter içerir. Windows konsolunda bu karakterler bozuk görünürse `chcp 65001` komutu denenebilir.

Föy 14’ün üçüncü görevinde iki JUnit 5 testi yazacaksınız. Gerekli proje ayarı yine ana kitabın Ek B kısmında anlatılır.

**Kitap Kod Deposu:** Föylerdeki programlar ve çözümleri, föy föy ayrı klasörlerde, GitHub üzerindeki kod deposunda sunulmuştur: [javaNYPKodlar](https://github.com/bmdersleri/javaNYPKodlar). Her föyün başındaki bağlantı ve kare kod, doğrudan o föyün klasörünü açar; çözüm programları klasörün `cozumler/` alt klasöründedir. Kendi çözümünüzü yazmadan bu klasöre bakmamanız önerilir.

![Kod sayfası QR](assets/kod_deposu_qr_sayfa.png){width=2cm}

## Föy–Bölüm Eşleme Tablosu

Aşağıdaki tablo her föyün konusunu, ana kitaptaki karşılığını ve Görev 3'te kurulan mini uygulamayı gösterir. Föyler bölümlerle aynı sırayı izler ve dönemin on dört haftasına karşılık gelir.

| Föy | Konu | Ana kitapta | Görev 3 mini uygulaması |
| --- | --- | --- | --- |
| Föy 1 | Java'ya Giriş: JDK, JVM ve İlk Program | Bölüm 1 | Kayıt özeti |
| Föy 2 | Tipler, Operatörler ve Kontrol Yapıları | Bölüm 2 | Transkript özeti |
| Föy 3 | Metotlar, Diziler ve Bellek Modeli | Bölüm 3 | Danışman kredi raporu |
| Föy 4 | Sınıf ve Nesne | Bölüm 4 | Kontenjanlı kayıt masası |
| Föy 5 | Kapsülleme, Erişim Belirleyiciler ve Paketler | Bölüm 5 | Bir ders şubesinin kontenjanı |
| Föy 6 | Kalıtım | Bölüm 6 | Ders türlerinin haftalık saati |
| Föy 7 | Çok Biçimlilik ve Object Sınıfı | Bölüm 7 | Dönem sonu not planı |
| Föy 8 | Soyut Sınıflar ve Arayüzler | Bölüm 8 | Kampüs tahsilatı |
| Föy 9 | İstisna Yönetimi | Bölüm 9 | Bellekteki not dökümünü kabul etmek |
| Föy 10 | Generics ve Koleksiyonlar | Bölüm 10 | Seçmeli ders yerleştirme |
| Föy 11 | Lambda İfadeleri ve Fonksiyonel Arayüzler | Bölüm 11 | Seçmeli ders öneri listesi |
| Föy 12 | Modern Java Yapıları: enum, record, sealed ve Pattern Matching | Bölüm 12 | Dönem not dökümü |
| Föy 13 | Tasarım İlkeleri ve Tasarım Kalıplarına Giriş | Bölüm 13 | Not raporunu adım adım ayırmak |
| Föy 14 | Dosya İşlemleri, Birim Testi ve Bütünleştirme | Bölüm 14 | Ders kataloğunu kaydetmek ve sınamak |

Föyler sırayla yapılmak üzere düzenlenmiştir, çünkü her föy kendi bölümüne kadar işlenen kavramları kullanır. Kod bakımından ise her föy kendi başına derlenir ve çalışır; önceki föyün programlarını bitirmiş olmak, bir sonrakine başlamak için gerekmez. Bir haftayı kaçıran okur, ilgili bölümü okuduktan sonra doğrudan o haftanın föyüne geçebilir.

## Ortak Bağlam: Üniversite Ders Kayıt Sistemi

Föylerdeki programlar, ana kitapla aynı alan üzerine kurulur: bir üniversitenin ders kayıt sistemi. Öğrenciler, dersler, öğretim üyeleri, kayıtlar ve notlar her föyün konusunu somutlaştırır. Tablodaki mini uygulamalar bu alanın farklı köşelerinden alınmıştır: Föy 1'de paralel dizilerle tutulan bir kayıt özeti, Föy 4'te kontenjanlı bir kayıt masası, Föy 7'de farklı değerlendirme türlerini tek hesapta toplayan bir not planı, Föy 14'te dosyaya yazılıp okunan ve sınanan bir ders kataloğu.

Kod tanımlayıcıları ana kitaptaki gibi Türkçe ve ASCII karakterlerle yazılır (`Ogrenci`, `OgretimUyesi`, `kayitOl()`); Java API adları (`List`, `equals`, `toString`) olduğu gibi kalır. Kod içindeki yorumlar Türkçedir.

Föylerdeki mini uygulamalar kasıtlı olarak küçüktür ve her biri yalnızca o haftanın kavramına gereken parçayı kurar. Parçaların bir araya geldiği uçtan uca hâli ana kitabın **Ek A: Uçtan Uca Proje — Üniversite Ders Kayıt Sistemi** kısmında verilir. Ek A, menü tabanlı ve çalışan bir konsol uygulamasının gereksinim tanımını, UML sınıf diyagramını, paket yapısını ve tam kodunu içerir. Föy 14'ün son ek görevi de okuru bu projeye yeni bir denetim fikri hazırlamaya yönlendirir. On dört föyü tamamlayan okur için Ek A, haftalar boyunca ayrı ayrı denenen kavramların tek bir sistemde birlikte nasıl çalıştığını görmenin yeridir.

Bu kitabın verimi, ana kitapla kurulan dengeye bağlıdır. Her bölüm kavramı kurar; her föy onu sınar. İkisini birlikte, sırayla ve kodu gerçekten çalıştırarak kullanan okur, dönem sonunda yalnızca Java sözdizimini değil, bir sistemi sınıflar ve nesneler üzerinden düşünmeyi de kazanmış olacaktır.
