# Bedenimi Tanıyorum ve Sağlıklı Yaşıyorum

İlkokul öğrencilerinin insan anatomisini ve temel iç organları etkileşimli, görsel ve keşfe dayalı bir deneyimle öğrenmelerine yardımcı olan 2D eğitsel dijital oyun.

* **Proje Durumu:** Oynanabilir sürüm hazır (Windows)
* **Hedef Platform:** Masaüstü / PC (Windows)
* **Hedef Kitle:** İlkokul 1. ve 2. sınıf öğrencileri
* **Oyun Motoru:** Unreal Engine 5.4 (UMG Widget Blueprint Sistemi)
* **Geliştirici:** Görkem Kılıç (`240601031` — [@gorkkllc](https://github.com/gorkkllc)) | Bireysel Proje (%100 Katkı)
* **Ders:** Atlas Üniversitesi — Dijital Oyun Tasarımı Bölümü (`1514311011 — Dijital Oyun Projesi 1`)

---

## Oyunu İndir ve Oyna

**[Oyunu indir (Windows, yaklaşık 200 MB)](https://github.com/gorkkllc/Bedenimi_Taniyorum_Saglikli_Yasiyorum/releases/download/v1.0-final/DijitalOyunProjesi_GorkemKilic_FINAL.zip)**

1. İndirilen `DijitalOyunProjesi_GorkemKilic_FINAL.zip` dosyasını bir klasöre çıkarın.
2. `BedenimiTaniyorum` klasöründeki `BedenimiTaniyorum.exe` dosyasına çift tıklayın.
3. Oyun fareyle oynanır. Çıkmak için `Alt + F4` tuşlarına basın.

Unreal Engine kurmanız gerekmez. Oyun imzasız olduğu için Windows "Windows kişisel bilgisayarınızı korudu" uyarısı gösterebilir. Bu durumda **Ek bilgi** ve ardından **Yine de çalıştır** seçilir.

![Oyundan ekranlar](gorseller/ekranlar.png)

---

## Ders Teslim Dosyaları

Briefte istenen dosyaları [`teslim/`](teslim/README.md) altında topladım.

| Öğretim elemanının istediği | Dosya / bağlantı | Durum |
| --- | --- | --- |
| Proje formu | [Doldurulabilir Word formu](teslim/01_Proje_Formu/Proje_Formu_Doldurulabilir.docx) | Öğrenci doldurup PDF dışa aktaracak |
| Kullanılan Unreal görselleri | [52 kaynak görsel varlığı](teslim/02_Unreal_Gorselleri/) | `.uasset`/PNG; projede Unreal Engine 5.4 ile açılır |
| Hedef kullanıcı testi | [Anonim test sonuçları](teslim/03_Kullanici_Testleri/kullanici_testi_sonuclari.md) | Eklendi |
| Çalışan prototip | [Windows v1.0-final](https://github.com/gorkkllc/Bedenimi_Taniyorum_Saglikli_Yasiyorum/releases/tag/v1.0-final) | Eklendi |
| Açıklamalı oyun ekranları | [Teslim kontrol listesi](teslim/README.md) | Oyun içinden yakalanıp eklenmeli |
| 60–90 saniye gösterim videosu | [Video notları](teslim/05_Gosterim_Videosu/README.md) | Henüz eklenmedi |
| Teste göre yapılan düzeltmeler, son form PDF'si, final commit kimliği | [Teslim kontrol listesi](teslim/README.md) | Final öncesi tamamlanmalı |
## Genel Bakış

**Bedenimi Tanıyorum ve Sağlıklı Yaşıyorum**, etkileşimli ortamların ve oyun tabanlı öğrenmenin çocukların insan biyolojisini anlamasına nasıl destek olabileceğini araştıran eğitsel bir 2D oyun projesidir.

Proje, özellikle **ilkokul 1. ve 2. sınıf öğrencileri** göz önünde bulundurularak tasarlanmıştır. Öğrenciler yalnızca ders kitaplarındaki düz metinlere bağlı kalmak yerine, seçtikleri karakter üzerinden vücuttaki temel organları keşfedebilir, organ görsellerini inceleyebilir ve rehber doktor karakterinin anlatımı eşliğinde organların görevlerini adım adım öğrenebilirler.

Geliştirme sürecinde bir **pedagog ile ön görüşme** gerçekleştirilmiş; görsellerin çocuklar için kaygı uyandırmayan yumuşak bir üslupla hazırlanması, metinlerin sadeleştirilmesi ve bilgilerin kısa zamanlı parçalara bölünmesi gerektiği belirlenmiştir. Ara değerlendirmede yalnızca Akciğer modülü çalışıyordu. Şimdi 10 organın tamamı sesli anlatımla çalışıyor; oyuna test bölümü, organ yerleştirme oyunu, rozet ve ayarlar ekranı da eklendi.

---

## Öğrenme Hedefleri

* Soyut anatomik kavramları yaş grubuna uygun etkileşimli görseller ve somut benzetmeler sayesinde anlaşılır kılmak.
* Keşif, tıklama ve adım adım takip yoluyla aktif öğrenmeyi teşvik etmek.
* İlkokul öğrencilerinin insan vücudundaki 10 temel iç organı birbirinden ayırt etmesini ve temel görevlerini kavramasını sağlamak.
* Eğitici içerik hedeflerini sade, dikkat dağıtmayan ve erişilebilir bir arayüz tasarımıyla birleştirmek.
* Dijital oyunların ilkokul düzeyinde sağlık ve biyoloji eğitiminde destekleyici bir araç olarak kullanımını incelemek.

---

## Mevcut Kapsam ve Durum

| Alan | Açıklama | Durum |
| :--- | :--- | :--- |
| **Giriş ve Karakter Seçimi** | Başlangıç ekranı ve kız/erkek çocuk ekranlarına geçiş | **Tamamlandı** |
| **Organ Modülleri** | Her ekranda 10 organ: pankreas, mesane, mide, karaciğer, kalp, böbrek, beyin, bağırsak, akciğer ve üreme organları (kız ekranında rahim). Organların adları altlarında yazar. Seçilen organın 3 adımlık bilgisi (Görevi, Nasıl Çalışır?, Eğlenceli Bilgi) sırayla gösterilir, organ bedendeki yerinde belirir. Anlatım bitene kadar diğer düğmeler kilitlenir | **Tamamlandı** |
| **Sesli Anlatım** | Her bilgi adımı için ayrı seslendirme, toplam 33 kayıt. Seslendiren: Görkem Kılıç | **Tamamlandı** |
| **İlerleme ve Rozet** | Renkli ilerleme çubuğu, sonuna kadar dinlenen organlarda yeşil tik, hepsi dinlenince "Organ Uzmanı" rozeti | **Tamamlandı** |
| **Test Bölümü** | *"Nefes almamızı sağlayan organ hangisi?"* gibi resimli sorular. Her testte 9 sorudan 5'i karışık sırayla gelir | **Tamamlandı** |
| **Organ Yerleştirme Oyunu** | 9 organ, üçerli gruplar hâlinde bedendeki soluk izlerinin üstüne sürüklenir | **Tamamlandı** |
| **Ayarlar ve Müzik** | Ses düzeyi, müziği açıp kapatma, anlatım sırasında kısılan fon müziği | **Tamamlandı** |
| **Hedef Kullanıcı Testi** | 8 yaş, 2. sınıftan 4 katılımcıyla soru formu uygulandı; anonim sonuçlar ve sınırlılıklar raporlandı | **Tamamlandı** |

> *Not: Üreme organları anlatım ekranlarında yer alır, test ve yerleştirme oyununda sorulmaz.*

---

## Teknoloji Yığını

| Teknoloji | Amaç |
| :--- | :--- |
| **Unreal Engine 5.4** | Oyun motoru ve geliştirme ortamı |
| **Blueprint Visual Scripting** | Oynanış mantığı, zamanlayıcı akışları ve animasyon döngüleri |
| **Unreal Motion Graphics (UMG)** | 2D kullanıcı arayüzü, ekran geçişleri ve dinamik bilgi panelleri |
| **Masaüstü / PC (Windows)** | Hedef çalıştırma ve test platformu |
| **Git & GitHub** | Versiyon kontrolü ve haftalık geliştirme takibi |

---

## Başlarken

### Gereksinimler

*Bu bölüm projeyi Unreal Engine içinde açmak isteyenler içindir. Yalnızca oynamak için yukarıdaki indirme bağlantısı yeterlidir.*

* Unreal Engine 5.4
* Git veya GitHub Desktop
* Standart fare (Mouse) girişine sahip Windows bilgisayar *(Projede harici sensör, API veya özel kontrolcü kullanılmamaktadır)*

### Depoyu Klonlayın

```bash
git clone https://github.com/gorkkllc/Bedenimi_Taniyorum_Saglikli_Yasiyorum.git
cd Bedenimi_Taniyorum_Saglikli_Yasiyorum
```

### Projeyi Açın

1. Klonladığınız `Bedenimi_Taniyorum_Saglikli_Yasiyorum` klasörünü açın.
2. `Bedenımı_Tanıyorum` klasöründeki `Bedenımı_Tanıyorum.uproject` dosyasına çift tıklayarak projeyi **Unreal Engine 5.4** ile başlatın.
3. Motorun proje varlıklarını ve paketlerini yüklemesini bekleyin.
4. Ana haritanın açık olduğundan emin olun ve üst menüden **Play (`Alt + P`)** butonuna basarak oyunu çalıştırın.

### Oyunu Deneyin

1. Giriş ekranının ortasındaki renkli oynat düğmesine tıklayın.
2. **Kız** ya da **Erkek** karakterini seçin.
3. Üstteki organlardan birine tıklayın, üç adımlık anlatımı dinleyin.
4. Bütün organları sonuna kadar dinleyince "Organ Uzmanı" rozeti çıkar.
5. Karakter seçme ekranındaki **Teste Başla** ve **Organ Yerleştir** düğmeleriyle öğrendiklerinizi deneyin.

---

## Depo Yapısı

```text
Bedenimi_Taniyorum_Saglikli_Yasiyorum/
├── Bedenımı_Tanıyorum/
│   ├── Bedenımı_Tanıyorum.uproject   # Unreal Engine 5.4 proje dosyası
│   ├── Config/                       # Proje ve motor ayarları
│   └── Content/
│       ├── UI/                       # Ekranlar (Widget Blueprint'ler)
│       ├── Audio/                    # Organ anlatımları ve fon müziği
│       ├── Textures/                 # 2D görseller
│       ├── Fonts/                    # Baloo 2 yazı tipi
│       └── Ayar/                     # Ses ve müzik ayarları
├── gorseller/                        # Oyundan ekran görüntüleri
└── README.md
```

Oynanabilir Windows sürümü ve ara değerlendirme prototipi [Releases](https://github.com/gorkkllc/Bedenimi_Taniyorum_Saglikli_Yasiyorum/releases) bölümündedir.

---

## Geliştirme Yol Haritası

Aşağıdaki yol haritası, ders takvimine göre tamamlanan ve planlanan adımları özetlemektedir:

* [x] **1–2. Haftalar (Araştırma):** Hedef kitle analizi, GitHub deposunun açılması, ilk README ve proje yapısının oluşturulması *(Sorumlu: Görkem Kılıç)*
* [x] **3–4. Haftalar (Tasarım):** Çekirdek döngü ve ekran akışı tasarımı, pedagog ön görüşmesi, kız/erkek karakter seçimi ve 2D arayüz taslakları *(Sorumlu: Görkem Kılıç)*
* [x] **5–7. Haftalar (İlk Prototip / Ara Değerlendirme):** Giriş, karakter seçimi ve bilgi ekranlarının UMG ile kurulması; 10 organ görselinin hazırlanması ve **Akciğer** etkileşiminin (10'ar sn 3 aşamalı metin + doktor animasyon döngüsü) kodlanması *(Sorumlu: Görkem Kılıç)*
* [x] **9–12. Haftalar (Üretim):** Kalan 9 organ butonunun modüler yapıya bağlanması ve her bilgi kartına sesli anlatım eklenmesi *(Sorumlu: Görkem Kılıç)*
* [x] **9–12. Haftalar (Ölçme Mekaniği):** Öğrenmeyi sınayan soru-cevap test bölümünün ve organ yerleştirme oyununun eklenmesi *(Sorumlu: Görkem Kılıç)*
* [x] **11–13. Haftalar (Kullanıcı Testleri):** Dört hedef kullanıcıyla oynanış ve okunabilirlik testlerinin uygulanması, sonuçların K1–K4 kodlarıyla anonim raporlanması *(Sorumlu: Görkem Kılıç)*
* [x] **14–16. Haftalar (Final):** Arayüz iyileştirmeleri, hata düzeltmeleri ve Windows sürümünün hazırlanması *(Sorumlu: Görkem Kılıç)*

---

## Görseller ve Test Bulguları

* **Ekran Görüntüleri:** Oyunun güncel ekran görüntüleri depo içerisindeki [`gorseller/`](./gorseller) klasöründe yer almaktadır.
* **Pedagog Ön Görüşmesi Bulguları (Tamamlandı):**
  * *Bulgu 1:* Gerçekçi anatomik organ çizimlerinin ilkokul öğrencilerinde korku ve çekince oluşturabileceği belirlenmiştir. → *Düzeltme:* Tüm organ ve karakter çizimleri sıcak, pastel tonlu ve çocuk dostu 2D illüstrasyonlarla yenilenmiştir.
  * *Bulgu 2:* Uzun metin bloklarının çocukların okuma hızını zorladığı tespit edilmiştir. → *Düzeltme:* Açıklamalar sadeleştirilerek yaklaşık 12'şer saniyelik 3 kısa adıma bölünmüş, her adıma sesli anlatım eklenmiştir.
* **Hedef Kullanıcı Testi (Tamamlandı):** 8 yaş, 2. sınıf düzeyinde 4 katılımcı ile 9 organ sorusu uygulandı. Toplam sonuç 25/36 doğru (%69,4); karaciğer görevi en çok tekrar gerektirdi; bağırsak, böbrek ve pankreas görevleri de tekrar gerektirdi. Katılımcılar K1–K4 kodlarıyla raporlandı. Bu tek oturumluk uygulama ön test/son test içermediğinden öğrenme etkisini kanıtlamaz. Ayrıntılar: [anonim kullanıcı testi sonuçları](testler/kullanici_testi_sonuclari.md).

---

## Kaynaklar, Katkı ve Yapay Zekâ Beyanı

* **Katkı Dağılımı:** Proje bireysel olarak yürütülmüş olup oyun tasarımı, UMG arayüz kurgusu, Blueprint kodlaması ve dokümantasyon süreçleri **Görkem Kılıç (%100)** tarafından, aşağıda belirtilen yapay zekâ araçlarının desteğiyle gerçekleştirilmiştir.
* **Kullanılan Yapay Zekâ Araçları ve Öğrenci Kontrolü:**
  * **ChatGPT ve Google Gemini (Görsel Üretimi ve Metin Sadeleştirme):** Oyundaki kız/erkek çocuk karakterleri, rehber doktor ve 10 iç organ illüstrasyonlarının üretimi ile eğitici metinlerin ilkokul düzeyine sadeleştirilmesinde kullanılmıştır.
  * **Google Gemini (Blueprint ve Dokümantasyon Desteği):** Unreal Engine 5 UMG Blueprint etkileşim kurgusu (ekran geçişleri, zamanlayıcı akışı ve doktor konuşma döngüsü) ve proje dokümantasyonunun düzenlenmesinde destek alınmıştır.
  * **Claude (Geliştirme Desteği):** Organ kilitleme ve ilerleme sistemi, test bölümü, organ yerleştirme oyunu, ayarlar ekranı, rozet, fon müziği, ekran düzeni, yazım denetimi, Windows paketi ve bu dokümanın güncellenmesi öğrencinin istekleri doğrultusunda Claude ile yapılmıştır.
  * **Kontrol Süreci:** Ara değerlendirme sürümündeki Blueprint düğümleri öğrenci tarafından kurulup test edilmiştir. Sonraki eklemeler öğrencinin istek ve geri bildirimleriyle şekillenmiştir.
* **Seslendirme:** Oyundaki bütün anlatımları Görkem Kılıç seslendirmiştir.
* **Yazı Tipi:** Baloo 2 (SIL Open Font License).

---

## Katkıda Bulunma

Geri bildirimler, hata bildirimleri ve eğitsel iyileştirme önerileri memnuniyetle karşılanır:

1. Yeni bir bildirim açmadan önce mevcut **Issues** sekmesini kontrol edin.
2. Hata bildirimlerinde hatanın hangi ekranda ve hangi adımda oluştuğunu açıkça belirtin.
3. Özellik önerilerinde, önerinin 1. ve 2. sınıf öğrencilerinin öğrenme veya arayüz deneyimine nasıl katkı sağlayacağını açıklayın.

---

## Proje Durumu ve Kapsam

**Bedenimi Tanıyorum ve Sağlıklı Yaşıyorum**, baştan sona oynanabilen, bağımsız bir akademik oyun projesidir. Dört hedef kullanıcıyla yapılan soru formu uygulamasının anonim sonuçları [`teslim/03_Kullanici_Testleri/`](teslim/03_Kullanici_Testleri/) klasöründedir; testten sonra yapılacak oyun iyileştirmeleri ve final sunum kaydı ayrıca tamamlanmalıdır.

Bu depo, projenin haftalık geliştirme sürecini şeffaf biçimde belgelemek ve ilkokul düzeyinde oyun tabanlı sağlık eğitimi çalışmalarına temel oluşturmak amacıyla hazırlanmıştır.

---

## Lisans

Bu depo için henüz açık kaynaklı bir lisans seçilmemiştir. Bir lisans eklenene kadar tüm haklar proje geliştiricisine (`Görkem Kılıç`) aittir; izinsiz çoğaltma veya ticari kullanım varsayılmamalıdır.

*Unreal Engine ve keşfederek öğrenme merakıyla geliştirilmiştir.*

## Brief teslim kontrolü

Ders briefindeki mevcut teslim durumu ve kalan işler [`teslim/README.md`](teslim/README.md) dosyasında tutulur. Ekran görüntüsü, gösterim videosu, kaynak/lisans kaydı ve test sonrası değişiklik kanıtları için ayrı yönergeler `teslim/05_Gosterim_Videosu`–`08_Test_Iyilestirmeleri` klasörlerindedir. Katılımcıların isimli ham formları kamuya açık depoya eklenmemiştir; anonim sonuç özeti [`testler/kullanici_testi_sonuclari.md`](testler/kullanici_testi_sonuclari.md) içindedir.

Mevcut bilgi ekranlarında kullanıcı isteği olan 12 saniye sonunda duraklama, ileri/geri denetimi ve son bilgi tamamlanmadan test düğmesinin gizlenmesi henüz uygulanmış veya doğrulanmış değildir. Bunları tamamlanmış özellik gibi README’de sunmayın.

