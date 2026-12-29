# İçindekiler


# Bilgi
**Eğitim Dili:** İngilizce

**Eğitim Adı:** Product Management for AI & Data Science

**Eğitmen:** Danielle Thé

**Organizasyon:** 365 Careers (Udemy)


# Notlar
Eğitimi, TUSAŞ'ın Udemy Business hesabı ile aldım, 5 Aralık 2026 tarihinde videoları izlemeye başladım. 29 Aralık 2026 tarihinde tüm ödevleri ve testleri ile birlikte tamamladım. Eğitim ile ilgili aldığım bazı notlar aşağıdadır:

Eğitmen, YZ projeleri için product management yapmanın zorluğundan ve bu konuda çözümler bulunması gerektiğinden bahsetti. Ardından veri bilimi takımının sadece teknik ve izole bir takım olarak bırakılmaması gerektiğinden bahsetti.
Bu noktada bir rapordan bahsetti: VentureBeat'in araştırmasında veri bilimi projelerinin yalnızca %13'ü gerçekten ürüne dönüştürülebiliyor imiş.

Eğitmen insanın görsel, işitsel ve kinestetik öğrenmesini örneklendirip ardından makinelerin de üç farklı şekilde öğrenebildiğinden bahsetti: supervised, unsupervised ve reinforcement learning. Bu üç öğrenme yönteminden hangisini seçeceğiniz için ise iki bilgiye ihtiyaç var: (1) what your ultimate goal is, (2) what type of data you have.

**When to Use AI** bölümünde, YZ'nin her şeyin çözümü olamayacağı açıkça anlatılıyor. Bazen çok daha basit çözümler daha mantıklıdır. Eğitmen sonunda da hangi durumda şirket tarafından YZ'ye yatırım yapılmasının daha uygun olacağına dair bazı fikirler veriyor.

Eğitmen, **Building a Hypothesis** bölümünde bir hipotez kurmanın güçlüğünden bahsetti ve bunun spesifik olması gerektiğini söyledi. Burada örnek olarak şunu verdi: Örneğin bir sosyal medya platformunuz var.
Düşünceniz ise kişiler takip etmek için diğer kişileri aradıklarında kendilerine uygun bir recommendation system tasarlanırsa daha çok kişiyi eklerler, böylelikle de daha fazla süre boyunca platformda zaman harcarlar. Bu da gerçekleştiğinde şirketiniz daha fazla reklam geliri elde eder. Bu mantıklı görünüyor. Bunun için bir makine öğrenmesi sistemi çalışılabilir. Ancak kişilerin öneri sistemini beğenmesi ve daha çok uygun kişiyi eklemesi durumunda, platformda daha fazla zaman geçirmemeleri de mümkün. Bu durumda hipotezlerinizi doğru seçmemiş olabilirsiniz.

**Data Growth Strategy** bölümünde eğitmen Veri Toplama Yolları'nı basitten zora şu şekilde sıralamıştı:
1. Open Data
2. Company Data
3. Crowdsourcing Labeled Data
4. New Feature Data
5. Acquisition or Purchased Data

**Agile & Data Kanban** bölümünde eğitmen bir Kanban Panosu'nun standart üç bölmeden oluştuğunu söyledi: Backlog, In Progress ve Done. AI ve data alanındaki bir product manager ise AI Kanban Panosu'nu kullanabilir. Bu ise şu bölmelerden oluşabilir: Data Backlog, Processing, Modeling, Training, Testing ve Done.

**Who Should Build Your Model** başlığı altında bir projede YZ çözümü kullanılacaksa geliştirilmeli mi, satın mı alınmalı... Bu noktalarda hangi faktörlere bakılmalı konusu tartışılıyor. Eğitmenin önerisi şudur:
# AI Strategy Decision Tree

```mermaid
flowchart TD
    A{Is this problem<br/>core to the business?}
    B{Can you get<br/>the data needed?}
    C{Do you have an<br/>experienced ML team?}

    A -->|No| D[Enterprise AI]
    A -->|Yes| B

    B -->|No| D
    B -->|Yes| C

    C -->|No| D
    C -->|No| E[MLaaS]
    C -->|Yes| E
    C -->|Yes| F[In-House AI]

    classDef decision fill:#117D8D,color:#FFFFFF,stroke:#0D6573,stroke-width:2px
    classDef outcome fill:#164E63,color:#FFFFFF,stroke:#164E63,stroke-width:2px

    class A,B,C decision
    class D,E,F outcome
```

## AI Implementation Approaches

| Approach | Description |
|---|---|
| **Enterprise AI** | Using existing enterprise-level AI solutions. |
| **MLaaS** | Machine Learning as a Service: leveraging external machine learning platforms and services. |
| **In-House AI** | Developing and maintaining AI solutions internally. |

Eğitmen Model Deployment Methods bölümünde şu yöntemlere yer vermişti:

1. **Ad-hoc Predictions via SQL (İhtiyaç Anında Tahmin):**
   İhtiyaç duyulduğunda SQL sorgusu çalıştırılarak modelden tahmin alınır.
   - Örnek: Bir banka analistinin belirli müşterilerin kredi riskini sorgulaması.

2. **Batch Predictions (Toplu Tahmin):**
   Model, çok sayıda veri üzerinde toplu olarak, genellikle belirli zaman aralıklarında tahmin üretir.
   - Örnek: Bir bankanın her gece tüm müşterilerinin kredi riskini hesaplaması.

3. **Real-time Predictions (Gerçek Zamanlı Tahmin):**
   Model, yeni veri geldiğinde düşük gecikmeyle anlık tahmin üretir.
   - Örnek: Sürücüsüz arabaların sensör verilerini anlık işleyerek yayaları ve engelleri tespit etmesi.

**Temel fark:** Ad-hoc ihtiyaç anında, batch toplu olarak, real-time ise anlık tahmin üretir.

# User Feedback Loop (Kullanıcı Geri Bildirim Döngüsü)

**User Feedback Loop (Kullanıcı Geri Bildirim Döngüsü)**, kullanıcıların sistemle etkileşimlerinden elde edilen bilgilerin sistemin performansını iyileştirmek ve geliştirmek amacıyla kullanılmasıdır.

Bu mekanizma sayesinde yapay zekâ sistemleri, kullanıcıların davranışlarından ve geri bildirimlerinden yararlanarak hatalarını belirleyebilir ve zaman içinde daha başarılı sonuçlar üretebilir.

## User Feedback Loop Nasıl Çalışır?

Amazon Alexa üzerinden temsili bir örnek:

- **Kullanıcı:** Alexa, salondaki ışıkları söndür.
- **Alexa:** Üzgünüm, isteğinizi anlayamadım.
- **Kullanıcı:** Alexa, salonun lambalarını kapat.
- **Alexa:** Tamam, salondaki lambaları kapattım.

### Sistemin Çıkarımı

İlk komut başarısız, ikinci komut başarılıdır. İki ifade aynı kullanıcı niyetini temsil ediyor olabilir.

Binlerce farklı kullanıcı benzer davranışlar sergilediğinde yapay zekâ, bu örüntüleri tespit ederek elde edilen bilgileri sistemin geliştirilmesinde kullanabilir.

## Kullanıcı Geri Bildirimlerinin İki Türü

| Explicit Feedback (Açık Geri Bildirim) | Implicit Feedback (Örtük Geri Bildirim) |
| --- | --- |
| Kullanıcı bilinçli ve doğrudan geri bildirim verir. | Kullanıcının davranışlarından dolaylı olarak geri bildirim elde edilir. |
| Yanıtı beğenme veya beğenmeme | Komutu tekrar etme |
| Yıldızla değerlendirme | Komutu farklı biçimde ifade etme |
| Hata bildirme | Asistanın sözünü kesme |
| Yanıtın yanlış olduğunu belirtme | Başarısız bir işlemi yeniden deneme |

## Amazon Alexa'da User Feedback Loop

Amazon Alexa, hem açık (explicit) hem de örtük (implicit) geri bildirim mekanizmalarından yararlanmaktadır.

Özellikle kullanıcıların bir komutu tekrar etmesi, farklı biçimde ifade etmesi veya Alexa'nın sözünü kesmesi, sistemin önceki etkileşimde başarısız olmuş olabileceğine ilişkin örtük geri bildirim sinyalleri olarak değerlendirilmektedir.

Bu sinyaller analiz edilerek doğal dil anlama modellerinin geliştirilmesinde ve sistem hatalarının düzeltilmesinde kullanılabilmektedir. Bazı düzeltmeler, yeni bir yazılım güncellemesi beklenmeden otomatik olarak gerçekleştirilebilmektedir.

**Önemli not:** Kullanıcının bir komutu tekrar etmesi, tek başına sistemin hata yaptığının kesin kanıtı değildir. Bu nedenle geri bildirim sinyallerinin analiz edilmesi ve değerlendirilmesi gerekir.

**AI Hierarchy of Needs**
Yapay zekâ ihtiyaçlar hiyerarşisi, başarılı bir yapay zekâ sisteminin geliştirilmesi için gerekli aşamaları göstermektedir. Piramidin her katmanı, kendisinden önceki katmanların üzerine inşa edilir.

                         /\
                        /  \
                       / AI \
                      /______\
                     /        \
                    /   Data   \
                   /   Science  \
                  /______________\
                 /                \
                /  Data Analytics  \
               /____________________\
              /                      \
             /  Data Infrastructure   \
            /__________________________\
           /                            \
          /       Data Collection        \
         /________________________________\

**Compelling Presentations with Storytelling** bölümünde şunlar anlatılıyordu:
## AI & Data Product Management: Storytelling Framework

AI ve veri ürünlerinin sunumunda storytelling (hikâyeleştirme), teknik bilgilerin kullanıcı odaklı, anlaşılır, etkileyici ve eyleme dönüştürülebilir bir anlatıya dönüştürülmesini sağlar.

### Storytelling Aşamaları

1. **Hero – Kahraman (User)**
   - Hikâyenin merkezinde kim var?
   - Ürünün hedef kullanıcısı kim?
   - Hikâyenin kahramanı ürün değil, kullanıcıdır.

2. **Goal – Hedef (User Want)**
   - Kullanıcı neyi başarmak istiyor?
   - Kullanıcının ihtiyacı, beklentisi veya ulaşmak istediği sonuç nedir?

3. **Villain – Engel (User Problem)**
   - Kullanıcının karşılaştığı problem nedir?
   - Kullanıcının hedefine ulaşmasını engelleyen faktörler nelerdir?

4. **Sidekick – Yardımcı Kahraman (Product)**
   - Geliştirilen AI veya veri ürünü nedir?
   - Ürün, kullanıcının karşılaştığı problemi çözmede nasıl bir rol üstleniyor?
   - Ürün, hikâyenin kahramanı değil, kullanıcının yardımcısıdır.

5. **Plot – Olay Örgüsü (How the Product Helps)**
   - Ürün, kullanıcının problemini nasıl çözüyor?
   - Yapay zekâ ve veri, çözüm sürecine nasıl katkı sağlıyor?
   - Kullanıcının mevcut durumundan hedeflenen duruma nasıl ulaşılıyor?

6. **Numbers – Sayılar (Impact)**
   - Ürünün ölçülebilir etkisi nedir?
   - Başarı hangi metriklerle değerlendiriliyor?
   - Zaman tasarrufu, maliyet azalması, doğruluk, verimlilik,
     kullanıcı memnuniyeti ve iş değeri gibi göstergeler nelerdir?

7. **Action – Eylem (Call to Action)**
   - Dinleyicilerin sunulan bilgiler doğrultusunda ne yapması bekleniyor?
   - Hangi kararın alınması veya hangi adımın atılması isteniyor?

### Temel Anlatı Akışı

Kullanıcı → Hedef → Problem → Ürün → Çözüm Süreci → Ölçülebilir Etki → Eylem

### Temel İlke

Etkili bir AI ve veri ürünü sunumu, ürünün teknik özelliklerinden ziyade
kullanıcının problemini, ürünün bu problemi nasıl çözdüğünü ve ortaya
çıkardığı ölçülebilir değeri merkeze almalıdır.

Eğitmen, **Bad Actors & Security** bölümünde şu örneği verdi:
Microsoft Tay – Başarısız Bir AI Ürünü Örneği (2016)
Microsoft, 23 Mart 2016'da Twitter üzerinden Tay (Thinking About You) adlı yapay zekâ destekli bir sohbet robotunu kullanıma sundu. Amaç, insanlarla etkileşime girerek öğrenen ve özellikle 18–24 yaş arasındaki kullanıcılarla doğal iletişim kurabilen bir yapay zekâ geliştirmekti.

Ancak bazı Twitter kullanıcıları, koordineli biçimde sistemin güvenlik açıklarından yararlanarak Tay'i manipüle etti. Tay, kısa sürede ırkçı, cinsiyetçi, antisemitik ve nefret söylemi içeren tweet'ler paylaşmaya başladı. Microsoft, yaklaşık 16 saat içerisinde Tay'i erişime kapatmak zorunda kaldı ve kamuoyundan özür diledi.
