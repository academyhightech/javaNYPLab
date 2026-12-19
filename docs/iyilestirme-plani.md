# Java ile Nesneye Yönelik Programlama • Ortak geliştirme planı

Başlangıç sürümleri JNYP 0.2.7 ve JNYPLAB 0.1.3. Her adımın doğrulama ölçütü aşağıdadır.

1. Dizgi ve kapaklar — boş sayfa, taşan kaynakça, satır kırılması, yer imleri ve sayfa etiketlerini kontrol et.
2. Kazanımlar — 14 bölümün görev bağlantılarını, değerlendirme sorularını ve JUnit uygulamasını eşleştir.
3. Yanılgılar — her bölümde bir karşı örnek ve tasarım kararı göster.
4. Otomatik sınama — 14 mini uygulamayı çözümden bağımsız çalıştırılabilir denetimlerle destekle.
5. Süre ve zorluk — her föy için üç görev ve isteğe bağlı çalışmanın sürelerini belirt.
6. Kademeli yardım — her mini uygulamaya üç ipucu, hata ayıklamaya günlük ekle.
7. Kavram haritaları — 14 bölümün kavramlarını ve ilişkilerini göster.
8. Kod sürümleri — eşleşen kaynakları sabitle ve kalıcı erişimi doğrula.
9. Bellek ve çalışma akışı — sekiz örneği önce, işlem ve sonra olarak görselleştir.
10. Dönem projesi — bağımsız föyleri koruyarak 14 çalışır ara sürümü Ek A ile ilişkilendir.

Son kontrol, iki kapaklı PDF ve JDK 25 ile çalıştırma sonuçlarını kapsar. Süreler öğrenci pilotu yapılana dek tahminidir.

## 19 Aralık 2026 • Uygulama kaydı

| Adım | Sonuç |
|---|---|
| 1 | Yeni kapaklı Word ve PDF önizlemeleri üretildi. Kaynakça aralıkları daraltıldı, Föy 7 koşulu bölündü, yinelenen föy numarası kaldırıldı. Her iki PDF’de kapak etiketleri var. |
| 2 | 14 bölümde ilk deney ve mini uygulama adlarıyla yönlendirme var. Her bölümde sekiz soru ve sekiz yanıt bulunuyor. Bölüm 10’da tip parametresi bildirimi açık yazıldı. Föy 14’te iki temel ve bir ek JUnit testi var. |
| 3 | Bölümlere birer yanılgı ve karşı örnek, Bölüm 13’e altı aşamalı tasarım karşılaştırması eklendi. |
| 4 | Kontrol.java ile 14 çözümde 44 seçilmiş çıktı satırı doğrulandı. Föy 1’de farklı bir program beklendiği gibi reddedildi. Föy 14’te JUnit Platform 1.13.4 ile 3 test geçti. |
| 5 | 42 temel göreve düzey ve tahmini süre verildi. Ek görevler ayrı süreyle belirtildi. |
| 6 | 14 mini uygulamaya üçer ipucu, laboratuvar önsözüne günlük eklendi. |
| 7 | 14 kavram haritası üretildi. |
| 8 | Eski baskılara ait yerel kod etiketleri jnyp-v0.2.7 ve jnyplab-v0.1.3, GitHub üzerinde doğrulanan a14efb424bb5c89bd987988704ee1b59ffbc4092 kaynak ağacına bağlandı. Yeni çalışma için ayrıca ZIP üretildi. |
| 9 | Bölüm 3, 4, 6, 7, 10 ve 11’e sekiz çalışma şeması eklendi. PDF’de toplam 22 yeni şema doğrulandı. |
| 10 | javaNYPKodlar/donem içinde 14 giriş noktası JDK 25’te tek tek çalıştırıldı. Son aşamada dosyadan okunan üç satır bağımsız beklenen değerlerle karşılaştırıldı. |

### Tekrarlama

Üç depo ve bookmaker aynı üst dizindeyken javaNYP kökünde BookMaker Python ortamını kullanın. Windows, Word ve Arial yazı tipi gerekir.

1. Şemalar değiştiyse `python tools/kavram_haritalari.py` komutunu çalıştırın.
2. `python tools/ortak_onizleme.py` ile iki kitabın final.md kaynaklarından önizlemeleri üretin.
3. `python tools/ortak_denetim.py` ile kaynak, şema, numaralandırma ve PDF kontrollerini çalıştırın.
4. Bir föyü sınamak için testler/README.md, dönem projesi için donem/README.md dosyasını kullanın.

### Kapsam ve sınırlar

201 ana kitap ve 121 laboratuvar kod bloğu dosya içeriği düzeyinde karşılaştırıldı. Tüm örnekler yeniden çalıştırılmadı. PDF’lerde iç sayfaların tamamı tarandı, seçilen sayfalar görsel olarak incelendi. Süreler için öğrenci pilotu yapılmadı. Önizlemeler yayımlanmış sürümleri değiştirmez. Kod arşivi yeni dosyaları içerir, çevrimiçi bağlantılar güncel yerel değişiklikler gönderilene kadar önceki sürümü gösterir. Etiketler yereldir.

### Önizleme dosyaları ve SHA-256

- `javaNYP/exports/onizleme/book_kapakli.pdf` — `f1aae9cd41e717ba2be096bface25daf2deb59b0aa1d2c53d04a61d961d5c7ac`
- `javaNYPLab/exports/onizleme/book_kapakli.pdf` — `d47eee8ccf541e12a04dec2690e7a1045e1b6f84a511befc97ec478797f2d48d`
- `javaNYP/exports/onizleme/javaNYPKodlar-20261219.zip` — `00aff502342d714ce09e47a7fe2dbc50dcbad9ce6095f16e1b50ede8ca30cf33`
