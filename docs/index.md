## Introduction to Security Operations Center (SOC)

### SOC Structure & Roles:
#### Overview SOCs:
Bir **Security Operations Center (SOC)**, bir organizasyon içinde yer alan merkezi bir birim/takımdır ve siber güvenlik tehditlerini izlemek, tespit etmek, analiz etmek ve bunlara yanıt vermekten sorumludur. Bu tehditler uygulamalar, cihazlar, sistemler, ağlar ve farklı konumlar genelinde olabilir.

Temel olarak SOC, bir organizasyonun **ilk savunma hattıdır** ve tüm siber güvenlik faaliyetleri için adeta bir **sinir merkezi** gibi çalışır.
SOC’nin bir organizasyon içindeki kritik rolü nedeniyle, kesintisiz güvenlik izleme ve hızlı olay müdahalesi sağlamak için **7/24 (24 saat, haftanın 7 günü)** çalışması gerekir.

Bir SOC (Security Operations Center), dört temel sütun üzerine inşa edilir: **insanlar, süreçler, araçlar ve istihbarat**.
- **Yetenekli analistler ve mühendisler**, operasyonların insan temelini oluşturur ve faaliyetleri yönlendirmek için belirlenmiş protokoller ve iş akışlarını kullanır.
- **Gelişmiş güvenlik platformları ve teknolojiler**, potansiyel tehditlerin gerçek zamanlı olarak izlenmesini, tespit edilmesini ve analiz edilmesini sağlar.
- **Güncel tehdit istihbaratı**, SOC’nin ortaya çıkan saldırı yöntemlerinden haberdar olmasını sağlayarak proaktif ve uyarlanabilir bir savunma yaklaşımı geliştirmesine yardımcı olur.

Bir SOC, bir organizasyonu etkili şekilde koruyabilmek için bu dört sütuna dayanır. Her bir sütun, SOC’nin etkinliği açısından kritik öneme sahiptir.

Bir SOC (Güvenlik Operasyon Merkezi) genellikle şu hizmetleri sağlar:
- Gerçek zamanlı güvenlik izleme
- Tehdit tespiti ve istihbaratı
- Olay müdahalesi
- Zafiyet yönetimi
- Adli bilişim (forensics)
- Raporlama ve uyumluluk

Yukarıdakiler, SOC’un sunduğu hizmet kategorilerini temsil eder; her birinin içindeki tüm faaliyetleri kapsamaz. Bir sonraki bölümde bu temel hizmetlere daha yakından bakacağız.

SOC hizmetleri genellikle yürüttükleri operasyonların niteliğine göre sınıflandırılır; yani reaktif mi yoksa proaktif mi olduklarına göre.
- **Reaktif hizmetler:** Bir saldırı veya kötü niyetli olay tespit edildikten sonra başlatılan çalışmalardır.
- **Proaktif hizmetler:** Herhangi bir ihlal belirtisi yokken SOC tarafından gerçekleştirilen önleyici çalışmalardır.

![Pasted image 20260503142731.png](subattachment/Pasted%20image%2020260503142731.png)

==Bir SOC'un işlevsel olduğunu, iyi yapılandırılmış olduğunu aşağıdaki kriterleri ne kadar gerçekleştirip gerçekleştirmediğinden anlayabiliriz:==

*1 —  Merkezi Komuta Merkezi*
Bir SOC, bir kuruluşun siber güvenliğinden sorumlu tek ve merkezi bir ekip/birim olarak çalışır.

- **7/24 Operasyon:** Tehditleri anında tespit edip müdahale edebilmek için sürekli çalışır.
- **Gerçek Zamanlı Tehdit İstihbaratı:** Merkezi görünürlük sayesinde olaylar ilişkilendirilir, saldırı kalıpları tespit edilir ve proaktif aksiyon alınır.
- **Birleşik Güvenlik Altyapısı:** SIEM, EDR, IDS/IPS ve güvenlik duvarı gibi araçlar entegre edilerek bütüncül bir güvenlik görünümü sağlanır.
- **Olay Koordinasyonu:** Güvenlik ekipleri, BT ekipleri ve yöneticiler, güvenlik olaylarına dair güncellemeler ve müdahale için SOC’a güvenir.

*2 — Sürekli İzleme*
Bir SOC; ağ trafiğini, sistem loglarını, uç noktaları ve bulut ortamlarını gerçek zamanlı izleyerek kötü niyetli faaliyetleri tespit eder.

- **Tehdit İstihbaratı Akışları:** Bilinen saldırı göstergelerini (IOC) tespit etmek için küresel tehdit istihbaratı kaynakları kullanılır.
- **Log Toplama ve Analiz:** Güvenlik duvarları, IDS, sunucular ve uç noktalardan loglar toplanıp analiz edilir.
- **Uyarı ve Önceliklendirme:** SIEM sistemleri kullanılarak uyarılar üretilir ve güvenlik olayları önceliklendirilir.
- **Davranış Analitiği & Makine Öğrenimi:** Kullanıcı ve varlık davranış analizi (UEBA) ile anormallikler ve içeriden gelen tehditler izlenir.
- **Ağ ve Uç Nokta İzleme:** NDR ve EDR araçları entegre edilerek şüpheli aktiviteler takip edilir.

*3 — Olay Müdahalesi ve Sınırlama*
SOC’un en kritik görevlerinden biri, siber güvenlik olaylarına hızlı şekilde müdahale ederek zararı azaltmak, tehdidi kontrol altına almak ve yayılmasını önlemektir.

- **Olay Yönetimi:** SOC analistleri, NIST 800-61 veya SANS gibi standartlara dayalı yapılandırılmış süreçler izler.
-  **Sınırlama Stratejileri:** Etkilenen sistemler izole edilir, erişimler iptal edilir veya zararlı IP/domain’ler engellenir.
- **Ortadan Kaldırma ve İyileştirme:** Zararlı yazılımlar temizlenir, zafiyetler kapatılır ve güvenlik kontrolleri güçlendirilir.
-  **Adli İnceleme:** Dijital kanıtlar toplanır, zararlı yazılımlar analiz edilir ve saldırının kaynağı tespit edilir.
-  **Dokümantasyon ve Raporlama:** Olay sonrası raporlar hazırlanarak yöneticilere ve ilgili birimlere sunulur

*4 — Koordinasyon ve İş Birliği*
SOC tek başına çalışmaz; etkili bir güvenlik için farklı ekiplerle yakın iş birliği gerekir.
- **BT Ekipleriyle İş Birliği:** Sistem yöneticileri, DevOps ve ağ ekipleriyle birlikte çalışarak yamalar uygulanır, güvenlik kontrolleri sağlanır ve iş sürekliliği korunur.
- **Üst Yönetimle İletişim:** SOC yöneticileri; güvenlik raporları, risk değerlendirmeleri ve olay etkisi analizlerini yönetime sunar.
- **Uyumluluk ve Hukuki Koordinasyon:** GDPR, HIPAA, PCI-DSS, ISO 27001 gibi standartlara uyum sağlanır ve olay bildirimleri için hukuk ekipleriyle çalışılır.
- **Güvenlik Farkındalığı ve Eğitim:** İnsan kaynakları ve çalışanlarla iş birliği yapılarak phishing ve sosyal mühendislik gibi riskler azaltılır.
- **Sürekli Güvenlik İyileştirme:** Geçmiş olaylardan çıkarılan derslerle güvenlik politikaları ve savunma stratejileri geliştirilir.
#### Key SOC Functions:

==Bir SOC’un nasıl çalıştığını analiz ederken, karmaşık güvenlik ve teknik süreçlerini daha küçük ve temel parçalara ayırmak; girdileri, çıktıları, hedefleri ve diğer ekiplerle olan etkileşimleri daha net görmeyi sağlar.==

Bu şekilde parçalama (modülerleştirme), kurumların performansı değerlendirmesine, operasyonları optimize etmesine ve etkili bir siber savunma sağlamasına yardımcı olur.

![Pasted image 20260503155651.png](subattachment/Pasted%20image%2020260503155651.png)

Bu  görsel, bir SOC’un çalışmasını oluşturan temel bileşenleri gösterir ve bunları tipik bir SOC ekibinin sorumlulukları kapsamında yer alan ana faaliyetler olarak sınıflandırır.
Her bir fonksiyonun amacı ve etkinliğinin nasıl değerlendirileceği detaylı şekilde ele alınacaktır.
###### 1-Veri Toplama ve Birleştirme (Data Collection & Aggregation) nedir?

Veri toplama ve birleştirme, bir SOC’un temelini oluşturan süreçtir. Kurumun IT altyapısındaki farklı kaynaklardan güvenlik ile ilgili verilerin toplanması, standart hale getirilmesi ve tek bir merkezde birleştirilmesini ifade eder.
Bu süreç sayesinde SOC analistleri ve güvenlik araçları, tehditleri tespit etmek, incelemek ve müdahale etmek için gerekli görünürlüğe sahip olur.

**Girdiler (Inputs):**
- Güvenlik logları (firewall, IDS/IPS, EDR, SIEM, bulut servisleri ve ağ cihazları)
- Kullanıcı aktiviteleri (Windows Event Log, Linux Syslog, Active Directory logları)
- Uygulama ve veritabanı logları
- Tehdit istihbaratı akışları (IOC ve IOA’lar)

**Süreç ve Hedefler:**
- Tüm güvenlik kaynaklarından veri toplayarak sistem genelinde görünürlük sağlamak
- Log verilerini standart hale getirip analiz edilebilir şekilde birleştirmek
- Adli inceleme ve uyumluluk için veri bütünlüğünü korumak

**Çıktılar (Outputs):**
- Merkezi ve yapılandırılmış loglar
- Tehdit istihbaratı ile zenginleştirilmiş veriler
- Şüpheli aktiviteler için gerçek zamanlı uyarılar
###### 2-Detection & Correlation (Tespit ve Korelasyon) nedir?

Detection ve correlation, SOC’un temel görevlerinden biridir ve farklı güvenlik olaylarını analiz ederek kötü amaçlı aktiviteleri erken aşamada tespit etmeyi sağlar.
- **Detection (Tespit):** Güvenlik araçları, log analizi ve davranışsal analiz kullanılarak şüpheli veya zararlı aktivitelerin belirlenmesidir.
- **Correlation (Korelasyon):** Farklı veri kaynaklarından gelen olayların birleştirilerek saldırı desenlerinin ortaya çıkarılması, yanlış alarmların azaltılması ve bağlamın anlaşılmasıdır.

**Girdiler (Inputs):**
- Veri toplama sürecinden gelen birleştirilmiş loglar
- Tehdit istihbaratı (IOC’lar: IP, domain, hash vb.)
- Davranışsal analiz verileri (UEBA, anomali tespiti)

**Süreç ve Hedefler:**
- Şüpheli aktiviteleri, anormallikleri ve politika ihlallerini tespit etmek
- SIEM sistemleri ve makine öğrenmesi modelleri ile olayları ilişkilendirip saldırı kalıplarını ortaya çıkarmak
- Yanlış pozitifleri azaltırken doğru ve güvenilir alarmlar üretmek

**Çıktılar (Outputs):**
- Korelasyon bilgisi içeren güvenlik uyarıları
- Önceliklendirilmiş tehdit listesi
- Doğrulanan tehditlerin inceleme ve müdahale sürecine yönlendirilmesi

###### 3-Alert Triage ve Önceliklendirme nedir?

Alert triage ve prioritization, güvenlik alarmlarının analiz edilmesi, sınıflandırılması ve önem derecesine göre sıralanması sürecidir. Amaç, hangi alarmların gerçek bir tehdit olduğunu hızlıca belirleyip doğru şekilde müdahale etmektir.
- **Triage (ayıklama):** Gelen alarmların incelenerek gerçek bir güvenlik tehdidi mi yoksa yanlış pozitif mi olduğunun belirlenmesidir.
- **Prioritization (önceliklendirme):** Tespit edilen alarmların risk seviyesine göre sıralanması ve en kritik olanların önce ele alınmasıdır.

**Girdiler (Inputs):**
- SIEM, IDS/IPS ve EDR sistemlerinden gelen güvenlik alarmları
- Korele edilmiş (ilişkilendirilmiş) tespit uyarıları
- Tehdit istihbaratı ve geçmiş saldırı verileri

**Süreç ve Hedefler:**
- Alarmları önem, olasılık ve etki düzeyine göre sınıflandırmak
- Yanlış pozitifleri filtreleyerek “alert fatigue” (alarm yorgunluğu) azaltmak
- Doğrulanan tehditleri daha ileri inceleme ve müdahale ekiplerine yönlendirmek

**Çıktılar (Outputs):**
- Düşük / Orta / Yüksek / Kritik olarak sınıflandırılmış alarmlar
- Derin analiz için Tier 2 analistlerine yönlendirme
- Olay dokümantasyonu ve raporlama

###### 4-Incident Investigation (Olay İncelemesi) nedir?

Incident investigation ve tehdit analizi, SOC’un kritik görevlerindendir. Amaç, bir güvenlik olayının gerçekten bir ihlal olup olmadığını, kapsamını, etkisini ve nasıl gerçekleştiğini anlamaktır.
- **Incident Investigation:** Güvenlik alarmlarını ve ilişkili olayları analiz ederek gerçek bir siber saldırı olup olmadığını ve saldırının nasıl gerçekleştiğini ortaya çıkarma sürecidir.
- **Threat Analysis:** Saldırganın kullandığı taktik, teknik ve prosedürleri (TTP) inceleyerek saldırının yöntemini anlamayı ve benzer saldırıları önlemeyi hedefler.

**Girdiler (Inputs):**
- Tier 1 analistlerinden gelen yükseltilmiş (escalated) alarmlar
- Ağ ve sistem logları, adli bilişim verileri
- Zararlı yazılım örnekleri ve tersine mühendislik raporları

**Süreç ve Hedefler:**
- Olayın kapsamını belirlemek (giriş noktası, etkilenen sistemler, etki alanı)
- Log analizi, uç nokta incelemesi ve tehdit avcılığı yapmak
- Zararlı yazılım davranışlarını, saldırı vektörlerini ve saldırgan TTP’lerini tespit etmek

**Çıktılar (Outputs):**
- Kök neden analizini içeren olay raporları
- MITRE ATT&CK çerçevesine göre saldırı zinciri haritalaması
- Sınırlama ve iyileştirme için öneriler

###### 5-Incident Response (Olay Müdahalesi) nedir?

Incident response, SOC içinde aktif bir saldırıyı durdurmak, zararı azaltmak ve sistemleri tekrar güvenli hale getirmek için yapılan hızlı müdahale sürecidir.
- **Containment (Sınırlama):** Tehdidin yayılmasını engellemek için izole etme ve kontrol altına alma sürecidir.
- **Response (Müdahale):** Tehdidi tamamen kaldırma, açıkları kapatma ve saldırganın tekrar girişini önleme işlemlerini kapsar.

**Girdiler (Inputs):**
- Doğrulanmış güvenlik olayları ve incelenmiş vakalar
- Adli analiz verileri, zararlı yazılım örnekleri, etkilenen sistem bilgileri

**Süreç ve Hedefler:**
- Aktif tehditleri ağ segmentasyonu veya hesap devre dışı bırakma gibi yöntemlerle sınırlamak
- Zararlı dosyaları kaldırmak, saldırganın kalıcılık mekanizmalarını silmek ve güvenlik açıklarını kapatmak
- SOAR sistemleri ile otomatik ve gerçek zamanlı müdahale gerçekleştirmek

**Çıktılar (Outputs):**
- Ağdan izole edilmiş sistemler
- Giderilmiş ve iyileştirilmiş tehditler ile aksiyon planları
- Paydaşlar için hazırlanmış sınırlama ve müdahale raporları

#### SOC Maturity Models:

Bir Güvenlik Operasyonları Merkezi (SOC) Olgunluk Modeli, bir SOC’un güvenlik olaylarını tespit etme, müdahale etme ve azaltma konusundaki yetkinliğini, etkinliğini ve operasyonel olgunluk seviyesini tanımlar. Kuruluşlar, güvenlik ihtiyaçlarına, mevcut kaynaklarına ve risk toleranslarına bağlı olarak SOC yeteneklerini zaman içinde geliştirir.

Olgun bir SOC, gelişmiş tehditleri etkili bir şekilde tespit etmek, incelemek ve azaltmak için proaktif, otomasyon odaklı ve sektör standartlarıyla uyumlu bir yapıya sahiptir.

SOC Olgunluğu Neden Önemlidir?
- Gelişen siber tehditlere karşı ölçeklenebilirlik ve uyum sağlama yeteneğini garanti eder.
- Olaylara müdahale süresini kısaltır ve tehdit tespit yeteneklerini geliştirir.
- SOC operasyonlarını sektörün en iyi uygulamaları ve uyumluluk standartlarıyla hizalar.
- Kuruluşların ilerlemelerini ölçmelerine ve güvenlik operasyonlarındaki eksiklikleri belirlemelerine yardımcı olur.

SOC olgunluğu genellikle, bir kuruluşun güvenlik yeteneklerini temel (reaktif) seviyeden ileri (proaktif ve otomatik) seviyeye kadar değerlendiren yapılandırılmış olgunluk modelleri kullanılarak ölçülür.

Bu nedenle, bu modelleri uygulamaya başlamadan önce onlara aşina olmak son derece önemlidir.
Gartner, SOC olgunluğunu minimum yeteneklerden tamamen otomatik, tehdit istihbaratı odaklı SOC’lara kadar uzanan beş seviyede sınıflandırır.

![Pasted image 20260505234140.png](subattachment/Pasted%20image%2020260505234140.png)

- **Başlangıç (Initial / Ad Hoc)**  
    Temel ve düzensiz güvenlik süreçleri vardır, çoğunlukla reaktiftir.
- **Gelişmekte (Developing)**  
    Bazı araçlar ve süreçler kurulmuştur, olaylara müdahale başlar ama hâlâ sınırlıdır.
- **Tanımlı (Defined)**  
    Süreçler standartlaştırılmıştır, roller nettir, izleme ve müdahale daha tutarlıdır.
- **Yönetilen (Managed)**  
    Ölçümleme, metrikler ve otomasyon artar, tehditler daha hızlı ve etkili yönetilir.
- **Optimize / İleri (Optimized / Advanced)**  
    Proaktif, otomasyon ve tehdit istihbaratı odaklı, sürekli iyileştirilen bir SOC yapısı vardır.

Bunun gibi 3-4 tane de benzer olgunluk modelleri de vardır. SOC-CMM, CMMI vb.
#### Types of SOCs:

Kuruluşlar, bütçe, uzmanlık, güvenlik ihtiyaçları ve uyumluluk gereksinimlerine bağlı olarak farklı türde Güvenlik Operasyon Merkezleri (SOC) tercih eder.
SOC’ler genellikle üç ana kategoriye ayrılır:

- Kurum İçi SOC -  In-House SOC(Özel Dahili Ekip)
- Yönetilen SOC - Managed SOC (Bir Yönetilen Güvenlik Hizmeti Sağlayıcısına – MSSP – dış kaynak olarak verilir)
- Hibrit SOC (Kurum içi ve yönetilen hizmetlerin birleşimi)

Kuruluşlar, güvenliklerini yönetmek için üç farklı SOC modelinden birini seçer: tüm güvenlik işlerinin şirket içindeki bir ekip tarafından yürütüldüğü kurum içi SOC, bu işlerin dışarıdaki uzman bir firmaya (MSSP) devredildiği yönetilen SOC ve her iki yaklaşımın birlikte kullanıldığı hibrit SOC; hangi modelin seçileceği ise şirketin bütçesine, teknik bilgi düzeyine, güvenlik ihtiyaçlarına ve karşı karşıya olduğu risklere bağlıdır.

*In-House SOC:*

Kurum içi SOC, bir kuruluşun tamamen kendi bünyesinde kurduğu ve işlettiği bir güvenlik merkezidir; burada çalışan siber güvenlik ekibi (Tier 1, Tier 2, Tier 3 analistler ve olay müdahale ekipleri) tehditleri izleme, tespit etme, analiz etme ve müdahale etme görevlerini üstlenir, kurumun kendi yönettiği SIEM, EDR, SOAR ve tehdit istihbaratı gibi araçları kullanır, genellikle 7/24 ya da belirli bir program dahilinde çalışır ve tüm süreçler kurumun güvenlik politikaları ile yasal/uyumluluk gereksinimlerine uygun şekilde yürütülür.


![Pasted image 20260506215543.png](subattachment/Pasted%20image%2020260506215543.png)

*Managed SOC:*

**Yönetilen SOC (Managed SOC)**, tamamen veya kısmen üçüncü taraf bir **Yönetilen Güvenlik Hizmeti Sağlayıcısına (Managed Security Service Provider-  MSSP)** devredilmiş bir güvenlik operasyon merkezidir.

- MSSP, kurum adına **7/24 güvenlik izleme, tehdit tespiti ve olay müdahalesi** hizmeti sunar.

**Temel Özellikler:**
- SOC hizmetleri, MSSP’ler tarafından **uzaktan sağlanır** (IBM Security, Secureworks, Palo Alto, AT&T Cybersecurity, Arctic Wolf gibi).
- Sağlayıcı tarafından yönetilen **bulut tabanlı SIEM, EDR ve tehdit istihbaratı çözümleri** kullanılır.
- MSSP’ye bağlı **güvenlik analistleri**, belirlenen **hizmet seviyesi anlaşmalarına (SLA)** göre tehditleri izler ve inceler.
- MSSP tarafından **tehdit istihbaratı ve küresel saldırı analizleri** sağlanır.

![Pasted image 20260506220152.png](subattachment/Pasted%20image%2020260506220152.png)

*Hybris SOC*

**Hibrit SOC (Hybrid SOC)**, kurum içi SOC operasyonlarının dış bir MSSP desteğiyle birleştiği bir modeldir. Bu yaklaşım, kuruluşların kritik güvenlik fonksiyonları üzerinde kontrolü korurken; tehdit izleme, istihbarat veya olay ön değerlendirmesi (triage) gibi belirli görevleri dış kaynak kullanımıyla yürütmesine olanak tanır.

**Özellikler:**
- Kurum içi SOC analistleri, **stratejik siber güvenlik fonksiyonlarını** yürütür (olay müdahalesi, dijital adli analiz, zafiyet yönetimi).
- MSSP, **log toplama, olay izleme, SIEM yönetimi ve 7/24 kapsama** gibi konularda dış destek sağlar.
- İş ihtiyaçlarına ve güvenlik bütçesine göre uyarlanabilen **esnek bir SOC modelidir**.
- Hassas incelemeleri kurum içinde tutarken, MSSP’nin **tehdit istihbaratından faydalanır**.

![Pasted image 20260506221703.png](subattachment/Pasted%20image%2020260506221703.png)
.
#### SOC Structure & Roles:

Bir SOC (Güvenlik Operasyon Merkezi), olayların verimli ve etkili bir şekilde tespit edilmesi, analiz edilmesi, müdahale edilmesi ve giderilmesini sağlamak amacıyla katmanlara (tier’lara) ayrılmış bir yapıda organize edilir.

- SOC Tier’ları, bir SOC içerisindeki uzmanlık seviyelerini, sorumlulukları ve iş akışını tanımlar.
- Her tier, olayları karmaşıklık düzeyi, önem derecesi ve gerekli teknik becerilere göre ele alır.
- Bu katmanlı yaklaşım; ölçeklenebilirlik, uzmanlaşma ve daha hızlı olay müdahalesi sağlar.

![Pasted image 20260507144901.png](subattachment/Pasted%20image%2020260507144901.png)

*Tier 1* SOC Analisti, güvenlik uyarılarını izlemekten, olayları ön değerlendirmeden (triage) geçirmekten ve ciddi tehditleri Tier 2 veya Tier 3 ekiplerine iletmekten sorumlu olan ilk savunma hattıdır.

**Gerekli Yetkinlikler:**
- SIEM, IDS/IPS ve uç nokta güvenlik çözümleri hakkında temel bilgi
- Log analizi ve tehdit istihbaratı platformlarına aşinalık
- Güçlü analitik düşünme ve karar verme becerileri
- Siber saldırı modelleri hakkında bilgi (MITRE ATT&CK, Cyber Kill Chain)

**Tier 1 Analistlerinin Yaygın Olarak Kullandığı Araçlar:**
- **SIEM Platformları:** Splunk, ELK, QRadar, Microsoft Sentinel
- **Tehdit İstihbaratı Kaynakları:** AlienVault OTX, VirusTotal, Recorded Future
- **Uç Nokta Güvenlik Çözümleri:** CrowdStrike, SentinelOne, Microsoft Defender

![Pasted image 20260507145832.png](subattachment/Pasted%20image%2020260507145832.png)

*Tier 2* SOC Analisti (Olay Müdahale Uzmanı), üst seviyeye iletilen uyarıları araştırır, saldırının kapsamını belirler ve olayları sınırlandırmak ile etkisini azaltmak için doğrudan aksiyon alır.

**Gerekli Yetkinlikler:**
- İleri düzey log analizi, adli bilişim incelemesi ve ağ güvenliği uzmanlığı
- Zararlı yazılım tersine mühendisliği (malware reverse engineering) ve exploit analizi bilgisi
- Olay müdahale çerçeveleri konusunda deneyim (NIST, SANS, ISO 27035)

**Tier 2 Analistlerinin Yaygın Olarak Kullandığı Araçlar:**
- **Adli Bilişim (Forensics):** Volatility, Autopsy, FTK Imager
- **Tehdit Avcılığı (Threat Hunting):** Splunk, ELK, Zeek, Suricata
- **Zararlı Yazılım Analizi (Malware Analysis):** IDA Pro, Ghidra, Cuckoo Sandbox

![Pasted image 20260507151357.png](subattachment/Pasted%20image%2020260507151357.png)

*Tier 3* SOC Analisti (Tehdit Avcısı / Kıdemli Analist), tespit edilememiş tehditleri proaktif olarak avlamaktan, ileri düzey adli bilişim analizleri gerçekleştirmekten ve yeni tespit teknikleri geliştirmekten sorumludur.

**Gerekli Yetkinlikler:**
- Ağ adli bilişimi, zararlı yazılım analizi ve saldırgan emülasyonu konusunda uzman seviyede bilgi
- Otomasyon için betik dilleri (Python, PowerShell) konusunda yetkinlik
- MITRE ATT&CK ve tehdit istihbaratı metodolojileri hakkında derinlemesine bilgi

**Tier 3 Analistlerinin Yaygın Olarak Kullandığı Araçlar:**
- **Tersine Mühendislik (Reverse Engineering):** IDA Pro, Radare2, Ghidra
- **Tehdit Avcılığı (Threat Hunting):** Velociraptor, Zeek, Splunk
- **SOAR Otomasyonu:** Cortex SOAR, Phantom XSOAR

![Pasted image 20260507151837.png](subattachment/Pasted%20image%2020260507151837.png)
.
#### Threat Hunters & Digital Forensics Teams:
Bir SOC (Security Operations Center) bağlamında, Threat Hunter ve Dijital Adli Bilişim (Digital Forensics) ekipleri; izleme, tespit ve olay müdahalesi gibi temel SOC işlevlerini tamamlayan uzmanlaşmış rollerdir. Genellikle Tier 2 operasyonlarıyla ilişkilendirilen Threat Hunter’lar, kurum ortamı içerisinde tehditleri proaktif olarak araştırır ve avlar. Tier 3 analistleri de tehdit tespiti faaliyetlerinde bulunsa da, uzmanlaşmış bir rol; log inceleme, proaktif tehdit avcılığı yürütme ve hem iç hem de dış kaynaklı potansiyel riskleri belirlemek amacıyla kamuya açık tehdit istihbaratını analiz etme görevlerine odaklanabilir. Her olay müdahalesi sürecine doğrudan dahil olmasalar bile, sağladıkları katkılar kurumun tehditleri tespit etme, analiz etme ve anlama yeteneklerini önemli ölçüde güçlendirir.

- Threat Hunter’lar — Geleneksel tespit mekanizmalarını aşmış tehditleri proaktif olarak aramaya odaklanır.
-  Dijital Adli Bilişim Ekipleri — Güvenlik olaylarını araştırma ve analiz  etme, dijital kanıt toplama ve saldırıların kök nedenini belirleme konusunda uzmanlaşmıştır.

Bu iki yüksek düzeyde uzmanlaşmış rol, proaktif savunma ve olay sonrası soruşturmalarda kritik bir rol oynar.
Her iki ekip de kurumların siber dayanıklılığını, olay müdahale yeteneklerini ve olay sonrası analiz süreçlerini geliştirmede hayati öneme sahiptir.

![Pasted image 20260509151408.png](subattachment/Pasted%20image%2020260509151408.png)

Threat Hunter’lar, mevcut güvenlik kontrollerini aşarak kurum ortamına sızmış gizli tehditleri ve saldırganları proaktif şekilde araştıran siber güvenlik uzmanlarıdır. Rolleri; tehditler büyük çaplı güvenlik olaylarına dönüşmeden önce onları tespit etmeyi ve etkisiz hale getirmeyi amaçlayan, proaktif ve hipotez odaklı bir yaklaşıma dayanır.

Threat Hunter’ların Yaygın Olarak Kullandığı Araçlar:
- SIEM Platformları: Splunk, ELK Stack, IBM QRadar, Microsoft Sentinel
- EDR Çözümleri: CrowdStrike Falcon, SentinelOne, Microsoft Defender for Endpoint
- Tehdit İstihbaratı Platformları (TIP): MISP, Recorded Future, OpenCTI
- Ağ Analizi Araçları: Zeek, Wireshark, Suricata
- MITRE ATT&CK Navigator — Saldırgan davranışlarını haritalamak ve takip etmek için kullanılır.
- Özel Betikleme (Custom Scripting): Tespit süreçlerini otomatikleştirmek amacıyla Python, PowerShell ve Bash kullanılır.
![Pasted image 20260509155057.png](subattachment/Pasted%20image%2020260509155057.png)

Dijital Adli Bilişim (Digital Forensics) ekibi; güvenlik olaylarını araştırmak, dijital olayları analiz etmek ve saldırının kök nedenini belirlemekten sorumludur. Bu ekipler; veri kurtarma, zararlı yazılım analizi ve hukuki ya da kurum içi kullanım amacıyla delil koruma konularında uzmanlaşmıştır.

Dijital Adli Bilişim Ekiplerinin Yaygın Olarak Kullandığı Araçlar:
- Bellek Adli Analizi (Memory Forensics): Volatility, Rekall
- Disk Adli Analizi (Disk Forensics): FTK Imager, Autopsy, EnCase
- Zararlı Yazılım Analizi (Malware Analysis): Ghidra, IDA Pro, Cuckoo Sandbox, ANY.RUN
- Paket Analizi (Packet Analysis): Wireshark, Zeek
- Log Analizi (Log Analysis): SIEM platformları olan Splunk, IBM QRadar ve ELK Stack
- Bulut Adli Analizi (Cloud Forensics): AWS CloudTrail, Microsoft Azure Security Center
![Pasted image 20260509155353.png](subattachment/Pasted%20image%2020260509155353.png)
.

#### Types of Incident Response Teams (CSIRT & IRT):

Olay müdahalesi, herhangi bir kuruluşun siber güvenlik stratejisinin kritik bir parçasıdır. Ancak tüm olay müdahale ekipleri aynı yapıda değildir.
Bir kuruluşun büyüklüğüne, olgunluk seviyesine ve organizasyon yapısına bağlı olarak, güvenlik olaylarını yönetmekten farklı türde ekipler sorumlu olabilir.

Bilgisayar Güvenliği Olay Müdahale Ekibi (CSIRT-Computer Security IRT), olay müdahale ekiplerinin en bilinen türlerinden biridir. Ancak olay müdahalesine yönelik tek yaklaşım bu değildir.
Kuruluşlar; özel (dedicated), dağıtık (distributed) veya hibrit olay müdahale ekiplerine sahip olabilir. Bu ekiplerin her biri farklı kapsam, görev ve sorumluluklara sahiptir.

Bir SOC  içerisinde hem Bilgisayar Güvenliği Olay Müdahale Ekibi (CSIRT) hem de Olay Müdahale (IR) ekipleri, siber güvenlik olaylarının yönetilmesi ve etkilerinin azaltılmasında kritik rol oynar. Görevleri çoğu zaman birbiriyle örtüşse de, olay müdahale yaşam döngüsü içerisinde farklı sorumluluklara hizmet ederler.

Bilgisayar Güvenliği Olay Müdahale Ekibi (CSIRT), bir kuruluş içerisinde siber güvenlik olaylarını yönetmekten sorumlu özel bir ekiptir.
CSIRT’ler genellikle; kuruluşun sistemlerini, ağlarını veya verilerini etkileyen güvenlik olaylarını tespit etmek, müdahale etmek, etkilerini azaltmak ve olay sonrası toparlanmayı sağlamak için belirlenmiş süreçleri takip eden yapılandırılmış ekiplerdir.
Temel amaçları, oluşan zararı en aza indirmek ve normal operasyonları mümkün olan en kısa sürede yeniden sağlamaktır.

![Pasted image 20260513235454.png](subattachment/Pasted%20image%2020260513235454.png)

Olay Müdahale Ekibi (IRT), güvenlik olaylarına yanıt veren, tehditleri inceleyen, kontrol altına alan ve ortadan kaldıran taktik bir güvenlik profesyonelleri grubudur.
Standart bir Olay Müdahale Ekibi (IRT), CSIRT’ten daha geniş kapsamlıdır ve hem siber güvenlik hem de siber olmayan olayları yönetebilir.
Bu tür ekipler genellikle BT, hukuk, insan kaynakları ve halkla ilişkiler gibi birimlerden oluşturulur; güvenlik ihlalleri, hizmet kesintileri ve uyumlulukla ilgili olayları yönetirler.
Temel odak noktaları ise teknik olayların çözülmesidir.
CSIRT’ten farklı olarak, önceden tanımlanmış bir yapıya sahip olan resmi bir ekipken, IRT (Olay Müdahale Ekibi) ihtiyaçlara göre oluşturulabilen geçici (ad hoc) veya çapraz fonksiyonlu bir yapı olabilir. Bu ekip, gerekli durumlarda BT, hukuk, uyumluluk, halkla ilişkiler ve diğer departmanlardan uzmanları sürece dahil eder.
==Bazı kuruluşlar IRT terimini CSIRT ile aynı anlamda kullanırken, bazıları IRT’yi daha geniş kapsamlı bir yapı olarak görür ve dış paydaşları da içeren bir ekip olarak değerlendirir.==

**Temel Özellikler:**

- **Geniş Kapsamlı Olayları Yönetir:** Sadece siber güvenlik ile sınırlı değildir; BT sistem arızaları, veri gizliliği ihlalleri ve iş sürekliliği sorunlarını da ele alabilir.
- **Çok Disiplinli Yapı:** Genellikle BT personeli, hukuk temsilcileri, uyumluluk (compliance) görevlileri ve iş birimi paydaşlarını içerir.
- **Derin Siber Güvenlik Uzmanlığı Eksik Olabilir:** CSIRT’ten farklı olarak, genel bir IRT özel siber güvenlik uzmanlarına sahip olmayabilir ve teknik müdahale için BT ekiplerine daha fazla bağımlı olabilir.

*SOC Incident Response Teamy(Embedded)*
Bir SOC tabanlı Olay Müdahale Ekibi, bir SOCiçinde yer alır ve güvenlik tehditlerinin gerçek zamanlı olarak izlenmesi, tespit edilmesi ve müdahale edilmesinden sorumludur.
Bağımsız bir CSIRT’ten farklı olarak, SOC içinde yer alan bu ekip doğrudan SIEM (Güvenlik Bilgi ve Olay Yönetimi) sistemlerinden ve diğer izleme araçlarından gelen alarmlara yanıt verir.

**Temel Özellikler:**
- **Gerçek Zamanlı Müdahale:** Güvenlik tehditlerini ortaya çıktıkları anda tespit etmek ve azaltmak için 7/24 çalışır.
- **Diğer SOC Fonksiyonlarıyla Entegrasyon:** SOC analistleri, tehdit avcıları (threat hunters) ve zafiyet yönetimi ekipleriyle yakın iş birliği içinde çalışır.
- **Taktik ve Hız Odaklı Yapı:** Derin adli analizlerden ziyade, tehditlerin anında kontrol altına alınmasına ve etkisinin azaltılmasına odaklanır.

*Distributed IRT*
Dağıtık Olay Müdahale Ekibi (DIRT), farklı konumlara veya iş birimlerine yayılmış birden fazla ekipten oluşur.
Büyük ölçekli işletmeler, devlet kurumları ve çok uluslu kuruluşlar, birden fazla bölgede olay müdahale kapsamı sağlamak için genellikle bu modeli kullanır.

**Temel Özellikler:**
- **Coğrafi Olarak Dağıtık Yapı:** Farklı zaman dilimleri ve bölgeler boyunca çalışarak küresel olay müdahale kapasitesi sağlar.
- **Merkezi Olmayan Yaklaşım:** Yerel ekipler olayları bağımsız olarak yönetir, ancak standartlaştırılmış müdahale prosedürlerini takip eder.
- **Yüksek Ölçeklenebilirlik:** Birden fazla lokasyonda olay müdahalesi gerektiren büyük organizasyonlar için uygun bir yapıdır.
#### Red Teamd and TI Teams:

Olgun bir siber güvenlik ortamında, SOC ekibi, Red Team ve Tehdit İstihbaratı Ekibi; bir kuruluşun tespit, müdahale ve savunma yeteneklerini geliştirmek amacıyla iş birliği içinde çalışır.  
Bu ekipler arasındaki etkileşim, güvenlik kontrollerinin gerçek dünya tehditleri ve saldırı teknikleri temel alınarak sürekli olarak test edilmesini, iyileştirilmesini ve geliştirilmesini sağlar.

Bir Red Team, bir kuruluşun güvenlik savunmalarını test etmek ve zorlamak amacıyla gerçek dünyadaki siber saldırıları simüle eder.  
Amaçları, gerçek tehdit aktörleri tarafından kullanılan taktik, teknik ve prosedürleri (TTP’ler) taklit ederek zayıflıkları tespit etmektir.

**![Pasted image 20260515224346.png](subattachment/Pasted%20image%2020260515224346.png)**
![Pasted image 20260515224918.png](subattachment/Pasted%20image%2020260515224918.png)

*Tehdit İstihbaratı Ekibi (Threat Intelligence Team) Nedir?*

Bir Tehdit İstihbaratı Ekibi, kuruluşun ortaya çıkan tehditleri anlamasına, tespit etmesine ve bunlara müdahale etmesine yardımcı olmak amacıyla tehdit istihbaratı (Threat Intelligence - TI) toplar, analiz eder ve dağıtır. Bu ekibin görevi; güvenlik verilerini zenginleştirmek, tespit stratejilerini bilgilendirmek ve proaktif tehdit avcılığı (threat hunting) faaliyetlerini desteklemektir.

![Pasted image 20260515225553.png](subattachment/Pasted%20image%2020260515225553.png)

![Pasted image 20260515231107.png](subattachment/Pasted%20image%2020260515231107.png)
.
### SOC Workflows & Processes:

####  Incident Detection & Incident Response and LifeCyle (NIST 8000-61) :

Güvenlik operasyonlarında, Olay Tespiti (Incident Detection) ve Olay Müdahalesi (Incident Response), olay yönetimi yaşam döngüsünün kritik aşamalarıdır. Her ikisi de kurumsal varlıkların korunması için hayati öneme sahip olsa da, farklı amaçlara hizmet ederler; ancak etkili bir güvenlik duruşunun sağlanmasında birbiriyle bağlantılıdırlar.

**Olay Tespiti (Incident Detection)**, günlük kayıtlarını (logları) analiz ederek, alarmları izleyerek ve kötü niyetli faaliyetlere işaret eden anormallikleri tespit ederek potansiyel güvenlik olaylarını belirleme ve tanıma sürecidir.
Bu süreç; yetkisiz veya şüpheli davranışlar büyümeden önce bunları tespit etmek amacıyla otomatik güvenlik araçlarının kullanımını, sürekli izlemeyi ve proaktif tehdit avcılığını içerir.

![Pasted image 20260517190208.png](subattachment/Pasted%20image%2020260517190208.png)

**Olay Müdahalesi (Incident Response - IR) ise**, doğrulanmış güvenlik olaylarını araştırma, kontrol altına alma, ortadan kaldırma ve bu olaylardan sonra toparlanma sürecidir.
Bu süreç, tehditlerin etkili bir şekilde etkisiz hale getirilmesini ve sistemlerin normal operasyonlarına en az zararla geri döndürülmesini sağlar.
Ayrıca IR, gelecekteki müdahale süreçlerini geliştirmek amacıyla olay sonrası değerlendirmeleri ve süreç iyileştirmelerini de kapsar.
![Pasted image 20260517192710.png](subattachment/Pasted%20image%2020260517192710.png)

Incident Detection, SOC içinde Tier 1 analistlerin SIEM, EDR ve log sistemleri üzerinden şüpheli aktiviteleri erken tespit edip olayları işaretlediği aşamadır; Incident Response ise Tier 2/3 SOC ekipleri ve incident response ekiplerinin doğrulanan saldırılara müdahale ederek izolasyon, temizleme ve sistemleri kurtarma süreçlerini yürüttüğü aşamadır. Threat Hunting (TH) ise bu iki süreçten farklı olarak, olay meydana gelmesini beklemeden veya tespit sistemlerini aşmış tehditleri yakalamak için hipotez tabanlı, proaktif araştırmalar yapan uzmanlar tarafından gerçekleştirilir; yani detection ve response’u destekleyen ama onların rutin akışına dahil olmayan daha ileri ve proaktif bir güvenlik faaliyetidir.
##### Incident Response Lifecyle (NIST 8000-61):

National Institute of Standards and Technology Özel Yayını 800-61, kuruluşların siber güvenlik olaylarına etkili bir şekilde hazırlanması, olayları tespit etmesi, müdahale etmesi ve olaylardan kurtulması için izlemeleri gereken standartlaştırılmış bir olay müdahale yaşam döngüsünü tanımlar.

Yaşam döngüsü dört ana aşamaya ayrılır:

- Hazırlık (Preparation)
- Tespit ve Analiz (Detection & Analysis)
- Sınırlandırma, Ortadan Kaldırma ve Kurtarma (Containment, Eradication & Recovery)
- Olay Sonrası Faaliyetler / Çıkarılan Dersler (Post-Incident Activity / Lessons Learned)

*Hazırlık Aşaması (Preparation Phase)*, olayların etkili bir şekilde tespit edilmesi ve bunlara müdahale edilmesi için gerekli politika, prosedür, araç ve kaynakların oluşturulmasını kapsar.
Temel Faaliyetler:
- Olay müdahale politikası geliştirmek ve ekip rollerini tanımlamak.
- İletişim planları ve eskalasyon süreçleri oluşturmak.
- Güvenlik araçlarını dağıtmak ve yapılandırmak (SIEM, EDR, IDS/IPS).
- Çalışanlara güvenlik farkındalığı eğitimi vermek.
- Yaygın senaryolar için olay müdahale playbook’ları oluşturmak ve test etmek.
- Tehdit modelleme ve risk değerlendirmeleri gerçekleştirmek.

*Tespit ve Analiz*, potansiyel güvenlik olaylarının belirlenmesine ve bunların doğruluğu ile etkisinin analiz edilmesine odaklanır.
Temel Faaliyetler:
- Güvenlik sistemlerini uyarılar ve şüpheli faaliyetler açısından izlemek.
- Uyarıları önem derecesine ve olası etkilerine göre önceliklendirmek ve sınıflandırmak.
- Olayları doğrulamak için tehdit istihbaratı ve adli analiz yöntemlerini kullanmak.
- Tüm bulguları eskalasyon ve soruşturma süreçleri için belgelemek.
- Kapsamı, etkilenen sistemleri ve saldırgan davranışlarını belirlemek.

 *Sınırlandırma, Ortadan Kaldırma ve Kurtarma* bir olay doğrulandıktan sonra saldırının durdurulmasına odaklanır ve tehdidin ortadan kaldırılması ile sistemlerin normal operasyonlarına geri döndürülmesini kapsar.
Temel Faaliyetler:
- Etkilenen sistemleri izole ederek ve kötü amaçlı trafiği engelleyerek tehdidi sınırlandırmak.
- Zararlı yazılımları kaldırarak, güvenlik açıklarını yamalayarak ve kalıcılık mekanizmalarının tamamen temizlendiğinden emin olarak tehdidi ortadan kaldırmak.
- Yedeklerden verileri geri yükleyerek ve sistem bütünlüğünü doğrulayarak sistemleri kurtarmak.
- Saldırganın tamamen kaldırıldığından emin olmak için kurtarma sonrası doğrulama gerçekleştirmek.

*Olay sonrası faaliyetler*, gelecekteki tespit ve müdahale yeteneklerini geliştirmek amacıyla olaydan ders çıkarılmasını sağlar.-
Temel Faaliyetler:
- Nelerin iyi gittiğini ve nelerin başarısız olduğunu analiz etmek için olay sonrası inceleme gerçekleştirmek.
- Bulgulara dayanarak olay müdahale planlarını ve tespit kurallarını güncellemek.
- Verileri zenginleştirmek amacıyla bulguları tehdit istihbaratı ekipleriyle paylaşmak.
- Belirlenen zayıflıklar konusunda SOC ekiplerine eğitim vermek.
- Düzenleyici ve uyumluluk gereksinimleri için raporlar hazırlamak.
####  Event Triage & Investigation Workflow:

Olay triyajı, güvenlik uyarılarının veya olaylarının analiz edilip sınıflandırılması sürecidir. Amaç, bunların potansiyel bir güvenlik ihlalini mi, yanlış pozitif bir durumu mu yoksa zararsız bir faaliyeti mi gösterdiğini belirlemektir.

Bu sürecin hedefi, bir olayın önemini ve ciddiyetini hızlıca değerlendirerek uygun sonraki adımlara karar vermektir.

![Pasted image 20260523130405.png](subattachment/Pasted%20image%2020260523130405.png)
Olay incelemesi, doğrulanmış güvenlik olaylarını dikkatli bir şekilde analiz ederek potansiyel bir güvenlik ihlalinin kök nedenini, kapsamını ve etkisini belirleme sürecidir.
Bu sürecin amacı, saldırıyı anlamak, tehdidi azaltmak ve gelecekte benzer olayların yaşanmasını önlemek için yeterli bilgi toplamaktır.

![Pasted image 20260523132013.png](subattachment/Pasted%20image%2020260523132013.png)

Örneğin;
SOC’ta, SIEM sistemi tarafından bir uyarı tetiklenir. Uyarı, harici bir IP adresinden dahili bir sunucuya yönelik birden fazla başarısız oturum açma girişimini ve ardından başarılı bir giriş yapıldığını göstermektedir.

Buradaki endişe, bunun bir brute-force (kaba kuvvet) saldırısı mı yoksa meşru bir kullanıcı etkinliği mi olduğunun belirlenmesidir.

![Ekran Görüntüsü_20260523_134103 2.png](subattachment/Ekran%20G%C3%B6r%C3%BCnt%C3%BCs%C3%BC_20260523_134103%202.png)

![Pasted image 20260523134014.png](subattachment/Pasted%20image%2020260523134014.png)

![Ekran Görüntüsü_20260523_134918.png](subattachment/Ekran%20G%C3%B6r%C3%BCnt%C3%BCs%C3%BC_20260523_134918.png)

#### Escalation and Communication Protocols:

Güvenlik operasyonlarında, olayların verimli, etkili ve şeffaf bir şekilde yönetilmesini sağlamak için eskalasyon ve iletişim protokolleri kritik öneme sahiptir.
Bu protokoller, olayların kuruluş içinde nasıl ve ne zaman üst seviyeye taşınacağını ve her aşamada kimlerin bilgilendirilmesi gerektiğini tanımlar.

- Olay Müdahalesini Hızlandırır: Olayların doğru zamanda doğru ekibe eskale edilmesini sağlar.
- Zararı En Aza İndirir: Olayların etkisinin daha hızlı bir şekilde kontrol altına alınmasına ve azaltılmasına yardımcı olur.
- Tutarlılığı Sağlar: Olayların nasıl yönetileceğini ve iletişimin nasıl kurulacağını standartlaştırır.
- Uyumluluk Gereksinimlerini Karşılar: Paydaşlara, düzenleyici kurumlara ve hukuki mercilere doğru dokümantasyon ve bildirim yapılmasını sağlar.
- Güveni Korur: İç ve dış paydaşlarla zamanında ve doğru iletişim kurulmasını sağlar.

*Olay Müdahalesinde Eskalasyon Nedir?*
Eskalasyon, bir olayın karmaşıklığı, ciddiyeti veya potansiyel etkisi ilk müdahaleyi yapan kişinin yetkinliklerini aştığında, olayın uygun ekibe veya yetkili makama devredilmesi sürecidir.

**Bir Olay Ne Zaman Eskale Edilmelidir?**
- Olay, mevcut müdahale ekibinin yetkinliğini veya yetkisini aşıyorsa.
- Olay, kritik altyapıyı veya hassas verileri etkiliyorsa.
- Olay hızla yayılıyor ya da birden fazla sistemi etkiliyorsa.
- Dış paydaşların veya düzenleyici kurumların sürece dahil edilmesi gerekiyorsa.
- Olay; itibar, finansal veya hukuki zarara yol açabilecek durumdaysa.

![Pasted image 20260526142236.png](subattachment/Pasted%20image%2020260526142236.png)

İletişim protokolleri, olay yaşam döngüsü boyunca kimlerin bilgilendirilmesi gerektiğini, hangi bilgilerin paylaşılacağını ve iletişimin nasıl yürütüleceğini tanımlar.

*İletişim Protokollerinin Temel Unsurları*

- **İletişim Kanalları:** İç ve dış iletişim için onaylı kanalları belirler (ör. e-posta, güvenli sohbet uygulamaları, telefon görüşmeleri, olay yönetim sistemleri).
- **Roller ve Sorumluluklar:** İç ekipler, yöneticiler, paydaşlar ve düzenleyici kurumlarla iletişimden kimin sorumlu olduğunu tanımlar.
- **Mesaj Tutarlılığı:** Yanlış bilgilendirmeyi önlemek için iletişimin tutarlı, doğru ve zamanında yapılmasını sağlar.
- **Gizlilik ve Uyumluluk:** Hassas bilgilerin yalnızca yetkili personelle paylaşılmasını garanti eder.
- **Güncelleme Sıklığı:** Güncellemelerin ne kadar sıklıkla sağlanacağını belirler (ör. kritik olaylar için her saat başı güncelleme).

![Pasted image 20260526143206.png](subattachment/Pasted%20image%2020260526143206.png)
.
#### Incident Containment and Eradication:

*Olay Kontrolü ve Kaldırma:

Olay müdahale yaşam döngüsünde, **Containment (Kontrol Altına Alma)** ve **Eradication (Ortadan Kaldırma)** aşaması; zararı en aza indirmek, yatay hareketi (lateral movement) önlemek ve tehditleri ortamdan tamamen temizlemek açısından kritik öneme sahiptir.
Etkili kontrol altına alma ve ortadan kaldırma stratejileri, olayların hızlı bir şekilde yönetilmesini sağlar ve saldırganların yeniden sisteme sızmasını veya daha fazla zarar vermesini önler.
Bu aşama, **Tespit ve Analiz (Detection and Analysis)** aşamasından sonra gerçekleşir ve başarılı bir **Kurtarma (Recovery)** süreci için temel oluşturur.

*Containment (Kontrol Altına Alma)*, bir güvenlik olayının kapsamını ve etkisini sınırlamak için alınan acil önlemleri ifade eder.
Amaç; etkilenen sistemleri izole etmek, saldırganın ağ içinde yatay hareket etmesini (lateral movement) engellemek ve tam tehdit temizleme sürecine hazırlanırken kurumun operasyonlarını sürdürebilmesini sağlamaktır.
- Zararlı yazılımın veya yetkisiz erişimin yayılmasını önlemek için etkilenen sistemleri izole etmek.
- Saldırganın ek sistemlere veya verilere erişim yeteneğini sınırlamak.
- Daha ileri inceleme için adli bilişim (forensic) kanıtlarını korumak.
- Kesinti süresini en aza indirerek iş sürekliliğini sağlamak.

**Kısa Vadeli (Short-term) Containment**
- Saldırının yayılmasını durdurmak için alınan **acil ve hızlı önlemlerdir**.
- Taviz verilmiş (compromised) sistemleri **geçici olarak izole etmeyi** amaçlar.

Örnekler:
- Etkilenen cihazların ağ bağlantısını kesmek
- Kötü amaçlı IP adreslerini veya alan adlarını engellemek
- Ele geçirilmiş kullanıcı hesaplarını devre dışı bırakmak
- Geçici ağ segmentasyonu uygulamak (ör. VLAN izolasyonu)

**Uzun Vadeli (Long-term) Containment**
- İşletmenin operasyonlarını sürdürmesine izin verirken **daha kapsamlı ve kalıcı koruma önlemleri** uygulamayı amaçlar.
- Tam bir temizleme (eradication) süreci planlanmadan önce **güvenlik duruşunu güçlendirmeye** odaklanır.

 Örnekler:
- Açıklara (vulnerabilities) karşı sistemleri yamalamak (patching)
- Sistemleri daha güvenli (hardened) yapılandırmalarla yeniden oluşturmak
- Daha güçlü ve gelişmiş izleme mekanizmaları kurmak

*Eradication*, olayın temel nedenini ortadan kaldırma ve saldırganın erişim veya kalıcılık (persistence) mekanizmalarının tamamen temizlenmesini sağlama sürecidir.
Amaç, ortamı tamamen temizlemek ve tehdidin yeniden ortaya çıkmasını engellemektir.

- Zararlı yazılımı veya diğer kötü amaçlı öğeleri (malware/artifacts) tespit edip kaldırmak.
- Sömürülen güvenlik açıklarını yamalamak ve saldırı vektörlerini kapatmak.
- Saldırganların kullandığı arka kapıları (backdoor) ve kalıcılık mekanizmalarını ortadan kaldırmak.
- Tehdidin ortamdan tamamen temizlendiğini doğrulamak (validation).

![Pasted image 20260526145218.png](subattachment/Pasted%20image%2020260526145218.png)
.
#### Case Example:

![Pasted image 20260527221930.png](subattachment/Pasted%20image%2020260527221930.png)![Pasted image 20260527222011.png](subattachment/Pasted%20image%2020260527222011.png)
![Pasted image 20260527222045.png](subattachment/Pasted%20image%2020260527222045.png)
![Pasted image 20260527222105.png](subattachment/Pasted%20image%2020260527222105.png)
.
### SOC Technologies & Tools:

Bir SOC’ta (Güvenlik Operasyon Merkezi), güvenlik tehditlerini tespit etmek, analiz etmek, müdahale etmek ve azaltmak için çeşitli araçlar ve teknolojiler kullanılır.  
Her araç, kuruluşun güvenlik duruşunu güçlendirmede belirli bir rol oynar.
Bu SOC araçları; logların toplanması, şüpheli olayların tespit edilip incelenmesi ve her olayın takip edilmesi, yönetilmesi ve ölçülmesi süreçlerini kolaylaştırmak için birlikte çalışır.

SOC’ta kullanılan temel araçların listesi aşağıdaki gibidir:
1. SIEM — Güvenlik Bilgisi ve Olay Yönetimi (Security Information and Event Management)
2. EDR — Uç Nokta Tespit ve Müdahale (Endpoint Detection and Response)
3. SOAR — Güvenlik Orkestrasyonu, Otomasyonu ve Müdahalesi (Security Orchestration, Automation, and Response)
4. NDR — Ağ Tespit ve Müdahale (Network Detection and Response)
5. IDS/IPS — Saldırı Tespit ve Önleme Sistemleri (Intrusion Detection and Prevention Systems)
6. Tehdit İstihbaratı Platformu (Threat Intelligence Platform)
7. Olay Yönetim Sistemi (Incident Management System)

*SIEM*, loglar, olay kayıtları, ağ cihazları, sunucular ve uygulamalar gibi çeşitli kaynaklardan güvenlik verilerini toplayan, birleştiren ve analiz eden merkezi bir platformdur. Gerçek zamanlı görünürlük, tehdit tespiti ve alarm üretimi sağlar.

**SIEM’in Temel Özellikleri:**
- **Log Toplama (Log Aggregation):** Güvenlik duvarları, sunucular ve uygulamalar gibi birden fazla veri kaynağından logları toplar.
- **Korelasyon (Correlation):** Anormallikleri ve potansiyel tehditleri tespit etmek için güvenlik olaylarını analiz eder ve ilişkilendirir.
- **Uyarı Mekanizması (Alerting):** Önceden tanımlanmış veya özel tespit kurallarına göre uyarılar oluşturur.
- **Gösterge Panelleri ve Raporlama (Dashboards and Reporting):** Güvenlik durumunu izlemek ve raporlar oluşturmak için görsel paneller sağlar.
- **Uyumluluk İzleme (Compliance Monitoring):** Güvenlik olaylarını kaydederek ve belgeleyerek uyumluluk gereksinimlerinin karşılanmasına yardımcı olur.

**SIEM neden bir SOC için gereklidir?**
- Güvenlik olaylarına ilişkin merkezi görünürlük sağlar.
- Korelasyon kuralları sayesinde gerçek zamanlı tehdit tespitine olanak tanır.
- Güvenlik olaylarının geçmiş kayıtlarını saklayarak olay inceleme ve soruşturma süreçlerini destekler.
- GDPR, HIPAA ve PCI-DSS gibi düzenleyici uyumluluk gereksinimlerinin karşılanmasına yardımcı olur.

**Popüler SIEM Çözümleri:**
- Splunk
- Microsoft Sentinel
- IBM QRadar
- Elastic Stack
- LogRhythm

*EDR* çözümleri; iş istasyonları, sunucular ve mobil cihazlar gibi uç noktalardaki tehditleri tespit etmeye, araştırmaya ve müdahale etmeye odaklanır.

**EDR’nin Temel Özellikleri:**
- **Gerçek Zamanlı Uç Nokta İzleme (Real-Time Endpoint Monitoring):**  
    Şüpheli davranışları tespit etmek için uç nokta etkinliklerini sürekli izler.
- **Tehdit Tespiti (Threat Detection):**  
    Uç noktalardaki kötü amaçlı yazılımları, fidye yazılımlarını ve dosyasız saldırıları belirler.
- **Otomatik Müdahale (Automated Response):**  
    Etkilenen dosyaları karantinaya alır veya ele geçirilmiş uç noktaları izole eder.
- **Adli Bilişim Yetenekleri (Forensic Capabilities):**  
    Olay sonrası inceleme için uç nokta etkinliklerini kaydeder.
- **Davranış Analizi (Behavioral Analysis):**  
    Anormal davranışları tespit etmek için makine öğrenmesini kullanır.

**EDR neden bir SOC için gereklidir?**
- Uç nokta tabanlı tehditlere karşı gerçek zamanlı görünürlük ve müdahale imkânı sağlar.
- Saldırganın kullandığı teknikleri anlamak için derin adli analiz (forensic) yetenekleri sunar.
- Enfekte sistemleri otomatik olarak izole ederek yayılımı (lateral movement) engeller.
- Geleneksel antivirüslerin tespit edemediği gelişmiş ve kalıcı tehditleri (APT’ler) yakalar.

**Popüler EDR çözümleri:**
- CrowdStrike Falcon
- SentinelOne
- Microsoft Defender for Endpoint
- Carbon Black

*SOAR* platformları, olay müdahale süreçlerini orkestre etmek (koordine etmek) ve otomatikleştirmek için kullanılır. SOC ekiplerinin güvenlik olaylarına otomatik yanıt vermesini sağlayarak manuel işleri ve müdahale süresini azaltır.

**SOAR’ın Temel Özellikleri:**
- **Otomasyon (Automation):** Alarm inceleme (alert triage), ticket oluşturma ve IP engelleme gibi tekrarlayan görevleri otomatikleştirir.
- **Orkestrasyon (Orchestration):** SIEM, EDR ve güvenlik duvarları gibi diğer güvenlik araçlarıyla entegre çalışarak müdahaleleri koordine eder.
- **Playbook Çalıştırma (Playbook Execution):** Önceden tanımlanmış müdahale senaryolarını (playbook) otomatik veya manuel olarak çalıştırır.
- **Vaka Yönetimi (Case Management):** Olayların takip edilmesi ve yönetilmesi için merkezi bir sistem sağlar.
- **İşbirliği (Collaboration):** Olay incelemelerinde ekiplerin birlikte çalışmasını kolaylaştırır.

*NDR* araçları, ağ trafiğine ilişkin detaylı ve ince seviyede görünürlük sağlar ve gelişmiş analiz yöntemleri kullanarak şüpheli davranışları, yatay hareketi (lateral movement) ve ağ içindeki komuta-kontrol (C2) aktivitelerini tespit eder.

**NDR’nin Temel Özellikleri:**
- **Ağ Trafik Analizi (Network Traffic Analysis):**  
    Giriş ve çıkış yapan tüm ağ trafiğini izler.
- **Anomali Tespiti (Anomaly Detection):**  
    Veri sızıntısı (data exfiltration) veya port taraması gibi anormal davranışları belirler.
- **Şifreli Trafik İncelemesi (Encrypted Traffic Inspection):**  
    Şifreli trafiği çözmeden analiz ederek tehditleri tespit eder.
- **Tehdit Avcılığı (Threat Hunting):**  
    Gizli tehditleri ortaya çıkarmak için proaktif analiz yapılmasını destekler.
- **Otomatik Müdahale (Automated Response):**  
    Güvenlik duvarları ve diğer sistemlerle entegre olarak otomatik engelleme işlemleri gerçekleştirebilir.

**NDR neden bir SOC için gereklidir?**
- Ağ seviyesinde görünürlük sağlayarak gizli (stealthy) tehditlerin tespit edilmesine yardımcı olur.
- Yatay hareketi (lateral movement) ve şüpheli trafik desenlerini belirler.
- Uç nokta kontrollerini (EDR) atlatan saldırıları tespit ederek EDR’yi tamamlar (complement eder).
- Zero-day saldırıları ve bilinmeyen tehditlerin tespit edilmesine yardımcı olur.

**Popüler NDR çözümleri:**
- Darktrace
- Vectra AI
- ExtraHop
- Cisco
- Cisco Secure Network Analytics
- Corelight

*IDS (Saldırı Tespit Sistemi),* şüpheli veya kötü amaçlı ağ aktivitelerini tespit eder ve bunlar hakkında uyarı üretir.-
*IPS (Saldırı Önleme Sistemi)*  ise sadece tespit etmekle kalmaz, aynı zamanda kötü amaçlı trafiği aktif olarak engeller veya önler.

**IDS/IPS Sistemlerinin Temel Özellikleri:**
- **İmza Tabanlı Tespit (Signature-Based Detection):**  
    Bilinen saldırı kalıplarını eşleştirerek tehditleri tespit eder.
- **Anomali Tabanlı Tespit (Anomaly-Based Detection):**  
    Bilinmeyen saldırıları, normal dışı ağ davranışlarını analiz ederek belirler.
- **Trafik Analizi (Traffic Analysis):**  
    Ağ paketlerini inceleyerek kötü amaçlı faaliyetleri tespit eder.
- **Aktif Önleme (Active Prevention – IPS):**  
    Kötü amaçlı paketleri gerçek zamanlı olarak engeller.
- **Uyarı ve Kayıt (Alerting and Logging):**  
    Şüpheli aktiviteleri loglar ve güvenlik ekiplerine bildirim gönderir.

**IDS/IPS neden bir SOC için gereklidir?**
- Gerçek zamanlı ağ saldırılarına karşı görünürlük sağlar.
- Bilinen saldırı vektörlerini kritik sistemlere ulaşmadan önce engelleyerek koruma sağlar.
- SIEM, EDR ve NDR gibi sistemleri tamamlayan ek bir güvenlik katmanı olarak çalışır.
- Zararsız trafiği filtreleyerek yanlış pozitifleri (false positives) azaltmaya yardımcı olur.

**Popüler IDS/IPS çözümleri:**
- Snort (IDS/IPS)
- Suricata (IDS/IPS)
- Cisco Firepower (IPS)
- Palo Alto Networks IPS
- Security Onion (IDS/IPS)

![Pasted image 20260529143142.png](subattachment/Pasted%20image%2020260529143142.png)
.
#### Threat Intelligence Feeds & Platforms:

**Tehdit İstihbaratı (Threat Intelligence)**, diğer adıyla **Siber Tehdit İstihbaratı (Cyber Threat Intelligence - CTI)**, bir kuruluşu hedef alan mevcut veya potansiyel tehditlere ilişkin bilgilerin toplanması, analiz edilmesi ve paylaşılması sürecidir.
Bu istihbarat; tehdit aktörleri, onların kullandığı taktikler, teknikler ve prosedürler (**TTP'ler**) ile uzlaşma/güvenlik ihlali göstergeleri (**IOC'ler**) hakkında ayrıntıları kapsar. Bu sayede kuruluşlar, siber tehditlere karşı proaktif bir şekilde savunma geliştirebilir ve güvenlik önlemlerini önceden alabilirler.

- **Uzlaşma Göstergeleri (Indicators of Compromise - IOC'ler):** Kötü amaçlı IP adresleri, alan adları, dosya hash değerleri veya e-posta başlıkları gibi, olası bir güvenlik ihlaline işaret eden dijital izler ve göstergelerdir.
- **Taktikler, Teknikler ve Prosedürler (Tactics, Techniques, and Procedures - TTP'ler):** Tehdit aktörlerinin kullandığı yöntemlere ilişkin bilgiler sunar. Bu bilgiler, gelecekteki saldırıların öngörülmesine ve etkilerinin azaltılmasına yardımcı olur.
- **Tehdit Aktörü Profilleri (Threat Actor Profiles):** Saldırganlar hakkında; motivasyonları, yetenekleri ve geçmiş faaliyetleri de dâhil olmak üzere ayrıntılı bilgiler içerir. Bu sayede kuruluşlar potansiyel tehditleri daha iyi anlayabilir ve uygun savunma stratejileri geliştirebilir.

Tehdit İstihbaratından (Threat Intelligence) etkin bir şekilde yararlanabilmek için kuruluşlar, Tehdit İstihbaratı Akışları (Threat Intelligence Feeds) ve Tehdit İstihbaratı Platformları (Threat Intelligence Platforms - TIPs) kullanırlar.

**Tehdit İstihbaratı Akışları (Threat Intelligence Feeds)***
- Bunlar, ortaya çıkan tehditler hakkında gerçek zamanlı bilgi sağlayan sürekli veri akışlarıdır.
- Ticari sağlayıcılardan, açık kaynak topluluklarından veya sektöre özel bilgi paylaşım gruplarından elde edilebilirler.
- Bu akışların güvenlik sistemlerine entegre edilmesi, kuruluşların tehditleri daha hızlı tespit etme ve bunlara zamanında müdahale etme yeteneğini artırır.

*Tehdit İstihbaratı Platformları (TIPs)*

**Tehdit İstihbaratı Platformları (Threat Intelligence Platforms - TIPs)**, birden fazla kaynaktan gelen tehdit istihbaratı verilerini toplamak, analiz etmek ve yönetmek için tasarlanmış özel çözümlerdir. Bu platformlar, kuruluşların tehdit bilgilerini bağlamsallaştırmasına, yanıt süreçlerini otomatikleştirmesine ve güvenlik ekipleri arasındaki iş birliğini kolaylaştırmasına olanak tanır.

*Örnek Tehdit İstihbaratı Platformları*

**Recorded Future**
- Makine öğrenimi ve doğal dil işleme (NLP) teknolojilerini kullanarak açık web ve karanlık web (dark web) dahil olmak üzere çeşitli kaynaklardan veri toplar ve düzenler.
- Platform, gerçek zamanlı tehdit istihbaratı sunarak kuruluşların proaktif savunma önlemleri almasına yardımcı olur.

**Anomali ThreatStream**
- Çeşitli kaynaklardan gelen tehdit verilerini bir araya getirir ve makine öğrenimi kullanarak tehditleri önem derecelerine göre sıralar.
- Tehdit tespiti ve müdahalesini otomatikleştirmek için SIEM sistemleri ve güvenlik duvarları (firewall) dahil olmak üzere birçok güvenlik çözümüyle entegre çalışır.

**Mandiant Advantage:** Mandiant Advantage, gösterge panelleri (dashboards), tehdit aktörü ve zafiyet verileri ile açık kaynak istihbaratı (**OSINT**) göstergeleri sunan ücretsiz bir sürüme sahiptir. Önemli bir yatırım yapmadan temel tehdit istihbaratı yeteneklerine sahip olmak isteyen kuruluşlar için uygun bir çözümdür.
 
**MISP Threat Sharing:** MISP, siber güvenlik göstergelerini ve kötü amaçlı yazılım (malware) analizlerini toplamak, depolamak ve paylaşmak için kullanılan açık kaynaklı bir platformdur. Birden fazla veri formatını destekler ve kuruluşlar arasında iş birliğini kolaylaştırarak tehditlerin tespit edilmesi ve bunlara müdahale edilmesini güçlendirir.

**OpenCTI:** OpenCTI, siber tehditlere ilişkin teknik ve teknik olmayan bilgileri yapılandıran, depolayan ve görselleştiren açık kaynaklı bir platformdur. Kapsamlı bir tehdit istihbaratı çözümü sunmak amacıyla MISP ve TheHive gibi diğer araçlarla entegre çalışabilir.

![Pasted image 20260530190054.png](subattachment/Pasted%20image%2020260530190054.png)

.
### SOC & Incident Response:

Olay müdahalesi (incident response), SOC’nin temel bir işlevidir ve tespit edilen herhangi bir güvenlik tehdidinin doğru şekilde analiz edilmesini, yönetilmesini ve çözülmesini sağlar.
SOC’nin birincil sorumluluğu, olayların erken aşamada tespit edilmesini ve kuruluşa yönelik riski en aza indirmek için etkili bir şekilde ele alınmasını sağlamaktır.

*Rol ve faaliyetler:*

**Tehdit Tespiti ve İzleme (Threat Detection & Monitoring)**

- SOC, şüpheli aktiviteleri veya IOC’leri (Indicator of Compromise – Uzlaşma Göstergeleri) tespit etmek için organizasyonun ağlarını, uç noktalarını (endpoint) ve sistemlerini SIEM, EDR ve IDS/IPS gibi araçlarla sürekli olarak izler.
- SOC içindeki IR (Incident Response) ekipleri, alarmları analiz etmekten ve bunların gerçek bir güvenlik olayı olup olmadığını belirlemekten sorumludur.

**Önceliklendirme (Triage)**
- Bir alarm tetiklendiğinde, SOC analistleri olayın ciddiyetini, kapsamını ve potansiyel etkisini belirlemek için triage (ön değerlendirme) yapar.
- IR ekipleri olayları düşük, orta, yüksek ve kritik gibi seviyelere göre sınıflandırır ve yanıt sürecini buna göre önceliklendirir.

**Olay İncelemesi (Incident Investigation)**
- IR ekibi, olayın kök nedenini, kapsamını ve etkisini belirlemek için derinlemesine inceleme yapar.
- Bu süreç log analizi, uç nokta adli analizi (endpoint forensics), ağ analizi ve bağlam sağlamak için tehdit istihbaratından yararlanmayı içerir.

**Etkisiz Hale Getirme / Sınırlandırma (Containment)**
- IR ekipleri, olayın yayılmasını sınırlamak için containment (sınırlama) stratejileri geliştirir ve uygular.

**İmha Etme (Eradication)**
- SOC/IR ekibi, zararlı yazılımların (malware) sistemden kaldırılmasını, güvenlik açıklarının yamalanmasını ve kalıcılık mekanizmalarının (backdoor gibi) ortadan kaldırılmasını sağlar.
-  Tehdidin tamamen temizlendiğinden emin olmak için kapsamlı sistem taramaları gerçekleştirirler.

**İyileştirme / Kurtarma (Recovery)**
- IR ekibi, sistemleri temiz yedeklerden geri yüklemek ve operasyonların normale dönmesini sağlamak için IT ekipleriyle koordineli çalışır.
- Sistem bütünlüğü doğrulanır ve geride herhangi bir kalıntı tehdit olup olmadığı kontrol edilir.

**Olay Sonrası İnceleme ve Analiz (Post-Incident Review & Analysis)**
- Olay çözüldükten sonra SOC, müdahale sürecini değerlendirmek için “ders çıkarma” (lessons learned) oturumu yapar.

**Dokümantasyon ve Raporlama (Documentation & Reporting)**
- IR ekibi, her olayın zaman çizelgesi, yapılan işlemler ve alınan önlemler dahil olmak üzere ayrıntılı dokümantasyonunu tutar.
- Raporlar gerektiğinde üst yönetim, hukuk ekipleri ve düzenleyici kurumlarla paylaşılır.

**Dış Paydaşlarla Koordinasyon (Coordination with External Stakeholders)**
- Ciddi olaylarda SOC/IR ekibi kolluk kuvvetleri, regülatörler ve dış danışmanlarla koordinasyon sağlayabilir.
- Veri ihlali bildirim yükümlülüklerine uyumu sağlar ve adli soruşturmalara destek verir.

![Pasted image 20260531180805.png](subattachment/Pasted%20image%2020260531180805.png)

SOC’nin temel misyonu, güvenlik olaylarını tespit etmek, müdahale etmek ve önlemektir.
Olay Müdahalesi (Incident Response), bu misyonun gerçekleştirilmesinde merkezi bir rol oynar ve şu şekilde katkı sağlar:

- Olayların yönetilmesi için yapılandırılmış bir yaklaşım sunar.
- Saldırıların hızlı bir şekilde tespit edilmesini ve sınırlandırılmasını (containment) sağlar.
- Hasarı en aza indirir ve operasyonların zamanında yeniden toparlanmasını garanti eder.
- Tespit, önleme ve müdahale kabiliyetlerinde sürekli iyileştirmeyi teşvik eder.

*SOC içindeki IR Ekibinin Karşılaştığı Yaygın Problemler*

- **Alarm Yorgunluğu (Alert Fatigue):** Çok yüksek sayıda yanlış pozitif (false-positive) alarmın yönetilmesi.
- **Beceri Eksiklikleri (Skill Gaps):** Ekibin adli bilişim (forensics), zararlı yazılım analizi (malware analysis) ve containment stratejileri konusunda yeterli uzmanlığa sahip olmaması.
- **Sınırlı Görünürlük (Limited Visibility):** Ağ veya uç nokta sistemlerinden gelen eksik veriler, olayların tam olarak araştırılmasını zorlaştırır.
- **Otomasyon Eksikliği (Lack of Automation):** Manuel süreçlerin fazla olması, olay müdahale sürecini yavaşlatır.
### SOC Automation & Optimization:

SOAR, _Security Orchestration, Automation and Response_ (Güvenlik Orkestrasyonu, Otomasyonu ve Müdahalesi) anlamına gelir.
SOAR, kuruluşların güvenlik operasyonlarını ve olay müdahale süreçlerini otomatikleştirmesine, koordine etmesine ve daha verimli hale getirmesine yardımcı olmak için tasarlanmış bir siber güvenlik çözümüdür. SOAR platformları; SIEM, EDR, IDS/IPS ve güvenlik duvarları gibi mevcut güvenlik araçlarıyla entegre çalışır ve güvenlik tehditlerine karşı otomatik iş akışları oluşturulmasını sağlar.

Bu sayede:
- Olaylara müdahale süreleri kısalır,
- İnsan kaynaklı hatalar azaltılır,
- Operasyonel verimlilik artırılır,
- Güvenlik ekiplerinin iş yükü hafifletilir.

**Orkestrasyon (Orchestration)**
- SIEM, EDR ve güvenlik duvarları gibi birden fazla güvenlik aracı arasında entegrasyon sağlar ve işlemleri koordine eder.
- Güvenlik sistemlerinin uyumlu ve verimli bir şekilde birlikte çalışmasını sağlar.
**Otomasyon (Automation)**
- Alarm önceliklendirme (alert triage), veri zenginleştirme (enrichment) ve müdahale işlemleri gibi tekrarlayan ve manuel görevleri otomatikleştirir.
- Yaygın ve düşük seviyeli güvenlik görevlerinde insan müdahalesini azaltarak müdahale sürecini hızlandırır.
**Müdahale (Response)**
- Tutarlı ve standartlaştırılmış olay müdahalesi için playbook'lar ve iş akışları sunar.
- Güvenlik olaylarına hızlı ve etkili bir şekilde müdahale edilmesini sağlar.
**Vaka Yönetimi (Case Management)**
- Olaylarla ilgili tüm bilgileri kolay takip ve iş birliği için merkezi bir yapıda toplar.
- Olayların belgelenmesine, ilerlemenin takip edilmesine ve sonuçların raporlanmasına yardımcı olur.

*SOAR Platformlarının Çalışma Prensibi*

**1. Uyarı Toplama (Alert Ingestion)**
- SOAR, SIEM, IDS/IPS, EDR ve tehdit istihbaratı platformları gibi çeşitli kaynaklardan gelen güvenlik uyarılarını toplar.
- Farklı güvenlik araçlarından gelen verileri merkezi bir yapıda birleştirir.

**2. Otomatik Ön Değerlendirme ve Zenginleştirme (Automated Triage and Enrichment)**
- Platform, uyarıları otomatik olarak analiz eder ve ek bağlamsal verilerle zenginleştirir.
- Bu veriler arasında tehdit istihbaratı bilgileri, coğrafi konum (geolocation) ve itibar (reputation) verileri bulunabilir.

**3. Otomatik Müdahale Uygulaması (Automated Response Execution)**
- Önceden tanımlanmış playbook'lara (müdahale senaryolarına) dayanarak otomatik aksiyonlar gerçekleştirir.
- Örneğin:
    - Enfekte olmuş uç noktaları (endpoints) izole etmek,
    - Kötü niyetli IP adreslerini veya alan adlarını engellemek,
    - İlgili paydaşları ve ekipleri bilgilendirmek.

 **4. Vaka Yönetimi ve Dokümantasyon (Case Management and Documentation)**
- SOAR, her olay için bir vaka kaydı oluşturur.
- Gerçekleştirilen tüm işlemleri kayıt altına alır.
- Analistlerin iş birliği yapmasına ve olayın durumunu takip etmesine olanak tanır.

**5. Olay Sonrası İnceleme (Post-Incident Review)**
- Gelecekteki müdahale stratejilerini geliştirmeye yardımcı olmak için analiz ve raporlama özellikleri sunar.
- Olaylardan çıkarılan derslerin değerlendirilmesini ve süreçlerin iyileştirilmesini sağlar

![Pasted image 20260606150313.png](subattachment/Pasted%20image%2020260606150313.png)

**Example SOAR Workflow:**
![Pasted image 20260606150514.png](subattachment/Pasted%20image%2020260606150514.png)

**SOAR Platformları:**
![Pasted image 20260606150607.png](subattachment/Pasted%20image%2020260606150607.png)
#### Automating SOC Workflows with Playbooks:

SOC (Güvenlik Operasyon Merkezi) bağlamında bir playbook, analistlere belirli güvenlik olaylarına müdahale ederken yol gösteren, önceden tanımlanmış ve yapılandırılmış iş akışları ile eylemler bütünüdür.

Bu playbooklar, olay müdahale sürecinin standartlaştırılmasına ve otomatikleştirilmesine yardımcı olarak güvenlik olaylarının tutarlı, verimli ve doğru bir şekilde ele alınmasını sağlar.

Özetle, playbook'lar güvenlik tehditlerine müdahale etmek için kullanılan adım adım rehberlerdir; hangi işlemlerin yapılacağını, hangi sırayla gerçekleştirileceğini ve bu işlemlerden kimin sorumlu olduğunu ayrıntılı olarak tanımlar.

- **Standardizasyon (Standardization)** – Her olayın tutarlı prosedürler kullanılarak ele alınmasını sağlar; böylece hata ve gözden kaçırma riskleri azaltılır.
- **Hız ve Verimlilik (Speed and Efficiency)** – Tekrarlayan ve zaman alan görevleri otomatikleştirerek olay müdahale sürecini hızlandırır.
- **Uyarı Yorgunluğunu Azaltma (Reduces Alert Fatigue)** – Düşük öncelikli uyarıların ilk değerlendirme (triage) süreçlerini otomatikleştirir ve analistlerin kritik tehditlere odaklanmasını sağlar.
- **Karar Vermeyi Kolaylaştırma (Simplifies Decision-Making)** – Analistlere net bir yol haritası sunarak, yüksek baskı altındaki durumlarda karmaşık kararlar alma ihtiyacını azaltır.
- **Öğrenmeyi Destekleme (Enhances Learning)** – Daha az deneyimli analistlere açık ve tekrarlanabilir bir müdahale süreci sağlayarak bilgi ve beceri gelişimlerini destekler.
- **Uyumluluğu Sağlama (Ensures Compliance)** – Dokümantasyon ve raporlama süreçlerini standartlaştırarak yasal düzenlemelere ve uyumluluk gereksinimlerine uygunluğu destekler.

*Nasıl Kullanılır:*

- **Olay Tespiti (Incident Detection)** – SOC, kimlik avı (phishing) e-postası veya kötü amaçlı yazılım (malware) uyarısı gibi potansiyel bir tehdidi tespit eder.
- **Playbook'un Tetiklenmesi (Playbook Triggering)** – Uyarının türüne bağlı olarak ilgili playbook, bir SOAR platformu aracılığıyla otomatik olarak tetiklenir veya bir analist tarafından manuel olarak başlatılır.
- **Otomatikleştirilmiş İşlemler (Automated Actions)** – Playbook; uyarı zenginleştirme (alert enrichment), ön değerlendirme (triage) veya ilk aşama izolasyon/engelleme (initial containment) gibi görevleri otomatik olarak başlatır.
- **Manuel Karar Noktaları (Manual Decision Points)** – Gerektiğinde playbook, analistin verileri inceleyip bir sonraki adımı seçmesini gerektiren karar noktaları sunar.
- **Nihai Müdahale (Final Response)** – Playbook, olayın kontrol altına alınması (containment), ortadan kaldırılması (eradication) ve sistemlerin normale döndürülmesi (recovery) adımlarının tamamlanmasını sağlar.
- **Dokümantasyon ve Raporlama (Documentation and Reporting)** – Gerçekleştirilen tüm işlemler kayıt altına alınır ve uyumluluk gereksinimlerini karşılamak ve olay sonrası analiz yapmak amacıyla raporlar oluşturulur.

*Örnek:*

**Amaç (Objective):** Olası kimlik avı (phishing) e-postalarını otomatik olarak analiz etmek ve bunlara müdahale etmek. Adımlar:

**1. Şüpheli E-posta Uyarısının Alınması**
- Şüpheli e-posta uyarısını SIEM sistemi veya posta kutusu izleme mekanizması aracılığıyla alın.

**2. Otomatik Analiz (Automated Analysis)**
- Gönderen alan adının (domain) itibarını kontrol edin.
    - a. E-posta başlıklarını (headers) ve ek dosyaların hash değerlerini tehdit istihbaratı kaynaklarıyla karşılaştırın.
    - b. E-posta içeriğini kötü amaçlı bağlantılar (malicious links) açısından tarayın.

**3. İzolasyon ve Engelleme (Containment)**
- E-postanın kötü amaçlı olduğu doğrulanırsa, tüm posta kutularından karantinaya alın.
    - a. Gönderenin alan adını e-posta güvenlik sisteminde engelleyin.

**4. Kullanıcının Bilgilendirilmesi (Notify User)**
- Alıcıya, e-postanın kötü amaçlı niteliğini açıklayan bir uyarı gönderin.

**5. Tespit Kurallarının Güncellenmesi (Update Detection Rules)**
- Gelecekte benzer saldırıları engellemek için yeni göstergeleri (Indicators of Compromise - IoC) tespit ve engelleme kurallarına ekleyin.

**6. Olayın Dokümante Edilmesi (Document the Incident)**
- Olayla ilgili ayrıntıları içeren bir olay raporunu otomatik olarak oluşturun.

*Örnek:*

**Amaç (Objective):** Uç noktalardaki (endpoints) kötü amaçlı yazılım tehditlerini otomatik olarak tespit etmek ve kontrol altına almak.

**1. Kötü Amaçlı Yazılım Uyarısının Alınması**
- EDR (Endpoint Detection and Response) veya SIEM sistemlerinden gelen kötü amaçlı yazılım uyarısını alın.

**2. Otomatik Zenginleştirme (Automated Enrichment)**
- Dosya hash değerini bir tehdit istihbaratı veritabanında tarayın.
    - a. Kötü amaçlı yazılımın kaynağını belirleyin (ör. kimlik avı e-postası, drive-by download saldırısı vb.).

**3. İzolasyon (Containment)**
- a. Etkilenen uç noktayı otomatik olarak ağdan izole edin.
- b. Bilinen Komuta ve Kontrol (Command and Control - C2) sunucularıyla olan iletişimi engelleyin.

**4. Temizleme ve Giderme (Remediation)**
- a. Otomatik bir kötü amaçlı yazılım taraması çalıştırın.
- b. Zararlı dosyaları kaldırın veya karantinaya alın.

**5. Kurtarma ve Doğrulama (Recovery and Validation)**
- a. Uç noktanın temiz olduğundan emin olun ve cihazı yeniden ağa bağlayın.

**6. Dokümantasyon (Documentation)**
- a. Gerçekleştirilen tüm işlemleri kayıt altına alın ve bir olay raporu hazırlayın.


![Pasted image 20260607225115.png](subattachment/Pasted%20image%2020260607225115.png)
.
#### AI & Machine Learning in SOC Operations:

SOC'larda (Güvenlik Operasyon Merkezleri), **Yapay Zekâ (Artificial Intelligence - AI)** ve **Makine Öğrenmesi (Machine Learning - ML)** teknolojileri; tehdit tespiti, analiz ve olay müdahale süreçlerini geliştirmek amacıyla kullanılmaktadır.

Bu teknolojiler, rutin görevleri otomatikleştirir, gelişmiş ve karmaşık tehditleri tespit eder ve güvenlik ekiplerinin siber saldırılara daha hızlı ve etkili şekilde yanıt vermesine yardımcı olur.

**Yapay Zekâ (AI)**, insan zekâsını taklit edecek şekilde tasarlanmış sistemleri ifade eder. **Makine Öğrenmesi (ML)** ise yapay zekânın bir alt dalı olup, sistemlerin açıkça programlanmadan verilerden öğrenmesini ve zaman içinde performansını geliştirmesini sağlar. 

![Pasted image 20260607225712.png](subattachment/Pasted%20image%2020260607225712.png)

*Yapay Zeka ve Makine Öğrenmesinin SOC Araçlarını Geliştirmesi:*

![Pasted image 20260607230122.png](subattachment/Pasted%20image%2020260607230122.png)

*SOC'ta Yapay Zekâ ve Makine Öğrenmesinin Gerçek Dünya Örnekleri:*

![Pasted image 20260607230217.png](subattachment/Pasted%20image%2020260607230217.png)
.

## Incident Response: Preparation

### IR Introduction:

**Olay Müdahalesi (Incident Response - IR)**, kuruluşların veri ihlalleri veya kötü amaçlı yazılım (malware) bulaşmaları gibi siber güvenlik olaylarını **tespit etmek, araştırmak, kontrol altına almak, ortadan kaldırmak ve sonrasında sistemleri normale döndürmek** için izledikleri yapılandırılmış süreçtir.

Bu sürecin amacı:
- Oluşan zararı en aza indirmek,
- Kurtarma süresini ve maliyetlerini azaltmak,
- Gelecekte benzer olayların tekrar yaşanmasını önlemektir.

Peki, tam olarak bir **"olay (incident)"** nedir?

**Olay (Event)**, bir sistemde veya ağda gözlemlenebilen herhangi bir gerçekleşmedir. Bu; bir kullanıcının oturum açması, bir dosyaya erişilmesi veya ağ trafiğinin oluşması gibi rutin işlemler olabilir. Olayların çoğu zararsızdır ve normal operasyonların bir parçasıdır.

**Olumsuz olaylar (Adverse Events)** ise olumsuz sonuçlara yol açan olaylardır. Bunlara örnek olarak şunlar verilebilir:
- Sistem çökmeleri,
- Paket seli (packet flood) saldırıları,
- Sistem ayrıcalıklarının (yetkilerinin) izinsiz kullanılması,
- Hassas verilere yetkisiz erişim,
- Verileri yok eden kötü amaçlı yazılımların çalıştırılması.
— NIST SP 800-61 Revizyon2 (Bilgisayar Güvenliği Olay Müdahale Kılavuzu) tanımına göre.

**Olay (Incident)**, bilgisayar güvenliği politikalarının, kabul edilebilir kullanım politikalarının veya standart güvenlik uygulamalarının ihlali ya da ihlal edilme tehdididir.  
— NIST 800-61 Revizyon 2 
Bir Incident; sistemlerin veya verilerin **gizliliğini (confidentiality)**, **bütünlüğünü (integrity)** ya da **erişilebilirliğini (availability)** tehdit eden, potansiyel bir güvenlik ihlalini, politika ihlalini veya kötü niyetli faaliyeti gösteren bir güvenlik olayı ya da birbiriyle ilişkili güvenlik olayları dizisidir.

==Her incident bir güvenlik eventdir , ancak event  bir  incident) değildir.==

**Olay (Incident) Örnekleri:**
- Birden fazla başarısız oturum açma girişiminin ardından başarılı bir oturum açma gerçekleşmesi  _(olası bir kaba kuvvet (brute-force) saldırısı)_
- Bir uç noktada (endpoint) kötü amaçlı yazılımın (malware) tespit edilip karantinaya alınması
- Bir sunucudan olağan dışı dışa doğru ağ trafiği gözlemlenmesi  _(olası veri sızdırma/veri dışarı çıkarma girişimi — data exfiltration)_
- Hassas dosyalara yetkisiz erişim sağlanması
- Bir kullanıcı hesabının geçerli bir gerekçe olmaksızın yetki yükseltme (privilege escalation) işlemi gerçekleştirmesi

**Not:** Bu tür durumlar, sistemlerin veya verilerin gizliliğini, bütünlüğünü ya da erişilebilirliğini tehdit edebileceğinden güvenlik olayı (incident) olarak değerlendirilir ve incelenmesi gerekir.

TÜm bunlar neticesinde **Olay Müdahalesinin (Incident Response) amacı**, organizasyonların güvenlik olaylarını hızlı bir şekilde tespit etmesine, kontrol altına almasına ve bu olaylardan kurtulmasına yardımcı olmaktır. Böylece zarar en aza indirilir, kesinti süresi azaltılır ve daha fazla güvenlik ihlalinin önüne geçilir.

Temel olarak amaç şudur:  
Bir güvenlik olayı gerçekleştiğinde, etkili ve planlı bir şekilde hareket ederek kritik sistemleri korumak, etkileri sınırlamak ve operasyonları mümkün olan en kısa sürede normale döndürmek.

**Olay Müdahale Uzmanı (Incident Responder)** ise, bir organizasyon içinde güvenlik olaylarını yöneten ve ele alan siber güvenlik profesyonelidir.
Temel görevi; güvenlik olaylarını **tespit etmek, analiz etmek, kontrol altına almak ve sistemleri yeniden çalışır hale getirmektir**. Amaç, oluşan zararı en aza indirmek ve normal operasyonların tekrar sağlanmasını sağlamaktır.

Bir Incident Responder, güvenlik olayı sırasında **ilk müdahale eden savunma hattıdır**. Sorumlulukları şunlardır:
- Tehditleri tespit etmek
- Saldırıyı analiz etmek
- Olayı kontrol altına almak (containment)
- Sistemleri ve hizmetleri geri yüklemek
- Olaydan ders çıkarılmasını sağlamak ve gelecekte benzer olayları önlemek
#### Types of Incidentrs & Attack Vectors:

Olay Müdahalesi (Incident Response) bağlamında, olaylar saldırganın nasıl erişim sağladığına, hedeflerine ve hedef aldığı sistemlere bağlı olarak farklı şekillerde ortaya çıkabilir. Farklı olay türlerini ve saldırı vektörlerini anlamak; müdahale ekiplerinin tehditleri doğru şekilde sınıflandırmasına, önceliklendirmesine ve etkili bir şekilde yanıt vermesine yardımcı olur.

Olay Müdahalesi (Incident Response) bağlamında **saldırı vektörleri (attack vectors)**, saldırganların bir sisteme, ağa veya uygulamaya **yetkisiz erişim sağlamak için kullandıkları belirli yollar, yöntemler veya tekniklerdir**. Bir saldırı vektörü, aslında saldırganın **sisteme nasıl girdiğini** ifade eder.

Attack vector = Saldırganın içeri sızma yolu

→ **Olay Türleri (Incident Types)**, ne olduğunu açıklar.  
→ **Saldırı Vektörleri (Attack Vectors)**, bunun nasıl gerçekleştiğini açıklar.

*Örnekler:*

![Pasted image 20260609003536.png](subattachment/Pasted%20image%2020260609003536.png)
![Pasted image 20260609003728.png](subattachment/Pasted%20image%2020260609003728.png)
.
### IR Teams:

Farklı kuruluşlar ve sektörler, Olay Müdahale (Incident Response) ekipleri için çeşitli adlandırmalar kullanmaktadır. Bu adlandırmalar genellikle ekibin yapısına, işlevine veya odak alanına göre belirlenir.

Bu isimler çoğu zaman birbirinin yerine kullanılabilse de, ekibin üstlendiği belirli roller ve sorumluluklar hakkında ipuçları verebilir.

**![Pasted image 20260609234736.png](subattachment/Pasted%20image%2020260609234736.png)**

Tüm Olay Müdahale (Incident Response) ekiplerinin temel görevi aynı olsa da; güvenlik olaylarını tespit etmek, müdahale etmek ve olay sonrası toparlanma (kurtarma) süreçlerini yürütmek, ekibe verilen isim genellikle organizasyon içindeki kapsamını, yapısını ve sorumluluk alanlarını yansıtır.
### IR Process and Frameworks:

#### NIST Incident Response Process (LifeCycle):

**Olay Müdahalesi (Incident Response - IR)**, kötü amaçlı yazılım bulaşmaları, veri ihlalleri, fidye yazılımı saldırıları ve yetkisiz erişimler gibi siber güvenlik olaylarını tespit etmek, incelemek, kontrol altına almak, ortadan kaldırmak ve sonrasında sistemleri yeniden normal hâline getirmek için kullanılan yapılandırılmış ve sistematik bir yaklaşımdır.

*Olay Müdahalesinin temel amaçları şunlardır:*
- Hasarı ve hizmet kesintilerini en aza indirmek
- Normal operasyonları mümkün olan en kısa sürede yeniden sağlamak
- Gelecekte yaşanabilecek olayların riskini azaltmak
- Yasal ve düzenleyici gerekliliklere uyumu sağlamak

Olay Müdahalesi yalnızca bir olaya tepki vermekten ibaret değildir; önemli olan, olaylara etkili, verimli ve amaç odaklı bir şekilde yanıt verebilmektir.

*Standartlaştırılmış Bir Çerçevenin Önemi*

Bir çerçeve (framework), olay müdahalesini (Incident Response) plansız ve anlık sorun çözme yaklaşımından çıkararak disiplinli ve profesyonel bir uygulamaya dönüştürür. Olay Müdahalesi, yüksek riskli ve zamana duyarlı bir faaliyettir. Yapılandırılmış ve tekrarlanabilir bir süreç olmadan, kuruluşlar olaylara tutarsız şekilde müdahale etme eğiliminde olur. Bu durum ise aşağıdaki sonuçlara yol açabilir:

- Olayın kontrol altına alınmasının ve sistemlerin toparlanmasının gecikmesi
- Hasarın ve hizmet kesintilerinin artması
- Zayıf iletişim ve görev/rol karmaşası
- Uyumluluk ve raporlama gerekliliklerinin gözden kaçırılması
- Geçmiş olaylardan ders çıkarılamaması

Bu nedenle standartlaştırılmış bir olay müdahale çerçevesi, kuruluşların güvenlik olaylarına hızlı, tutarlı ve etkili bir şekilde yanıt vermesini sağlayarak operasyonel ve güvenlik risklerini azaltır.

==**NIST SP 800-61**, dünya genelinde en yaygın olarak benimsenen ve tavsiye edilen olay müdahale (Incident Response - IR) çerçevesidir.==

Bu çerçeve, bir olay müdahale yeteneğinin geliştirilmesi, işletilmesi ve olgunlaştırılması için sağlam bir temel sağlar. Ayrıca, diğer birçok standart ve araçla uyumlu şekilde çalışabilir. Birden fazla olay müdahale çerçevesi bulunmasına rağmen, **NIST'in Olay Müdahale Çerçevesi**, sahip olduğu açıklık, esneklik ve kapsamlı yaklaşım sayesinde küresel ölçekte standart olarak kabul edilmektedir. Bu özellikleri sayesinde kuruluşlar, siber güvenlik olaylarını yönetmek için tutarlı ve etkili bir süreç oluşturabilirler.

**NIST Özel Yayını (SP) 800-61r2**, kuruluşların siber güvenlik olaylarına etkili bir şekilde hazırlanması, bu olayları tespit etmesi, müdahale etmesi ve sonrasında toparlanması için izlemeleri gereken standartlaştırılmış bir olay müdahale yaşam döngüsünü tanımlar.

*1. Hazırlık (Preparation)*
Kuruluşun olası güvenlik olaylarına karşı hazır olmasını sağlayan süreçleri kapsar. Bu aşamada politikalar, prosedürler, araçlar, ekipler ve eğitimler oluşturulur.

**Temel Faaliyetler:**
- Bir olay müdahale politikası geliştirmek ve ekip rollerini tanımlamak.
- İletişim planları ve eskalasyon (yetki yükseltme/bildirim) süreçleri oluşturmak.
- Güvenlik araçlarını (SIEM, EDR, IDS/IPS) kurmak ve yapılandırmak.
- Çalışanlara yönelik güvenlik farkındalığı eğitimleri düzenlemek.
- Yaygın olay senaryoları için olay müdahale kılavuzları (playbook) oluşturmak ve test etmek.
- Tehdit modelleme ve risk değerlendirmeleri gerçekleştirmek.

*2. Tespit ve Analiz (Detection & Analysis)*
Güvenlik olaylarının belirlenmesi, doğrulanması ve etkilerinin analiz edilmesi sürecidir. Olayın türü, kapsamı ve ciddiyeti değerlendirilir.

**Temel Faaliyetler:**
- Uyarıları ve şüpheli aktiviteleri tespit etmek için güvenlik sistemlerini izlemek.
- Uyarıları, önem derecesi ve potansiyel etkilerine göre ön değerlendirmeden geçirmek (triage) ve kategorize etmek.
- Olayları doğrulamak için tehdit istihbaratı ve adli bilişim (forensic) analizlerinden yararlanmak.
- Tüm bulguları, eskalasyon ve soruşturma süreçleri için dokümante etmek.
- Olayın kapsamını, etkilenen sistemleri ve saldırganın davranışlarını belirlemek.

*3. Kontrol Altına Alma, Ortadan Kaldırma ve Kurtarma (Containment, Eradication & Recovery)*
Olayın yayılmasını önlemek için gerekli önlemler alınır, tehdidin kaynağı ortadan kaldırılır ve etkilenen sistemler güvenli bir şekilde yeniden çalışır duruma getirilir.

**Temel Faaliyetler:**
- Etkilenen sistemleri izole ederek ve kötü amaçlı trafiği engelleyerek tehdidi kontrol altına almak.
- Kötü amaçlı yazılımları kaldırarak, güvenlik açıklarını yamalayarak ve kalıcılık sağlayan mekanizmaların tamamen temizlendiğinden emin olarak tehdidi ortadan kaldırmak.
- Verileri yedeklerden geri yükleyerek ve sistem bütünlüğünü doğrulayarak sistemleri kurtarmak.
- Saldırganın tamamen uzaklaştırıldığından emin olmak için kurtarma sonrası doğrulama kontrolleri gerçekleştirmek.

*4. Olay Sonrası Faaliyetler (Post-Incident Activity / Lessons Learned)*
Olay sonrasında gerçekleştirilen değerlendirme sürecidir. Olayın nedenleri incelenir, alınan dersler belirlenir ve gelecekte benzer olayların önlenmesi için iyileştirmeler yapılır.

**Temel Faaliyetler:**
- Olay sonrasında, nelerin başarılı olduğunu ve hangi noktaların yetersiz kaldığını analiz etmek amacıyla bir değerlendirme (post-incident review) gerçekleştirmek.
- Elde edilen bulgular doğrultusunda olay müdahale planlarını ve tespit kurallarını güncellemek.
- Verileri zenginleştirmek amacıyla bulguları tehdit istihbaratı ekipleriyle paylaşmak.
- Belirlenen zayıflıklar konusunda SOC (Güvenlik Operasyon Merkezi) ekiplerine eğitim vermek.

Bu dört aşama, kuruluşların siber güvenlik olaylarını sistematik, tutarlı ve etkili bir şekilde yönetmelerine yardımcı olan NIST Olay Müdahale Çerçevesinin temelini oluşturur.
#### SANS Incident Responce Process:

**SANS Enstitüsü**, Incident Handler’s Handbook aracılığıyla, özellikle güvenlik profesyonelleri tarafından operasyonel ortamlarda ve olay müdahalesi (IR) eğitimlerinde yaygın olarak kullanılan **altı aşamalı bir olay müdahale yaşam döngüsü** tanımlamaktadır.
Bu süreç, olay müdahalesine yönelik uygulamalı ve taktiksel bir yaklaşımı vurgular; hazırlık aşamasından çıkarılan derslere kadar her adımı ayrıntılı şekilde ele alır.
Açık, anlaşılır ve sade yapısı sayesinde bu model, özellikle **SOC (Güvenlik Operasyon Merkezi)** ekiplerinde, **MSSP (Yönetilen Güvenlik Hizmeti Sağlayıcısı)** ortamlarında ve operasyonel olay müdahale ekiplerinde çalışan uzmanlar arasında oldukça popülerdir.

SANS Olay Müdahale süreci, kuruluşların güvenlik olaylarını etkili bir şekilde tespit etmesine, müdahale etmesine ve bu olaylardan kurtulmasına yardımcı olmak için tasarlanmış net, **altı aşamalı bir yaşam döngüsü** tanımlar.

1. Hazırlık (Preparation)
2. Tanımlama (Identification)
3. Kontrol Altına Alma (Containment)
4. Ortadan Kaldırma (Eradication)
5. Kurtarma (Recovery)
6. Öğrenilen Dersler (Lessons Learned)

*Preparation:*
**Hazırlık Aşaması**, olayları etkili bir şekilde tespit etmek ve bunlara müdahale etmek için gerekli olan politika, prosedür, araç ve kaynakların oluşturulmasını kapsar.

**Temel Faaliyetler:**
- Olay müdahale (IR) politikaları, planları ve playbook’lar geliştirmek
- Ekip rollerini, sorumlulukları ve iletişim kanallarını tanımlamak
- Loglama, izleme ve uyarı sistemlerini kurmak
- Personeli eğitmek ve masa başı (tabletop) tatbikatları gerçekleştirmek
- Güvenli yapılandırmalar, varlık envanterleri ve yedeklemeler oluşturmak

*Identification:*
Bu aşama, potansiyel güvenlik olaylarının belirlenmesine ve bunların gerçekliğini ile etkisini doğrulamak için analiz edilmesine odaklanır.

**Temel Faaliyetler:**
- SIEM, EDR, IDS ve loglar gibi güvenlik araçlarını şüpheli aktiviteler için izlemek
- Uyarıları doğrulamak ve olası olayları sınıflandırmak
- Olayın kapsamını, ciddiyetini ve etkisini belirlemek
- Kanıtları kaydetmek ve olaylara önem derecesi atamak
- Tam müdahale sürecini başlatıp başlatmamaya veya eskalasyona karar vermek

*Containment:*
Olayın yayılmasını engellemek ve oluşan zararı sınırlamak.

**Temel Faaliyetler:**
- Etkilenen sistemleri izole etmek (ör. ağ segmentasyonu, cihazların bağlantısını kesmek)
- Saldırganın daha fazla faaliyetini durdurmak için kısa vadeli kontrol önlemleri uygulamak
- İş sürekliliğini sağlamak için uzun vadeli kontrol stratejilerini değerlendirmek
- Sonraki analizler için geçici (volatile) verileri korumak

*Eradication:*
Olayın nedenini ve ortamda bıraktığı izleri sistemden tamamen temizlemek.

**Temel Faaliyetler:**
- Kök nedeni belirlemek (ör. kötü amaçlı yazılım, güvenlik açığı bulunan yazılım, çalınmış kimlik bilgileri)
- Zararlı dosyaları, arka kapıları ve kalıcılık (persistence) mekanizmalarını kaldırmak
- Sistemleri yamalamak veya parolaları değiştirmek
- Gerekirse ele geçirilmiş sistemleri yeniden imajlamak (re-image)

*Recovery:*
Sistemleri geri yükleyerek ve doğrulayarak normal operasyonlara yeniden dönmeyi sağlamak.

**Temel Faaliyetler:**
- Sistemleri temiz yedeklerden geri yüklemek
- Sistemlerin doğru çalıştığını ve tehditlerden arındırıldığını doğrulamak için izlemek
- Etkilenen sistemleri kontrollü bir şekilde tekrar ağa dahil etmek
- Sistem bütünlüğünü ve kullanıcı erişim kontrollerini doğrulamak

*Post-Incident Activity (Lessons Learned)*  
Olaydan ders çıkararak savunmaları geliştirmek ve olay müdahale sürecini iyileştirmek.

**Temel Faaliyetler:**
- Olay sonrası değerlendirme (post-incident review) veya bilgilendirme toplantısı (debrief) gerçekleştirmek
- Zaman çizelgesini, alınan aksiyonları ve sonuçları dokümante etmek
- Nelerin işe yaradığını ve hangi alanlarda iyileştirme gerektiğini belirlemek
- Olay müdahale planlarını, politikalarını ve tespit araçlarını güncellemek
- Bulguları ilgili paydaşlar ve ekiplerle paylaşmak

![Pasted image 20260610151704.png](subattachment/Pasted%20image%2020260610151704.png)
.
####  The IR Responsibility Matrix:

Güvenlik olaylarına müdahale ederken zaman kritik bir faktördür ve sorumlulukların netliği de en az bunun kadar önemlidir. Net olarak tanımlanmış roller ve sorumluluklar olmadan, iyi hazırlanmış bir organizasyon bile müdahale sırasında gecikmeler, kafa karışıklığı ve zayıf koordinasyon yaşayabilir.

Kimin sorumlu olduğu, kimin hesap vereceği, kiminle danışılacağı ve kimin bilgilendirileceğinin belirlenmesi; her aksiyonun bilinçli, zamanında ve etkili olmasını sağlar. Bu da görev çakışmalarını azaltır, boşlukları ortadan kaldırır ve ekiplerin baskı altında daha verimli bir şekilde birlikte çalışmasını mümkün kılar.

Sonraki slaytlarda, **RACI** gibi çerçeveler kullanılarak sorumlulukların net bir şekilde atanmasının iletişimi nasıl geliştirdiğini, karar alma süreçlerini nasıl hızlandırdığını ve sonuç olarak daha hızlı ve verimli bir olay müdahalesine nasıl katkı sağladığını inceleyeceğiz.

RACI, kuruluşların görevleri tamamlamak, karar almak veya süreçleri yürütmek söz konusu olduğunda kimin neye dahil olduğunu net bir şekilde tanımlamalarına yardımcı olan yaygın olarak kullanılan bir sorumluluk atama matrisidir. Bu süreçler arasında Olay Müdahale (Incident Response - IR) süreci de yer alır.

![Pasted image 20260610152557.png](subattachment/Pasted%20image%2020260610152557.png)

- Belirsizliği ortadan kaldırır: kimin ne yaptığını netleştirir.
- Hesap verebilirliği artırır: çapraz fonksiyonlu ekiplerde sorumluluğu netleştirir.
- Zaman açısından kritik durumlarda hiçbir şeyin gözden kaçmamasını sağlar.
- Karmaşık veya yüksek stresli olaylarda iletişimi basitleştirir ve düzenler.
- Olay müdahale sürecine dahil olan tüm ekipleri (teknik, hukuk, PR ve yönetim) uyumlu hâle getirir.

Olay Müdahale (IR), genellikle karmaşık, hızlı tempolu ve SOC analistlerinden BT personeline, hukuk, PR ve üst yönetim liderliğine kadar birçok ekibi kapsayan bir süreçtir. Net olarak tanımlanmış roller olmadan, en kritik anlarda bile kafa karışıklığı ve gecikmeler yaşanabilir. İşte bu noktada RACI matrisi son derece değerli hâle gelir.RACI matrisi, olay müdahale sürecine yapı, açıklık ve hesap verebilirlik kazandırır. Doğru kişilerin doğru zamanda sürece dahil olmasını sağlar, kafa karışıklığını azaltır, müdahale hızını artırır ve kuruluşların bir olaydan sonra öğrenerek kendini geliştirmesine yardımcı olur.

![Pasted image 20260610154006.png](subattachment/Pasted%20image%2020260610154006.png).
### Preparation

Hazırlık Aşaması, Olay Müdahale (Incident Response - IR) sürecinin ve yaşam döngüsünün ilk ve temel aşamasıdır.

Bu aşama, bir olay gerçekleşmeden önce bir kuruluşun ihtiyaç duyacağı yeteneklerin, politikaların, araçların, insanların ve süreçlerin oluşturulmasını ve geliştirilmesini kapsar — yani bir olaya hazırlık sürecidir.

Bu aşamanın amacı, bir kuruluşun olası bir güvenlik olayını etkili bir şekilde ele alabilecek şekilde donanımlı ve hazır olmasını sağlamak, zararı en aza indirmek ve koordineli, zamanında bir müdahale gerçekleştirebilmektir.

==IR sürecinin bu aşaması tepkisel (reaktif) değil, önleyicidir (proaktiftir).==

Hazırlık aşaması genellikle aşağıdaki faaliyetleri kapsar:
- Olay müdahale ekibinin (Incident Response Team - IRT) oluşturulması ve eğitilmesi.
- Tüm müdahale eden kişilerin rollerini, sorumluluklarını ve eskalasyon (yükseltme) yollarını anlamalarının sağlanması.
- Olay müdahale planlarının, politikalarının ve çalışma kılavuzlarının (playbook) geliştirilmesi.
- İzleme ve tespit sistemlerinin kurulması ve yapılandırılması.
- Araçların, güvenlik kontrollerinin, karşı önlemlerin vb. konuşlandırılması.
- Bunların kuruluşun ihtiyaçlarına ve risk analizlerine/değerlendirmelerine göre belirlenmesi.
- Kullanıcı farkındalık eğitimleri ve yetkinlik geliştirme çalışmaları.
- Masa başı (tabletop) egzersizleri ve simülasyonların gerçekleştirilmesi.
#### People, Process&Technology:

Hazırlık Aşaması’nın bileşenlerini daha iyi anlayabilmek için **İnsanlar (People), Süreçler (Processes) ve Teknoloji (Technology)** çerçevesi uygulanabilir.
Bu yaklaşım, hazırlık sürecinin karmaşıklığını daha yönetilebilir ve birbiriyle ilişkili kategorilere ayırmaya yardımcı olur.
Hazırlık faaliyetlerini bu üç alana ayırarak; eğitilmiş personelden tanımlanmış iş akışlarına ve doğru şekilde yapılandırılmış araç ve sistemlere kadar nelerin yerinde olması gerektiğine dair yapılandırılmış bir görünüm elde ederiz. Bu sınıflandırma yalnızca ekipler arasında açıklığı ve uyumu artırmakla kalmaz, aynı zamanda hazırlık aşamasının kapsamlı, düzenli ve uygulanabilir olmasını da sağlar.

Bu üçlü yapı, herhangi bir olay meydana gelmeden önce yerinde olması gereken temel bileşenleri temsil eder: ==(Aşağıda Process ve Teknoloji tekrar incelenecek.)==

*İnsanlar (People)*
Tehditler ortaya çıktığında bunları tespit edecek, değerlendirecek ve müdahale edecek eğitimli bireyleri (Olay Müdahale Ekibi - IR Team) temsil eder.
Başarılı bir olay müdahale kabiliyetinin temeli, doğru rollerde yer alan, baskı altında etkili şekilde yanıt verebilecek şekilde eğitimli ve hazırlanmış doğru insanlarla başlar.

**Temel Odak Alanları:**
- **Olay Müdahale Ekibi (Incident Response Team - IRT):** Ekip yapısını, rolleri ve eskalasyon (yükseltme) yollarını tanımlama
- **Rol Netliği:** Kimlerin sorumlu, hesap verebilir, danışılan ve bilgilendirilen olduğunu belirlemek için RACI gibi çerçevelerin kullanılması
- **Eğitim ve Tatbikatlar:** Masa başı (tabletop) egzersizleri, red/blue team simülasyonları ve uygulamalı araç eğitimleri gerçekleştirilmesi
- **Farkındalık:** Sadece güvenlik ekibinin değil, tüm çalışanların şüpheli faaliyetleri nasıl bildireceğini ve müdahale protokollerini nasıl takip edeceğini bilmesinin sağlanması

*Süreçler (Processes)*  
Olayların nasıl ele alınacağına dair iyi tanımlanmış, tekrarlanabilir bir yapının mevcut olmasını sağlar. (2) Süreçler, tutarlı ve koordineli bir müdahale için gerekli olan yapı ve tekrarlanabilirliği sağlar. Hazırlık aşaması bu süreçlerin tanımlanmasını ve dokümante edilmesini kapsar.

**Temel Odak Alanları:**
- **IR Politikası ve Planı:** Kuruluşun olayları nasıl tespit ettiği, bildirdiği, eskalasyon yaptığı ve müdahale ettiği süreçleri tanımlayan resmi dokümanlar
- **Olay Sınıflandırma ve Şiddet (Severity):** Olayların nasıl kategorize edileceğini ve nasıl önceliklendirileceğini belirleme
- **Playbook ve Runbook’lar:** Belirli olay türleri (ör. fidye yazılımı, içeriden tehdit) için önceden tanımlanmış iş akışları
- **İletişim Protokolleri:** İç “war room” iletişim kanalları, dış bildirim süreçleri ve yasal/düzenleyici raporlama zaman çizelgeleri
- **Olay Sonrası İnceleme Süreci:** Öğrenilen derslerin nasıl kaydedileceğini ve iyileştirme için nasıl kullanılacağını tanımlama

*Teknoloji (Technology)*  
Teknoloji, ekibin izleme, tespit etme, analiz etme ve müdahale etme yeteneklerini mümkün kılar — ancak bu araçların olay meydana gelmeden önce doğru şekilde kurulmuş, yapılandırılmış ve erişilebilir olması gerekir.

**Temel Odak Alanları:**
- **İzleme ve Tespit Araçları:** SIEM, EDR, IDS/IPS, log toplama sistemleri
- **Adli Analiz ve Triage Araçları:** Bellek analizi, disk imaj alma, ağ trafiği yakalama araçları
- **Erişim Yönetimi:** Olay müdahale ekibinin gecikme olmadan gerekli yetkilere sahip olmasının sağlanması
- **IR Araç Seti (Toolkit):** İnceleme, izolasyon (containment) ve kurtarma için seçilmiş araç koleksiyonu
- **Varlık Envanteri ve Ağ Görünürlüğü:** Hangi sistemlerin bulunduğunu ve “normal” durumun nasıl göründüğünü bilmek
#### Ek: Incident Response Hieararchy of Needs:

Olay Müdahale İhtiyaçlar Hiyerarşisi (Incident Response Hierarchy of Needs), **Matt Swannman** tarafından oluşturulmuş kavramsal bir modeldir. Bu model, bir kuruluşun güvenlik olaylarına etkili bir şekilde yanıt verebilmesi için oluşturması gereken hazırlık katmanlarını (seviyelerini) tanımlar. https://github.com/swannman/ircapabilities

Bu model, etkili bir olay müdahale programı oluşturmak için yapılandırılmış bir yaklaşım sunar ve özellikle SOC (Security Operations Center) veya tehdit avcılığı (threat hunting) gibi ileri düzey yeteneklerin çalışabilmesi için önce hangi temellerin atılması gerektiğine vurgu yapar.

Piramid 10 katmandan oluşur ve her katman, kendisinden önce gelen katmanın üzerine inşa edilir.

Bu piramidin yanında, Swannman’ın **Plateaus Modeli (Plato Modeli)** de bulunur. Bu model ise bir organizasyonun güvenlik operasyonlarındaki olgunluk seviyeleri arasında nasıl ilerlediğini takip eder ve gelişim sürecini aşamalı olarak gösterir.

![Pasted image 20260614235105.png](subattachment/Pasted%20image%2020260614235105.png)

Swannman’s Pyramid, kuruluşların güvenlik duruşlarını kademeli olarak nasıl geliştirebileceklerini anlamalarına yardımcı olmak için tasarlanmış görsel bir çerçevedir.

Piramitin her katmanı bir yetenek seviyesini temsil eder; en alt seviyede temel ihtiyaçlar bulunur ve yukarı doğru daha gelişmiş, proaktif stratejilere doğru ilerler.

Tehdit avcılığı (threat hunting) piramidin üst kısımlarında yer alır. Bu durum, onun son derece uzmanlaşmış bir faaliyet olduğunu ve araçlar, görünürlük ve iyi tanımlanmış süreçler gibi alt katmanlarda oluşturulmuş güçlü temel unsurlara bağlı olduğunu gösterir.

**1 — Varlık Envanteri (Asset Inventory)**  
Piramidin tabanı, doğru bir varlık envanteridir. Kuruluşlar önce donanım, yazılım ve hassas veriler dahil olmak üzere varlıklarını tanımlamalı ve sınıflandırmalıdır. Herhangi bir tespit veya müdahale stratejisi uygulanmadan önce neyin korunması gerektiğini anlamak kritik öneme sahiptir.

**2 — Telemetri (Telemetry)**  
Telemetri, güvenlik izleme için gerekli olan sistem, ağ ve uç nokta verilerinin toplanmasını kapsar. Bu katman, kuruluşların potansiyel tehditleri belirlemek ve normal ile anormal aktiviteleri gözlemlemek için gerekli verilere sahip olmasını sağlar.

**3 — Tespit (Detection)**  
Tespit, tehditleri belirlemek için kullanılan araç ve mekanizmalara odaklanır. Buna saldırı tespit sistemleri (IDS), SIEM çözümleri ve şüpheli aktiviteler için uyarı üreten diğer otomatik tespit araçları dahil olabilir. Bu katman, olası güvenlik olaylarına ilişkin görünürlük sağlamak açısından hayati öneme sahiptir.

**4 — Triyaj (Triage)**  
Triyaj, tespit edilen olayların analiz edilmesi ve önceliklendirilmesi sürecidir; böylece ciddiyetleri ve potansiyel etkileri belirlenir. Güvenlik ekipleri uyarıları değerlendirir ve acil müdahale gerektiren en kritik olaylara odaklanır. Verimli triyaş, uyarı yorgunluğunu (alert fatigue) önlemek ve gerçek tehditlere hızlı yanıt vermek açısından çok önemlidir.

**5 — Tehditler (Threats)**  
Bu aşamada kuruluşlar, belirli tehdit aktörlerini, taktikleri, teknikleri ve prosedürleri (TTP’ler) aktif olarak izler. Bu katman, tehdit istihbaratını kullanarak bilinen ve ortaya çıkan tehditleri belirlemeye odaklanır ve güvenlik ekiplerinin saldırganların bir adım önünde olmasını sağlar.

**6 — Davranışlar (Behaviors)**  
“Davranışlar” katmanı, bir güvenlik olayını gösterebilecek anormal veya şüpheli davranışların analiz edilmesini içerir. Sadece imza tabanlı tespitlere dayanmak yerine, kuruluşlar normal davranıştan sapmaları ve anormal aktivite örüntülerini tespit etmeye odaklanır.

**7 — Tehdit Avcılığı (Threat Hunting)**  
Tehdit avcılığı, siber güvenlikte proaktif bir yaklaşımdır; güvenlik ekipleri ağlar, uç noktalar ve veri kaynakları içinde gizli tehditleri aktif olarak arar. Uyarıların tetiklenmesini beklemek yerine, tehdit avcıları veriyi derinlemesine inceleyerek geleneksel tespit sistemlerinden kaçmış olabilecek ihlal belirtilerini ortaya çıkarmaya çalışır.

**8 — İzleme (Track)**  
İzleme, bir tehdit aktörü tespit edildikten sonra onun faaliyetlerinin sürekli olarak izlenmesi ve takip edilmesidir. Kuruluşlar saldırganın hareketleri üzerinde görünürlüğü sürdürerek, onun evrimini ve sonraki adımlarını öngörmek için gerekli bağlamı sağlar.

**9 — Eylem (Act)**  
“Act” katmanı, tespit edilen tehditlere karşı uygun aksiyonların alınmasını içerir. Bu; sınırlama (containment), giderme (remediation) ve kurtarma (recovery) süreçlerini kapsayabilir. Bu aşamada güvenlik ekipleri, tehdidi etkisiz hale getirmek ve daha fazla zararı önlemek için kararlı adımlar atar.

**10 — İş Birliği (Collaboration)**  
Son katman, güvenilir ortaklarla iş birliğinin önemini vurgular. Buna sektör paydaşları, devlet kurumları ve tehdit istihbaratı grupları dahildir. Kuruluşlar birlikte çalışarak değerli içgörüler ve istihbarat paylaşabilir, böylece saldırgan kampanyalarını bozabilir ve savunmalarını daha geniş ölçekte güçlendirebilirler.
#### Processes:

Hazırlık Aşaması bağlamında **süreçler**, bir kuruluşun güvenlik olaylarını nasıl tespit edeceğini, bunlara nasıl müdahale edeceğini ve olay sonrasında nasıl toparlanacağını belirleyen **resmileştirilmiş, dokümante edilmiş ve tekrarlanabilir prosedürleri** ifade eder.

Bu süreçler, olay müdahalesi (Incident Response - IR) fonksiyonunun temelini oluşturur ve müdahale faaliyetlerinin doğaçlama şekilde değil; **yapılandırılmış, koordineli, kurumsal hedeflerle ve yasal/düzenleyici gerekliliklerle uyumlu** biçimde yürütülmesini sağlar.

**Hazırlık Aşamasında Olay Müdahalesi Süreçlerinin Temel Bileşenleri**

1. Olay Müdahale Politikası
2. Olay Müdahale Planı (IRP)
3. Müdahale Kılavuzları (Playbook'lar) ve Operasyon Kılavuzları (Runbook'lar)
4. Olay Sınıflandırma ve Ciddiyet Derecelendirme Modelleri/Çerçeveleri
5. Eskalasyon ve Bildirim Prosedürleri
6. Olay Sonrası Değerlendirme Prosedürleri
##### Olay Müdahale Politikası:
**Olay Müdahale Politikası (Incident Response Policy)**, bir kuruluşun siber güvenlik olaylarını tespit etme, bunlara müdahale etme ve bu olaylardan sonra toparlanma stratejilerini ve prosedürlerini ana hatlarıyla belirleyen temel bir dokümandır.
Bu politika, olayların etkili bir şekilde yönetilmesi için bir yol haritası görevi görür ve tüm paydaşların rollerini ve sorumluluklarını anlamalarını sağlar.

1. **Amaç ve Kapsam**
    - Politikanın hedeflerini ve kapsadığı sistemleri, verileri ve personeli tanımlar.
2. **Tanımlar**
    - Ortak bir anlayış sağlamak amacıyla "güvenlik olayı", "ihlâl" ve "zafiyet" gibi terimleri açıklar.
3. **Roller ve Sorumluluklar**
    - Olay müdahale ekibi üyelerini ve bir olay sırasında yerine getirecekleri özel görevleri belirler.
4. **Olay Sınıflandırması**
    - Olayların ciddiyet ve etkilerine göre kategorize edilmesi için kriterler oluşturur.
5. **İletişim Planı**
    - Paydaşlara ve yetkili mercilere yapılacak bildirim gereklilikleri de dâhil olmak üzere, kurum içi ve kurum dışı iletişim protokollerini ayrıntılı olarak açıklar.
6. **Eğitim ve Farkındalık**
    - Personelin olası olaylara hazırlıklı olmasını sağlamak için düzenli eğitim ve farkındalık programlarının önemini vurgular.
7. **Gözden Geçirme, Revizyon ve Güncellemeler**
    - Değişen tehditlere ve kurumsal değişikliklere uyum sağlamak amacıyla politikanın hangi sıklıkla ve hangi süreçlerle gözden geçirileceğini ve güncelleneceğini belirtir.

FRSecure, PurpleSEC, Center for Internet Security(CIS), iCIMS gibi çeşitli templateler vardır.
##### Olay Müdahale Planı (IRP):

Bir siber güvenlik olayı meydana geldiğinde, birçok kuruluş — özellikle de küçük ve orta ölçekli işletmeler — etkili bir şekilde müdahale etmeye hazır değildir.
Resmî **Olay Müdahale Planları (Incident Response Plans - IRP)** ve **müdahale kılavuzları (playbook'lar)** geliştirmek kritik öneme sahiptir; çünkü bunlar bir kuruluşun güvenlik ihlallerini nasıl tespit edeceğini, bunlara nasıl müdahale edeceğini ve sonrasında nasıl toparlanacağını tanımlar.
Etkili bir olay müdahalesi, yalnızca araçlar edinmekten veya genel olay müdahalesi yönergelerini takip etmekten ibaret değildir.
Bunun yerine, kuruluşun mevcut güvenlik olgunluğunu yansıtan, iyi tanımlanmış bir temel üzerine inşa edilmeli ve aynı zamanda olay müdahale programının işletmenin hedefleri, gereksinimleri ve risk toleransı ile uyumlu olması sağlanmalıdır.

**Olay Müdahale Planı (Incident Response Plan - IRP)**, bir kuruluşun siber güvenlik olaylarını tespit etmek, bunlara müdahale etmek ve olaylardan sonra toparlanmak için izleyeceği prosedürleri tanımlayan yapılandırılmış bir dokümandır.

==IRP, genel olarak bir güvenlik olayı meydana geldiğinde izlenecek yolu belirler. Bu plan, kuruluşun mevcut kapasitesi, kaynakları ve altyapısıyla uyumlu olmalıdır.==
Ayrıca, olayların etkili bir şekilde yönetilmesi, oluşabilecek zararın en aza indirilmesi ve normal operasyonların mümkün olan en kısa sürede yeniden sağlanması için bir yol haritası görevi görür.

*1. Giriş*
- **Planın Amacı:** Planın neden oluşturulduğunu ve hangi hedeflere ulaşmayı amaçladığını açıklar.
- **Kapsam:** Planın hangi sistemler, veriler, departmanlar ve olay türleri için geçerli olduğunu tanımlar.
- **Varsayımlar:** Herhangi bir ön koşulu veya kabul edilen şartları belirtir (örneğin; günlükleme ve izleme mekanizmalarının hâlihazırda kurulmuş olması, olay müdahale ekibinin mevcut olması vb.).
- **Referanslar:** İlgili politika, standart ve dış düzenlemelere yönelik bağlantıları içerir (örneğin; Olay Müdahale Politikası, GDPR gereklilikleri vb.).

*2. Roller ve Sorumluluklar*
- **Olay Müdahale (IR) Ekibi Yapısı:** Temel olay müdahale ekibi üyelerinin ve rollerinin belirlenmesi.
- **Özel/Uzman Roller:** Olay Müdahale Yöneticisi, SOC Analisti, Adli Bilişim Uzmanı, Hukuk Birimi, İletişim/Halkla İlişkiler (PR) gibi roller.
- **Eskalasyon İrtibat Kişileri:** Farklı olay ciddiyet seviyelerinde kimlerin bilgilendirilmesi gerektiğini belirler (üst düzey yöneticiler dâhil).

*3. Olay Sınıflandırması ve Ciddiyet Seviyeleri*
- **Olay Kategorileri:** Olay türlerinin tanımlanması (örneğin; kötü amaçlı yazılım enfeksiyonları, iç tehditler vb.).
- **Ciddiyet Seviyeleri:** Etki, aciliyet ve kapsam temel alınarak düşük, orta, yüksek ve kritik gibi ciddiyet ölçeklerinin belirlenmesi.
- **Sınıflandırma Kriterleri:** İlk bulgulara veya göstergelere (belirtilere) dayanarak olayların nasıl kategorize edileceğinin tanımlanması.

*4. Olay Müdahale Süreci ve Prosedürler (IR Process & Procedures)*
_(Genellikle NIST veya SANS olay müdahale çerçevelerine dayanır.)_

- **Hazırlık (Preparation):** Araçların, eğitimlerin, erişimlerin ve olay müdahalesi hazır olma durumunun gözden geçirilmesi.
- **Tespit ve Analiz (Detection and Analysis):**  
    i. Olası olayların nasıl tespit edileceği (örneğin SIEM alarmları vb.)  
    ii. Triage (önceliklendirme) süreci, ilk kanıt toplama ve olay korelasyonu  
    iii. İlk olay kaydı (logging) ve ticket oluşturma
- **Sınırlama (Containment):**  
    i. Kısa vadeli ve uzun vadeli sınırlama stratejileri  
    ii. Sistemlerin izole edilmesi veya erişimin kısıtlanması için kriterler
- **Temizleme (Eradication):**  
    i. Tehdidin ortadan kaldırılması (örneğin; kötü amaçlı yazılımın temizlenmesi, zafiyetlerin yamalanması).  
    ii. Temizleme sonrası doğrulama adımları.
- **Kurtarma (Recovery):**  
    i. Sistemlerin geri yüklenmesi ve olay sonrası güvenlik durumunun doğrulanması.
- **Olay Sonrası Faaliyetler (Post-Incident Activity):**  
    i. Olay sonrası inceleme (Post-Incident Review - PIR) yapılması.  
    ii. Elde edilen derslerin kaydedilmesi ve IRP’nin veya güvenlik kontrollerinin güncellenmesi.
- **Dahili İletişim Prosedürleri:**  
    i. Kurum içinde kimlerin, ne zaman bilgilendirilmesi gerektiği (teknik ekipler, üst yönetim vb.).
- **Harici İletişim Prosedürleri:**  
    i. Düzenleyici kurumlar, kolluk kuvvetleri, müşteriler ve iş ortaklarının bilgilendirilmesi.
- **Halkla İlişkiler / Veri Açıklama Prosedürleri:**  
    i. Basın bültenleri, veri ihlali bildirim yükümlülükleri ve medya yönetimi.
- **Delil Yönetimi Protokolleri:**  
    i. Delil zinciri (chain of custody) prosedürleri, adli kopyalama (forensic imaging) gibi süreçler.
- **Olay Takibi ve Ticket Yönetimi:**  
    i. Olayların kaydedilmesi, izlenmesi ve kapatılması için kullanılan sistemler veya yöntemler.
- **Saklama Gereksinimleri:**  
    i. Olay kayıtlarının ne kadar süreyle saklanacağı (genellikle yasal ve düzenleyici gerekliliklere bağlıdır),
    
 **Planın Test Edilmesi ve Gözden Geçirilmesi**
- **Masa Başı Egzersizleri (Tabletop Exercises - TTX) ve Simülasyonlar:**  
    i. Olay müdahale planının düzenli olarak test edilmesi için zamanlama ve yapılandırma.
- **Plan Gözden Geçirme Döngüsü:**  
    i. Gözden geçirme sıklığı (örneğin; yıllık veya büyük olaylardan sonra).

**Ekler (Appendices)**
- **İletişim Listeleri:** IR ekibi, eskalasyon yolları, harici destek sağlayıcılar (İSS’ler, adli bilişim firmaları, tedarikçiler vb.).
- **Sözlük (Glossary):** Planda kullanılan teknik veya hukuki terimlerin tanımları.
- **Şablonlar ve Formlar:** Olay bildirim formları, kontrol listeleri ve bildirim şablonları.

*Özetle*
- **Olay Müdahale Politikası (Incident Response Policy)**, bir kuruluşun siber güvenlik olaylarını yönetmeye yönelik niyetini ve taahhüdünü ortaya koyan, üst düzey ve resmî bir dokümandır.
- **Politika = Stratejik Yönlendirme (Strategic Directive)**
- **Plan = Taktiksel Uygulama Rehberi (Tactical Execution Guide)**

CISA Incident Response Plan (IRP) Basics:
+ https://www.cisa.gov/sites/default/files/publications/Incident-Response-Plan-Basics_508c.pdf
GovRAMP - Incident Response Plan (IRP) Template
+ https://govramp.org/blog/document/incident-response-plan-irp-template/
University of Connecticut (UConn) - Incident Response Plan
- https://security.uconn.edu/incident-response-plan/
##### Incident Response Playbooks:

**Olay Müdahale (IR) Playbook’u**, belirli bir güvenlik olayı türünü ele almak için tasarlanmış, uygulanabilir ve adım adım ilerleyen özel bir rehberdir.
Olay Müdahale (IR) playbook’ları, belirli siber güvenlik olaylarına yanıt verirken izlenecek spesifik adımları detaylı şekilde tanımlar.

Daha kapsamlı Olay Müdahale Planları’ndan (IRP) farklı olarak playbook’lar, daha çok kontrol listesi (checklist) gibi çalışır ve şu gibi hedeflenmiş senaryolar için kullanılır: kimlik avı (phishing) saldırıları, bilgi sızıntıları, fidye yazılımları, hizmet engelleme (DoS) saldırıları, web sitesi tahrifatı (defacement) ve benzeri tehditler.

- Olay nasıl tespit edilir
- Olay nasıl analiz edilir
- Olay nasıl kontrol altına alınır ve ortadan kaldırılır
- Toplanması gereken özel deliller
- Özel iletişim ve eskalasyon adımları

Bir playbook, belirli bir olay türüne özel olarak hazırlanmış, bağlayıcı ve yol gösterici talimatlar içerir.Belirli bir olay kategorisi için ayrıntılı yanıt adımlarını tanımlar.
Bunu, belirli bir olay türü için hazırlanmış detaylı bir müdahale kılavuzu olarak düşünebilirsiniz.

Tipik bir IR playbook’u şunları içerir:

- **Tetikleyici koşullar:** Playbook’un ne zaman başlatılması gerektiğini tanımlayan durumlar
- **Adım adım iş akışları:** Müdahale ekiplerinin izlemesi gereken eylemleri ayrıntılı olarak belirleyen süreçler
- **Olay kapatma kriterleri:** Müdahale sürecinin ne zaman tamamlanmış sayılacağını belirleyen ölçütler

Ayrıca, IR playbook şablonları sunan birçok herkese açık kaynak bulunmaktadır. Bu şablonlar, kendi playbook’larınızı oluştururken başlangıç noktası olarak kullanılabilir ve kuruluşunuzun ortamına ile tehdit yapısına göre özelleştirilebilir.

*Özetle:*
- **Olay Müdahale Planı (IRP)**, bir itfaiyenin acil durum el kitabı gibidir.
- **Olay Müdahale Playbook’u**, bir ev yangınına veya kimyasal sızıntıya nasıl müdahale edileceğine dair kesin prosedür gibidir.

Her ikisi de kritiktir; ancak biri genel sistemi tanımlarken, diğeri belirli tehditler için taktiksel uygulama adımlarını sağlar.

+ Incident Playbook: Incident Response Playbooks Mapped to MITRE Attack Tactics and Techniques.
+ https://github.com/austinsonger/Incident-Playbook
+ Public Playbooks: Repository of playbooks and workflows based on the NIST 800.61 r2 guide.
+ https://gitlab.com/syntax-ir/playbooks
###### Examples:

Bu repo altında çeşitli playbook örnekleri vardır:

https://gitlab.com/syntax-ir/playbooks
#### Technology:

Bir olay meydana gelmeden önce, olay müdahale ekipleri; tespit, inceleme, sınırlandırma ve kurtarma süreçlerini destekleyecek doğru teknolojilerin mevcut olduğundan, doğru şekilde yapılandırıldığından ve kullanıma hazır olduğundan emin olmalıdır.

Bu kısımda, her olay müdahale uzmanının anlaması gereken temel teknolojik hazırlıkları ve bu hazırlıkların başarılı bir olay yönetimi için neden kritik öneme sahip olduğunu ele alacağız.

Teknoloji, olay müdahale ekiplerinin bir güvenlik olayı sırasında ihtiyaç duyduğu görünürlüğü, erişimi ve araçları sağlar.
Doğru teknoloji olmadan, en iyi eğitim almış müdahale ekipleri bile olayları göremeyen, yavaş hareket eden ve etkisiz kalan bir duruma düşebilir. Hazırlık aşamasında ise teknoloji, bir ihlal gerçekleşmeden önce hazır ve kullanılabilir durumda olmalıdır.

Olay müdahalesini destekleyen teknolojiler; güvenlik analistlerinin inceleme yürütmek, müdahale faaliyetlerini gerçekleştirmek ve olayları yönetmek için kullandığı sistemler, araçlar ve platformlardan oluşur. Etkili bir olay müdahalesi, bir güvenlik ihlali sırasında gerekli tüm faaliyetleri destekleyecek altyapı, donanım ve yazılımın hazır ve kullanılabilir durumda olmasına bağlıdır.

Etkili bir olay müdahale kabiliyeti, aşağıdaki temel araçlar ve kaynaklarla desteklenmelidir:

- Olay müdahalesi yönetim yazılımı
- Bir tehdit istihbaratı platformu
- İyi donatılmış bir olay müdahale araç seti
- Özel inceleme yazılımlarıyla donatılmış bilgisayarlar
- Müdahale ekiplerinin güvenli şekilde çalışabilmesi için izole edilmiş ağ segmentleri
- Temel ağ ekipmanları ve kablolama altyapısı
- Delil toplama amacıyla kullanılacak, temizlenmiş ve güvenli depolama sürücüleri
- Güvenli iletişim araçları (sesli iletişim, mesajlaşma ve e-posta)
- Soruşturmalar sırasında hassas bilgileri korumak için şifreleme yazılımları

Bu araç ve kaynaklar, güvenlik olaylarının etkili bir şekilde tespit edilmesi, analiz edilmesi, kontrol altına alınması ve çözümlenmesi için gerekli teknolojik temeli oluşturur.

#### Incident Management with TheHive:

Olay yönetimi (Incident Management), güvenlik olaylarının etkisini en aza indirmek, normal operasyonları yeniden sağlamak ve kanıtları korumak amacıyla olayların tanımlanması, yönetilmesi ve çözümlenmesini sağlayan yapılandırılmış bir süreçtir. Bu süreç, daha geniş kapsamlı olan Olay Müdahalesi (Incident Response - IR) disiplininin temel işlevlerinden biridir.

Olay yönetiminin temel amaçları şunlardır:

- Olayları hızlı ve etkili bir şekilde tespit etmek ve müdahale etmek
- Tehdidin yayılmadan önce kontrol altına alınmasını sağlamak
- Normal operasyonları mümkün olan en kısa sürede yeniden başlatmak
- Gerçekleştirilen tüm işlemlerin belgelenmesini ve izlenebilir olmasını sağlamak
- Savunma mekanizmalarını ve müdahale yeteneklerini geliştirmek için olaylardan ders çıkarmak

Bu hedefler, bir güvenlik olayının etkisini en aza indirirken kurumun operasyonel sürekliliğini korumasına yardımcı olur.

Bir **Olay Yönetim Platformu (Incident Management Platform)**, güvenlik ekiplerinin siber güvenlik olaylarını merkezi bir şekilde yönetmesini, takip etmesini ve müdahale faaliyetlerini yapılandırılmış ve tutarlı bir biçimde koordine etmesini sağlayan özel bir yazılım çözümüdür. Bu platform, bir güvenlik olayı sırasında operasyonel merkez görevi görür. Uyarıların sisteme alınması, olay kayıtlarının oluşturulması, görevlerin atanması, ilerlemenin takip edilmesi ve ekipler arasındaki iş birliğinin sağlanması bu platform üzerinden gerçekleştirilir.


![Pasted image 20260615211550.png](subattachment/Pasted%20image%2020260615211550.png)

*TheHive,* güvenlik operasyon merkezlerinin (SOC’lar), CSIRT’lerin ve olay müdahale ekiplerinin güvenlik olaylarına yönelik yanıtlarını yapılandırılmış ve iş birliğine dayalı bir şekilde yönetmelerine ve koordine etmelerine yardımcı olmak için tasarlanmış açık kaynaklı bir olay müdahale ve vaka yönetimi platformudur.

![Pasted image 20260615212022.png](subattachment/Pasted%20image%2020260615212022.png)

TheHive, uyarıların yönetilmesi, soruşturma görevlerinin takip edilmesi, kanıtların (observables) yönetilmesi ve olay müdahale faaliyetlerinin dokümante edilmesi için merkezi bir çalışma alanı olarak görev yapar. Birden fazla analistin bulunduğu veya yüksek sayıda uyarının üretildiği ortamlarda özellikle olay müdahale iş akışlarını sadeleştirmek ve standartlaştırmak amacıyla tasarlanmıştır.

![Pasted image 20260615212056.png](subattachment/Pasted%20image%2020260615212056.png)

TheHive entegrasyonları:

![Pasted image 20260615212346.png](subattachment/Pasted%20image%2020260615212346.png)

Entegrasyonlardan biri olan Cortex ile TheHive'nin berbaer kullanılmazı her zaman önerilir:

Cortex, TheHive’ın resmi analiz ve otomasyon motorudur. Observables (gözlemlenebilir veriler-IOC's) üzerinde zenginleştirme işlemlerini otomatikleştirmek ve doğrudan TheHive içinden müdahale aksiyonları gerçekleştirmek için kullanılan yardımcı bir uygulamadır.

Cortex, TheHive’ın otomasyon tarafındaki “beyni” gibi çalışır; bu sayede olay müdahale ekipleri platformdan ayrılmadan anında bağlam (context) elde edebilir.

- Observables (ör. IP’ler, URL’ler, hash’ler) üzerinde analizörleri çalıştırır ve tarama yapar
- Bir IP’yi VirusTotal üzerinde kontrol etmek veya MISP’te(Malware Information Sharing Platform & Threat Sharing) bilinen IOC’leri sorgulamak gibi otomatik işlemler gerçekleştirir
- Gerçek dünyada aksiyon almak için “responder” bileşenlerini kullanır (ör. bir IP’yi firewall üzerinde engellemek, bir sistemi bilgilendirmek)

Yaygın Cortex Analyzers:

+ Virus Total
+ URLhaus
- AbuselPDB
+ Shodan
+ MISP
+ Whois/RDAP
+ Censys

*TheHive Terminoloji:*

- **Alert:** Bir güvenlik olayıyla ilgili bildirimdir (SIEM, analist veya araçlardan gelebilir) ve bir olay vakasına yükseltilebilir.
- **Case:** Görevler, observables(ioc's), etiketler, önem dereceleri ve analist yorumlarını içeren resmi olay soruşturmasıdır.
- **Task:** Bir vakanın yönetimi sırasında yapılması gereken adım veya işlemdir (ör. “logları toplama”, “zararlı yazılım analizi”).
- **Observable:** Analiz edilebilen veya zenginleştirilebilen herhangi bir gösterge (ör. dosya hash’i, IP adresi, domain, e-posta adresi).
- **Tag:** Vakaları veya observables’ları gruplamak ve filtrelemek için kullanılan özel sınıflandırma etiketleridir (ör. #ransomware, #phishing).

**TLP (Trafik Işığı Protokolü)**  
TLP, bilgilerin ne kadar hassas olduğunu ve nasıl paylaşılabileceğini belirtmek için kullanılan standart bir sınıflandırma şemasıdır.

![Pasted image 20260615214229.png](subattachment/Pasted%20image%2020260615214229.png)

**PAP (Permissible Actions Protocol- İzin Verilen Eylemler Protokolü)**  
PAP, bilginin nasıl paylaşılacağını değil, nasıl kullanılabileceğini tanımlamak için kullanılan bir sınıflandırma sistemidir (TLP ise paylaşımı düzenler).

![Pasted image 20260615214454.png](subattachment/Pasted%20image%2020260615214454.png)
.

#### Incident Response Toolkit:

**Olay Müdahale (Incident Response - IR) Araç Seti**, güvenlik olaylarına müdahale eden ekiplerin güvenlik soruşturmaları, olayın kontrol altına alınması ve olay sonrası analiz süreçlerinde kullandıkları özenle seçilmiş araçlar ve yardımcı programlardan oluşan bir koleksiyondur.

Bu araç seti, müdahale ekiplerine bir siber olay sırasında:

- Kanıt toplama,
- Adli bilişim (dijital forensik) incelemeleri yapma,
- Uyarıları ön değerlendirmeden geçirme (triage),
- Hızlı ve etkili aksiyon alma

gibi faaliyetleri gerçekleştirebilmeleri için gerekli teknik yetenekleri sağlar. Kuruma veya kullanım bağlamına bağlı olarak, **IR (Olay Müdahale) Araç Seti** aşağıdaki isimlerle de anılabilir:

- Müdahale Uzmanı Araç Kiti (Responder Kit)
- Siber İlk Müdahale Araç Seti (Cyber First Responder Toolkit)
- Dijital Adli Bilişim Araç Seti (Digital Forensics Toolkit)
- IR Yardımcı Araç Paketi (IR Utility Pack)
- Soruşturma Araç Seti (Investigation Toolkit)
- Güvenlik Analisti Araç Seti (Security Analyst Toolkit)

Farklı isimlerle anılsa da temel amaç aynıdır: **olay müdahale ekiplerini, güvenlik olaylarını verimli, tutarlı ve etkili bir şekilde yönetebilmeleri için kullanıma hazır araçlarla donatmak.**

**IR (Olay Müdahale) araç setleri** genellikle adli bilişim, analiz, veri toplama ve ön değerlendirme (triage) araçlarının bir kombinasyonunu içerir. Aşağıda kategorilere göre bir sınıflandırma yer almaktadır:

*Kanıt Toplama ve İmaj Alma (Evidence Collection & Imaging)*
- **FTK Imager** – Disk imajı (kopyası) oluşturma
- **Magnet RAM Capture / Belkasoft RAM Capturer** – Bellek (RAM) edinimi
- **dd** – Komut satırı tabanlı disk imajlama aracı (Linux)

*Bellek ve Disk Adli Analizi (Memory and Disk Forensics)*
- **Volatility / Rekall** – Bellek (RAM) analizi
- **Autopsy / Sleuth Kit** – Dosya sistemi adli incelemesi

*Günlük ve Olay Analizi*
- Log Parser – Windows günlük (log) analizi
- SysmonView – Sysmon günlüklerinin görselleştirilmesi

*Paket Yakalama ve Ağ Analizi*
- Wireshark / tcpdump – Ağ trafiğinin incelenmesi ve yakalanması

*Zararlı Yazılım Analizi ve IOC Triage:
- PEStudio – Statik zararlı yazılım analizi
- VirusTotal Uploader – Dosya ve hash taraması
- CyberChef – Kodlanmış/gizlenmiş verilerin çözülmesi ve analiz edilmesi
- YARA – Zararlı yazılım tespiti için desen eşleştirme (pattern matching)

*Artefakt Toplama (Windows)*
- KAPE (Kroll Artifact Parser and Extractor) – Windows adli bilişim artefaktlarını toplar
 - EZ Tools (Eric Zimmerman) – Registry Explorer, Timeline Explorer
 
*Sistem Yardımcı Araçları ve Betikleme*
 - PsExec / PSKill (Sysinternals) – Uzaktan komut çalıştırma ve süreç sonlandırma
- PowerShell ve Bash betikleri – Otomasyon ve ön değerlendirme (triage) için

Bu araçlar, olay müdahale ekiplerinin dijital kanıtları güvenli bir şekilde toplamasına, analiz etmesine ve olayın kök nedenini ortaya çıkarmasına yardımcı olur.
##### Kendi IR (Olay Müdahale) Araç Setinizi Nasıl Oluşturursunuz?

**1. Kullanım Amacınızı Belirleyin**
- Windows ortamı için mi, Linux için mi yoksa bulut (cloud) ortamları için mi bir araç seti oluşturuyorsunuz?
- Bu araç seti sahada kullanılmak üzere (USB/Canlı Önyükleme ortamı) mi yoksa özel olay müdahale iş istasyonlarında mı kullanılacak?

**2. İhtiyacınız Olan Temel Yetenekleri Belirleyin**
- Kanıt toplama mı? Bellek analizi mi? Günlük (log) incelemesi mi?
- Olay müdahale prosedürleriniz ve çalışma rehberlerinizle (playbook'larınızla) uyumlu araçları dahil edin.

**3. Araçları Seçin ve Test Edin**
- Güvenilir, iyi desteklenen araçları tercih edin (mümkünse açık kaynaklı veya üretici tarafından onaylanmış araçlar).
- Üretim ortamında kullanmadan önce tüm araçları bir test/sandbox ortamında deneyin.
- Kullanım talimatlarını dokümante edin veya hızlı başvuru kılavuzu hazırlayın.

**4.raç Setini Paketleyin ve Düzenleyin**
- Yapılandırılmış bir klasör sistemi oluşturun:
	
	`IR-Toolkit/`
	`├── Collection/`
	`├── Forensics/`
	`├── MalwareAnalysis/`
	`├── Scripts/`
	`├── Logs/`
	`├── Documentation/`

Ayrıca şunları oluşturmayı düşünün:
- Yazmaya karşı korumalı (write blocker) bir USB üzerinde taşınabilir bir sürüm
- Araçların önceden yüklü olduğu bir sanal makine (VM) imajı (FlareVM, REMnux or custom vb)
- Bulut tabanlı (cloud-hosted) bir araç seti, özellikle cloud-native olaylara müdahale için

**5. Güncel Tut ve Bakımını Yap (Maintain and Update)**
- Araçları güncel tutun
- Araç setinizi düzenli olarak şu kriterlere göre gözden geçirin:
    - Yeni saldırı trendleri
    - Geçmiş olaylardan çıkarılan dersler
    - Ekip geri bildirimleri
.

## Incident Response: Detection

### Introduction to Detection & Analysis

#### The Role of Detection & Analysis in IR:

**Olay Müdahalesinin (IR) Tespit ve Analiz (Detection and Analysis) aşaması**, güvenlik ekiplerinin potansiyel güvenlik olaylarını belirlediği, doğruladığı ve değerlendirdiği kritik bir süreçtir.

Bu aşama, hazırlık ile aktif müdahale arasındaki köprüyü oluşturur ve tehditlerin erken tespit edilmesini, kapsamlı şekilde analiz edilmesini ve kontrol altına alma ile iyileştirme faaliyetleri için uygun şekilde eskale edilmesini sağlar.

- Otomatik sistemler veya manuel gözlem yoluyla şüpheli faaliyetleri tespit etmek.
- Uyarıları (alert) ve olayları analiz edip ön değerlendirmeden (triage) geçirerek bunların gerçek bir güvenlik olayı oluşturup oluşturmadığını belirlemek.
- Olayların kapsamını belirlemek ve sınıflandırmak; böylece önem derecelerini, etkilerini ve önceliklerini ortaya koymak.
- Yalnızca doğrulanmış ve önceliklendirilmiş olayların eskale edilmesini sağlayarak zamanında müdahaleyi mümkün kılmak.

*Tespit ve Analiz (Detection & Analysis) Aşamasındaki Temel Faaliyetler:*

**1. Olay Verilerinin Toplanması (Event Collection)**
Güvenlik araçları (örneğin güvenlik duvarları, EDR'ler, SIEM'ler, IDS/IPS'ler), günlükler (loglar), olaylar, ağ akışları ve sistem uyarıları gibi ham telemetri verilerini toplar.

**Yaygın veri kaynakları şunlardır:**
- Windows Olay Günlükleri (Windows Event Logs), Sysmon, Linux syslog
- Ağ trafiği verileri (NetFlow, PCAP dosyaları)
- Uygulama günlükleri (web sunucuları, VPN'ler vb.)

**2. Uyarı Oluşturma**

Olaylar, güvenlik tespit araçları (örneğin SIEM sistemleri) tarafından analiz edilerek uyarılar üretilir. Bu uyarılar;
- imza tabanlı kurallara,
- davranış analizlerine,
- korelasyon motorlarına veya makine öğrenimi yöntemlerine  dayanılarak oluşturulur.

**3. Uyarı Önceliklendirme ve İlk Değerlendirme (Alert Triage)**

- Analistler, gelen uyarıları şu amaçlarla inceler:
    - Uyarıların gerçek ve geçerli olup olmadığını doğrulamak,
    - Yanlış pozitifleri (false positives) elemek,
    - Şiddet (severity) ve etki (impact) düzeylerine göre önceliklendirmek.

Önceliklendirme ve ilk değerlendirme sürecinde şu unsurlardan yararlanılır. Bu süreçte, varlık değeri ve kullanıcı kimliği gibi bağlamsal bilgilerle yapılan zenginleştirme çalışmalarından ve bilinen IOC'ler ile zararlı yazılım hash'lerini içeren tehdit istihbaratından yararlanılır.

**4. Olay Tespiti (Incident Identification)**
- ==Doğrulanan uyarılar, belirli kriterleri karşıladığında (örneğin politika ihlali veya doğrulanmış bir güvenlik ihlali) olay (incident) olarak yükseltilir.==
- Bu aşama şunları içerir:
    - Olayın kapsamının belirlenmesi (hangi sistemler/kullanıcılar etkilendi?)
    - Saldırının giriş noktasının, saldırganın eylemlerinin ve amacının belirlenmesi
    - Olası veri kaybı veya iş etkisinin değerlendirilmesi

**5. Sunucu ve Ağ Analizi (Host and Network Analysis)**
Uç noktalarda (endpoint) ve ağ trafiğinde derinlemesine inceleme yapılır:
- **Uç noktalarda:** süreç ağaçları (process trees), dosya aktiviteleri, kayıt defteri (registry) değişiklikleri, oturum açma davranışları incelenir.
- **Ağda:** olağandışı iletişimler, yatay hareket (lateral movement), komuta-kontrol (C2) trafiği analiz edilir/incelenir.

**6. Dokümantasyon ve Devretme (Documentation and Handoff)**
- Tüm bulgular aşağıdaki amaçlarla dokümante edilir:
    - Müdahale (containment) ve temizleme (eradication) ekiplerine devretmek
    - Zaman çizelgeleri (timeline) ve saldırı yollarını (attack paths) oluşturmak
    - Tespit içeriklerini (kurallar, playbook’lar) geliştirmek ve iyileştirmek

*Bu Aşamada Gerekli Beceriler*
- Log analizi ve SIEM kullanımı konusunda yetkinlik
- Windows ve Linux sistem iç yapıları (internals) hakkında bilgi
- Ağ trafiği analizi (PCAP, protokol çözümleme)
- Adli analiz ve inceleme araçlarının kullanımı (ör. Wireshark, Velociraptor, Splunk, Zeek)
- Davranışları bilinen tekniklerle eşleştirmek için MITRE ATT&CK çerçevesine aşinalık

EK:
**Zeek** (eski adıyla **Bro**), ==ağ trafiğini derinlemesine inceleyen ve şüpheli aktiviteleri analiz eden ücretsiz, açık kaynaklı bir **ağ güvenliği izleme (NSM)** platformudur==. Vern Paxson tarafından 1995 yılında geliştirilmeye başlanan bu araç, bir saldırı tespit sisteminden (NIDS) ziyade kapsamlı bir ağ analiz motoru olarak çalışır. 

Ne İşe Yarar?
Zeek, ağınızdaki tüm veri akışını (paketleri) "olaylara" (events) dönüştürerek anlamlı günlük dosyalarına (log) çevirir. 
- **Trafik Analizi:** Ağdaki tüm bağlantıları (TCP, UDP, ICMP), HTTP isteklerini, DNS sorgularını, SSL/TLS sertifika detaylarını ve SMTP aktivitelerini detaylıca kaydeder. 
- **Güvenlik İzleme:** Ağ trafiğinde meydana gelen anormallikleri veya bilinen zararlı (malicious) aktiviteleri tespit eder. 
- **Kapsamlı Loglama:** Elde ettiği verileri `conn.log`, `dns.log`, `http.log` gibi yapılandırılmış metin veya JSON formatında dosyalar halinde sunar. Bu loglar SIEM (Güvenlik Bilgi ve Olay Yönetimi) sistemlerine aktarılarak kolayca alarm mekanizmalarına bağlanabilir.
- **Programlanabilirlik:** Kendi özel betik dili (scripting language) sayesinde, ağınızın ihtiyaçlarına veya belirli güvenlik kurallarına göre özelleştirilebilir.

#### Understanding Events, Alerts & Incidents:

Güvenlik izleme ve olay müdahalesi bağlamında, **olaylar (events), uyarılar (alerts) ve olaylar/ihlal durumları (incidents)** arasında ayrım yapmak kritik öneme sahiptir. Bu terimlerin yanlış anlaşılması, verimsiz önceliklendirmeye, analist zamanının boşa harcanmasına ve hatta saldırıların/ihlallerin gözden kaçmasına yol açabilir.

*Event:*

**Bir olay (event)**, bir sistem, ağ veya cihaz üzerinde gözlemlenebilir herhangi bir meydana gelmedir.
- **Örnekler:**
- Bir kullanıcının bir iş istasyonuna giriş yapması
- Bir dosyanın açılması veya değiştirilmesi
- Bir işlemin (process) oluşturulması veya sonlandırılması
- Bir paketin ağ üzerinden iletilmesi

- **Temel Özellikler:**
- Büyük hacimlerde üretilir (büyük ağlarda günde milyonlarca olabilir)
- ==Çoğu zararsızdır ya da zararlı olmak zorunda değildir  ve normal sistem faaliyetlerinin bir parçasıdır==
- Denetim (audit), sorun giderme ve izleme için kaydedilir

Olayları(events) ham veri olarak düşünün. Güvenlik telemetrinizin temel yapı taşlarıdır.

*Alert:*

**Bir uyarı (alert)**, bir güvenlik izleme sistemi (örneğin SIEM, IDS, antivirüs) tarafından, önceden tanımlanmış bir kural veya koşul tetiklendiğinde oluşturulan bildirimdir. Bu durum genellikle potansiyel olarak şüpheli veya kötü amaçlı bir etkinliğe işaret eder.
- **Örnekler:**
- Yetkisiz bir ülkeden yapılan giriş denemesi
- Bellekte bir zararlı yazılım imzasının tespit edilmesi
- Bir kullanıcının beklenmedik şekilde Domain Admins grubuna eklenmesi
- Olağandışı derecede büyük bir dışa veri aktarımı (outbound data transfer)

**Temel Özellikler:**
- Tespit kurallarına (detection rules), sezgilere (heuristics) veya davranışsal taban çizgilerine (behavioral baselines) dayanır
- Yanlış pozitifler (false positives) içerebilir
- Analistler tarafından önceliklendirme (triage) ve doğrulama gerektirir

Bir uyarı (alert) bir sinyaldir: “Hey, bir şeyler yanlış olabilir.”

*Incident:*

==**Bir olay (incident)**, uyarıların (alerts) ve ilgili verilerin analizi sonucunda, güvenlik politikasının veya kabul edilebilir kullanım kurallarının ihlali olarak **doğrulanmış veya güçlü şekilde şüphelenilen** durumdur.==
- **Örnekler:**
- Birden fazla uç noktada dosyaları şifreleyen bir fidye yazılımı (ransomware) saldırısı
- Bir saldırganın yetkisiz şekilde kritik sistemlere erişim sağlaması
- Müşteri kişisel verilerinin (PII) harici bir sunucuya sızdırılması (data exfiltration)
- Kimlik bilgisi hırsızlığı ve ağ içinde yatay hareket (lateral movement) gerçekleştirilmesi

**Temel Özellikler:**
- ==Olaylar (incidents) aksiyon gerektirir ve bir Olay Müdahale (IR – Incident Response) sürecini başlatır==
- ==Bir veya birden fazla uyarı (alert) ve olayı (event) içerebilir==
- Mutlaka dokümante edilmeli, analiz edilmeli ve giderilmelidir (remediation).

Bir olay (incident), **incelenmesi, kontrol altına alınması ve çözülmesi gereken doğrulanmış tehdittir.**

![Pasted image 20260617011845.png](subattachment/Pasted%20image%2020260617011845.png)
.
### Log Sources & Telemetry:

#### Types of Log Sources:
Loglama, bir cihaz, sunucu veya ağ üzerinde gerçekleşen sistem ve uygulama olaylarının otomatik olarak kaydedilmesini ifade eder. Bu kayıtlar; işletim sistemleri, uygulamalar ve ağ cihazları tarafından üretilir ve faaliyetler, hatalar, istekler ve davranışlarla ilgili ayrıntıları yakalamak için kullanılır.

Loglama, sistem yönetimi, sorun giderme ve güvenlik operasyonlarında kritik bir rol oynar. Başlıca amaçları şunlardır:
- **Denetim (Auditing):** Kullanıcı eylemlerini ve sistem değişikliklerini sorumluluk takibi için izlemek
- **Sorun giderme (Troubleshooting):** Yazılım veya donanım arızalarını teşhis etmek
- **Davranış izleme (Behavior Monitoring):** Normal ve anormal aktiviteleri anlamak
- **Güvenlik izleme (Security Monitoring):** Yetkisiz erişimleri veya kötü amaçlı faaliyetleri tespit etmek
- **Uyumluluk (Compliance):** Yasal ve düzenleyici gereksinimleri karşılamak (ör. HIPAA, PCI-DSS)

Loglar olmadan, olayları tespit etmek ve bu olayların kök nedenini anlamak neredeyse imkânsız olurdu. Güvenlik izleme ve olay müdahalesi bağlamında loglar genellikle üç ana kaynak kategorisinden gelir:

1. **Uç Nokta Logları (Endpoint Logs)**
2. **Ağ Logları (Network Logs)**
3. **Uygulama Logları (Application Logs)**

*Endpoint Logs:*

Bunlar, iş istasyonları, sunucular, dizüstü bilgisayarlar ve mobil cihazlar gibi bireysel sistemler veya cihazlar tarafından üretilen loglardır.
- **Yaygın Kaynaklar:**
- Windows Olay Günlükleri (Security, Application, System)
- Sysmon logları (sistem etkinliğine dair ayrıntılı telemetri)
- Linux logları (örn. /var/log/syslog, auth.log, Auditd logları)
- Antivirüs ve EDR logları
- Uygulama çökme logları veya süreç izleme araçları

**Olay Müdahalesindeki (IR) Uygulanabilirliği / Önemi:**
- Kullanıcı girişlerini, başarısız giriş denemelerini, süreç çalıştırmalarını ve registry değişikliklerini tespit etmek
- Yanal hareket (lateral movement), kalıcılık (persistence) ve ayrıcalık yükseltme (privilege escalation) faaliyetlerini araştırmak

*Network Logs:*

 Bunlar, sistemler arasındaki trafik hakkında görünürlük sağlayan ağ altyapısı ve izleme araçları tarafından üretilen loglardır.
- **Yaygın Kaynaklar:**
- Güvenlik Duvarı (Firewall) logları (izin/verme kuralları, NAT aktiviteleri)
- Saldırı Tespit/Önleme Sistemleri (IDS/IPS) (örn. Snort, Suricata)
- NetFlow/IPFIX (ağ akışlarına ait özetlenmiş meta veriler)
- Paket yakalamaları (PCAP’ler) (tam trafik incelemesi)
- VPN, DHCP, DNS ve Proxy logları

**Olay Müdahalesindeki (IR) Uygulanabilirliği / Önemi:**
- Komuta-kontrol (C2) trafiğini ve veri sızdırma (data exfiltration) faaliyetlerini tespit etmek
- Hostlar arasındaki yanal hareketi (lateral movement) izlemek
- Yetkisiz dış bağlantıları belirlemek

*Application Logs:*

 Bunlar, uygulama içinde kullanıcı aktivitelerini, hataları ve işlemleri izlemek için yazılım uygulamaları ve servisler tarafından üretilen loglardır.
- **Yaygın Kaynaklar:**
- Web sunucu logları (örn. Apache, Nginx)
- Veritabanı erişim logları
- Kimlik doğrulama sistemleri (örn. LDAP, Active Directory)
- VPN geçitleri ve e-posta geçitleri
- Özel uygulama denetim (audit) logları

**Olay Müdahalesindeki (IR) Uygulanabilirliği / Önemi:**
- Ele geçirilmiş kullanıcı hesaplarını veya kimlik bilgilerini tespit etmek
- Hassas verilere yönelik yetkisiz erişimleri izlemek
- Uygulama katmanı saldırılarını (örn. SQL enjeksiyonu, dosya yükleme saldırıları) tespit etmek

Etkili olay tespiti ve analizi, tam görünürlük ve bağlam sağlamak için bu kaynaklar arasındaki verilerin ilişkilendirilmesine (correlation) dayanır.

![Pasted image 20260617220534.png](subattachment/Pasted%20image%2020260617220534.png)
.
#### Windows Event Loging:

Windows Olay Günlüğü (Windows Event Logging), Microsoft Windows işletim sistemi tarafından sistem etkinliği, uygulama davranışı, güvenlik olayları ve diğer işletim sistemi işlemleri hakkında bilgi kaydetmek ve saklamak için kullanılan yerleşik bir mekanizmadır.

Bu loglar; sistem denetimi, sorun giderme ve güvenlik izleme için kritik bir bileşendir.

1 - **Olay Üretimi (Event Generation)**
Sistemde bir eylem gerçekleştiğinde (örn. bir kullanıcı giriş yaptığında, bir servis başlatıldığında, bir dosya değiştirildiğinde), Windows bir olay (event) üretir.  
Bu olay şunları içerir:
- Benzersiz bir Event ID (Olay Kimliği)
- Bir zaman damgası (timestamp)
- Kaynak (örn. Microsoft-Windows-Security-Auditing)
- Önem/seviye (Information, Warning, Error, Critical)
- Olay verisi (kullanıcı hesabı, süreç, dosya yolu, IP adresi vb.)

2 - **Olay Günlüğü Servisi (Event Logging Service)**
- Windows Event Log servisi (eventlog), bu olayları yakalar ve sistem dizininde .evtx formatında saklanan yapılandırılmış log dosyalarına yazar: `C:\Windows\System32\winevt\Logs\`

3 - **Depolama ve Saklama (Storage & Retention)**
- ==Her log türü (Security, System, Application vb.) ayrı bir **.evtx** dosyası olarak saklanır.==
- Bu loglar; yapılandırılmış ayarlara (boyut, saklama politikası vb.) bağlı olarak döngüsel olarak yeniden yazılabilir (rotasyon), arşivlenebilir veya üzerine yazılabilir.

4 - **Loglara Erişim (Accessing Logs)**
Loglar şu yöntemlerle görüntülenebilir:
- Event Viewer grafik arayüzü (eventvwr.msc)
- PowerShell komutları (örn. Get-WinEvent, Get-EventLog)
- Komut satırı araçları (örn. wevtutil)
- SIEM çözümleri (örn. logların Splunk, ELK gibi sistemlere gönderilmesi) 

*Types of Windows Event Logs:*

1 - **Güvenlik Logları (Security Logs)**
- Sistem erişimi, giriş/çıkış aktiviteleri, hesap yönetimi ve yetki kullanımıyla ilişkilidir.
- Denetim (audit) politikaları aracılığıyla kontrol edilir.
- Güvenlik Denetim alt sistemi (Security Auditing subsystem) tarafından yönetilir.
**Yaygın Event ID’ler:**
- 4624 - Başarılı oturum açma (Successful logon)
- 4625 - Başarısız oturum açma (Failed logon)
- 4670 - Nesne üzerindeki izinlerin değiştirilmesi
- 4688 - Süreç oluşturulması (Process created)

2 - **Sistem Logları (System Logs)**
- Windows sistem bileşenleri ve sürücüler (kernel, sürücüler, servisler vb.) tarafından kaydedilen olaylardır.
- Donanım veya işletim sistemi seviyesindeki sorunların giderilmesi için kullanışlıdır.
 **Yaygın Olay Kaynakları (Event Sources):**
- Service Control Manager
- NTFS
- Kernel-General  vb. 

3 - **Uygulama Logları (Application Logs)**
- Kullanıcı modu uygulamaları tarafından yazılan olaylardır.
- Hata mesajları, başarısızlıklar, uyarılar veya uygulamaya özel log kayıtlarını içerebilir.
- **Örnek kaynaklar:** MSExchange, .NET Runtime, SQLServer

4 - **Kurulum Logları (Setup Logs)**
- Windows Kurulumu, Windows Update veya sistem kurulum bileşenleriyle ilgili yükleme loglarını içerir.

5 - **Yönlendirilmiş Olaylar (Forwarded Events)**
- Uzak Windows sistemlerinden gelen olayların merkezi olarak toplanmasıdır.
- Windows Event Forwarding (WEF) ve yapılandırılmış bir subscription (abonelik) yöneticisi gerektirir.

6 - **Ek Loglar (Microsoft veya 3. Parti Araçlar aracılığıyla)**
- **Sysmon Logları** — Sysinternals Sysmon aracılığıyla süreç, ağ ve sürücü seviyesinde detaylı izleme sağlar
- **Windows Defender Logları** — kötü amaçlı yazılım tespiti ve koruma olaylarını kaydeder
- **PowerShell Operasyonel Logları** — PowerShell komutları ve script aktivitelerini izler
- **Terminal Services Logları** — uzak masaüstü (RDP) ve oturum hizmetleri aktivitelerini kaydeder

*IR Tarafında Kullanım Durumları/Senaryolaru:*

**Kullanıcı Davranışı İzleme (User Behavior Monitoring):** Giriş desenleri, yetkisiz erişimler
**Süreç Takibi (Process Tracking):** Şüpheli veya beklenmeyen program çalıştırmaları
**Yetki Kötüye Kullanımı Tespiti (Privilege Abuse Detection):** Yönetici grubu değişiklikleri, token kötüye kullanımı
**Yanal Hareketin İzlenmesi (Lateral Movement Tracing):** RDP, WinRM üzerinden uzaktan erişim
**Kalıcılık Mekanizması Tespiti (Persistence Mechanism Discovery):** Zamanlanmış görevler, servis kurulumu
##### DEMO:
Logların depolandığı konum:
![Pasted image 20260618211410.png](subattachment/Pasted%20image%2020260618211410.png)

*Event Viewer:*

![Pasted image 20260618211629.png](subattachment/Pasted%20image%2020260618211629.png)
Yukarıda Windows Logs altında günlük türleri görülmektedir. Application seçilirse:

![Pasted image 20260618212358.png](subattachment/Pasted%20image%2020260618212358.png)

Application altında log bilgileri  yukarıdaki gibi görülmektedir., çeşitli filtreler sağ panelden uygulanabilir her bir spesifik logun içeriğine bakılabilir.
#### Linux Logging:

Linux günlükleme (logging), Linux tabanlı sistemlerin olayları, mesajları ve sistem etkinliklerini kaydetme sürecini ifade eder. Bu günlükler, sistem yönetimi, sorun giderme, performans izleme ve güvenlik analizi için hayati öneme sahiptir. Linux, günlükleri yakalamak ve depolamak için metin tabanlı günlük dosyaları, günlükleme servisleri (daemon'lar) ve çekirdek (kernel) düzeyindeki mesajların bir kombinasyonunu kullanır.

==**Daemon**, Linux ve Unix benzeri işletim sistemlerinde arka planda çalışan ve belirli hizmetleri sürekli olarak sağlayan bir programdır. Kullanıcı doğrudan etkileşimde bulunmasa bile sistem çalıştığı sürece görevini yerine getirir. Basitçe söylemek gerekirse **daemon'lar Linux'taki servislerdir**.==
###### Linux’ta Logging Nasıl Çalışır ve Logging Tipleri:

*1 - Olay Üretimi (Event Generation)*
Bir sistem bileşeni, uygulama veya kullanıcı eylemi gerçekleştiğinde bir olay (event) mesajı oluşturulur.

Bu olaylar şunlar olabilir:
- Sistem düzeyindeki mesajlar (ör. servis başlatma/durdurma, çekirdek (kernel) mesajları)
- Uygulama çıktıları (ör. hatalar, erişim günlükleri)
- Güvenlikle ilgili aktiviteler (ör. giriş denemeleri)

*2 - Günlükleme Daemon’ları (Logging Daemons)*  
Günlükleme sistemi, bu olayları günlükleme daemonları aracılığıyla yönlendirir ve depolar. Bunlar şunlardır:
- rsyslog (çoğu modern dağıtımda varsayılan)
- syslog-ng
- systemd ile birlikte kullanılan **journald**

Bu daemonlar şu görevleri yerine getirir:
- Mesajları filtreleme ve işleme
- Öncelik/önem (severity) etiketleme
- Dosyalara, uzak sunuculara veya diğer loglama sistemlerine yönlendirme

syslog, Linux/Unix sistemlerde log mesajlarının nasıl iletileceğini tanımlayan bir standarttır; rsyslog, bu syslog mesajlarını alıp dosyalara yazan, filtreleyen ve gerekirse ağ üzerinden başka sistemlere gönderebilen klasik ve gelişmiş bir log servisidir; journald ise systemd ile gelen modern loglama sistemidir ve logları binary formatta saklayarak journalctl üzerinden kolayca sorgulanabilir, daha yapılandırılmış ve systemd ile entegre bir kayıt yönetimi sunar. syslog-ng ise, syslog tabanlı logları toplayıp işleyen ve çok esnek şekilde yönlendirebilen güçlü bir log daemon’udur.

Geleneksel `syslogd` veya `rsyslog` servisleri, sistem henüz boot aşamasındayken (arka plan servisleri yüklenmeden önce) erken dönem logları toplamakta zorlanıyordu. `journald`, systemd'nin çekirdeğiyle birlikte çalıştığı için **sistem düğmesine basıldığı andan itibaren** her şeyi kaydetmeye başlar.

*3 - Depolama ve Biçimlendirme*

Kayıtlar (loglar), /var/log/ dizini altında düz metin dosyaları olarak saklanır(Debian tabanlı). 

- /var/log/auth.log → Kimlik doğrulama ve yetkilendirme günlükleri
- /var/log/syslog → Genel sistem etkinliği günlükleri
- /var/log/kern.log → Çekirdek (kernel) mesajları
- /var/log/messages → Genel sistem mesajları (systemd dışı) 
vb.

**Arch Linux / Manjaro / modern systemd tabanlı bir sistem** kullanıyorsan:

- **audit/**  
    → Güvenlik denetim logları (auditd varsa)
- **btmp**  
    → Başarısız giriş denemeleri (binary dosya)
- **wtmp**  
    → Başarılı giriş/çıkış kayıtları (login history)
- **lastlog**  
    → Her kullanıcının son giriş zamanı
- **journal/**  
    →  En önemli kısım  
    → systemd journal logları (syslog + auth + kernel hepsi burada birleşir)
- **pacman.log**  
    → Paket yöneticisi logu (Arch sistemlerinde kurulum/güncellemeler)
- **cups/**  
    → Yazıcı (printing) logları
- **libvirt/**  
    → Sanal makine (KVM/QEMU) logları
- **glusterfs/**  
    → Dağıtık dosya sistemi logları
- **swtpm/**  
    → TPM (güvenlik çipi emülasyonu) logları
- **snapper.log**  
    → Snapshot (btrfs snapshot sistemi) logları
- **private/**  
    → systemd journal’ın özel/veri alanı
- **old/**  
    → Eski logların arşivi (bazı sistemlerde rotation sonrası oluşur)

*4 - Loglara Erişim*

Log dosyalarını görüntülemek için **cat, less veya tail** komutları kullanılır.
- **cat, less, tail** → log dosyalarını görüntülemek için kullanılır
- **grep veya awk** → logları aramak ve filtrelemek için kullanılır
- **systemd tabanlı sistemlerde journalctl** → sistem journal loglarını sorgulamak için kullanılır

Örneğin; `journalctl -xe`  systemd tabanlı sistemlerde **son sistem loglarını “detaylı ve açıklamalı hata odaklı” şekilde görüntülemek** için kullanılır.

---

*Types of Linux Log Files:*

**1.Kimlik Doğrulama (Authentication) Log Kayıtları :**
Konum(lar):
- /var/log/auth.log
- /var/log/secure

Giriş denemelerini, SSH erişimlerini ve sudo kullanımını içerir.  
Kaba kuvvet (brute force) saldırılarını, ayrıcalık yükseltme (privilege escalation) girişimlerini ve yetkisiz oturum açmaları tespit etmek için kullanışlıdır.

**2 - Sistem Logları**  
Konum(lar):
- /var/log/syslog
- /var/log/messages

Genel sistem ve servis (daemon) etkinliklerini içerir.  
Servis çökmelerini, sistem hatalarını ve yeniden başlatmaları tespit etmek için kullanışlıdır.

**3 - Kernel Logları**  
Konum:
- /var/log/kern.log

Linux çekirdeğinden gelen mesajları kaydeder (örneğin donanım hataları, sürücü sorunları).

**4 - Uygulama Logları (Application Logs)**

- Konum(lar): Uygulamaya göre değişir, genellikle `/var/log/` dizininde veya özel yollar altında bulunur.

Örneğin:
- /var/log/apache2/access.log
- /var/log/mysql/error.log

Özel veya üçüncü taraf uygulamalar kendi log dosyalarına yazabilir.

**5 - Denetim Logları (Audit Logs)**  
Araç: auditd (Linux Denetim Daemon’u)  
Konum: /var/log/audit/audit.log

Sistem çağrılarını, dosya erişimlerini ve kullanıcı aktivitelerini ayrıntılı (granüler) seviyede takip eder.  
Düzenleyici uyumluluk (compliance) ve detaylı adli analiz (forensics) için kullanılır.

**6 - systemd Günlüğü (Systemd Journal) (varsa)**  
Araç: journald  
Komut: journalctl

Çekirdek loglarını, servis loglarını, kimlik doğrulama olaylarını ve daha fazlasını merkezi bir ikili (binary) günlük içinde toplar.

*Use Cases:*

![Pasted image 20260618224328.png](subattachment/Pasted%20image%2020260618224328.png)

![Pasted image 20260618224442.png](subattachment/Pasted%20image%2020260618224442.png)
.
### Log Collection & Aggregation:

#### Log Collection & Shipping & Aggregation:

![Pasted image 20260620004702.png](subattachment/Pasted%20image%2020260620004702.png)
Merkezi bir loglama hattı (centralized logging pipeline), farklı sistemlerden gelen logların toplandığı, taşındığı, işlendiği, depolandığı ve merkezi bir konumda analiz edildiği mimari ve süreçtir. Bu merkezi konum genellikle bir SIEM (Splunk) ya da bir log analitik platformu (ELK Stack) olur. Olay tespiti, tehdit avcılığı, denetim ve adli inceleme için gereklidir.

![Pasted image 20260620000701.png](subattachment/Pasted%20image%2020260620000701.png)

**Günlük (Log) toplama**, bir BT (Bilgi Teknolojileri) ortamındaki çeşitli sistem, servis ve cihazlardan elde edilen log verilerinin bir araya getirilmesi sürecidir.

Bu loglar şu bileşenler tarafından üretilir:
- **Uç Noktalar** (Örn. Windows, Linux)
- **Ağ Cihazları** (Örn. güvenlik duvarları, yönlendiriciler/router'lar)
- **Uygulamalar** (Örn. web sunucuları, veri tabanları)
- **Güvenlik Araçları** (Örn. antivirüs, IDS/IPS)

Günlük toplamanın birincil amacı; görünürlüğü merkezileştirmek, izlemeyi (monitoring) desteklemek ve analiz ya da uyarı (alerting) süreçlerine hazırlık yapmaktır.

**Günlük (Log) toplama**, merkezi bir log hattının (logging pipeline) ilk adımı olup; izleme, tespit, uyarı ve adli bilişim (forensik) incelemeleri için kritik bir öneme sahiptir.

- Loglar ya **çekilir** (talep üzerine sorgulanır) ya da **itilir** (otomatik olarak gönderilir).
- Toplama işlemi **ajan tabanlı** (örn. Filebeat, Winlogbeat) veya **ajansız** (örn. syslog) olarak gerçekleştirilebilir.
- Loglar, **ham (raw) formatta** toplanabileceği gibi veri alımı (ingestion) esnasında **ayrıştırılabilir (parsed) veya normalleştirilebilir**.

*Push-Based Toplama:*
Push modelinde, kaynak sistem (örn. bir Linux sunucusu) loglarını aktif olarak bir log sunucusu veya SIEM gibi merkezi bir hedefe **gönderir (push).

**Nasıl Çalışır:**
- Uç noktadaki bir log taşıyıcı/ajan (log shipper/agent) logları iletir.
- Loglar TCP/UDP, Beats veya HTTP protokolleri üzerinden gönderilir.
- ==Alıcı sistem pasiftir; gelen logları bekler.==

**Örnekler:**
- Linux üzerindeki **rsyslog**'un logları uzak bir sunucuya itmesi.
- **Winlogbeat**'in Windows Olay Günlüklerini (Event Logs) ELK platformuna itmesi.
- Bir güvenlik duvarının (firewall) logları syslog aracılığıyla bir SIEM'e itmesi.

(**Syslog**, bilgisayar sistemlerinde log (kayıt) mesajlarını toplamak, iletmek ve saklamak için kullanılan standart bir  logging  protokolü ve servis yapısıdır.)

**Avantajları:**
- Gerçek zamanlıya yakın (near real-time) veri iletimi
- Merkezi sistem üzerinde minimum yapılandırma gereksinimi

**Zorlukları / Dezavantajları:**
- Logları gönderecek kaynak sistemin güvenilir olması gerekir
- Ağ (network) sorunları yaşandığında, log iletimi kullanıcıya fark ettirmeden (sessizce) başarısız olabilir

*Pull-Based Toplama:*
Pull (çekme) modelinde, merkezi sistem (ör. SIEM veya log toplayıcı), uç noktalardan logları belirli bir zaman planına veya tetikleyiciye göre **ister ve çeker**.

**Nasıl çalışır:**
- Toplayıcı (collector), kaynak sistemle kimlik doğrulama yapar
- Logları almak için SSH, WMI, API veya paylaşımlı klasörler kullanır
- Agent çalıştırılamayan sistemler için uygundur

**Örnekler:**
- Bir SIEM’in Windows makinelerden WMI üzerinden log çekmesi
- Bir web sunucusundan Apache loglarının SSH/SCP ile alınması
- Ağ cihazlarından SNMP veya API kullanılarak veri toplanması

**Avantajlar (Benefits):**
- Log toplama üzerinde merkezi kontrol sağlar
- Agent kurulmasının mümkün olmadığı veya uygun olmadığı eski (legacy) sistemler için kullanışlıdır

**Zorluklar (Challenges):**
- Ağ üzerinde daha yüksek yük oluşturabilir
- Çekme aralıkları nedeniyle gecikme (latency) oluşabilir
- Kaynak sistemlere güvenli ve güvenilir erişim gerektirir

*Agent-based Toplama:*
Host (ana) sisteme hafif bir agent kurulur. Bu agent logları gerçek zamanlı olarak izler ve bunları bir log işleyiciye veya SIEM’e gönderir. ==Aslında push-baed bir yöntemdir deniilebilir.==

**Nasıl çalışır:**
- Agent, log dosyalarını veya sistem API’lerini okur
- Logları formatlar ve iletir (ör. JSON formatında)
- Gönderim öncesinde metadata veya etiket ekleyebilir

**Örnekler:**
- Linux log dosyaları için Filebeat kullanımı
- Windows Event Log’ları için Winlogbeat kullanımı
- Gelişmiş Windows telemetrisi için NXLog veya Sysmon kullanımı

**Benefits:**
- Verimli ve gerçek zamanlı (real-time) çalışır
- Dayanıklıdır (local buffering ve retry mekanizmaları sayesinde)
- Logları göndermeden önce zenginleştirme (enrichment) veya filtreleme yapabilir

**Zorluklar (Challenges):
- Her uç noktaya kurulum ve bakım gerektirir
- Sıkı kontrol edilen (tightly controlled) ortamlarda güvenlik/uyumluluk endişeleri oluşturabilir

*Agentless yöntemler*

Agentless (agentsiz) yöntemler, kaynak sisteme herhangi bir yazılım (agent) kurulmasını gerektirmez. Bunun yerine, yerleşik (native) protokoller ve açık portlar kullanılarak loglar toplanır.

**Nasıl çalışır:**
- WMI, SSH, syslog veya API sorgulama (polling) kullanılır
- Genellikle collector (toplayıcı) sistem tarafından periyodik olarak erişim sağlanır

**Örnekler:**
- Windows sistemlerden WMI kullanarak log toplama
- Ağ cihazlarından syslog ile log alma
- Bir web uygulamasının audit loglarını REST API üzerinden sorgulama

---

*Log Shipping Nedir?*

Log shipping, toplanan logların kaynak sistemden merkezi bir log analiz platformuna veya SIEM (Security Information and Event Management) sistemine (ör. ELK, Splunk) aktarılması sürecidir.

**Log Shipping’in Önemi**
- Merkezi analiz ve korelasyon yapılmasını sağlar
- Logların ele geçirilmiş sistemlerde değiştirilmesini (tampering) önler
- Gerçek zamanlı uyarı (alerting) ve otomatik tespit mekanizmalarını destekler
- Uzun süreli log saklama ve uyumluluk (compliance) gereksinimlerini karşılar

![Pasted image 20260620004116.png](subattachment/Pasted%20image%2020260620004116.png)

**Yaygın log shipping tools:**

![Pasted image 20260620004245.png](subattachment/Pasted%20image%2020260620004245.png)

*Best Practices:**

- Transit halindeki logları korumak için **TLS şifrelemesi** kullanın.
- Kesinti durumlarında veri kaybını önlemek için logları **yerel olarak buffer (önbelleğe) alın**.
- Destekleniyorsa **kimlik doğrulama ve imza doğrulaması** (signature verification) etkinleştirin.
- Log toplama altyapısını üretim sistemlerinden **ayrı (izole) tutun**.

*Log aggregation*
Log aggregation, farklı kaynaklardan gelen log verilerinin toplanıp **tek bir merkezi sistemde birleştirilmesi** sürecidir. Bu sayede loglar daha kolay **aranabilir, ilişkilendirilebilir (correlate edilebilir), analiz edilebilir ve izlenebilir** hale gelir.

---
*Terminoloji:*

![Pasted image 20260620004804.png](subattachment/Pasted%20image%2020260620004804.png)

![Pasted image 20260620004904.png](subattachment/Pasted%20image%2020260620004904.png)
![Pasted image 20260620005123.png](subattachment/Pasted%20image%2020260620005123.png)

---
#### Log Shipping Protocols & Formats:

Merkezi loglama bağlamında, log shipping protokolleri logların bir kaynaktan (örn. Windows/Linux sistem) bir hedefe (örn. SIEM, ELK stack) nasıl iletildiğini tanımlar.

Log formatları ise log verisinin taşıma ve sisteme alınma (ingestion) sürecinde nasıl yapılandırıldığını belirler.
Bu iki unsur, logların güvenilir şekilde aktarılmasını, güvenli biçimde iletilmesini ve tespit ile analiz için doğru şekilde ayrıştırılmasını sağlar.

![Pasted image 20260620005832.png](subattachment/Pasted%20image%2020260620005832.png)

**Güvenlik Hususları (Security Considerations)**
- Özellikle **TCP üzerinden Syslog, Beats veya HTTP** kullanılırken logların iletim sırasında korunması için **TLS/SSL şifrelemesi** kullanın.
- Agent'ları veya istemcileri **anahtarlar (keys) ya da tokenlar** ile kimlik doğrulamasından geçirin.
- Veri kaybını önlemek için **hız sınırlama (rate limiting)** ve **buffering (tamponlama)** mekanizmaları uygulayın. Bu sayede ağ kesintileri veya sistem yoğunluğu sırasında loglar kaybolmaz.

*Log Formats:*

![Pasted image 20260620010132.png](subattachment/Pasted%20image%2020260620010132.png)

- **Syslog**: Ağ cihazları ve Linux sistemlerde en yaygın kullanılan formattır.
- **JSON**: Günümüzde ELK ve bulut tabanlı log yönetim sistemlerinde en popüler formattır.
- **CEF / LEEF**: SIEM entegrasyonlarını kolaylaştırmak için standart alanlar içerir.
- **Protobuf**: Daha az bant genişliği kullanır ve yüksek performanslı veri iletimi sağlar. Özellikle modern EDR ve adli bilişim (DFIR) araçlarında tercih edilir.
####  Log Collection with Splunk  DEMO:

**Step 1 - Configure Splunk and SERVER01 to receive logs:**

Open Splunk from the desktop and navigate to _Settings_, then _Forwarding and receiving_

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/1.png)

Click on _Add new_ next to **Configure receiving** to add a new receiver. Enter port _9997_ and click _Save_

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/2.png)

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/3.png)

Next, open up Windows Firewall settings to allow traffic on port 9997 through the local firewall.
Go to _inbound rules_ and create a new rule

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/4.png)

Choose the following options to create the rule: - Port - TCP, on port 9997 only - Allow the connection - Enable for all profiles - Name: **Splunk Forwarder**

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/5.png)

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/6.png)

**Step 2 - Install and configure the Splunk Forwarder on DC01:**

Open up RDP to connect to DC01. Use the Domain Admin credentials listed in the lab summary

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/7.png)

Open up the _Tools_ folder on the desktop of DC01 and launch the Splunk Forwarder installer

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/8.png)

Check the box at the top to accept the license agreement, and ensure that **An on-premises Splunk Enterprise instance is selected**, then choose _Customize Options_

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/9.png)

Accept the default installation location, and accept all the defaults on the SSL certificate screen

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/10.png)

Ensure **Local System** is selected for the account that Splunk Forwarder will be installed as

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/11.png)

On the following screen, select **Security Logs** and **Enable AD monitoring** and choose _Next_

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/12.png)

Enter a username for the Splunk administrator account, and then either enter a password or let the installer generate a random password

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/13.png)

**Leave the Deployment Server information empty**

On the **Receiving Indexer** screen, enter the IP address for SERVER01, and the port that you previously configured for the receiver on Splunk (should be 9997)

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/14.png)

Return to SERVER01 (we're done on DC01 for now) and go back to Splunk. Click on _Splunk>Enterprise_ at the top, and then choose _Search & Reporting_ from the navigation bar

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/15.png)

Enter the following search query in the search bar to verify you're receiving logs. Ensure you change the time frame on the right of the search bar to **All time**

`index=* host=DC01`

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/16.png)

After a moment, you should see results returned. If you do not see any events after the search completes, go back and double-check your configuration to ensure all settings are correct.

**Step 3 - Install Splunk Forwarder on LINUX01 and configure to send logs to SERVER01:**

Use Putty to SSH to the Linux server. Use the credentials for the Linux server listed in the lab information to connect.

Once connected via SSH, there are a few prerequisites to complete before installing the forwarder:

- Create a new user to be the owner for the installation:

```bash
sudo useradd -m splunk
```

- Create a variable to easily store the installation location:

```bash
export SPLUNK_HOME="/opt/splunkforwarder"
```

- Create the folder

```bash
sudo mkdir $SPLUNK_HOME
```

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/17.png)

With the prerequisites completed, we can install the forwarder now

```bash
sudo dpkg -i splunkforwarder-9.0.4-de405f4a7979-linux-2.6-amd64.deb
```

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/18.png)

Now that the forwarder is installed, change the ownership of the folder to the user we created earlier:

```bash
sudo chown splunk:splunk $SPLUNK_HOME -R
```

Now change directories into the **$SPLUNK_HOME/bin** directory. **The rest of the commands will not work if this step is not completed**

```bash
cd $SPLUNK_HOME/bin
```

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/19.png)

Start the Splunk Forwarder (accepting the license agreement):

```bash
sudo ./splunk start --accept-license
```

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/20.png)

You will be prompted to create a new administrator for this forwarder. Enter a username and password when prompted. **You will need this information again in a moment**

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/21.png)

The forwarder will take a moment to start, and then it will show its completed startup:

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/22.png)

Next, we need to tell Splunk where to send its logs. Enter the following command to configure the forwarding. Enter the username/password you just created when prompted.

```bash
sudo ./splunk add forward-server 172.31.115.110:9997
```

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/23.png)

Next, we need to tell Splunk what logs to monitor. In our case, we need to monitor the file **/var/log/auth.log**. Use the following command to configure this. If done within a few minutes of the last command, you should not be prompted for the username again.

```bash
sudo ./splunk add monitor /var/log/auth.log
```

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/24.png)

Now, for good measure, restart the Splunk Forwarder to ensure all the new settings are applied

```bash
sudo ./splunk restart
```

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/25.png)

Once the restart is complete (should only take a few seconds), return to the Splunk search console and repeat our previous search, but replacing the host with _ip-172-31-115-111_ this time.

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4740/26.png)

Now that we have all of the logs being sent to the Splunk server, feel free to perform various searches to see what type of data we are capturing.
### SIEM Fundamentals:

#### Introduction to SIEM:

**SIEM (Güvenlik Bilgileri ve Olay Yönetimi)**, bir kuruluşun altyapısı genelinde toplanan günlük (log) ve olay verilerine dayanarak gerçek zamanlı görünürlük, ilişkilendirme (korelasyon), tehdit tespiti ve uyarı mekanizmaları sağlayan merkezi bir platform/çözümdür.

Adından da anlaşılacağı üzere, bir SIEM iki temel yeteneği bir araya getirir:

1. **Security Information Management (SIM) – Güvenlik Bilgileri Yönetimi**
    - Geçmiş verilerin analizi
    - Log (günlük) yönetimi
2. **Security Event Management (SEM) – Güvenlik Olay Yönetimi**
    - Gerçek zamanlı izleme
    - Uyarı ve alarm üretme

`SIEM = SIM + SEM:  Güvenlik Bilgileri Yönetimi + Güvenlik Olay Yönetimi`

**SIEM çözümleri şunları yapabilir:**
- Güncel veya geçmiş olayları ve log verilerini analiz eder, olay korelasyonu gerçekleştirir ve tehdit izleme faaliyetlerini yürütür (**Güvenlik Olay Yönetimi - Security Event Management**).
- Analiz ve raporlama amacıyla farklı kaynaklardan log verilerini toplar, indeksler ve yönetir (**Güvenlik Bilgileri Yönetimi - Security Information Management**).

Daha akıcı bir çeviriyle:

> **SIEM çözümleri**, mevcut veya geçmiş olay ve günlük (log) verilerini analiz ederek olaylar arasında ilişki kurabilir, tehditleri izleyebilir ve tespit edebilir. Ayrıca farklı kaynaklardan gelen log verilerini toplayıp indeksleyerek analiz ve raporlama süreçlerini destekler. Bu sayede hem **Güvenlik Olay Yönetimi (SEM)** hem de **Güvenlik Bilgileri Yönetimi (SIM)** işlevlerini tek bir platformda sunar.


*Popüler SIEM Platformları*

 **Açık Kaynak (Open Source) ve Açıklamaları**
- **Splunk Enterprise Security**  
    Kurumsal ortamlarda yaygın kullanılan, ölçeklenebilir log yönetimi, gerçek zamanlı izleme ve güçlü analiz yetenekleri sunan lider bir ticari SIEM platformudur.
- **IBM Security QRadar**  
    IBM’in amiral gemisi SIEM çözümüdür. Kapsamlı tehdit tespiti, log korelasyonu ve otomatik müdahale özellikleri sunar. IBM’in diğer güvenlik ürünleriyle iyi entegre olur.
- **LogRhythm NextGen SIEM**  
    Log yönetimi, UEBA (User and Entity Behavior Analytics) ve SOAR yeteneklerini birleştirir. Hızlı tehdit tespiti, müdahale ve güçlü uyumluluk özellikleriyle bilinir.
- **Microsoft Sentinel**  
    Azure üzerine inşa edilmiş bulut tabanlı SIEM çözümüdür. Yapay zekâ destekli analiz, ölçeklenebilir veri alımı ve Microsoft ekosistemiyle güçlü entegrasyon sunar.
- **Elastic Security (ELK Stack)**  
    Elasticsearch, Logstash ve Kibana (ELK) üzerine kuruludur. Açık kaynak bileşenler içerir, ancak bazı gelişmiş özellikler ticari lisans gerektirebilir.
- **Wazuh**  
    Tamamen açık kaynak bir güvenlik platformudur. Log analizi, dosya bütünlüğü izleme, saldırı tespiti (IDS) ve uyumluluk raporlama özellikleri sunar. Topluluk desteklidir ve oldukça esnektir. Sistemlerden, sunuculardan, ağ cihazlarından ve uygulamalardan log toplayarak güvenlik olaylarını izler, analiz eder ve tehditleri tespit eder.
    Wazuh kendi başına bir SIEM çözümüdür; ancak logları depolamak ve görselleştirmek için sıklıkla:
	- Elasticsearch veya OpenSearch
	- Kibana veya OpenSearch Dashboards

- **OSSIM (Open Source SIEM)**  
    AT&T Cybersecurity tarafından geliştntroduction to the ELK Stackirilen OSSIM, olay korelasyonu ve tehdit tespiti için çeşitli açık kaynak araçlarını bir araya getirir. Maliyet açısından uygun, giriş seviyesi bir SIEM çözümüdür.
- **Security Onion**  
    Zeek, Suricata, Snort, Wazuh ve ELK Stack gibi araçları birleştiren ücretsiz ve açık kaynak bir Linux dağıtımıdır. Kurumsal düzeyde güvenlik izleme ve log yönetimi sağlar.
- **Graylog**  
    Gerçek zamanlı arama ve uyarı özellikleri sunan açık kaynak bir log yönetim platformudur. Ek özellikler ve eklentilerle SIEM olarak genişletilebilir.
- **OpenSearch**  
    Elasticsearch ve Kibana’nın topluluk tarafından geliştirilen açık kaynak bir çatallamasıdır (fork). Arama, analiz ve görselleştirme yetenekleri sunar ve özel SIEM çözümlerinin temelini oluşturabilir.

*How Works SIEM:*

**SIEM, bir log (günlük) hattı/pipeline sürecini şu temel aşamalarla takip eder:**

 **1. Log Toplama (Log Collection)**

Ortam genelinden log ve olay verileri toplanır:
- Windows / Linux sunucuları
- Güvenlik duvarları (firewall), IDS/IPS sistemleri
- Uygulamalar, uç noktalar (endpoint’ler), kimlik doğrulama sistemleri
- Bulut ve yerinde (on-prem) altyapılar

 **2. Normalizasyon ve Ayrıştırma (Normalization & Parsing)**
Ham log verileri standart bir formata dönüştürülür:
- Loglar yapılandırılmış hale getirilir
- IP adresi, kullanıcı adı, zaman damgası (timestamp) gibi alanlar ayrıştırılır ve çıkarılır

 **3. Birleştirme ve Saklama (Aggregation & Storage)**
Loglar indekslenmiş veritabanlarında depolanır.
- Hızlı arama, raporlama ve denetim (audit) yapılmasını sağlar
- Farklı kaynaklardan gelen loglar bir araya getirilir ve organize edilir

**4. Korelasyon ve Tespit (Correlation & Detection)**
Birden fazla sistemdeki olaylar arasındaki desenleri analiz eder.
- Farklı sistemlerdeki aktiviteleri ilişkilendirir
- Tespit kurallarına göre eşleştirme yapar (ör. brute force + şüpheli giriş = alarm/uyarı)

**5. Uyarı ve Gösterge Panelleri (Alerting & Dashboards)**
- Şüpheli bir aktivite tespit edildiğinde uyarılar (alert) oluşturur.
- SOC (Security Operations Center) analistlerinin izlemesi için görsel paneller (dashboard) sunar.

**6. Arama ve İnceleme (Search & Investigation)**
- Derinlemesine olay incelemesi (deep-dive investigation) yapılmasını sağlar.
- Tehdit avcılığı (threat hunting) ve zaman çizelgesi (timeline) oluşturma süreçlerini destekler.
#### Introduction to the ELK Stack:

*ELK Stack Nedir?*

**ELK Stack**, özellikle log verileri olmak üzere büyük miktardaki verileri gerçek zamanlı olarak **arama, analiz etme ve görselleştirme** amacıyla kullanılan güçlü ve açık kaynaklı bir araçlar paketidir.

**ELK**, aslında **Elastic Stack** teriminin kısaltılmış hâlidir ve yığını (stack) oluşturan temel bileşenlerin baş harflerinden oluşur:
- **E — Elasticsearch**
- **L — Logstash**
- **K — Kibana**

*Bileşenler*
**Elasticsearch (E)**
- Verilerin depolandığı ve indekslendiği arama ve analiz motorudur.
- Çok hızlı arama ve sorgulama imkânı sunar.
- Büyük ölçekli log verilerini işleyebilir.

 **Logstash (L)**
- Veri toplama ve işleme aracıdır.
- Farklı kaynaklardan gelen logları toplar, filtreler ve dönüştürür.
- İşlenen verileri Elasticsearch'e gönderir.

**Kibana (K)**
- Verilerin görselleştirilmesini sağlayan web tabanlı arayüzdür.
- Dashboard, grafik ve raporlar oluşturulmasına olanak tanır.
- Güvenlik analistlerinin logları ve olayları kolayca incelemesini sağlar.

Bu araçlar/bileşenler, **Elastic.co** tarafından geliştirilmiştir ve büyük miktardaki verilerin verimli bir şekilde işlenmesi ve analiz edilmesi için yaygın olarak birlikte kullanılır. ELK bu bileşenlerin bir arada kullanılması nedeniyle  **“stack” (yığın)** olarak da adlandırılır.
Günümüzde **Elastic Stack** terimi daha doğru bir ifade olarak kabul edilmektedir. Çünkü artık veri toplama ve izleme (monitoring) yeteneklerini geliştiren **Beats** ve **Elastic Agent** gibi ek araçları da içermektedir.

*ELK Neden Oluşturuldu:*

Modern BT ortamlarında sistemler şu kaynaklardan çok büyük miktarda günlük (log) verisi üretir:
- Web sunucuları
- Uygulamalar
- İşletim sistemleri
- Güvenlik araçları (ör. güvenlik duvarları ve antivirüs yazılımları)

Bu verileri manuel olarak yönetmek, aramak ve anlamlandırmak neredeyse imkânsızdır. **ELK**, aşağıdaki amaçlarla geliştirilmiştir:
- Birden fazla sistemden gelen log verilerini merkezi bir noktada toplamak.
- Verileri hızlı bir şekilde indekslemek ve aramak.
- Eğilimleri, kalıpları ve anormallikleri görselleştirmek.
- Gerçek zamanlı izleme ve uyarı mekanizmalarını etkinleştirmek.

*ELK Stack'in Temel Amacı*

ELK Stack'in ne amaçla kullanıldığını anlamanın en iyi yolu, onu bir **veri işleme hattı (data pipeline)** olarak düşünmektir:
1. **Çeşitli kaynaklardan log verilerini toplar**  
    (Logstash veya Beats aracılığıyla).
2. **Verileri etkin bir şekilde depolar ve indeksler**  
    (Elasticsearch kullanarak).
3. **Verilerin incelenmesini ve görselleştirilmesini sağlar**  
    (Kibana aracılığıyla).

Stack'i oluşturan bileşenlerin sunduğu esneklik ve uyumluluk sayesinde ELK, aşağıdaki alanlarda yaygın olarak tercih edilen bir çözüm haline gelmiştir:

- **Log yönetimi**
- **Güvenlik izleme**
- **Uygulama performansı izleme (APM)**
- **İş zekâsı**
- **Operasyonel analizler**

![Pasted image 20260622061554.png](subattachment/Pasted%20image%2020260622061554.png)

**ELK Stack**, üç temel bileşenden oluşur: **Elasticsearch**, **Logstash** ve **Kibana**. Bunun yanı sıra, daha gelişmiş log toplama yetenekleri sağlamak amacıyla **Beats** gibi ek araçlar da sıklıkla bu yapıya entegre edilir.
##### ELK Stack'in Temel Bileşenleri:

Her bileşen, veri işleme hattında belirli bir rol üstlenir. Şimdi bunların her birine daha yakından bakalım.

 *1. Elasticsearch – Arama ve Analiz Motoru*
**Elasticsearch**, yatay ölçeklenebilirlik ve gerçek zamanlı performans için tasarlanmış, dağıtık yapıda ve REST tabanlı bir arama ve analiz motorudur.

**Temel Özellikleri**
- Yapılandırılmış ve yapılandırılmamış verileri (loglar, metrikler, metinler vb.) depolar.
- Neredeyse anlık arama ve filtreleme imkânı sunar.
- Güçlü tam metin arama (full-text search) özellikleri sağlayan **Apache Lucene** altyapısı üzerine kurulmuştur.
- Yüksek ölçeklenebilirlik ve hata toleransı sunar.

**Güvenlik Operasyonlarındaki Kullanımı**

Elasticsearch, logların hızlı bir şekilde indekslenmesi ve geri getirilmesi için kullanılır. Bu sayede güvenlik analistleri:
- Uzlaşma Göstergelerini (Indicators of Compromise - IOC) arayabilir,
- Kullanıcı faaliyetlerini takip edebilir,
- Farklı veri kümeleri arasında hızlı geçişler (pivot işlemleri) gerçekleştirebilir,
- Güvenlik olaylarını daha hızlı analiz edebilir.

Bu özellikleri sayesinde Elasticsearch, güvenlik operasyon merkezlerinde (SOC) kritik bir bileşen olarak görev yapar.

*2. Logstash – Veri İşleme Hattı*
**Logstash**, verileri toplayan, dönüştüren ve Elasticsearch'e gönderen sunucu taraflı bir veri toplama (ingestion) aracıdır.

**Temel Özellikleri**
- Syslog, dosyalar, API'ler vb. gibi birden fazla veri kaynağını destekler.
- Grok desenleri (grok patterns) veya koşullu ifadeler kullanarak log verilerini ayrıştırabilir, filtreleyebilir ve zenginleştirebilir.
- Verileri Elasticsearch'e, dosyalara veya **Kafka** gibi mesajlaşma sistemlerine aktarabilir.

**Güvenlik Operasyonlarındaki Kullanımı**
Logstash, farklı kaynaklardan gelen logların standartlaştırılmasına yardımcı olur. Ayrıca:
- Kullanıcı adları,
- IP adresleri,
- Süreç (process) isimleri gibi önemli alanları çıkarır,
- Verilerin temiz ve aranabilir bir formatta Elasticsearch'e aktarılmasını sağlar.

Bu sayede güvenlik ekipleri, farklı sistemlerden gelen logları tek bir formatta inceleyebilir ve daha etkili analizler gerçekleştirebilir.

*Kibana- Veri Görselleştirme Katmanı*
**Kibana**, Elasticsearch'te depolanan verilerin görselleştirilmesini sağlayan kullanıcı arayüzüdür (frontend).

**Temel Özellikleri**
- Etkileşimli panolar (dashboard'lar) ve veri görselleştirmeleri (grafikler, çizelgeler, tablolar) oluşturmayı sağlar.
- Verileri filtrelemek ve aramak için **KQL (Kibana Query Language)** kullanır.
- Verilerin gerçek zamanlı olarak incelenmesini destekler.
- **Elastic Security** içerisinde uyarılar (alerts), tespit kuralları (detection rules) ve zaman çizelgesi tabanlı soruşturmalar (timeline-based investigations) oluşturulmasına olanak tanır.

**Güvenlik Operasyonlarındaki Kullanımı**
Kibana, güvenlik ekiplerinin:
- Şüpheli faaliyetleri gerçek zamanlı panolar üzerinden izlemesine,
- Log verilerindeki eğilimleri ve anormallikleri görselleştirmesine (örneğin, başarısız oturum açma girişimlerindeki ani artışları tespit etmesine),
- Olayları detaylı incelemek için belirli kayıtların derinlemesine analizini yapmasına, olanak sağlar.

Bu özellikleri sayesinde Kibana, güvenlik operasyon merkezlerinde (SOC) izleme, tehdit avcılığı ve olay müdahalesi süreçlerinde kritik bir rol oynar.

*4. Beats (Ek Bileşen) – Hafif Veri Toplama Aracıları*
**Beats**, uç noktalara (endpoints) veya sunuculara kurulan, belirli türdeki verileri toplayıp **Logstash** ya da **Elasticsearch**'e ileten hafif ajanlardır (agents).

**Yaygın Beats Türleri**
- **Filebeat:** Log dosyalarını okur (ör. Apache logları, sistem logları).
- **Winlogbeat:** Windows olay günlüklerini (Event Logs) toplar.
- **Packetbeat:** Ağ trafiğini yakalar ve analiz eder.
- **Metricbeat:** CPU, RAM ve diğer sistem performans metriklerini toplar.

**Güvenlik Operasyonlarındaki Kullanımı**
Beats, uç noktalarda ve sunucularda yaygın olarak kullanılır. Başlıca amacı:
- Çok çeşitli kaynaklardan log ve telemetri verilerini sürekli olarak toplamak,
- Bu verileri yapılandırılmış bir formatta merkezi sisteme iletmek,
- Güvenlik ekiplerinin ihtiyaç duyduğu verilerin kesintisiz şekilde toplanmasını sağlamaktır.

Bu sayede güvenlik operasyon merkezleri (SOC), farklı sistemlerden gelen logları merkezi olarak izleyebilir, analiz edebilir ve olası tehditleri daha hızlı tespit edebilir.

Logstash güçlüdür ancak daha fazla kaynak (CPU, RAM) tüketir. Beats ise:
- Hafiftir.
- Düşük kaynak kullanır.
- Kurulumu kolaydır.
- Verileri gerçek zamanlı gönderir.

Bu nedenle çoğu mimaride sunuculara Beats kurulur ve veriler merkezi sisteme aktarılır.
##### Güvenlik Operasyonlarında(SOC) ELK Stack:

**ELK Stack**, modern Güvenlik Operasyon Merkezlerinde (SOC) merkezi bir rol oynar. Log verilerini toplama, depolama, analiz etme ve görselleştirme yetenekleri sayesinde siber tehditlerin izlenmesi ve bunlara müdahale edilmesi süreçlerinde vazgeçilmez bir araçtır.

![Pasted image 20260622063808.png](subattachment/Pasted%20image%2020260622063808.png)

*Özet:*
ELK Stack, SOC ekiplerine aşağıdaki yetenekleri kazandırır:
- Merkezi log yönetimi
- Gerçek zamanlı güvenlik izleme
- Hızlı tehdit tespiti
- Etkili olay müdahalesi
- Proaktif tehdit avcılığı
- Gelişmiş veri analizi ve görselleştirme

Bu özellikler sayesinde ELK Stack, günümüz siber güvenlik operasyonlarının temel teknolojilerinden biri olarak kabul edilmektedir.

*Örnek:*

![Pasted image 20260622063916.png](subattachment/Pasted%20image%2020260622063916.png)
.

##### DEMO:

###### Senaryo:

Çalıştığınız kuruluş, izinsiz giriş tespit (intrusion detection) yeteneklerini geliştirmek amacıyla bir SIEM çözümü olarak özelleştirilmiş bir **ELK Stack** değerlendirmektedir. SOC yöneticisi, ELK Stack’in yapısını ve tespit (detection) kabiliyetlerini öğrenmenizi görevlendirdi. Ayrıca yaygın saldırgan davranışlarını ELK aramalarına (search sorgularına) dönüştürmenizi istedi.

*Öğrenme Hedefleri*
Bu laboratuvarın amacı, ELK Stack’in mimarisini ve tespit yeteneklerini tanımak ve anlamaktır.

*ELK'e Giriş*
[Elastic](https://www.elastic.co/?utm_source=chatgpt.com) tarafından geliştirilen **ELK**, kullanıcıların günlük (log) kaynaklarını gerçek zamanlı olarak analiz edip inceleyebilmesi için uçtan uca arama ve görselleştirme yetenekleri sunan açık kaynaklı bir yığındır (stack).

ELK, birlikte çalışan üç temel uygulamadan oluşur:

- **Elasticsearch** – Verileri depolayan, indeksleyen ve hızlı arama yapılmasını sağlayan arama ve analiz motoru.
- **Logstash** – Farklı kaynaklardan gelen logları toplayan, işleyen ve Elasticsearch’e aktaran veri işleme aracıdır.
- **Kibana** – Elasticsearch’te depolanan verilerin görselleştirilmesini ve analiz edilmesini sağlayan web tabanlı arayüzdür.

Yüksek seviyede bakıldığında ELK mimarisi aşağıdaki gibidir:

![Content Image](https://assets.ine.com/cybersecurity-lab-images/37b8b3a1-190c-4056-95b9-ae9de63cd8d1/image3.png)
Yoğun işlem gerektiren veya yüksek veri hacmine sahip ortamlarda, **ELK mimarisi**, tamponlama (buffering) ve dayanıklılığı (resilience) artırmak amacıyla **Apache Kafka**, **RabbitMQ** ve **Redis** ile güçlendirilebilir. Güvenliği artırmak için ise **NGINX** kullanılabilir.

Bu bileşenler sayesinde ELK altyapısı daha ölçeklenebilir, daha güvenilir ve yüksek trafik altında daha dayanıklı hale gelir.

![Content Image](https://assets.ine.com/cybersecurity-lab-images/37b8b3a1-190c-4056-95b9-ae9de63cd8d1/image4.png)

Şimdi ELK'nin tüm bileşenlerini daha ayrıntılı inceleyelim.

- **Elasticsearch**, Lucene arama motorunu temel alan ve RESTful API'lerle oluşturulmuş bir NoSQL veritabanıdır. Temel olarak ELK Stack'in indeksleme, depolama ve sorgulama bileşenidir. Kullanıcılara, Logstash tarafından işlenen günlük (log) kayıtları üzerinde gelişmiş sorgular ve analiz işlemleri gerçekleştirme imkânı sunar.
- **Logstash**, log kayıtlarının toplanmasından, dönüştürülmesinden ve taşınmasından sorumlu araçtır. Logstash'in en önemli avantajlarından biri, farklı kaynaklardan gelen verileri bir araya getirebilmesi ve bunları standart bir formata dönüştürebilmesidir. Logstash'in üç temel işlev alanı vardır:

*1. Girdi İşleme (Process Input)*
Log kayıtlarını uzak kaynaklardan alıp makinenin anlayabileceği bir formata dönüştürür. Logstash kayıtları birçok farklı yöntemle alabilir:
- Düz metin dosyalarını (flat files) okuyarak,
- TCP soketleri üzerinden olayları alarak,
- Syslog mesajlarını doğrudan okuyarak.
Logstash girdi işlemesini tamamladıktan sonra bir sonraki aşamaya geçer.

*2. Log Kayıtlarını Dönüştürme ve Zenginleştirme (Transform and Enrich Log Records)*
Logstash, kullanıcıların log kayıtlarının formatını ve hatta içeriğini değiştirmesine olanak tanır.
Özellikle **filter (filtre) eklentileri**, önceden tanımlanmış koşullara bağlı olarak olaylar üzerinde ara işlemler gerçekleştirebilir. Örneğin:
- Alan ekleme veya kaldırma,
- Veri formatını değiştirme,
- IP adreslerinden coğrafi konum bilgisi çıkarma,
- Tarih ve saat alanlarını normalize etme.
Bir log kaydı dönüştürüldükten sonra Logstash bunu sonraki aşamaya gönderir.

*3. Log Kayıtlarını Gönderme (Output)*
İşlenmiş log kayıtları, çeşitli çıktı (output) eklentileri kullanılarak **Elasticsearch**'e gönderilir.

- **Kibana**, Elasticsearch'te bulunan verilerin görselleştirilmesi için kullanılan araçtır. Kibana sayesinde kullanıcılar:
    - Elasticsearch'te saklanan verileri görüntüleyebilir,
    - Bu veriler üzerinde sorgular çalıştırabilir,
    - Sonuçları tablolar, grafikler ve özel panolar (dashboards) aracılığıyla analiz edebilir.

Kibana, özellikle SOC analistleri ve olay müdahale ekipleri için verilerin anlamlandırılmasını büyük ölçüde kolaylaştırır.

> **Not:** **Beats**, ELK Stack'in ek bir bileşenidir. Uzak sistemlerde kurulması gerekir ve bu sistemlerdeki logların Logstash'e gönderilmesini sağlar.

*ELK'te Arama (Search)*

Olay müdahale uzmanları (Incident Responders) olarak, ELK üzerinde geçirdiğimiz zamanın büyük kısmı büyük olasılıkla **Kibana** içerisinde geçecektir. Bu nedenle odak noktamız, Kibana üzerinden sorgular çalıştırmak ve log verileri içerisinde tehdit avcılığı (threat hunting) ile olay inceleme faaliyetleri yürütmek olacaktır.

![Content Image](https://assets.ine.com/cybersecurity-lab-images/37b8b3a1-190c-4056-95b9-ae9de63cd8d1/image5.png)

- **[x]** Kibana sorguları genellikle **AlanAdı:AramaTerimi (FieldName:SearchTerm)** formatında yazılır. Alan adları ve arama terimleri **büyük/küçük harf duyarlıdır (case sensitive)**.
- **[x]** **AND** ve **OR** gibi mantıksal (Boolean) operatörler desteklenir. Bazı durumlarda bu operatörler açıkça yazılmasa bile Kibana tarafından varsayılabilir.
- **[x]** Joker karakterler (**wildcards**, örneğin `*` ve `?`) ve serbest metin (free text) aramaları kullanılabilir. Ancak performans üzerindeki etkileri nedeniyle bunların dikkatli ve mümkün olduğunca sınırlı kullanılması önerilir.

*Bu Laboratuvar Kapsamında*
Bu laboratuvarda, ELK'nin gelişmiş özelliklerinden ziyade **temel Kibana işlemleri ve sorgularına** odaklanacağız. Amaç, ELK tarafından toplanan ve indekslenen verileri daha iyi organize etmeyi, analiz etmeyi ve incelemeyi öğrenmektir.

Bu süreçte şunları öğreneceksiniz:

- Kibana üzerinde temel aramalar yapmak,
- Belirli alanlara göre log kayıtlarını filtrelemek,
- Boolean operatörleri kullanarak daha hassas sorgular oluşturmak,
- Wildcard aramalarından yararlanmak,
- ELK tarafından toplanan veriler içerisinde olayları ve şüpheli aktiviteleri daha hızlı tespit etmek.

Bu temel beceriler, daha sonra gerçekleştirilecek **tehdit avcılığı (Threat Hunting)**, **olay inceleme (Incident Investigation)** ve **tespit mühendisliği (Detection Engineering)** çalışmalarının temelini oluşturacaktır.
###### Tasks:

**Görev 1: Veriyi daha iyi anlamak için uygun gördüğünüz alanları ekleyin**  
Kibana'ya bağlandıktan sonra yalnızca iki sütundan oluşan bir belge (documents) tablosuyla karşılaştığınızı göreceksiniz. Toplanan olayları daha iyi anlayabilmek için faydalı olacağını düşündüğünüz ek alanları tabloya ekleyin.

**Görev 2: Eyleme dönüştürülebilir bir görselleştirme oluşturun**  
Kibana'nın görselleştirme özelliklerini deneyin. Öncelikle veri kümesinde bulunan tüm kullanıcıları belirleyin ve ardından şüpheli veya anormal davranışları hızlıca tespit etmenizi sağlayacak bir görselleştirme oluşturmaya çalışın. Elinizde bulunan verilere dayanarak tespit etmek istediğiniz herhangi bir davranışı seçebilirsiniz.

**Görev 3: Sistem süreçleri gibi adlandırılmış dosyaları tespit edecek bir arama oluşturun**  
Saldırganların kötü amaçlı yazılımlarını meşru Windows süreçleri gibi adlandırarak dikkat çekmemeye çalıştıkları bilinen bir gerçektir. Bu davranışı tespit etmek için bir ELK araması oluşturun.

**İpucu:** Bu dosyalar meşru karşılıklarının bulunduğu dizinlerde değil, farklı konumlarda yer alacaktır.

---

**Görev 4: Windows klasöründeki bir çalıştırılabilir dosyayla etkileşime giren şüpheli servisleri tespit edecek bir arama oluşturun**  
Yeni bir servisin eklenmesi incelenmeye değer bir durumdur. Saldırganlar, istismar (exploitation) ve kalıcılık (persistence) amaçlarıyla sıklıkla Windows servislerinden yararlanırlar.

Saldırganlar tarafından oluşturulan servislerin Windows klasöründeki bir çalıştırılabilir dosya ile etkileşime girmesi sık karşılaşılan bir durumdur. Bu davranışı tespit etmek için bir ELK araması oluşturun.

**İpucu:** Servis oluşturulmasıyla ilişkili Windows Security Log Event ID'lerini ve Windows Event ID'lerini belirleyin. Ayrıca şu kaynağı inceleyin:  
[https://github.com/palantir/windows-event-forwarding/tree/master/AutorunsToWinEventLog](https://github.com/palantir/windows-event-forwarding/tree/master/AutorunsToWinEventLog)

---

**Görev 5: Şüpheli kod enjeksiyonunu tespit edecek bir arama oluşturun**  
Saldırganlar, istismar veya kaçınma (evasion) amaçlarıyla çalışan süreçlere kod enjekte etmeleriyle bilinirler. Mevcut verileri kullanarak bu davranışı tespit edecek bir arama oluşturun.

**İpucu:** Aşağıdaki kaynağı dikkatlice inceleyin (özellikle tespit kısmını):  
[https://attack.mitre.org/techniques/T1055/](https://attack.mitre.org/techniques/T1055/)

Bu kaynaktan edindiğiniz bilgileri ilgili bir Sysmon Event ID ile birleştirin.

---

**Görev 6: Zayıf servis izinleri üzerinden olası ayrıcalık yükseltmeyi (privilege escalation) tespit edecek bir arama oluşturun**  
Windows ortamlarında SYSTEM ayrıcalıklarıyla çalışan servisler görmek yaygındır. Aynı şekilde bu servislerin gevşek izinlere sahip olması da sık rastlanan bir durumdur. Özellikle güvenilmeyen kullanıcıların veya grupların servise ayrıcalıklı erişime ya da servis ikili dosyasının bulunduğu klasör üzerinde izinlere sahip olduğu durumlar görülebilir.

Saldırganlar bu tür zayıf servis izinlerinden yararlanarak ayrıcalıklarını yükseltebilirler.

**İpuçları:**

- Servis oluşturma, yapılandırma ve silme işlemleriyle ilişkili olan **sc** çalıştırılabilir dosyasına odaklanın.
- **start** veya **sdshow** seçeneklerine odaklanın (saldırganlar bir servisin izinleri hakkında ayrıntılı bilgi almak istediklerinde bunları kullanırlar).
- Kendi çalıştırılabilir dosyalarını daha yüksek ayrıcalıklarla çalıştırabilmek için saldırganların **sc** komutunun başka bir seçeneğini değiştirmeleri gerekir. Bunun hangi seçenek olabileceğini düşünün.

---

**Görev 7: Olası Windows oturum ele geçirme (session hijacking) faaliyetlerini tespit edecek bir arama oluşturun**  
Tasarım gereği, SYSTEM seviyesinde komut çalıştırma yetkisine sahip ayrıcalıklı bir Windows kullanıcısı, oturum açmış herhangi bir kullanıcının RDP oturumunu parola girmeden ele geçirebilir. Bu davranış ve temel nedeni aşağıdaki kaynakta açıklanmaktadır:

[http://www.korznikov.com/2017/03/0-day-or-feature-privilege-escalation.html](http://www.korznikov.com/2017/03/0-day-or-feature-privilege-escalation.html)

Bu yöntemi kullanarak gerçekleştirilen olası Windows oturum ele geçirme faaliyetlerini tespit edecek bir arama oluşturun.

**İpucu:** Saldırganların bu amaçla kullandığı Windows çalıştırılabilir dosyası **tscon**'dur.

---

**Görev 8: SYSTEM ayrıcalıklarıyla çalıştırılan whoami komutunu tespit edecek bir arama oluşturun**  
Saldırganlar bir sisteme erişim sağladıklarında genellikle sahip oldukları erişim seviyesini belirlemek için **whoami** gibi komutlar çalıştırırlar. Bu saldırgan davranışından yararlanarak ihlalleri tespit edebilirsiniz.

SYSTEM seviyesindeki ayrıcalıklarla çalıştırılan **whoami** komutunu tespit edecek bir arama oluşturun.

---

**Görev 9: LSASS tarafından Microsoft imzası taşımayan bir kütüphanenin yüklenmesini tespit edecek bir arama oluşturun**  
Bir kullanıcı Windows sistemine giriş yaptığında, **Local Security Authority Subsystem Service (LSASS)** sürecinin belleği kullanıcı kimlik bilgileri ve diğer hassas bilgilerle dolu olur. Bu nedenle LSASS süreci yakından izlenmesi gereken bir süreçtir.

LSASS sürecinin Microsoft tarafından imzalanmamış bir kütüphaneyi (DLL) yüklediği durumları tespit edecek bir arama oluşturun.

**İpucu:** Sysmon, belirli bir süreç tarafından yüklenen DLL'leri izlemeye yardımcı olabilecek bir Event ID içerir.
###### Çözüm:

**Kali Machine**

![Content Image](https://assets.ine.com/content/threat-hunting-professional/Effectively_Using_the_ELK_Stack/1.jpg)

Below, you can find solutions for every task of this lab. Remember though, that you can follow your own strategy (which may be different from the one explained in the following lab.

*Task 1: Add any fields you see fit to enhance your understanding of the data*

Once you are connected to Kibana, first change the time picker to **Last 15 years** and then submit an empty search. You should come across the following.

![Content Image](https://assets.ine.com/content/threat-hunting-professional/Effectively_Using_the_ELK_Stack/2.jpg)

As we can see, the documents (or events if you like) table consists of two columns only. We can enhance our understanding of the gathered events by adding more fields. To do so, we simply click on **Available Fields** and then click the add button that appears next to each field upon mouse hover.

![Content Image](https://assets.ine.com/content/threat-hunting-professional/Effectively_Using_the_ELK_Stack/3.jpg)

A good start would be adding the **event_id** field and the **computer_name** field. Then, the results will look like the ones depicted below.

![Content Image](https://assets.ine.com/content/threat-hunting-professional/Effectively_Using_the_ELK_Stack/4.jpg)

Go through each available field and experiment with how documents/events are presented until you feel comfortable enough to start your analysis.
At any time, you can remove an added field simply by hovering over it and pressing the remove button that appears.

![Content Image](https://assets.ine.com/content/threat-hunting-professional/Effectively_Using_the_ELK_Stack/5.jpg)

*Task 2: Create an actionable visualization*

To identify all users included in the dataset you can start by submitting an empty search, expanding **Available Fields** and then inspecting the **event_data.User** field. If you do you so will come across the below.

![Content Image](https://assets.ine.com/content/threat-hunting-professional/Effectively_Using_the_ELK_Stack/6.jpg)

Do you notice that _500 records_ message? This is because, by default, results are limited to 500 records. You can change that by going to the **Management** tab and then clicking **Advanced Settings**, but let's create a visualization instead.

To do so, click on the **Visualize** tab and press the button with the cross.

![Content Image](https://assets.ine.com/content/threat-hunting-professional/Effectively_Using_the_ELK_Stack/7.jpg)

Then, click on **Data Table**.

![Content Image](https://assets.ine.com/content/threat-hunting-professional/Effectively_Using_the_ELK_Stack/8.jpg)

Now, click on the **logstash-*** index...

![Content Image](https://assets.ine.com/content/threat-hunting-professional/Effectively_Using_the_ELK_Stack/9.jpg)

and submit the search below.

```
event_data.User:*
```

The search above can be translated as **winlog.event_data.User:"exists"**. This means that it will provide us with all the documents that contain the specified field. To identify all users, we need to create an aggregation. To create one, click the **Split Rows** tab and choose **Terms** from the Aggregation drop-down menu. On the **Field** drop-down menu choose **winlog.event_data.User.keyword**. Finally, click the play button on your upper right.

![Content Image](https://assets.ine.com/content/threat-hunting-professional/Effectively_Using_the_ELK_Stack/10.jpg)

You should now see the below

![Content Image](https://assets.ine.com/content/threat-hunting-professional/Effectively_Using_the_ELK_Stack/11.jpg)

These results above do not contain all users, but only five of them. Why so? This is because of the default **Size** of the aggregation we created being five. To see all users we can specify a larger size like fifty (50) and then press the play button once again.

![Content Image](https://assets.ine.com/content/threat-hunting-professional/Effectively_Using_the_ELK_Stack/12.jpg)

You can save this visualization if you like by pressing **Save** on your upper right and specifying a name.

If we would like a more actionable visualization we can focus, for example, on the [Windows Security Log Event ID 4776](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4776) and the [Windows Security Log Event ID 4625](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625) events. Both of them can be used to identify unsuccessful logins.

Suppose that we want to be able to see when unsuccessful login attempts occurred.
First we have to create the appropriate ELK search.
One viable search is the below.

```
(event_id:4776 AND -keywords:"Audit Success") OR event_id:4625
```

Event ID 4625 is related solely to unsuccessful login attempts, but Event ID 4776 is related to computers attempting to validate the credentials for an account. When a successful login attempt occurs the corresponding Event ID 4776 document will contain an "_Audit Success_" keyword and an Error Code "_0x00_" (see below).

![Content Image](https://assets.ine.com/content/threat-hunting-professional/Effectively_Using_the_ELK_Stack/12_1.png)

Obviously we want those out, hence the _AND -keywords:"Audit Success"_ part of the search.
To create such a visualization we click **Visualize,** we press the button with the cross and we choose **Area**

![Content Image](https://assets.ine.com/content/threat-hunting-professional/Effectively_Using_the_ELK_Stack/12_2.png)

Then, we click on the **logstash-*** index, we submit the search above and we click on **X-Axis**.

There, we choose **Date Histogram** on the **Aggregation** drop-down menu, **@timestamp** on the **Field** drop down menu and **Monthly** on the **Interval** drop-down menu. If you do so and press the play button, you should see the following.

![Content Image](https://assets.ine.com/content/threat-hunting-professional/Effectively_Using_the_ELK_Stack/12_3.png)

*Task 3: Create a search to identify files that are named like system processes*

The important fields to focus on are **event_data.Image** and **event_data.TargetFilename**.
A viable search to detect files that are named like legitimate Windows processes but are located in a path other than the expected one is the below.

```
( event_data.Image:("*\\rundll32.exe" "*\\svchost.exe" 
"*\\wmiprvse.exe" "*\\wmiadap.exe" "*\\smss.exe" "*\\wininit.exe" "*\\taskhost.exe" "*\\lsass.exe" "*\\winlogon.exe" "*\\csrss.exe" "*\\services.exe" "*\\svchost.exe" "*\\lsm.exe" "*\\conhost.exe" "*\\dllhost.exe" "*\\dwm.exe" "*\\spoolsv.exe" "*\\wuauclt.exe" "*\\taskhost.exe" "*\\taskhostw.exe" "*\\fontdrvhost.exe" "*\\searchindexer.exe" "*\\searchprotocolhost.exe" "*\\searchfilterhost.exe" "*\\sihost.exe") AND -event_data.Image:("*\\system32\\*" "*\\syswow64\\*" "*\\winsxs\\*") ) OR ( event_data.TargetFilename:("*\\rundll32.exe" "*\\svchost.exe" "*\\wmiprvse.exe" "*\\wmiadap.exe" "*\\smss.exe" "*\\wininit.exe" "*\\taskhost.exe" "*\\lsass.exe" "*\\winlogon.exe" "*\\csrss.exe" "*\\services.exe" "*\\svchost.exe" "*\\lsm.exe" "*\\conhost.exe" "*\\dllhost.exe" "*\\dwm.exe" "*\\spoolsv.exe" "*\\wuauclt.exe" "*\\taskhost.exe" "*\\taskhostw.exe" "*\\fontdrvhost.exe" "*\\searchindexer.exe" "*\\searchprotocolhost.exe" "*\\searchfilterhost.exe" "*\\sihost.exe") AND -event_data.TargetFilename:("*\\system32\\*" "*\\syswow64\\*" "*\\winsxs\\*") )
```


_AND -event_data.Image_ is excluding the expected paths.

_event_data.TargetFilename_ is used in case the file included in the event_data.Image field interacted with another file. For example, if PowerShell downloaded a file named 65536.exe you would see the below.

​ **event_data.Image**: C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe
​ **event_data.TargetFilename**: C:\Users\PhisedUser\AppData\Local\Temp\65536.exe

If you submit the search above, you should see 6 hits.

![Content Image](https://assets.ine.com/content/threat-hunting-professional/Effectively_Using_the_ELK_Stack/13.jpg)

If you are not able to see the exact same result representation, you can add the respective fields by following the steps mentioned in task 1.

*Task 4: Create a search to identify suspicious services interacting with an executable from the Windows folder*

When it comes to suspicious service detection the [Windows Security Log Event ID 4697](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4697) and the [Windows Event ID 7045](https://logrhythm.com/blog/detecting-rogue-processes-in-the-services-session/) events will prove useful. The same applies for Autoruns logs.

A viable search to identify suspicious services interacting with an executable from the windows folder is the following.

```
(event_id:("4697" "7045") OR (log_name:Autoruns AND event_data.Category:Services) ) AND 
event_data.CommandLine.keyword:/.*%[s|S][y|Y][s|S][t|T][e|E][m|M][r|R][o|O][o|O][t|T]%\\[^\\]*\.exe/ AND -event_data.CommandLine:(*paexe* *psexesvc* *winexesvc* *remcomsvc*)
```

_event_id:("4697" "7045")_ is used to identify services being installed.

_log_name:Autoruns AND event_data.Category:Services_ is used to identify auto-start services detected by the [Autoruns](https://docs.microsoft.com/en-us/sysinternals/downloads/autoruns) MS tool. [_event_data.Category:Services_ is used to limit the Autorun-derived documents to those only related to services]

`-event_data.CommandLine:(*paexe* *psexesvc* *winexesvc* *remcomsvc*)` excludes services that interact with expected Windows executables inside the Windows folder.

If you submit the search above, you should see 7 hits.

![Content Image](https://assets.ine.com/content/threat-hunting-professional/Effectively_Using_the_ELK_Stack/14.jpg)

*Task 5: Create a search to identify suspicious code injection*

Sysmon contains a _CreateRemoteThread_ event (Event ID 8) that detects when a process creates a thread in another process. Malware usually do that so that the target process can load a malicious DLL (whose path is written in the virtual address space of the target process) or a malicious portable executable.

![Content Image](https://assets.ine.com/cybersecurity-lab-images/37b8b3a1-190c-4056-95b9-ae9de63cd8d1/image22.png)

It should be noted that remote threads can be created on a Windows system for legitimate purposes as well. Such an example is _EtwpNotificationThread_, which is related to threads (thread entry points actually) being "created" in the context of a process, so that certain tasks can be performed on behalf of the kernel.

To conclude the task, a viable search to identify suspicious code injection (based on Sysmon's Event ID 8) is the following.

```
event_id:8 AND source_name:"Microsoft-Windows-Sysmon" AND -(event_data.SourceImage:"*\\VBoxTray.exe" AND event_data.TargetImage:"*\\csrss.exe") AND -(event_data.StartFunction:EtwpNotificationThread AND event_data.SourceImage:"*\\rundll32.exe")
```

If you submit the search above, you should see 53 hits.

![Content Image](https://assets.ine.com/content/threat-hunting-professional/Effectively_Using_the_ELK_Stack/15.jpg)

If you are not able to see the exact same result representation, you can add the respective fields by following the steps mentioned in task 1.

[_wce_](https://www.ampliasecurity.com/research/wcefaq.html) that you see on the **event_data.SourceImage** field is a known [Credential Dumping](https://attack.mitre.org/techniques/T1003/) tool that targets the Local Security Authority Subsystem Service (LSASS) process (whose memory contains a variety of credentials).

*Task 6: Create a search to identify possible privilege escalation via weak service permissions*

As mentioned in this task's description attackers will interact with the **sc** Windows executable in order to identify if a service has weak permissions and if they have any kind of privileged access over it.

If they have enough privileges, attackers may also attempt to specify an executable of their own to be executed by the insufficiently secure service. This can be done again through the **sc** executable and the **config** option (binPath = 

We can search for possible privilege escalation via weak service permissions as follows.

```
event_data.Image:"*\\sc.exe" AND (event_data.CommandLine:(*start* *sdshow*) OR (event_data.CommandLine:*config* AND event_data.CommandLine:*binPath*)) AND event_data.IntegrityLevel:Medium
```

_event_data.IntegrityLevel:Medium_ ensures that we don't get results from privileged users (such as admins) performing legitimate service tasks.

If you submit the search above, you should see 3 hits.

![Content Image](https://assets.ine.com/content/threat-hunting-professional/Effectively_Using_the_ELK_Stack/16.jpg)

If you are not able to see the exact same result representation, you can add the respective fields by following the steps mentioned in task 1.

*Task 7: Create a search to identify possible Windows session hijacking*

As already mentioned in this task's description we can focus on any **tscon** invocation. More specifically, we are interested in any **tscon** invocation with SYSTEM-level privileges.

A viable search to identify possible Windows session hijacking via the described attacker technique is the below.

```
event_data.Image:"*\\tscon.exe" AND event_data.User:"NT AUTHORITY\\SYSTEM"
```

Alternatively, you can use the following search.

```
event_data.Image:"*\\tscon.exe" AND (event_data.LogonId:0x3e7 OR event_data.SubjectLogonId:0x3e7 OR event_data.User:"NT AUTHORITY\\SYSTEM")
```

If you submit any of the searches above, you should see 1 hit.

![Content Image](https://assets.ine.com/content/threat-hunting-professional/Effectively_Using_the_ELK_Stack/17.jpg)

If you are not able to see the exact same result representation, you can add the respective fields by following the steps mentioned in task 1.

*Task 8: Create a search to identify the whoami command being executed with System privileges*

It is quite trivial to create a search to detect the whoami command being executed with SYSTEM-level privileges.

A viable search is the following.

```
event_data.Image:"*\\whoami.exe" AND (event_data.LogonId:0x3e7 OR event_data.SubjectLogonId:0x3e7 OR event_data.User:"NT AUTHORITY\\SYSTEM")
```

The LogonIds used in this and the previous tasks are usually met when SYSTEM-level access is involved.
If you submit the search above, you should see 4 hits.

![Content Image](https://assets.ine.com/content/threat-hunting-professional/Effectively_Using_the_ELK_Stack/18.jpg)

If you are not able to see the exact same result representation, you can add the respective fields by following the steps mentioned in task 1.

*Task 9: Create a search to identify LSASS loading a library not signed by Microsoft*

Sysmon's _Event ID 7: Image loaded_ can be used to monitor the DLLs being loaded by a specific process. Thankfully this event contains information about the library's signature in its data (_Signature_ entry).

A viable search to identify LSASS loading a library not signed by Microsoft is the following.

```
event_id:7 AND event_data.Image:"*\\lsass.exe" AND -event_data.Signature:*Microsoft*
```

If you submit the search above, you should see 54 hits.

![Content Image](https://assets.ine.com/content/threat-hunting-professional/Effectively_Using_the_ELK_Stack/19.jpg)

If you are not able to see the exact same result representation, you can add the respective fields by following the steps mentioned in task 1.
The DLL being loaded (_wceaux.dll_) is the one the credential dumping tool you identified in task 5 uses to gather or alter credentials.
#### Introduction to Splunk for Security Operations:
Splunk, bir **Güvenlik Bilgileri ve Olay Yönetimi (SIEM)** aracı ve **veri analitiği platformudur**.

Sunucular, ağ cihazları, uygulamalar ve güvenlik araçları gibi çeşitli kaynaklardan verileri toplar (içe aktarır) ve bu verileri **aranabilir** ve **eyleme dönüştürülebilir** hâle getirir. Splunk'u, **makine verileriniz için dev bir arama motoru** olarak düşünebilirsiniz.

Splunk aşağıdaki veri türlerini işler:
- İşletim sistemlerinden gelen **günlük (log) dosyaları**.
- Güvenlik duvarları (firewall), **IDS/IPS** ve antivirüs sistemlerinden gelen **uyarılar (alerts)** ve **telemetri verileri**.
- Web sunucuları, veritabanları ve API'ler dâhil olmak üzere **uygulama günlükleri (application logs)**.
- **AWS**, Microsoft Azure ve Google Cloud Platform (GCP) gibi bulut altyapılarından gelen günlük kayıtları.

Temel olarak, **günlük (log) veya olay (event) üreten her türlü kaynak**, Splunk tarafından alınabilir (ingest edilebilir) ve analiz edilebilir.

+ Real-time alerting on suspicious behavior Business Intelligence + Analyzing user behavior + Tracking KPIs using machine data Compliance + Ensuring log retention and audit trails + Automating compliance reporting

*Splunk Kullanım Alanları*

**1. IT Operasyonlarının İzlenmesi (IT Operations Monitoring)**
- Performans sorunlarını tespit etme ve giderme
- Sistem çalışma süresi (uptime) ve uygulama sağlığını izleme

**2. Güvenlik İzleme (Security Monitoring)**
- Tehditleri tespit etme ve analiz etme
- Şüpheli davranışlar için gerçek zamanlı uyarılar oluşturma

**3. İş Zekâsı (Business Intelligence)**
- Kullanıcı davranışlarını analiz etme
- Makine verileri üzerinden KPI’ları (Anahtar Performans Göstergeleri) takip etme

**4. Uyumluluk (Compliance)**
- Log saklama ve denetim izlerini (audit trails) sağlama
- Uyumluluk raporlamasını otomatikleştirme

Temel olarak Splunk, **hem teknik operasyonları hem de güvenlik ve iş analitiğini tek bir platformda birleştiren güçlü bir veri analiz aracıdır.**

*Splunk Nasıl Çalışır?*

==**1 - Veri Toplama (Data Ingestion)**==  
Öncelikle Splunk, çeşitli kaynaklardan verileri toplar. Bu kaynaklar şunlardır:

- **Sunucular** (sistem logları)
- **Ağ cihazları** (firewall’lar, router’lar)
- **Uygulamalar** (web ve veritabanı logları)
- **Bulut servisleri** (AWS CloudTrail, Azure Monitor)
- **Güvenlik araçları** (antivirüs, EDR, IDS/IPS sistemleri)

**Forwarder (İletici) bileşenleri:**
- **Universal Forwarder (UF):**  
    Hafiftir, sadece veriyi toplar ve iletir (işleme yapmaz).
- **Heavy Forwarder (HF):**  
    Veriyi indeksleyiciye göndermeden önce **parse edebilir (ayrıştırabilir) ve kısmen işleyebilir**.

==**2 - İndeksleme (Indexing)**==
Veri Splunk’a ulaştıktan sonra **parçalanır (parse edilir)** ve indekslere kaydedilir.

**Parsing (Ayrıştırma):**  
Splunk, ham veriyi **olaylara (events)** böler, zaman damgaları (timestamps) ekler ve **anahtar-değer çiftlerini (key-value pairs)** çıkarır.

**Indexing (İndeksleme):**  
Ayrıştırılmış veriler, **zaman tabanlı (time-series) indeksler** içine kaydedilir. Bu sayede veriye hızlı şekilde erişim sağlanır.

**Örnek:**  
Tek bir firewall log kaydı, şu bilgilere sahip aranabilir bir olaya dönüşür:
- Zaman damgası (timestamp)
- Kaynak IP (source IP)
- Hedef IP (destination IP)
- Yapılan işlem (allowed / blocked vb.)
Sonuç olarak Splunk, ham log verisini **anlaşılır, aranabilir ve analiz edilebilir olaylara** dönüştürür.

==**3 - Arama ve Görselleştirme (Search & Visualization)**==
**SPL (Search Processing Language):**
- Veriyi filtrelemek, ilişkilendirmek ve analiz etmek için kullanılan özel sorgu dilidir.
- Örnekler:
    - `index=firewall action=blocked`
    - `stats count by src_ip`

**Dashboard (Gösterge Panelleri):**
- Grafikler, çizelgeler ve tablolar kullanarak **gerçek zamanlı görselleştirme** sağlar.
- Sistem sağlığını izlemek, anormallikleri tespit etmek ve raporlama yapmak için kullanılır.
- Eşik değerler (threshold) belirlenerek uyarılar oluşturulabilir.
    - Örnek: "5 dakika içinde başarısız login sayısı 10’u geçerse alarm ver"
Özetle Splunk, veriyi sadece saklamakla kalmaz; onu **sorgulanabilir, analiz edilebilir ve görselleştirilebilir bilgiye dönüştürür.**

---

*Splunk’un Farklı Sürümleri*

Splunk, farklı kullanım senaryolarına, organizasyon büyüklüklerine ve kurulum tercihlerine göre çeşitli sürümler sunar.

 ==**1. Splunk Free (Ücretsiz Sürüm)**==
Splunk Enterprise’ın sınırlı bir versiyonudur.

**Temel Özellikler:**
- Tek kullanıcı erişimi
- Günde maksimum **500 MB veri indeksleme**
- Kullanıcı kimlik doğrulama (authentication) ve **rol tabanlı erişim kontrolü yoktur (RBAC yoktur)**

**Kullanım Amacı:**
- Küçük ölçekli testler
- Kişisel öğrenme ve deneme ortamları

==**2. Splunk Enterprise**==
Tam özellikli, **yerinde (on-premises)** kurulan Splunk çözümüdür.

**Temel Özellikler:**
- Lisansa bağlı olarak **sınırsız veri indeksleme**
- **Kümeleme (clustering)**, ölçekleme (scaling) ve **dağıtık arama (distributed search)** desteği
- **Rol tabanlı erişim kontrolü (RBAC)**
- Tüm Splunk uygulamaları (apps) ve premium çözümlerle uyumluluk

**Kullanım Amacı:**
- Orta ve büyük ölçekli işletmeler
- Karmaşık IT ve güvenlik ortamları

**Enterprise Futures:**

**1. Security Posture Dashboards**
- Kuruluşun güvenlik durumuna dair üst düzey (high-level) bir görünüm sunar.
- Başarısız giriş denemeleri (failed logins), kötü amaçlı yazılım tespitleri (malware detections), veri sızdırma girişimleri (data exfiltration attempts) gibi olaylar için paneller içerir.
- Farklı güvenlik alanlarındaki tehditleri gerçek zamanlı ve görsel olarak  gösterir.

**2. Correlation Searches (Korelasyon Aramaları)**
- Birden fazla log kaynağını ve olayı ilişkilendirerek şüpheli desenleri (patterns) tespit eder.
- Brute force saldırıları, lateral movement (ağ içinde yatay hareket) ve veri sızdırma gibi senaryolar için önceden hazırlanmış kullanım senaryoları (use cases) içerir.
- Analistler, kendi ortamlarına özel özel kurallar (custom rules) oluşturabilir.

**3. Risk-Based Alerting (RBA)**
- Varlıklara (assets) ve kullanıcılara, yaptıkları aktivitelere göre risk puanı (risk score) atar.
- Çok fazla uyarı (alert fatigue) sorununu azaltır; en yüksek riskli davranışları önceliklendirir.
- Olayların bağlamına göre (context-aware) daha akıllı ve hedefli inceleme (investigation) yapılmasını sağlar.

 **4. Threat Intelligence Framework (Tehdit İstihbarat Çerçevesi)**
- STIX/TAXII, MISP, VirusTotal gibi kaynaklardan gelen tehdit beslemelerini (threat feeds) içeri alır ve standartlaştırır (normalize eder).
- Gelen verileri bilinen IOC’ler (Indicators of Compromise) ile eşleştirir: IP adresleri, domainler, hash değerleri vb.
- Tehditleri otomatik olarak zenginleştirir (enrichment) ve önceliklendirir (triage).

 **5. Incident Review & Workflows (Olay İnceleme ve İş Akışları)**
- Güvenlik olaylarını triage etmek (önceliklendirmek), atamak ve çözmek için merkezi bir kontrol paneli sunar.
- Analistler olayları inceleyebilir,yorum ekleyebilir (comments) ve gerektiğinde üst seviyeye eskalasyon yapabilir.
- Güvenlik operasyonlarını kolaylaştırır ve ekipler arası iş birliğini (collaboration  artırır.

**6. MITRE ATT&CK Entegrasyonu**
- Tespit edilen olayları ve alarmları MITRE ATT&CK çerçevesindeki taktik ve tekniklerle eşleştirir.
- Analistlerin saldırının nasıl ilerlediğini (attack progression) anlamasına yardımcı olur.
- Güvenlik kapsamındaki eksiklikleri (coverage gaps) tespit etmeyi kolaylaştırır.

### Detection Engineering:

***Detection Engineering***

Detection Engineering, bir ortamda şüpheli veya kötü niyetli davranışları tespit eden algılama mantıklarının tasarlanması, geliştirilmesi, test edilmesi ve iyileştirilmesi disiplinidir. Detection Engineering, bir saldırıyı veya şüpheli davranışı fark edecek güvenlik kurallarını ve alarmlarını tasarlama işidir.
 
Olay Müdahalesi (Incident Response - IR) bağlamında, tehdit istihbaratı, gerçek dünya saldırıları ve eyleme dönüştürülebilir güvenlik alarmları arasındaki boşluğu kapatan stratejik ve taktiksel katmandır.

Detection Engineering, olay müdahale ekiplerinin zamanında, ilgili ve yüksek doğrulukta alarmlarla donatılmasını sağlayarak aşağıdakilere olanak tanır:

- Saldırgan davranışlarını saldırı zincirinin erken aşamalarında tespit etmek.
- Sistemde kalış süresini (dwell time) en aza indirmek.
- İlk inceleme (triage) ve sınırlandırma (containment) süreçlerini hızlandırmak.

*Detection Engineering'in Olay Müdahalesindeki (IR) Rolü*
**1. Olay Öncesi (Pre-Incidetn | Hazırlık)**
- Bilinen tehdit aktörlerinin TTP'lerine (Taktikler, Teknikler ve Prosedürler) dayalı algılama kuralları oluşturulur ve devreye alınır (ör. MITRE ATT&CK).
- Saldırı simülasyonları gerçekleştirilir ve tehdit emülasyonu veya purple teaming çalışmalarıyla kurallar iyileştirilir.

**2. Olay Sırasında (During Incident | Tespit ve Analiz)**
- Belirli saldırgan davranışlarına dayalı olarak alarm mantığı tetiklenir.
- Olay müdahale ekipleri, soruşturmaları yönlendirmek, alarmları doğrulamak ve ihlalin kapsamını belirlemek için bu tespitlere güvenir.

**3. Olay Sonrası (Çıkarılan Dersler)**
- Müdahale ekipleri, algılamadaki eksiklikleri analiz eder ve elde edilen bulguları kural mantığını ve alarm kapsamını geliştirmek amacıyla geri besleme olarak kullanır.

**Neden Önemlidir?**
Detection Engineering yalnızca arka planda yürütülen teknik bir görev değildir; proaktif, hızlı ve doğru olay müdahalesini mümkün kılan iş birliğine dayalı bir fonksiyondur.

Detection Engineering'i anlayan olay müdahale uzmanları:
- Alarmların nasıl oluşturulduğunu ve gerçekte neyi temsil ettiğini daha iyi kavrayabilir.
- Algılama kurallarının ayarlanması (tuning) ve doğrulanmasına (validation) katkıda bulunabilir.
- Gerçek saldırı senaryolarına dayanarak algılama stratejilerinin önceliklendirilmesine ve geliştirilmesine yardımcı olabilir.

*Detection Engineering'in Temel Yetkinlikleri*

**1. Algılama Kuralları Yazma ve Test Etme**
Aşağıdaki teknolojiler kullanılarak algılama mantıkları geliştirilir:
- SPL (Splunk)
- KQL (Microsoft Sentinel)
- YARA
- Üreticiye (vendor) özgü alan özel dilleri (DSL'ler)
- Algılama kuralları, gerçek veya simüle edilmiş veriler kullanılarak doğrulanır ve test edilir (ör. Atomic Red Team).

**2. Alarm Analizi (Triage) ve Yanlış Pozitiflerin Azaltılması**
- Alarm kalitesi; uygunluk, bağlam ve gürültü (noise) açısından analiz edilir.
- Kurallar; filtreler, eşik değerleri (thresholds) veya zenginleştirme (enrichment) kaynakları ayarlanarak optimize edilir.

**3. Olaydan Algılamaya Geri Bildirim Sağlama**
- Olay müdahalelerinden elde edilen dersler yeni algılama içeriklerine dönüştürülür.
- Geçmişte tespit edilememiş faaliyetleri ortaya çıkarmak için geriye dönük sorgular (retrospective queries) oluşturulur.

**4. Tehdit Avcıları ve Mühendislerle İş Birliği**
- Algılama kurallarının iyileştirilmesini önermek veya yeni algılama mantıkları talep etmek için algılama mühendisleriyle açık ve etkili iletişim kurulur.
- TTP'ler (Taktikler, Teknikler ve Prosedürler) ile olay müdahalesi bulguları, uygulanabilir ve eyleme dönüştürülebilir formatlarda paylaşılır.

*Olay Müdahalesinde (IR) Algılama Kuralları (Detection Rules)*

Olay Müdahalesi (IR) ve Güvenlik Operasyonları kapsamında, Detection Rules, güvenlik platformları (ör. SIEM, EDR ve NDR) tarafından bir ortam içerisindeki şüpheli veya kötü niyetli faaliyetleri tespit etmek için kullanılan mantık tabanlı talimatlardır. Bu kurallar, güvenlik olaylarının izlenmesi, alarm üretilmesi ve bazı durumlarda ilk analiz (triage) süreçlerinin otomatikleştirilmesine yardımcı olur.

Detection rules; bir BT ortamında şüpheli davranışları, kötü amaçlı faaliyetleri veya beklenen normal davranışlardan sapmaları belirlemek için kullanılan, önceden tanımlanmış mantıksal ifadelerden oluşur.

Bu kurallar, otomatik izleme ve gerçek zamanlı alarm üretimini mümkün kılarak güvenlik ekiplerinin potansiyel tehditleri hızlı bir şekilde tespit etmesine ve önceliklendirmesine olanak tanır.

İster Splunk gibi bir SIEM platformunda, ister bir EDR sisteminde, isterse bir Ağ Tespit ve Yanıt (NDR) çözümünde kullanılsın, detection rules tehdit tespitinin ilk savunma hattı olarak görev yapar.

***Tespit Yöntemleri***

 *1- İmza Tabanlı Tespit (Signature-Based Detection)*
Gözlemlenen veriler ile bilinen göstergeleri (ör. dosya hash'leri, IP adresleri, karakter dizileri vb.) eşleştirir.
- Bilinen kötü amaçlı yazılımları (malware), istismarları (exploits) veya belirli tehdit aktörlerinin TTP'lerini tespit etmek için kullanılır.

`rule Suspicious_Mimikatz`
`{`
    `strings:`
        `$a = "mimikatz"`

    `condition:`
        `$a`
`}`

Bu kural, taranan dosya veya bellekte **"mimikatz"** karakter dizisini arar. Eğer bu ifade bulunursa kural tetiklenir ve ilgili nesne şüpheli olarak işaretlenir. Bu yöntem, önceden bilinen tehditleri tespit etmede etkili olsa da daha önce görülmemiş veya değiştirilmiş (obfuscated) tehditleri kaçırabilir.

*2- Davranış Tabanlı Tespit (Behavior-Based Detection)*
- Davranış Tabanlı Tespit, eylem dizilerini veya normal davranış kalıplarından sapma gösteren olağandışı aktiviteleri izleyerek çalışır.
- Genellikle aşağıdaki faaliyetlerin tespitinde kullanılır:
    - Kimlik bilgisi dökümü (Credential Dumping)
    - Yetki yükseltme (Privilege Escalation)
    - Yanal hareket (Lateral Movement)

`if process.name == "lsass.exe"`
`and parent.name != "winlogon.exe"`
`then alert`

Bu kural, **lsass.exe** sürecinin normalde beklenen ebeveyn süreç (**winlogon.exe**) tarafından başlatılıp başlatılmadığını kontrol eder.

- Eğer **lsass.exe**, **winlogon.exe** dışında bir süreç tarafından başlatılmışsa alarm üretilir.
- Bu durum, kimlik bilgilerini çalmaya yönelik saldırılar veya sistem süreçlerinin kötüye kullanılması gibi şüpheli faaliyetlerin göstergesi olabilir.

*3- Sezgisel / Anomali Tabanlı Tespit (Heuristic/Anomaly-Based Detection)*
- Normal davranışlardan sapmaları tespit etmek için istatistiksel yöntemler veya makine öğrenimi teknikleri kullanır.
- Kullanıcı davranışları, ağ trafiği veya dosya erişim kalıplarındaki sıra dışı durumları (outlier'ları) tespit etmek amacıyla kullanılır.

![Pasted image 20260625000358.png](subattachment/Pasted%20image%2020260625000358.png)

Bu kural, normal kullanıcı davranışlarına göre olağan dışı derecede yüksek veri transferlerini izler.
- Bir kullanıcının bir saat içinde 10 GB'tan fazla veri aktarması,
- Ve bu kullanıcının BT (IT) ekibine ait olmaması durumunda sistem alarm üretir.

Bu tür tespit yöntemleri, veri sızdırma (Data Exfiltration), içeriden gelen tehditler (Insider Threats) veya ele geçirilmiş hesapların kötüye kullanımı gibi faaliyetleri ortaya çıkarmada oldukça etkilidir. Ancak normal davranışın doğru şekilde modellenmesi gerektiğinden, başlangıçta yanlış pozitif alarmlar üretebilir ve düzenli olarak iyileştirilmesi gerekir.

 *4- Eşik Tabanlı Tespit (Threshold-Based Detection)*
- Eşik tabanlı tespit, önceden tanımlanmış bir limit aşıldığında alarm üretme mantığıyla çalışır.
- Genellikle aşağıdaki durumların tespitinde kullanılır:
    - DDoS saldırıları
    - Brute-force (kaba kuvvet) girişimleri
    - Toplu dosya silme (mass file deletion)

**Örnek (SIEM Kuralı – KQL):**

```
FailedLogons| where ResultType == "0x18"| summarize count() by AccountName, bin(TimeGenerated, 5m)| where count_ > 20
```

**Açıklama:**

Bu kural, belirli bir zaman aralığında (5 dakika içinde) başarısız giriş denemelerini analiz eder:
- `ResultType == "0x18"` → başarısız oturum açma denemelerini filtreler
- `summarize count()` → her kullanıcı için deneme sayısını hesaplar
- `bin(TimeGenerated, 5m)` → veriyi 5 dakikalık zaman dilimlerine böler
- `count_ > 20` → 5 dakika içinde 20’den fazla başarısız giriş varsa alarm üretir
Bu yaklaşım, özellikle **brute-force saldırıları** gibi kısa sürede yoğun tekrar eden kötü niyetli aktiviteleri tespit etmek için etkilidir.

*5- TTP Tabanlı Tespit (MITRE ATT&CK Uyumlu)*
- Bu yaklaşım, saldırganların kullandığı taktik, teknik ve prosedürleri (TTP’ler) tespit etmeye odaklanır.
- MITRE ATT&CK gibi çerçeveler temel alınarak tehdit davranışlarıyla eşleştirme yapılır.
- Özellikle **ATT&CK kapsam haritalama (coverage mapping)** ve tehdit görünürlüğü sağlamak için kullanılır.

```
index=wineventlog EventCode=4688| where New_Process_Name="*powershell*"  and CommandLine="*EncodedCommand*"
```

Bu sorgu, Windows olay kayıtlarında (EventCode 4688):
- Yeni oluşturulan process’ler içinde **PowerShell** kullanımını arar
- Komut satırında **EncodedCommand** parametresi olup olmadığını kontrol eder

**Neden önemli?**
- `EncodedCommand`, saldırganların PowerShell komutlarını gizlemek için sık kullandığı bir tekniktir.
- Bu davranış, MITRE ATT&CK kapsamında genellikle **obfuscation / execution teknikleri** ile ilişkilidir.

Bu tür TTP tabanlı tespitler, yalnızca tek bir göstergeye değil, saldırgan davranışının bütününe odaklandığı için modern tehditleri yakalamada oldukça etkilidir ve güvenlik ekiplerine daha geniş kapsamlı görünürlük sağlar.


*6- Korelasyon Kuralları (Correlation Rules)*
- Korelasyon kuralları, tekil olayları değil, birden fazla olayı/zaman içinde gerçekleşen aktiviteleri birleştirerek daha karmaşık saldırıları tespit eder.
- Amaç, saldırı zincirinin (attack chain) farklı aşamalarını ilişkilendirerek bütünsel bir tehdit resmi oluşturmaktır.

**Kullanım Senaryosu:**
- Phishing (oltalama) saldırısının ardından kimlik bilgisi ele geçirilmesi
- Ardından VPN üzerinden anormal giriş yapılması
- Sonrasında yanal hareket (lateral movement)

**Örnek:**
- Kural 1: Phishing e-postasının teslim edildiğini tespit et
- Kural 2: E-posta sonrası anormal VPN girişini tespit et

**Korelasyon Kuralı:**
- Eğer bu iki olay **30 dakika içinde** gerçekleşirse alarm üret

**Açıklama:**
Bu yaklaşım:
- Tek bir olaya değil, olaylar arasındaki ilişkiye odaklanır
- Düşük seviyeli alarmları birleştirerek **yüksek güvenilirlikte (high-confidence) tehdit tespiti** sağlar
- Özellikle çok aşamalı saldırılarda (multi-stage attacks) oldukça etkilidir

Korelasyon kuralları, SIEM sistemlerinde en güçlü tespit mekanizmalarından biridir çünkü saldırganın tek bir hareketini değil, tüm saldırı zincirini görünür hale getirir.

---

***Detection Rules and Alerts:***

Splunk ve Elastic gibi platformlarda, **algılama kuralı (detection rule)** şüpheli veya kötü niyetli aktiviteyi tespit etmek için kullanılan mantığı veya deseni tanımlar; örneğin belirli event ID’lerin, process isimlerinin veya davranışsal göstergelerin eşleştirilmesi gibi. Temelde “neyi arayacağını” belirtir.

**Alert (uyarı)** ise, algılama kuralının koşulları karşılandığında tetiklenen tepki mekanizmasıdır. Yani “ne yapılacağını” tanımlar; örneğin e-posta gönderme, ticket oluşturma veya bir olayı loglama gibi.

Algılama kuralı analitik bileşen iken, alert bu mantığı operasyonel hale getirir. Böylece zamanında bildirim ve müdahale mümkün olur. Bu iki unsur birlikte, etkili tehdit izleme ve olay müdahalesi (incident response) için kritik bir rol oynar.

- ==**Detection Rule (Tespit Kuralı)** = Neyin aranacağını / neyin tespit edileceğini tanımlar.==
- ==**Alert (Uyarı)** = Tespit edildiğinde ne yapılacağını belirtir.==

### Triage & Escalation and IOC's:

#### From Logs to Incident: The Triage Process:

***SOC’ta “Triage” (Önceliklendirme) Ne Demektir?***

Siber güvenlik operasyonlarında **triage**, ham güvenlik sinyallerinin (logların) hızlı ve sistematik bir şekilde filtrelenmesi sürecidir. Bu sayede yalnızca gerçek ve yüksek etkili tehditler bir Olay Müdahale Uzmanına (Incident Responder) iletilir.

Bu süreç, tıptaki triaj ile aynı mantıkla çalışır:  
“**Kimin hemen doktora ihtiyacı var, kim bekleyebilir ve kim tamamen sağlıklı?**”

Incident Response bağlamında triage, güvenlik uyarılarının veya olaylarının analiz edilip kategorize edilmesi sürecidir. Amaç, bu olayların bir **güvenlik olayı (incident)** olup olmadığını, bir false positive) mi olduğunu veya zararsız bir aktivite mi olduğunu belirlemektir. Temel hedef, bir olayın ilgisini ve ciddiyetini hızlıca değerlendirmek ve buna göre uygun sonraki adımlara karar vermektir.

*Bir Log Nasıl Olay (Incident) Haline Gelir? – Süreç*

**1. Log Üretimi**
Uç nokta (endpoint), ağ cihazı veya bulut servisi ham logları üretir.

**2. Toplama ve Normalizasyon**

Loglar **SIEM** sistemine (Syslog, Beats vb. aracılarla) gönderilir.  
Burada veriler ayrıştırılır ve ortak bir şemaya dönüştürülür (örneğin: vendor, kaynak IP, process adı vb.).

**3. Korelasyon / Tespit (Detection)**

SIEM, normalleştirilmiş kayıtları:
- Tespit kurallarıyla (detection rules)
- İmza tabanlı kontrollerle
- Davranış analitiğiyle
- Tehdit istihbarat listeleri/veritabanlarıyla karşılaştırarak analiz eder.

 **4. Olay (Event) Oluşturma**
Tek bir kural eşleşmesi, bir **event (olay kaydı)** olarak işaretlenir ve rule ID ile birlikte meta veriler eklenir.

**5. Uyarı (Alert) Oluşturma**
Event puanlanır, zenginleştirilir (enrichment) ve **alert (uyarı)** haline getirilir.  
Bu uyarı **Tier 1 analiz kuyruğuna** düşer.

**6. Tier 1 Triage (Önceliklendirme)**
Analist uyarıyı değerlendirir:
- Reddeder (false positive)
- Ya da yükseltir (escalation)
Yükseltme yapılırsa uyarı bir **case (inceleme vakası / ticket)** haline gelir.

**7. Tier 2 İnceleme (Incident Response)**
Olay müdahale uzmanı vakayı devralır ve tam kapsamlı incident response sürecini yürütür:
- Analiz
- İzolasyon (containment)
- Temizleme (eradication)
- Kurtarma (recovery)
- Olay sonrası değerlendirme (post-mortem)

---
***Süreç Detayı:***

**1 – Log → Olay (Event)**
Cihazlar, uç noktalar ve bulut servisleri log üretir (örneğin bir Windows Sysmon kaydı).
Bir SIEM veya log işleme aracı bu ham logları ayrıştırarak yapılandırılmış bir olaya dönüştürür ve şu alanları çıkarır:
- host (ana bilgisayar)
- process_name (işlem adı)
- user (kullanıcı)
- timestamp (zaman damgası)
==Bu aşamada veriler, ham metin olmaktan çıkar ve sorgulanabilir, tutarlı bir yapıya dönüşür.==

**2 – Olay (Event) → Alarm (Alert)**
Tespit mantığı (kurallar, imzalar, davranış analitiği, tehdit istihbaratı eşleşmeleri veya makine öğrenimi modelleri) bu olayları değerlendirir.

Bir kural eşleşmesi gerçekleştiğinde:
- Sistem bunu bir **alarm (alert)** olarak işaretler
- İlk meta veriler eklenir (ör. kural ID’si, etkilenen varlık, zaman)
- Alarm, SOC (Güvenlik Operasyon Merkezi) inceleme kuyruğuna alınır

 **3 – Alert → Triage (Ön İnceleme / Sınıflandırma)**
Tier 1 analistleri veya SOAR (Security Orchestration, Automation and Response) playbook’ları alarm kuyruğunu işler:

 1. Girdi Alma ve Deduplication (Tekilleştirme)
		- Aynı veya tekrar eden alarmlar birleştirilir
		- Bilinen güvenli (benign) tarayıcılar ve sistem aktiviteleri bastırılır (suppress edilir)

 2. İlk Sınıflandırma
		Alarm, bir kategoriye etiketlenir:
		- Phishing (oltalama)
		- Malware (zararlı yazılım)
		- Privilege Escalation (yetki yükseltme)

		Ayrıca MITRE ATT&CK taktik ve teknikleri (TTP) ile eşleştirme yapılabilir.

 3. Bağlam Zenginleştirme (Context Enrichment)
		Genellikle saniyeler içinde yapılır (≈ < 30 sn):
		- Varlık kritikliği (asset criticality)
		- Kullanıcı yetkisi (user privilege)
		- IP itibar bilgisi (IP reputation)
		- Son aktiviteler / geçmiş alarm kayıtları

 4. Ciddiyet Skorlama (Severity Scoring)
	Bir formül kullanılarak hesaplanır:
	**Impact × Likelihood (Etki × Olasılık)**
	Sonuç olarak alarm şu seviyelerden biri olur:
	- Critical (Kritik)
	- High (Yüksek)
	- Medium (Orta)
	- Low (Düşük)

 5. Karar Verme (Disposition Decision)
	a. Close / Suppress (Kapat / Bastır)
	- Yanlış pozitif (false positive) doğrulandıysa
	- Politikaya uygun normal aktiviteyse
	
	b. Contain & Resolve (İzole et ve çöz)
	- Hızlı otomatik müdahale (ör. workstation izolasyonu)
	- Eskalasyon gerektirmeyen durumlar

 5. Escalation (Yükseltme)
	Şu durumlarda üst ekiplere iletilir:
	- Belirsiz (uncertain) durumlar
	- Yüksek veya kritik seviyeli alarmlar
	- Derin adli analiz (forensic) gerektiren vakalar

**4 - Yükseltilmiş Uyarı Olayı (Escalated Alert Incident Case)**

Yükseltmeler için SOAR/SIEM bir olay (incident) kaydı açar (ServiceNow, TheHive, JIRA vb.).

Kayıt şu bilgilerle doldurulur: zenginleştirilmiş loglar, bağlantıları, önem derecesi (severity), daha önce alınmış izolasyon/engelleme (containment) aksiyonları ve SLA zamanlayıcıları.

Sahiplik, Tier 1 (Alert Monitor) ekibinden Tier 2 (Incident Responder) ekibine devredilir.

*Örnek:*
![Pasted image 20260625010135.png](subattachment/Pasted%20image%2020260625010135.png)

---
#### Managing Alert Noise: False Positive & Escalation Criteria:

**Alert Noise**
Alert gürültüsü, bir SOC’un (Security Operations Center) izleme kuyruğunda yer alan; alakasız, yinelenen, düşük değerli veya açıkça yanlış pozitif güvenlik alarmlarının oluşturduğu yoğun alarm akışıdır.

Bu durum genellikle şu nedenlerle ortaya çıkar:
- Tespit (detection) kurallarının fazla geniş tanımlanması
- Tehdit istihbaratı (threat intelligence) akışlarının zararsız trafiği de eşlemesi
- Aynı olayın SIEM sistemine birden fazla kez ulaşması

Sonuç olarak, kuyruk “gürültü” ile dolar ve gerçek tehditlerin fark edilmesini zorlaştırır. Bu durum analistlerin dikkatini tüketir ve Ortalama Triyaj Süresi (**Mean Time to Triage - MTTT**) gibi metrikleri olumsuz etkiler.

Etkili gürültü azaltma; kural ince ayarı (rule tuning), tekrarların kaldırılması (deduplication), bastırma filtreleri (suppression filters) ve iş bağlamı ile zenginleştirme (business-context enrichment) gibi yöntemlerle sağlanır. Böylece analistler gerçekten incelenmesi gereken alarmlara odaklanabilir.

*Key Terms*
- **Yanlış Pozitif (False Positive - FP):**  
    Ortada aslında bir sorun veya saldırı yokken sistemin varmış gibi alarm vermesidir. Yani normal bir durumu yanlışlıkla tehdit sanır.
- **Doğru Pozitif (True Positive - TP):**  
    Gerçekten bir tehdit veya kural ihlali olduğunda sistemin bunu doğru şekilde tespit edip alarm üretmesidir.
- **Doğru Negatif (True Negative - TN):**  
    Her şey normal giderken sistemin alarm vermemesi, yani doğru şekilde “sorun yok” demesidir.
- **Yanlış Negatif (False Negative - FN):**  
    Gerçek bir tehdit olmasına rağmen sistemin bunu fark edememesi ve alarm üretmemesidir. Yani tehlikeyi kaçırmasıdır.

**Yükseltme Kriterleri (Escalation Criteria):**  
Bir alarmın Tier 1 tarafından Tier 2 olay (incident) kaydına yükseltilmeden önce karşılaması gereken önceden tanımlanmış koşullardır.  

Örneğin: Kritik (Critical) seviye veya “taç mücevher” (crown-jewel) olarak kabul edilen bir varlık üzerinde Yüksek (High) seviye alarm oluşması.

![Pasted image 20260625014514.png](subattachment/Pasted%20image%2020260625014514.png)

Bu tablo Tier 1’in “bunu yükseltmeli miyim?” sorusuna  örnek bir yaklaşım sunar. Bir güvenlik alarmının ne zaman incident’e yükseltileceğini belirleyen karar kriterlerini açıklar: alarmın risk seviyesi (Critical/High), etkilenen varlığın önemi (örneğin domain controller veya ödeme sistemi gibi kritik sistemler), saldırının hangi aşamada olduğu (keşif, ilk erişim, C2, yatay hareket veya veri sızdırma), yasal/regülasyon etkisi (GDPR, PCI DSS gibi veri ihlali riskleri), kuralın güvenilirliği ve yanlış pozitif oranı, benzer olayların geçmişteki sonuçları, Tier 1’in olayı tek başına çözüp çözemeyeceği ve olayın iş saatleri ya da SLA açısından aciliyet durumu birlikte değerlendirilir; bu faktörlerden biri veya birkaçı yüksek risk gösteriyorsa alarm bir incident olarak yükseltilir ve daha üst seviye müdahale süreci başlatılır.
#### IOC's(Indicators of Compromise)

***Indicators of Compromise – IOC’ler***

BirIOC/IOC , bir uç noktanın (endpoint) veya ağın ihlal edilmiş olabileceğini gösteren adli (forensic) bir veri parçasıdır. Genel olarak IOC’ler, bir sistemde şüpheli ya da kötü amaçlı faaliyetlerin izini süren dijital kanıtlar olarak kabul edilir ve genellikle bir güvenlik olayı gerçekleştiğinde sistemlerde veya ağlarda ortaya çıkar.

IOC’ler, siber güvenlik uzmanlarının kötü amaçlı faaliyetleri veya siber tehditleri tespit etmesi, incelemesi ve bunlara müdahale etmesi için kullandığı ipuçlarıdır. Bu tehditler arasında veri ihlalleri, fidye yazılımı (ransomware) saldırıları veya içeriden gelen tehditler (insider threats) yer alabilir.

Şu gibi sorulara yanıt bulmaya yardımcı olurlar:
- Bu sistem ele geçirilmiş mi?
- Ne tür bir saldırı gerçekleşmiş?
- Başka hangi sistemler etkilenmiş olabilir?

IOC’lerin tespiti genellikle **reaktif (tepki temelli)** bir süreçtir; yani bir gösterge keşfedildiğinde çoğu zaman sistemde zaten bir **ihlal (compromise)** gerçekleşmiş olur.

Ancak tehdit henüz devam ederken tespit yapılabilirse, bir IOC’nin zamanında fark edilmesi saldırının verdiği zararı önemli ölçüde azaltabilir. Bu durum, saldırganın faaliyetlerinin daha hızlı **sınırlandırılmasını (containment)** ve **engellenmesini** mümkün kılar.

Buna rağmen, tehdit aktörlerinin (saldırganların) giderek daha gelişmiş yöntemler kullanması, IOC’lerin güvenilir şekilde tespit edilmesini zorlaştırmaktadır.

Yaygın göstergeler arasında şunlar bulunur:
- Hashler
- Komuta ve kontrol (Command-and-Control – C2) alan adları
- Sabit IP adresleri
- Registry (kayıt defteri) değişiklikleri
- Bilinen dosya adları

Bu göstergeler sık sık değiştirilir (rotasyon) veya gizlenir (obfuscation). Bu durum, IOC’lerin “ömrünü” kısaltır ve tespit süreçlerini daha karmaşık hâle getirir.

Tıpkı bir ormanda geri dönüş yolunu bulmanı sağlayan **ekmek kırıntıları (breadcrumbs)** gibi, IOC’ler de bir ihlal veya sızma sırasında ya da sonrasında saldırganların geride bıraktığı **dijital izlerdir**.

Bu “ekmek kırıntıları”;
- IP adresleri
- Dosya hash’leri
- URL’ler
- Registry (kayıt defteri) değişiklikleri

gibi unsurları içerir. Bu göstergeler her zaman olayın tamamını anlatmaz, ancak doğru şekilde takip edildiklerinde savunma ekiplerini saldırının:

- kaynağına (source),
- etkisine (impact),
- ve kapsamına (scope) ulaştırabilirler.

![Pasted image 20260625020211.png](subattachment/Pasted%20image%2020260625020211.png)

***Siber Güvenlikte IOC’lerin Rolü***

IOC’ler (Uzlaşma Göstergeleri), tehdit aktörlerinin geride bıraktığı **dijital izlerdir**. Siber güvenlikteki rolleri genel olarak şu başlıklar altında toplanır:

*1 - Tespit (Detection)*

IOC’ler, SIEM, EDR ve güvenlik duvarları gibi otomatik araçların bilinen tehditleri **algılamasını veya engellemesini** sağlar.

**Örnek:**  
Bir endpoint’in bilinen kötü amaçlı bir IP adresiyle iletişim kurması durumunda güvenlik aracı bir **alarm (alert)** üretir.

*2 - İnceleme ve Önceliklendirme (Investigation & Triage)*

Analistler, gelen alarmları değerlendirmek ve bunların gerçek bir tehdit olup olmadığını anlamak için IOC’leri kullanır.

**Örnek:**  
Bir alarmda tespit edilen dosya hash’i VirusTotal üzerinde kontrol edilir ve bunun bilinen bir RAT (Remote Access Trojan - Uzaktan Erişim Truva Atı) olduğu anlaşılır.

*3 - Tehdit Avcılığı ve Tehdit İstihbaratı (Threat Hunting & Intelligence)*

Gelişmiş güvenlik ekipleri, gizli tehditleri ortaya çıkarmak için IOC’leri aktif olarak arar ve ilişkili aktiviteleri keşfetmek için bunlar arasında bağlantı kurar.

IOC zenginleştirme (enrichment) sayesinde, kötü amaçlı aktiviteler belirli tehdit aktörleri veya saldırı kampanyaları ile ilişkilendirilebilir.

*4 - Olay Müdahalesi ve Temizleme (Incident Response & Remediation)*

Bir siber olay sırasında IOC’ler, ihlalin kapsamını belirlemede (scoping) kritik rol oynar.

Ayrıca tehdidin etkisiz hale getirilmesine yardımcı olur:
- Firewall kurallarıyla engelleme
- Antivirüs imzaları oluşturma
- Zararlı bağlantıların kesilmesi

---

***Types of IOC's***

*1 - Ağ Tabanlı IOC’ler (Network-Based IOCs)*

Bu göstergeler, ağ trafiği içinde gözlemlenir ve genellikle şüpheli veya kötü amaçlı etkinliğin ilk işaretleri arasında yer alır.

 **Örnekler**
- Tehdit aktörleri veya komuta-kontrol (C2) sunucularıyla ilişkili IP adresleri
- Kimlik avı (phishing), zararlı yazılım dağıtımı veya geri arama altyapısında kullanılan alan adları (domain) veya **URL’ler**
- Olağandışı port kullanımı (örneğin: 443 üzerinden HTTPS yerine farklı protokollerle C2 trafiği)
- **Beaconing (işaretleşme) desenleri:** Komuta-kontrol sunucusuyla düzenli ve düşük hacimli dış trafik

==**Beacon**, genellikle bir sistemin belirli aralıklarla dışarıya “işaret göndermesi” anlamına gelir.==

**Kullanım Alanları (Use Cases)**
- Güvenlik duvarları (firewall), IDS/IPS ve proxy logları tarafından kolayca tespit edilebilir
- Dışa giden (outbound) tehditleri engellemede etkilidir
- Yanal hareket (lateral movement) tespitine yardımcı olur

**Sınırlamalar (Limitations)**
- Domain fluxing, fast-flux hosting veya IP rotasyonu gibi kaçınma teknikleri güvenilirliği azaltır
- Şifreli trafik, yükü (payload) veya belirli IOC’leri görünmez hale getirebilir

*2 - Dosya Tabanlı IOC’ler (File-Based IOCs)*

Bu göstergeler, kötü amaçlı yazılım veya şüpheli faaliyetlerle ilişkili belirli dosyalar ve dosya özellikleri üzerinden tanımlanır.

**Örnekler**
- Bilinen zararlı yazılımlara veya dropperlara ait dosya hash’leri**
    (MD5, SHA-1, SHA-256)
- Şüpheli dosya adları veya dosya yollar  
    (örneğin: `%APPDATA%\badfile.exe`, `C:\Temp\payload.ps1`)
- Zararlı yazılımı imzalamak için kullanılan dijital sertifikalar  (özellikle çalınmış veya tekrar kullanılanlar)
- Anormal dosya boyutu veya metadata (örneğin gizlenmiş büyük dosyalar)

 **Kullanım Alanları (Use Cases)**
- Bilinen zararlı yazılımların tespit edilmesi ve engellenmesinde etkilidir
- Endpoint’ler ve e-posta sistemleri üzerinde ölçekli tarama yapılabilir
- Kurumsal sistemlerde yaygın tehditleri hızlıca filtrelemeye yardımcı olur

 **Sınırlamalar (Limitations)**
- Çok değişkendir (volatile): dosyada küçük bir değişiklik bile hashi tamamen değiştirir
- Saldırganlar, tespit edilmemek için **polymorphic (çok biçimli)** veya **packed (sıkıştırılmış/şifrelenmiş)** zararlı yazılımlar kullanabilir
- Bu yöntemler hash tabanlı tespiti kolayca aşabilir

*3 - Davranışsal IOC’ler (Behavioral IOCs)*

Bu göstergeler, kullanılan araçlardan veya dosyalardan bağımsız olarak, **şüpheli veya kötü amaçlı niyet gösteren davranış kalıplarını** ifade eder.

**Örnekler**
- Anormal oturum açma (login) aktiviteleri  (örneğin: yeni coğrafi konumlardan, olağandışı saatlerde girişler)
- Beklenmeyen süreç davranışları  (örneğin: Microsoft Word’ün PowerShell başlatması)
- Yanal hareket (lateral movement) aktiviteleri  (örneğin: PsExec kullanımı, birden fazla sisteme RDP ile erişim)
- Kalıcılık (persistence) teknikleri  (örneğin: registry değişiklikleri, zamanlanmış görevler (scheduled tasks))

**Kullanım Alanları (Use Cases)**
- Saldırganın kullandığı araçlardan ziyade nasıl davrandığın odaklandığı için tespit edilmesi daha zordur
- Yeni (novel) veya gelişmiş saldırıları ve içeriden gelen tehditleri tespit etmek için idealdir

 **Sınırlamalar (Limitations)**
- Etkili analiz için **baz çizgisi (baselining)** ve bağlam gerekir   (örneğin: UEBA - User and Entity Behavior Analytics, EDR analizleri)
- Doğru şekilde ayarlanmazsa **yanlış pozitif (false positive)** üretme ihtimali daha yüksektir

*Pyramid of Pain*'e bakacak olursak; IOC’lerin saldırganlar üzerindeki etkisini gösteren bir modeldir. Temel fikir şudur:

> Bir IOC’yi tespit edip engellediğinde, saldırgana ne kadar “acı” (zorluk) yaşatıyorsun?

![Pasted image 20260625020616.png](subattachment/Pasted%20image%2020260625020616.png)

Pyramid of Pain modeli, farklı IOC türlerinin siber güvenlik açısından saldırgana ne kadar “zorlayıcı” olduğunu gösterir ve temelde aşağıdan yukarıya çıktıkça etkinin arttığını anlatır. En alt seviyedeki hash ve IP adresleri gibi göstergeler kolayca değiştirilebildiği için saldırgan üzerinde düşük etki yaratır ve hızlıca aşılabilir. Domainler ve ağ/host artifaktları biraz daha maliyetli değişiklikler gerektirse de hâlâ esnektir. Araçlar (tools) seviyesine gelindiğinde saldırganların kullandıkları yazılımları değiştirmesi gerekir, bu da operasyonel maliyeti artırır. En üst seviyede yer alan TTP’ler (taktikler, teknikler ve prosedürler) ise saldırganın davranış biçimini temsil eder ve değiştirilmesi en zor olan kısımdır; bu nedenle en yüksek savunma değeri burada oluşur. Bu model, modern siber güvenlikte yalnızca basit IOC’lere değil, davranışsal analiz ve saldırı metodolojisini anlamaya odaklanmanın neden kritik olduğunu açıkça ortaya koyar.

---
***Identifying IOCs***

IOC tespiti, bir ortamda **uzlaşma göstergelerinin (IOCs)** keşfedilmesi ve tanınması sürecidir. Bu süreç genellikle **uyarıların incelenmesi (alert triage)**, **tehdit avcılığı (threat hunting)** veya **olay müdahalesi (incident response)** kapsamında gerçekleştirilir.

Amaç, kötü amaçlı aktiviteyi işaret edebilecek **veri parçalarını (artifacts)** ortaya çıkarmak ve doğrulamaktır.

| Aşama                           | Açıklama                                                                                     |
| ------------------------------- | -------------------------------------------------------------------------------------------- |
| **Tespit (Detection)**          | Güvenlik araçları şüpheli davranışları loglar veya alarm üretir.                             |
| **Çıkarma (Extraction)**        | Analistler gözlemlenebilir verileri belirler: IP, URL, dosya hash’i, registry anahtarı vb.   |
| **Korelasyon (Correlation)**    | Göstergeler farklı sistemler ve zamanlar arasında eşleştirilerek saldırı modeli oluşturulur. |
| **Zenginleştirme (Enrichment)** | IOC’ler bilinen tehdit veritabanlarıyla karşılaştırılır ve ek bağlam sağlanır.               |
| **Doğrulama (Validation)**      | Göstergenin gerçekten kötü amaçlı mı, yoksa zararsız mı olduğu belirlenir.                   |
IOC tespiti genellikle **güvenlik telemetrisi (security telemetry)** üzerinden toplanan verilerle başlar. Bu kaynaklar, şüpheli davranışları, dijital izleri ve olayları kaydeder.

Yaygın tespit kaynakları:
- Endpoint logları (EDR sistemleri)
- Ağ trafiği verileri (firewall, proxy, IDS/IPS)
- E-posta güvenlik sistemleri
- Kimlik doğrulama logları (login/authentication logs)
- Sistem ve uygulama logları

*IOC Correlation & Identification (Korelasyon ve Tespit)*

Potansiyel bir IOC tespit edildikten sonra, bunun gerçekten kötü amaçlı olup olmadığını anlamak için **korelasyon ve bağlamsal analiz** yapılır.

**Korelasyon (Correlation)**

IOC’ler şu unsurlarla ilişkilendirilir:
- Farklı hostlarda görülen benzer olaylar veya alarmlar
- Bilinen saldırı kampanyaları veya malware aileleri
- Zaman içindeki benzer davranış kalıpları

Ağ çıkış trafiğinde tespit edilen bir **IP adresi**, aynı zamanda e-posta sisteminde yakalanan **phishing domain** ile ilişkilendirilir. Bu tür bir korelasyon, tek bir göstergenin ötesinde daha büyük bir saldırı zincirini ortaya çıkarabilir.
#### IOC Analysis & Enrichment:

**IOC analizi**, şüpheli IP adresleri, dosya hash'leri veya alan adları gibi **uzlaşma göstergelerini (Indicators of Compromise - IOC)** inceleyip anlamlandırma sürecidir. Amaç, bu göstergelerin bir siber saldırının parçası olup olmadığını belirlemektir.

Bunu bir **dijital dedektiflik** gibi düşünebilirsiniz:
- Bir uyarıda (alert) veya günlük kaydında (log) bir ipucu (IOC) bulursunuz.
- Bu IOC'yi araştırarak bilinen kötü amaçlı bir gösterge olup olmadığını kontrol edersiniz.
- Nereden geldiğini, kim tarafından kullanıldığını ve ne yapmaya çalıştığını incelersiniz.
- Son olarak, tehlikeli olup olmadığına ve müdahale gerektirip gerektirmediğine karar verirsiniz.

**IOC Enrichment**, ham **Uzlaşma Göstergelerine (Indicators of Compromise - IOC)** bağlamsal bilgiler ekleyerek bunları tespit (detection), ön değerlendirme (triage), inceleme (investigation) ve müdahale (response) süreçlerinde daha anlamlı, doğru ve uygulanabilir hâle getirme işlemidir.

Ham IOC'ler (örneğin bir IP adresi veya dosya hash'i) yalnızca bir ipucu sunar. **IOC zenginleştirme** ise şu kritik soruların yanıtlanmasını sağlar:

- Bu gösterge neyi temsil ediyor?
- Bilinen kötü amaçlı (malicious) bir gösterge mi?
- Hangi tehdit aktörleri (threat actors) veya saldırı kampanyalarıyla ilişkilendiriliyor?
- Bu durum ne kadar acil ve ne seviyede müdahale gerektiriyor?

Kısacası, **IOC zenginleştirme**, tek başına sınırlı bilgi sunan bir IOC'yi, güvenlik analistlerinin daha hızlı ve doğru karar vermesini sağlayacak ayrıntılı istihbarata dönüştürme sürecidir.

***IOC Zenginleştirme Teknikleri***

*1. Bağlamsal Veri Ekleme (Adding Contextual Data)*

Bu adımda, IOC'ye (Uzlaşma Göstergesi) ortam ve tehdit ile ilgili ek bilgiler eklenerek güvenlik analistlerinin daha doğru ve hızlı karar vermesi sağlanır.

| **Bağlam Türü**                                               | **Amacı**                                                                                                                                                                                                                                                            |
| ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Coğrafi Konum (Geo-Location)**                              | Bir IP adresinin coğrafi kaynağını belirler. Örneğin, komuta ve kontrol (C2) trafiğinin tehdit faaliyetleriyle bilinen bir ülkeden gelip gelmediğini gösterir.                                                                                                       |
| **ASN (Autonomous System Number – Otonom Sistem Numarası)**   | IP adreslerini sahiplik bilgisine göre gruplandırmaya yardımcı olur (örneğin belirli bir barındırma sağlayıcısı veya VPN hizmeti). Saldırgan altyapısına ait IP kümelerini tespit etmek için kullanışlıdır.                                                          |
| **WHOIS Bilgileri**                                           | Alan adının kayıt bilgilerini ortaya çıkarır. Bunlar; alan adı sahibi, oluşturulma tarihi ve iletişim bilgileri gibi verilerdir. Yeni kaydedilmiş alan adları veya gizlilik korumalı kayıtlar (privacy-protected registrations) potansiyel risk göstergesi olabilir. |
| **Tehdit Aktörü İlişkilendirmesi (Threat Actor Association)** | IOC'yi bilinen tehdit aktörleri veya saldırı kampanyalarıyla ilişkilendirir. Bu sayede saldırganın kullanabileceği **TTP'ler (Tactics, Techniques and Procedures – Taktikler, Teknikler ve Prosedürler)** ile olası motivasyonları hakkında fikir edinilir.          |

*2. Tehdit İstihbaratı Kaynaklarından Yararlanma (Leveraging Threat Intelligence Sources)*

Harici ve dahili **Tehdit İstihbaratı (Threat Intelligence - TI)** kaynakları, IOC'lerin doğrulanmasını ve küresel ile kurumsal bilgilerle zenginleştirilmesini sağlar. Böylece bir göstergenin gerçekten tehdit oluşturup oluşturmadığı daha güvenilir şekilde değerlendirilebilir.

|**Kaynak Türü**|**İşlevi**|
|---|---|
|**Harici Tehdit Akışları (External Threat Feeds)**|VirusTotal, AbuseIPDB, AlienVault OTX, Recorded Future veya ticari Tehdit İstihbaratı sağlayıcıları gibi kaynaklar; IOC'ler hakkında itibar (reputation) puanları, etiketler (tags) ve ilişkili göstergeler sunar. Bu bilgiler IOC'nin kötü amaçlı olup olmadığını doğrulamaya yardımcı olur.|
|**Sandbox Sonuçları (Sandbox Results)**|ANY.RUN ve Hybrid Analysis gibi dinamik analiz ortamları, dosya veya URL'leri güvenli bir sanal ortamda çalıştırarak davranışlarını gözlemler. Böylece zararlı faaliyetler analiz edilir ve ek IOC'ler (örneğin oluşturulan dosyalar, bağlantı kurulan IP'ler veya alan adları) elde edilir.|
|**Passive DNS ve Passive SSL**|Alan adlarının geçmişte hangi IP adreslerine çözümlendiğini ve hangi SSL/TLS sertifikalarını kullandığını gösterir. Bu sayede saldırganların aynı altyapıyı farklı kampanyalarda yeniden kullanıp kullanmadığı tespit edilebilir.|
|**Dahili İtibar Veritabanları (Internal Reputation Databases)**|Yeni bulunan IOC'leri geçmiş güvenlik olayları, tehdit avcılığı (threat hunting) sonuçları veya yanlış pozitif (false positive) kayıtlarıyla karşılaştırır. Kuruma özgü tehditlerin belirlenmesi açısından kritik öneme sahiptir.|
**Tehdit istihbaratı kaynaklarından yararlanma**, ham bir IOC'nin yalnızca teknik bir gösterge olmaktan çıkıp geçmişi ve itibarı bilinen bir tehdide dönüşmesini sağlar. Bu süreç sayesinde analistler şu sorulara yanıt bulabilir:

- Bu IOC daha önce kötü amaçlı faaliyetlerde kullanılmış mı?
- Başka güvenlik araştırmacıları veya kuruluşlar tarafından raporlanmış mı?
- Hangi zararlı yazılımlar veya tehdit aktörleriyle ilişkilendiriliyor?
- Kurumumuzda daha önce benzer olaylarda görülmüş mü?
- Aynı saldırı altyapısının parçası olabilecek başka IP adresleri, alan adları veya dosya hash'leri var mı?

*3. Daha Etkili Karar Verme İçin IOC Zenginleştirme (Enrichment for Enhanced Decision Making)*

Zenginleştirilmiş IOC'ler yalnızca daha fazla bilgi sunmakla kalmaz, aynı zamanda **stratejik karar verme süreçlerini** de destekler. Elde edilen bağlamsal bilgiler, olay müdahalesinin her aşamasında daha doğru ve hızlı karar alınmasını sağlar.

|**Amaç**|**IOC Zenginleştirmenin Katkısı**|
|---|---|
|**Olayın Ciddiyetini Belirleme (Determine Severity)**|Bir IOC'nin, bilinen bir fidye yazılımı (ransomware) altyapısıyla ilişkili olduğunun tespit edilmesi, oluşturulan uyarının kritik seviyesini önemli ölçüde artırır.|
|**Kapsamı Belirleme (Define Scope)**|IOC'nin birden fazla ana bilgisayarda (host) görülmesi, yanal hareket (lateral movement) belirtilerinin bulunması veya birden fazla kullanıcının aynı IOC ile etkileşime girmesi gibi bağlamsal bilgiler, olayın kapsamının beklenenden daha geniş olduğunu gösterir.|
|**Müdahaleyi Önceliklendirme (Prioritize Response)**|Düşük yaygınlığa ancak yüksek etkiye sahip tehditlerle (örneğin veri sızdırma veya saldırganın sistemi doğrudan kontrol ettiği _hands-on-keyboard_ saldırıları) ilişkilendirilen IOC'ler, daha hızlı izolasyon ve müdahale gerektirir.|
|**Ön Değerlendirme (Triage) Doğruluğunu Artırma**|Zenginleştirilmiş bilgiler, Seviye 1 (Tier 1) güvenlik analistlerinin yanlış pozitifleri (false positives) hızlıca elemesini ve gerçek tehditleri güvenle üst seviyeye (escalation) iletmesini sağlar.|

 ***IOC İşlemlerinde Sorumluluklar***

- **Tier 1 SOC analistleri**, olay müdahale (incident response) sürecinin ön saflarında görev yapar.
- Temel rolleri; alarmları önceliklendirmek (triage), tehditleri erken aşamada tespit etmek ve özellikle IOC'leri kullanarak daha ileri düzeyde müdahale gerekip gerekmediğini belirlemektir.

*Temel Sorumluluklar*
**1. Alarm Önceliklendirme (Alert Triage) ve IOC Eşleştirme**
-   Analistler, **SIEM** ve **EDR** platformları gibi güvenlik araçları tarafından oluşturulan alarmları inceler.
-   Alarm verileri içerisinde **IOC'leri** (örneğin şüpheli IP adresleri, alan adları ve dosya hash değerleri) ararlar.
- Tespit edilen IOC'ler, kurumun dahili engelleme listeleri (blocklist) veya tehdit istihbaratı (threat intelligence) kaynaklarından gelen **"bilinen kötü (known bad)"** IOC listeleriyle karşılaştırılır.
-   **Amaç:** Gerçek tehditleri hızlı bir şekilde tespit etmek ve yanlış pozitif (false positive) alarmları elemek.

**2 - Gelişmiş Karar Alma İçin Zenginleştirme**
Zenginleştirilmiş IOC’ler (Indicators of Compromise), yalnızca bilgilendirici değildir; aynı zamanda stratejiktir. Kritik karar alma süreçlerine doğrudan katkı sağlar:

| Amaç                           | Zenginleştirmenin Faydası                                                                                                                                                       |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Şiddeti Belirleme**          | Bilinen fidye yazılımı (ransomware) altyapısıyla ilişkilendirilen bir IOC, bir alarmın kritik seviyesini artırır.                                                               |
| **Kapsamı Tanımlama**          | Birden fazla host üzerinde gözlemlenme, yanal hareket (lateral movement) kanıtı veya birden fazla kullanıcının IOC ile etkileşimi gibi bağlamlar kapsamı genişletir.            |
| **Müdahaleyi Önceliklendirme** | Düşük yaygınlığa sahip ancak yüksek etkili tehditlerle (ör. veri sızdırma veya doğrudan saldırgan kontrolü içeren saldırılar) ilişkili IOC’ler daha hızlı izolasyon gerektirir. |
| **Triage Doğruluğu**           | Tier 1 analistlerin yanlış pozitifleri hızlıca ayıklamasına veya gerçek tehditleri güvenle eskalasyon yapmasına yardımcı olur.                                                  |

**3 - Temel IOC Zenginleştirme**
Tier 1 analistleri, IOC’lere bağlam eklemek için hafif düzeyde araştırma yapar:
- VirusTotal kullanarak bir dosya hash’i veya URL’nin antivirüs üreticileri tarafından işaretlenip işaretlenmediğini kontrol eder.
- Şüpheli IP kaynaklarını belirlemek için coğrafi IP (geoIP) verisini inceler (ör. Kuzey Kore’den gelen bir oturum açma denemesi).
- Alan adı kayıt bilgilerini kontrol etmek için WHOIS sorgusu yapar (ör. yeni kayıt edilmiş veya anonimleştirilmiş alan adları).

Bu zenginleştirme şu soruya yanıt vermeye yardımcı olur:  Bu IOC gerçekten kötü amaçlı mı, yoksa sadece olağandışı mı?

**4 - Eskalasyon Karar Verme**
Analiz ve zenginleştirme sonuçlarına dayanarak Tier 1 analistleri şu kararlardan birini verir:
- Daha derin inceleme için Tier 2 veya Olay Müdahale (Incident Response) ekiplerine eskalasyon yapar.
- Eğer yanlış pozitif veya zararsız olduğu belirlenirse alarmı kapatır.
- Kararlar; kanıt, bağlam ve standart operasyon prosedürlerine göre verilir.

*Tier 2 / Olay Müdahale (Incident Responder) IOC Yönetim Sorumlulukları*
- Olay Müdahale Uzmanları (IR’lar), SOC içinde daha derin ve analitik bir seviyede çalışır.
- Tier 1 veya Tier 2 analistleri bir alarmı eskale ettiğinde, IR’lar devreye girerek tehdidin tam kapsamını belirler, olayı kontrol altına alır (containment) ve gelecekteki tespit kabiliyetini artırır.
- Bunu yaparken genellikle ileri düzey IOC analiz teknikleri kullanırlar.

IR ekiplerinin temel amacı yalnızca alarmı incelemek değil, aynı zamanda:
- saldırının nasıl gerçekleştiğini anlamak,
- hangi sistemlerin etkilendiğini ortaya çıkarmak,
- tehdidin yayılmasını durdurmak,
- ve benzer olayların tekrarını önleyecek tespit mekanizmalarını güçlendirmektir.

*Gelişmiş IOC Korelasyonu ve Pivotlama*
**Bağlantı analizi (Link analysis):**  
    Domainler, IP adresleri ve hash değerleri arasında bağlantılar kurularak saldırgan altyapısı veya davranış kalıpları ortaya çıkarılır.

**Pivotlama (Pivoting):**  
    Bilinen bir IOC’den (ör. bir dosya hash’i) başlanarak farklı sistemlerde arama yapılır ve şu unsurlar tespit edilir:
    - Birden fazla enfekte olmuş host
    - Yanal hareket (lateral movement)
    - Komuta-kontrol (C2) ilişkileri

Bu yaklaşım, IR ekiplerinin yalnızca tek bir alarmı değil, tüm saldırı zincirini (kill chain) ortaya çıkarmasını sağlar. Böylece:
- Kör noktalar (blind spots) azaltılır
- Saldırının kapsamı netleşir
- Tüm enfekte alanlar daha hızlı izole edilebilir

 **Tehdit Avı Platformlarının ve Kötü Amaçlı Yazılım Sandbox’larının Kullanımı**

- Tehdit Avı Platformları: Davranışsal mantık ve IOC eşleştirmesi kullanarak büyük veri kümeleri içinde tehditlerin proaktif olarak aranmasına olanak tanır.
- Kötü Amaçlı Yazılım Sandbox’ları: Şüpheli dosyaları izole ortamlarda çalıştırarak davranışlarını gözlemler, ikincil IOC’leri çıkarır ve yükün (payload) işlevselliğini doğrular.

**Yeni IOC’lerin Üretilmesi**
IR (Incident Response) çalışmaları sırasında genellikle şu tür yeni IOC’ler keşfedilir:
- Kampanyada kullanılan ek alan adları, hash değerleri veya URL’ler.
- Davranışsal göstergeler (ör. belirli registry değişiklikleri, process ağaçları).
- Altyapı yeniden kullanım desenleri

Bu göstergeler daha sonra:
- Tespit mantığına geri beslenir (ör. SIEM kuralları, EDR alarmları, firewall blokları).
- Tehdit istihbarat ekipleriyle paylaşılır ve kurum genelindeki savunmaları güçlendirmek için zenginleştirilir.
- Gelecekte yanlış pozitifleri azaltmak ve uyarı sistemlerini ince ayar yapmak için kullanılır.
## Incident Response: Analysis

### Incident Analysis:
#### Bridging the Gap: Detection & Analysis:

Önceki kısımda, **Olay Müdahalesi - Tespit (Incident Response - Detection)** bölümünde; logların (kayıtların) nasıl toplandığını, ayrıştırıldığını (parse), ilişkilendirildiğini (correlate) ve önceliklendirilerek incelendiğini (triage) öğrendiniz. Bu süreç sayesinde yalnızca güvenilir alarmlar olay müdahale uzmanına ulaşır.

**Tespit (Detection)** şu soruya cevap verir:

> **"Şüpheli bir olay az önce gerçekleşti. Bununla ilgilenmeli miyiz?"**

Bir Tier 2 analisti / Olay Müdahale Uzmanı (Incident Responder) bu soruya **"Evet, ilgilenmeliyiz."** cevabını verdiği anda süreç **Analiz (Analysis)** aşamasına geçer. Bu aşamada amaç, gelen uyarıyı ayrıntılı bir anlayışa dönüştürerek tam olarak ne olduğunu, olayın ne kadar yayıldığını ve nasıl durdurulacağını belirlemektir.

Olay müdahalesinin (Incident Response) analiz aşaması, üst seviyeye eskale edilmiş bir uyarının güvenilir bir güvenlik olayı (security event) veya güvenlik ihlali (security incident) olarak kabul edildiği anda başlayan sistematik ve disiplinli inceleme sürecidir.

**Tespit (Detection)** aşaması şüpheli bir olayın meydana geldiğini veya gerçekleşmekte olduğunu belirler. Buna karşılık **Analiz (Analysis)** aşaması ise ne olduğunu, nasıl gerçekleştiğini, nerede meydana geldiğini ve ne kadar yayıldığını (kapsamını - scope) ortaya çıkarır.

Olay müdahale uzmanları; SIEM olay kayıtları (SIEM events), uç nokta telemetrisi (endpoint telemetry), bellek dökümleri (memory captures), disk imajları (disk images), ağ paket yakalamaları (network packet captures) ve Açık Kaynak İstihbaratı (OSINT - Open-Source Intelligence) gibi çeşitli kanıt kaynaklarından yararlanarak olayı doğrular, saldırganın gerçekleştirdiği faaliyetleri adım adım yeniden oluşturur (rekonstrüksiyon yapar) ve olayın işletme üzerindeki etkisini değerlendirir.

Analiz  aşamasının temel amacı belirsizliği ortadan kaldırmaktır. Bu süreçte false positives elenir, true positives doğrulanır ve ilgili loglar ile dijital kanıtlar (artifacts) arasında ilişki kurularak gözden kaçmış yanlış negatifler (false negatives) ortaya çıkarılır.

Etkilenen ana bilgisayarlar (hosts), kullanıcılar, veri kümeleri (data sets) ve zaman çizelgesi (timeline) doğru şekilde belirlenerek olayın kapsamı netleştirilir. Böylece olay müdahale ekipleri hem gereksiz kesintilere yol açabilecek aşırı müdahalelerin (over-reaction) hem de saldırganın sistemde kalıcı erişim noktalarını (footholds) gözden kaçırabilecek yetersiz müdahalelerin (under-reaction) önüne geçer.

Bu aşama ayrıca olayın **kök nedenini (root cause)** belirlemeyi amaçlar. Örneğin, olayın nedeni bir **oltalama (phishing) e-postası**, **yaması uygulanmamış (unpatched) bir web uygulaması güvenlik açığı** veya benzeri bir zafiyet olabilir. Böylece uygulanacak **iyileştirme (remediation)** çalışmaları yalnızca belirtileri değil, olayın gerçek nedenini de ortadan kaldırmaya odaklanır.

=="Loglar arasında pivot yapmak (Pivoting through logs)..."==  Bu ne anlama gelir?

**Loglar arasında pivot yapmak**, log verilerinizde bulunan tek bir kanıt parçasından (örneğin bir IP adresi, process hash değeri, kullanıcı ad, dosya yolu, URL vb.) yola çıkarak, bunu bir **başlangıç noktası (pivot point)** olarak kullanıp olayla ilişkili diğer kayıtları keşfetmeye yönelik araştırma tekniğidir. Bu yöntem sayesinde olayla bağlantılı diğer aktiviteler ortaya çıkarılır ve güvenlik olayının daha geniş ve daha net bir resmi elde edilir.

---

*Analizin Kapsamı Nedir?*

- **Kanıtların Korunması (Evidence Preservation)** – Verilerin bütünlüğünü sağlamak amacıyla uçucu belleği (volatile memory) yakalayın, log dışa aktarımlarını (log exports) güvence altına alın ve disk imajlarını (disk images) oluşturun.
- **Zaman Çizelgesinin Yeniden Oluşturulması (Timeline Reconstruction)** – Saldırganın faaliyetlerini dakika dakika ortaya koyan bir kronoloji oluşturmak için uç nokta (endpoint),ağ (network) ve bulut (cloud) olaylarını birleştirin.
- **IOC Genişletme ve Avcılık (IOC Expansion & Hunting)** – Yeni hash değerleri, alan adları (domains), IP adresleri, kayıt defteri anahtarları (registry keys) ve beacon (işaretleşme) kalıplarını çıkarın; ardından ek güvenlik ihlallerini ortaya çıkarmak için bunları kurum genelinde araştırın.
- **Kök Neden ve Etki Analizi (Root-Cause & Impact Analysis)** – Saldırının giriş vektörünü (entry vector), istismar edilen güvenlik açıklarını (exploited vulnerabilities), yatay hareket (lateral movement) yollarını ve erişilen ya da dışarı sızdırılan (**exfiltrated**) verileri belirleyin.
- **İş Bağlamı Haritalaması (Business Context Mapping)** – Doğru önem derecesini (severity) ve uyumluluk (compliance) kapsamında yapılması gereken işlemleri belirlemek için, etkilenen varlıkların kritikliğini ve düzenleyici kapsamı (**PCI**, **PHI**, **PI**) ile çapraz doğrulama yapın.

| **Kategori**                                                         | **Somut Faaliyetler ve Kullanılan Araçlar**                                                                                                                                                                                                                                           |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Evidence Preservation**                                            | Bellek yakalama (**Velociraptor**, **WinPMem**), disk imajı alma (disk imaging), logların güvenli bir depolama alanına (secure bucket) dışa aktarılması.                                                                                                                              |
| **Timeline Reconstruction**                                          | **Sysmon**, **Windows Event Logs**, **EDR**, **NetFlow** ve **Zeek** verilerinin birleştirilerek tek bir zaman çizelgesi oluşturulması (**Timesketch**, **Plaso**).                                                                                                                   |
| **IOC Genişletme ve Tehdit Avcılığı (IOC Expansion & Hunting)**      | Yeni hash değerleri, IP adresleri ve alan adlarının (domains) çıkarılması; ardından SIEM veya EDR arama yetenekleri kullanılarak kurum genelinde pivot aramaları yapılması.                                                                                                           |
| **Host Artefact Analysis**                                           | Çalışan süreçlerin (processes), **Windows Registry** kayıtlarının, **Scheduled Tasks** görevlerinin, **kalıcılık (persistence)** anahtarlarının, **$MFT (Master File Table)** ve **USN Journal**'ın (Windows) ya da **journald** ve **ext journal** kayıtlarının (Linux) incelenmesi. |
| **Zararlı Yazılım ve Betik Ön İncelemesi (Malware & Script Triage)** | Statik dize (string) analizi, sandbox ortamında çalıştırma, **C2 (Command and Control)** yapılandırmasının belirlenmesi ve bulguların **MITRE ATT&CK** teknikleriyle eşleştirilmesi.                                                                                                  |
| **Network Traffic Verification**                                     | PCAP dosyalarının çözülmesi veya incelenmesi, **beaconing (düzenli C2 iletişimi)** ve **veri sızdırma (exfiltration)** örüntülerinin tespit edilmesi, bulguların **DNS sorguları** ile ilişkilendirilmesi.                                                                            |
| **İş Bağlamı Haritalaması (Business Context Mapping)**               | Varlık kritikliğinin **CMDB (Configuration Management Database)** üzerinden, veri hassasiyetinin ise **PCI**, **PHI** ve diğer hassas veri sınıflandırmaları üzerinden değerlendirilmesi; ayrıca kullanıcı yetkilerinin analiz edilmesi.                                              |

*Analiz (Analysis) Aşaması Neden Vardır?*

- **Doğrulama (Verification)** – Olayın gerçekten bir güvenlik olayı olduğunu doğrulamak ve yanlış pozitifleri (false positives) elemek.
- **Kapsam Belirleme (Scoping)** – Etkilenen tüm ana bilgisayarları (hosts), kullanıcıları, verileri ve zaman çizelgesini (timeline) belirlemek.
- **Kök Nedenin Belirlenmesi (Root-Cause Discovery)** – Saldırının giriş vektörünü (entry vector) ve istismar edilen güvenlik açığını veya zayıflığı tespit etmek.
- **Etki Değerlendirmesi (Impact Assessment)** – Olayın iş süreçleri ve yasal/düzenleyici gereklilikler (regulatory ramifications) üzerindeki etkilerini değerlendirmek ve boyutunu belirlemek.
- **Karar Desteği (Decision Support)** – Sınırlandırma (containment), ortadan kaldırma (eradication) ve kurtarma (recovery) süreçlerinde kullanılmak üzere uygulanabilir ve eyleme dönüştürülebilir istihbarat sağlamak.


**Analiz aşaması**, kapsamı tam olarak belirlenmiş ve güçlü kanıtlarla desteklenmiş güvenlik olayını **sınırlandırma (containment)** ve **ortadan kaldırma (eradication)** için ilgili ekiplerine devreder(ya da aynı ekip olabilir).

**Sistem izolasyonu (isolation)** komutları, **güvenlik duvarı (firewall)** engelleme kuralları, **EDR karantina (quarantine)** işlemleri ve **yama (patch)** talimatları; analiz sırasında oluşturulan **zaman çizelgesi (timeline)** ve **IOC (Indicators of Compromise) paketi** temel alınarak hazırlanır.

**Kurtarma (Recovery)** ekipleri de bu  çıktıları kullanarak sistemlerin tamamen temizlendiğini doğrular ve sistemlerin üretim ortamına (production)  güvenli bir şekilde geri alınacağı zamanı planlar. Titizlikle yürütülmüş bir analiz aşaması olmadan, sonraki müdahale adımları yanlış hedefe yöneltilebilir, eksik kalabilir veya olayın gerçek etkisine kıyasla gereğinden fazla ya da yetersiz olabilir. Bu durum ise kuruluşu yeniden enfekte olma (reinfection) riskiyle ve düzenleyici yaptırımlarla (regulatory penalties karşı karşıya bırakabilir.

*Özetle*

**Tespit (Detection)** alarmı çalar; **Analiz (Analysis)** ise bu alarmı net ve eyleme dönüştürülebilir bir tabloya çevirir.

Kapsamlı bir analiz olmadan, **sınırlandırma (containment)** eksik kalabilir, **ortadan kaldırma (eradication)** yanlış hedefe yönelebilir ve **kurtarma (recovery)** geçici olabilir. Bu aşamada ustalaşmak, sonraki tüm olay müdahalesi (Incident Response - IR) adımlarının kararlı, verimli ve tamamen gerekçelendirilmiş olmasını sağlar.
#### First Response: The First 5 Minutes:

*“İlk Müdahale” (First Response) / “Acil Önceliklendirme” (Hot Triage) Nedir?*

Bir uyarı (alert) eskale edildiğinde, müdahaleyi yapan kişinin gerçekleştirdiği ilk adımlar **ilk müdahale (first response)** olarak adlandırılır (çoğu zaman “hot triage” olarak da bilinir).

Bu aşama, hızlı bir değerlendirme sürecidir ve “Bu kötü görünüyor” ifadesini **“Evet ya da hayır; ve önümüzdeki bir saat içinde ne yapmalıyız?”** kararına dönüştürür.

**First Response**, disk imajı alma, bellek adli analizi (memory forensics) veya üst düzey yönetim bilgilendirmeleri (board-room briefings) gibi süreçler başlamadan çok önce gerçekleştirilir.

*Amacı:*

| **Hedef**                                                                            | **Neden Önemlidir**                                                                                                                                         |
| ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Uyarıyı doğrulamak (Validate the alert)**                                          | İnsanları harekete geçirmeden veya üretim sistemlerini etkileyebilecek aksiyonlar almadan önce yanlış eskalasyonları (false escalations) ortadan kaldırmak. |
| **Uçucu kanıtları korumak (Preserve volatile evidence)**                             | Canlı ağ bağlantıları, RAM üzerindeki artefaktlar ve log tamponları (log buffers) dakikalar içinde kaybolabilir.                                            |
| **Kapsam ve riski tahmin etmek (Estimate scope & risk)**                             | Olayın tek bir ana bilgisayarı mı, tüm bir alt ağı (subnet) mı yoksa bulut kiracılıklarını (cloud tenants) mı etkilediğini belirlemek.                      |
| **Gerekirse hızlı sınırlandırmayı tetiklemek (Trigger rapid containment if needed)** | Erken sistem izolasyonu veya IP engelleme işlemleri, veri hırsızlığını (data theft) veya fidye yazılımı (ransomware) çalışmasını durdurabilir.              |

*Tipik Faaliyetler (2 - 10 Dakika)*
- **Aç ve durumu anla (Open & orient)** – Olay kaydını (ticket) aç, varlık kritikliğini (asset criticality), SLA’yi ve varsa otomatik uygulanmış sınırlandırma (auto-containment) adımlarını not et.
- **Tetikleyici sorguyu yeniden çalıştır** – Bunun bir parse hatası ya da geliştirme/lab trafiği olmadığını doğrulamak için zaman aralığını biraz genişleterek aynı sorguyu tekrar çalıştır.
- **Ana IOC üzerinden pivot yap** – Temel bir IOC (IP, hash, kullanıcı) üzerinden tek bir pivot gerçekleştirerek olası yatay hareketi (lateral movement) veya tekrarlayan tespitleri kontrol et.
- **Uçucu verileri anlık olarak kaydet (Snapshot volatile data)** – Eğer sistem hâlâ aktifse canlı bellek (live memory capture), açık dosya listesi (open-file list) ve mevcut ağ bağlantıları (network sockets) gibi uçucu verileri yakala.
- **Sınırlandırma kararı al (Containment decision)** – Aktivite devam ediyorsa ve risk yüksekse hemen izolasyon/engelleme uygula; değilse koordineli müdahale için daha sonra yapılacak şekilde işaretle.
- **Dokümante et ve bildir (Document & notify)** – Olay kaydına kısa ve net 1–2 satır ekle ve vardiya lideri (shift lead) veya varlık sahibine (asset owner) bilgi ver.

*Full/Deep Analysis'den Farkı*

| **Acil Önceliklendirme (Hot Triage / First Response)**                           | **Tam/Derin Analiz (Full/Deep Analysis)**                                                               |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| 2–10 dakika                                                                      | Dakikalar, saatler veya günler                                                                          |
| Yüksek seviyede kapsam belirleme, “kanamayı durdurma” (stop-the-bleed) kararları | Derinlemesine ana bilgisayar ve ağ analizi, adli inceleme (forensics), kök neden analizi ve etki ölçümü |
| Sınırlı, hızlı sorgular ve canlı müdahale araçları                               | Tam SIEM pivotları, bellek ve disk imajlama, zararlı yazılım tersine mühendisliği                       |
| Nöbetçi (on-call) müdahale eden kişi tarafından yürütülür                        | Tüm olay müdahale ekibi, uzmanlar ve yönetim dahil olabilir                                             |

---

 *The First 5 Minutes: Rapid Incident-Validation Checklist*
 
Zaman, yükseltilmiş (escalated) bir uyarının kuyruğunuza (queue) düşmesiyle birlikte başlar.

Bu ilk beş dakika, bir güvenlik ihlalini (breach) hızlıca kontrol altına alıp alamayacağınızı ya da yanlış bir alarm (false alarm) için zaman kaybedip kaybetmeyeceğinizi belirler.

Altta, yeni bir vakayı (case) devraldığınız her seferde kullanabileceğiniz kısa ve pratik bir **Hızlı Olay Doğrulama Kontrol Listesi (Rapid Incident-Validation Checklist)** yer almaktadır.

![Pasted image 20260627232624.png](subattachment/Pasted%20image%2020260627232624.png)

***İlk 5 Dakika: Örnek Senaryo***

Saat 02:17’de, SOC’un (Security Operations Center) alarm sistemi yüksek öncelikli (high-severity) bir uyarı üretir:

> “FIN-APP-SVR01 (bir finans sunucusu) üzerinde çalışan bir **PowerShell çıkış script’i**, son tehdit istihbaratı (threat-intel) akışlarında **APT29 altyapısıyla ilişkilendirilen 45.145.12.77 IP adresiyle iletişim kurdu.**”

Bir **Tier-1 analisti** bu uyarıyı zaten önceden incelemiş (triage etmiş), güvenilir olduğuna karar vermiş ve olayı nöbetçi Olay Müdahale Uzmanı (Incident Responder) olan sana eskale etmiştir.

 *1 - Onayla ve Durumu Anla (Dakika 0–1)*
- Olay kaydını (ticket) IR platformunda aç (örn. **TheHive** veya **ServiceNow**).
- Triage özetini hızlıca gözden geçir: kural adı, önem seviyesi (severity), etkilenen host, zaman damgası ve varsa otomatik sınırlandırma (ör. EDR ağ izolasyonu).
- SLA sayacının başladığını doğrula.
**Neden:**  
Çift iş yapmayı (duplicate work) önlemek ve Tier-1 ekibinin zaten ne yaptığını net şekilde bilmek.

*2 - Hızlı Doğrulama (Dakika 1–2)*
- Tetikleyici SIEM sorgusunu yeniden çalıştır, ancak zaman penceresini ±5 dakika genişlet.

**Splunk SPL Sorgu Örneği:**

`index=oswin host=FIN-APP-SVR01 process_name=powershell.exe`
`| search CommandLine="*45.145.12.77*"`
`| table _time, User, CommandLine, ParentProcess`

- Olayın bir **parsing hatası**, **test trafiği** veya **sandbox tetiklemesi (detonation)** olmadığını doğrula.

**Neden:**  
Daha fazla zaman ve efor harcamadan önce yanlış eskalasyonları yakalamak.

*3 - Kapsam Anlık Görüntüsü (Dakika 2–3)*
- Hash, kullanıcı ve IP üzerinde pivot yaparak şunları kontrol et:
    - Diğer hostlar aynı IP ile iletişim kurmuş mu?
    - Aynı PowerShell hash’i başka sistemlerde çalışmış mı?
- Varlık kritikliğini kontrol et: finans sunucusu = **“crown jewel” (kritik varlık)** → potansiyel olarak yüksek etki.
- FIN-APP-SVR01’in son 24 saat içinde başka alarm üretip üretmediğini incele.

**Neden:**  Olayın izole mi olduğunu yoksa zaten yatay yayılım (lateral movement) gösterip göstermediğini belirlemek. Bu, uygulanacak **sınırlandırma (containment) kapsamını** doğrudan yönlendirir.

*4 - İlk Sınırlandırma Kararı (Dakika 3–4)*

Eğer sunucu hâlâ **beaconing (komuta-kontrol iletişimi)** yapıyorsa, EDR üzerinden host izolasyonu veya IP için güvenlik duvarı (firewall) engellemesi başlat.
- Eğer beaconing durduysa ve sistemi izole etmenin iş açısından riski yüksekse, **ertelenmiş sınırlandırma (deferred containment)** planla ancak gerekli dokümantasyonu başlat.

**Neden:**  
Erken müdahale, **veri sızdırmayı (data theft)** veya **ikinci aşama zararlı yüklerin (second-stage payloads)** çalışmasını durdurabilir.

Erken izolasyon her zaman doğru olmayabilir. İzolasyon (host isolation), teknik olarak saldırıyı durdurabilir ama aynı   anda delil kaybına da neden olabilir ayrıca:

Eğer makineyi erken izole edersen:
- saldırganın aktif bağlantılarını
- bellekteki (RAM) geçici izleri
- ağ üzerinden yaptığı davranışları

kaçırabilirsin.  Bu da **kök neden analizini zorlaştırır**.

*5 - Dokümantasyon ve İletişim (Dakika 4–5)*
- Olay kaydına (ticket) kısa ve net bir not ekle:
    > “FIN-APP-SVR01 üzerinde 45.145.12.77 IP’sinden kötü amaçlı PowerShell indirme aktivitesi doğrulandı. Aynı IP’ye bağlanan başka host yok. Host CrowdStrike üzerinden izole edildi. Sonraki adım: bellek yakalama (memory capture) ve kalıcılık (persistence) kontrolü.”

- Eğer izolasyon hizmetleri etkileyebilecekse **Finance-IT** iletişim kişisini bilgilendir (page et).
- Ham olay verisini (raw event JSON/SOAR vb.) ve genişletilmiş arama sonuçlarını ekle.

**Neden:**  
Net bir **denetim izi (audit trail)** oluşturur ve tüm paydaşların bilgilendirilmesini sağlar.

*Sonrasında Ne Olur?*
Olay doğrulandıktan ve ilk kapsam belirlendikten sonra, daha derin bir analiz aşamasına geçilir: bellek dökümleri (memory dumps), disk incelemesi (disk triage), kalıcılık avcılığı (persistence hunting) ve kurum genelinde IOC taramaları (IOC sweeps) yapılır.

Ancak bu ilk beş dakika — yani **olayı kabul etme, doğrulama, kapsam belirleme, sınırlandırma ve dokümantasyon** adımları — bundan sonra sizin ve tüm olay müdahale ekibinin alacağı her kararın temelini oluşturur.
#### Beyond First Response: Deep Analysis

 *Derin Analiz (Deep Analysis)” Ne Anlama Gelir?*

Olay müdahalesinde **Derin Analiz (Deep Analysis)**, hızlı bir “evet/hayır ve ne kadar büyük?” doğrulamasından, adli bilişim seviyesinde (forensic-level) bir incelemeye geçişi ifade eder. Bu aşama; tehdidin nasıl çalıştığını, neleri değiştirdiğini, hangi verilere eriştiğini ve yan etki oluşturmadan (collateral damage) nasıl ortadan kaldırılabileceğini belirlemeyi amaçlar.

Bu aşama genellikle şu durumlarda tetiklenir:
- Aktivitenin kötü amaçlı olduğu doğrulanmış, ancak henüz tam kapsamı belirlenmemişse.
- Kritik sistemler (crown-jewel) veya düzenlemeye tabi veriler (regulated data) sürece dahilse.
- Ya da sınırlandırma kararları **cerrahi hassasiyet** gerektiriyorsa (ör. kök neden yamasının uygulanması, seçici geri alma, yasal delil koruma gibi).

*Endpoint merkezli analiz*

**Temel görevler:**
- Kod enjeksiyonu, kimlik bilgileri ve zararlı yazılım yapılandırmalarını çıkarmak için tam bellek adli analizi (Volatility, Rekall).
- Kalıcılık mekanizmalarını, zaman manipülasyonlarını (timestomp) ve silinmiş dosyaları tespit etmek için disk ve registry analizi.
- Terk edilmiş/düşürülmüş çalıştırılabilir dosyalar ve scriptler üzerinde ikili dosya inceleme ve tersine mühendislik (Ghidra, CyberChef).
- Dosya sistemi, log ve registry zaman damgalarını birleştirerek süper zaman çizelgesi oluşturma (Plaso/Timesketch).
- Shellbags, jump list’ler ve tarayıcı geçmişi gibi kullanıcı izlerinin incelenmesi.

**Kullanılan araçlar ve artefaktlar:**
- RAM dökümleri, SMFT/USN kayıtları, Sysmon ve Windows logları, zamanlanmış görev XML dosyaları, kötü amaçlı ikili dosyalar.

*Network merkezli analiz (Ağ odaklı analiz)*
**Temel görevler:**
- Trafik yüklerini çözümlemek veya incelemek için tam paket yakalama (PCAP) analizi (Wireshark, Zeek PCAP analizörü).
- C2 (komuta-kontrol) zamanlaması ve jitter analizi için beacon pattern tespiti (RITA, Arkime).
- HTTP/2 çoklu akışları dahil olmak üzere exfiltrated verileri, sertifikaları çıkarmak için protokol ayrıştırma.
- ASN, TLS parmak izi, JA3/JA4 hash gibi tehdit istihbaratı verileriyle korelasyon.
- Alt ağlar arasındaki yatay hareketi haritalamak için trafik akışlarının grafiklenmesi (Malcom, Splunk Traffic App).

**Kullanılan araçlar ve artefaktlar:**
- PCAP dosyaları, NetFlow verileri, Zeek logları, TLS el sıkışma verileri, DNS sorgu logları.

***Exampe:***
![Pasted image 20260628000407.png](subattachment/Pasted%20image%2020260628000407.png)
*Uyarı (00:00) → Splunk kritik bir uyarı oluşturur:*
Seviye 1 analist ilk triyajı gerçekleştirmiş ve bunu doğrulama ve analiz (gerekirse) için nöbetçi olay müdahale uzmanı olarak size iletmiştir.

Bilet/vaka aşağıdaki bilgileri içermektedir:  

`FIN-SQL01 üzerinde gizli bir PowerShell oturumu çalıştırılmıştır ve bu oturum, 198.51.100.77 adresindeki uzak bir sunucudan “beacon.exe” adlı bir ikili/yürütülebilir dosyayı indirmektedir.`

*First 5 Minutes:*

| Dakika | Aksiyon                                                                | Sonuç                                                                                 |
| ------ | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| 0-1    | Bileti açar ve Seviye 1 analistin eklediği bilgileri okursunuz.        | Etkilenen sunucu, kullanıcı ve ilk hash doğrulanır.                                   |
| 1-2    | SIEM sorgusu yeniden çalıştırılır (+5 dk).                             | Üç eşleşen PowerShell olayı tespit edilir.                                            |
| 2-3    | Hash ve IP üzerinden pivot yapılır.                                    | Başka hiçbir sunucuda aktivite görülmez; varlık üretim ortamında bir SQL sunucusudur. |
| 3-4    | EDR sunucuyu izole eder ve firewall IP’yi engeller.                    | Aktif beacon trafiği durdurulur.                                                      |
| 4-5    | Bilet güncellenir, loglar eklenir ve DBA sorumlusuna bildirim yapılır. | Olay doğrulanır, kapsam tek kritik sunucu olarak belirlenir.                          |
**Daha derin analiz neden artık gerekli:** Kritik öneme sahip bir veritabanı sunucusu güvenilmeyen kod çalıştırdı; bunun sonucunda düzenleyiciler, verilerin okunup okunmadığı veya değiştirilip değiştirilmediğine dair kanıt talep edebilir.  Sunucunun tekrar üretim ortamına (production) alınmasından önce kök neden (root cause) ve kalıcılık (persistence) mutlaka tespit edilmelidir.

*Derin Endpoint Analiz Adımları*
 
 **1 -Bellek Adli Analizi (Memory Forensics)**
- RAM, Velociraptor kullanılarak dökülür (dump edilir), ardından Volatility ile `malfind` çalıştırılır ve `sqlservr.exe` sürecinde enjekte edilmiş shellcode aranır.
- Süreç stringlerinden C2 (Command & Control) URL’si ve AES anahtarı çıkarılır.

 **2 - Disk ve Registry İncelemesi**
- MFT ve Sysmon Event 11 analiz edilerek `beacon.exe` dosyasının şu konuma bırakıldığı doğrulanır:  
    `C:\ProgramData\Adobe\`
- Registry hive incelemesi, yeni bir run-key (başlangıç kaydı) oluşturulduğunu gösterir:  
    `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\Adobe Update`

	**NOT:** Master File Table (MFT), NTFS dosya sisteminin “kalbi”dir.
	Windows disklerinde her dosya ve klasör hakkında meta veriyi tutar:
	- Dosya adı
	- Boyut
	- Zaman damgaları (oluşturma/değiştirme)
	- Diskteki fiziksel konum
	- Silinmiş dosya izleri

	**Adli analizde neden önemlidir?**-
	- Silinen dosyaları bile izlemeye yardımcı olur
	- Dosya oluşturulma / çalıştırılma zamanlarını doğrular
	- Malware’in sisteme ne zaman bırakıldığını gösterir

**3 - Binary Triage**
- Statik analiz sırasında string içeriklerinde 7-Zip ile oluşturulmuş self-extract (kendi kendini açan arşiv) yapısı ve Mimikatz DLL bileşenleri tespit edilir.
- Sandbox ortamında (offline çalıştırma) yapılan dinamik analiz, credential dump (kimlik bilgisi dökümü) modülünün aktif şekilde çalıştığını doğrular.

**4 - Zaman Çizelgesi Oluşturma (Timeline Development)**
- MFT, Prefetch, Windows Event ID 4688 ve Sysmon logları Timesketch üzerinde birleştirilir ve korelasyon yapılır.
- İlk çalıştırmanın, HR-LAPTOP02 adlı cihazdan bir RDP oturumu üzerinden gerçekleştiği ve bunun saldırıdan **18 dakika önce** olduğu tespit edilir.

**5 - IOC Genişletme & Kurumsal Av (Enterprise Threat Hunting)**
- `beacon.exe`, shellcode ve 7-Zip payload’a ait hash değerleri EDR (Endpoint Detection & Response) platformu genelinde taranır.
- Aynı imzaya sahip  iki ek bulaşma staging sunucularında tespit edilir.
- Staging sunucular, ayrı bir containment (izolasyon) sürecine alınmak üzere kuyruğa eklenir.

**6 - Root-Cause Identification**
- RDP loglarında, domain admin yetkisine sahip `svc_backup` hesabı ile başarılı giriş tespit edilir.
- Active Directory (AD) logları ile korelasyon kurulduğunda, HR-LAPTOP02 üzerinde **bir saat önce password spray (şifre deneme saldırısı)** alarmı oluştuğu görülür.

*Deliverables/Outputs:*

| Çıktı                                                  | Containment & Recovery’e Katkısı                                                                                         |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| IOC seti (hashler, IP, registry key)                   | Yeni firewall engelleme kuralları, EDR karantina kuralları ve SIEM tespit kuralları oluşturulur                          |
| Kök neden raporu (kompromize RDP kimlik bilgileri)     | Acil parola sıfırlamaları yapılır, 2FA devreye alınır ve RDP audit politikası güncellenir                                |
| Adli zaman çizelgesi ve veri erişim listesi            | Veritabanı yöneticisi (DBA) veri bütünlüğünü doğrular, hukuk/uyum ekibi veri ihlali bildirim yükümlülüğünü değerlendirir |
| Tespit açığı (PowerShell downgrade kuralının olmaması) | Tespit mühendisliği ekibi yeni güvenlik kontrolleri yazar ve SOAR playbook güncellenir                                   |

*Ana Çıkarım (Key Takeaway)*

Özetle: Daha derin analiz, “FIN-SQL01 üzerinde malware var” şeklindeki hızlı tespiti; tam, doğru ve kapsamlı bir olaya dönüştürür. Bu kapsamlı anlatım aşağıdaki kritik bilgileri içerir:

- Giriş vektörü / İlk erişim noktası (Initial Access Vector)
- Yanal yayılım (Lateral Movement) ve kapsam (scope)
- Kimlik bilgisi sızıntısı (Credential Exposure)
- Veri etkisi (Data Impact)
- Somut temizleme ve ortadan kaldırma adımları (Eradication Steps)

Bu yaklaşım, sınırlama (containment) sürecinin daha isabetli olmasını ve kurtarma (recovery) sürecinin hem güvenli hem de uyumlu (compliant) şekilde yürütülmesini sağlar.
#### Event Triage & Collection:

Bir olay doğrulandıktan sonra, müdahale eden kişi sonraki analiz sürecinin parçası olarak daha fazla artefakt incelemek durumunda kalabilir. Bu artefaktları analiz edebilmek için uç noktalardan (endpoint) kanıt/veri toplanması gerekir.

Ancak veri/kanıt toplama sürecine başlamadan önce, hangi veri/kanıtların toplanacağını ve hangi sırayla toplanacağını belirlemek için olaya özgü bir “kanıt triage” süreci uygulanmalıdır.

Event triage, hızlı ancak yapılandırılmış bir karar mekanizması sağlar ve şu hedefleri güvence altına alır:
- En doğru artefaktları, en uygun sırayla toplamak (en yüksek değerli ve en uçucu olanlardan başlayarak, örneğin RAM gibi)
- Zincirleme muhafaza (chain of custody) sürecini koruyarak her bir öğenin hem hukuki hem de teknik açıdan savunulabilir olmasını sağlamak
- Ad-hoc (plansız,geçici) seçimler yerine, tekrarlanabilir ve yeniden kullanılabilir bir puanlama matrisi kullanarak analiz sürecinde “karar verememe” durumunu önlemek.

*Event Triage’ın Toplama / Elde Etme (Acquisition) Sürecini Şekillendirmesi*

Event triage, veri toplama aşamasından önce uygulanan bir karar filtresidir. Bu süreç iki temel soruya yanıt verir:

1. **Adli değer (Forensic Value):**  
    “Hangi artefaktlar soruşturma açısından en yüksek değeri sağlar?”
2. **Uçuculuk (Volatility):**  
    “Hangi artefaktlar en hızlı şekilde kaybolur veya değişir?”

Müdahale ekipleri genellikle her aday artefaktı iki ayrı ölçekte değerlendirir: **adli değer** ve **uçuculuk**. Bu değerlendirme hızlı bir puanlama matrisi ile yapılır (1 = düşük, 3 = yüksek).

Her artefakt için elde edilen toplam puan, toplama önceliğini belirler.

![Pasted image 20260628191549.png](subattachment/Pasted%20image%2020260628191549.png)

**Nasıl çalışır:**
1. Her bir artefaktı (RAM dökümü, Sysmon log’u, PCAP, registry hive, zararlı yazılım örneği vb.) iki boyut üzerinden puanla:
    - Adli değer (forensic value)
    - Uçuculuk (volatility)
2. Bu iki puanı topla. Bu durumda alınabilecek maksimum toplam puan **6’dır**.
3. Toplam puanı en yüksekten en düşüğe doğru sıralayarak toplama işlemini gerçekleştir.

Bir olay doğrulandıktan, kapsamı belirlenip (scoped) kanıt triage işlemi tamamlandıktan sonra bir sonraki adım, daha derin analizleri desteklemek amacıyla kanıtların toplanması / elde edilmesi (collection/acquisition) sürecidir.

Kanıt toplama / elde etme (acquisition), triage aşamasında belirlenen tüm artefaktların, derinlemesine analiz için kullanılmak üzere tam (eksiksiz) ve hukuken savunulabilir (defensible) bir kopyasının alınması sürecidir.

Bu süreç, şu gibi temel sorulara yanıt vermeyi mümkün kılar:
- Saldırının / olayın nedeni neydi?
- Saldırı nasıl gerçekleşti / nasıl ilerledi?
- Hangi sistemlere erişildi ve neler değiştirildi?
- Hangi verilere erişildi?
- Herhangi bir veri sızdırıldı mı / çalındı mı?

![Pasted image 20260628192222.png](subattachment/Pasted%20image%2020260628192222.png)

Artık kanıt triage ve toplama sürecini anladığımıza göre, analiz sırasında kullanılan farklı kanıt kaynaklarına ve bunların hangi araçlarla elde edilebileceğine odaklanabiliriz.

Aşağıda, ilk müdahale (first response) ve sonrasındaki derin analiz sırasında referans olarak kullanabileceğiniz operasyonel bir kontrol listesi içerir. Bu liste:

- Ne toplanacağını,
- Neden değerli olduğunu,
- Ve bunu elde etmek için kullanılan kanıtlanmış araçları

satır satır açıklar. Her artefakt için **zincirleme muhafazayı (chain of custody) korumak amacıyla**, her öğe derhal **hash’lenmeli, loglanmalı ve güvenli şekilde saklanmalıdır**.

![Pasted image 20260628193030.png](subattachment/Pasted%20image%2020260628193030.png)

![Pasted image 20260628193047.png](subattachment/Pasted%20image%2020260628193047.png)

**Kanıt Toplama (Evidence Acquisition): Hızlı İş Akışı**

- **Uçuculuk → Değer önceliklendirmesi**
    - RAM > live process list > geçici (transient) loglar > disk imajı
- **Güvenilir ve sürüm kontrollü araçlar kullan**
    -  Her elde  edilen kanıtın özetlenmiş bir kopyasını saklayın.
- **Anında hash alma**
    - Her döküm için SHA-256 hesapla
        - Örnek: `sha256sum mem.raw > mem.raw.sha256`
- **Her adımı logla**
    - Kim, neyi, nerede ve ne zaman yaptı bilgilerini kaydet
    - Ticket sistemi veya özel bir chain-of-custody formu kullan
- **Güvenli saklama**
    - Write-once S3 bucket
    - Değiştirilemez (immutable) evidence NAS
    - Şifrelenmiş harici disk kullan

*Özetle:*

**Event triage, hızlı bir önceliklendirme adımıdır.**
Bu aşamada her artefaktın uçuculuğu (_volatility_) ve adli değeri (_forensic value_) dikkate alınarak neyin toplanacağı, ne kadar hızlı toplanacağı ve hangi sırayla alınacağı belirlenir.

**Veri toplama (acquisition)** ise bu önceliklendirmeden sonra gelir:  
Belirlenen sıralamaya göre uygun araçlar kullanılarak yüksek öncelikli öğeler önce yakalanır (örneğin RAM dökümünün disk imajından önce alınması). Her artefakt hash’lenir ve loglanarak zincirleme muhafaza (_chain of custody_) korunur.

Bunu şöyle düşünebilirsin:  
Kanıt triage, zaman baskısı altında hazırlanan bir **alışveriş listesi** gibidir; acquisition ise bu listedeki ürünleri raftan toplama sürecidir.
Eğer triage yapılmazsa, en kritik ve kısa ömürlü kanıtlar kaybolurken düşük değerli veya daha az acil verilerle vakit kaybedilme riski ortaya çıkar.
### Endpoint Analysis:

#### Introduction to Endpoint Analysis:

**Uç Nokta Analizi (Endpoint Analysis)**, bir uyarı (alert) sonrasında kötü amaçlı bir etkinliğe dahil olabileceği düşünülen tek bir host’un sistematik şekilde incelenmesidir. Bu host; bir iş istasyonu, dizüstü bilgisayar, sunucu, sanal makine (VM), container veya mobil cihaz olabilir.

Bu süreçte, uç nokta üzerinde bulunan kanıt kaynakları kullanılır:
- olay günlükleri (event logs)
- bellek (memory)
- registry hive’ları
- dosya sistemi artefaktları
- çalışan süreçler (running processes)
- ağ soketleri (network sockets) olabilir.

Bu veriler sayesinde müdahale eden kişi, saldırganın o uç nokta ile nasıl etkileşime geçtiğini yeniden kurgular:
- **Giriş vektörü (Entry vector)**  
    Phishing bağlantısı, RDP brute-force, USB üzerinden bulaşma vb.
- **Çalıştırma ve yetki yükseltme (Execution & privilege escalation)**  
    Script’ler, Living-off-the-Land Binary’leri (LOLBins), servis kurulumları
- **Kalıcılık (Persistence)**  
    Scheduled task’ler, Run anahtarları, WMI event subscriber’ları
- **Kimlik bilgisi hırsızlığı ve lateral movement**  
    LSASS dump işlemleri, cache’lenmiş token’lar
- **Yerel etki (Local impact)**  
    Dosya sızdırma (exfiltration), veritabanı değişiklikleri, ransomware bırakılması

Bir SIEM, “FIN-WS-01” üzerinde şüpheli bir şey gerçekleştiğini söyleyebilir; ancak uç nokta analizi, bu host üzerinde gerçekte ne olduğunu adım adım ortaya koyar. Süreç boyunca oluşan süreçler (processes), bırakılan dosyalar (files dropped), değiştirilen registry anahtarları, ele geçirilen kimlik bilgileri ve uçucu bellek (volatile memory) ya da disk üzerinde kalan artefaktlar detaylı şekilde incelenir.

Kısacası, uç nokta analizi, “Host X üzerinde kötü bir şey oldu” şeklindeki belirsiz bir uyarıyı; **kanıta dayalı, net ve kronolojik bir olay anlatısına** dönüştürür. Bu sayede olay müdahale ekipleri tehditleri hedefe yönelik şekilde ortadan kaldırabilir (surgical response), kalıcılığı temizleyebilir ve saldırının tekrar oluşmasını önleyebilir.

| Amaç                                                                        | Neden Kritik                                                                                                                                                                              |
| --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Uyarıyı doğrulama (Validate the alert)**                                  | Yanlış pozitif (false positive) riskini ortadan kaldırarak gerçek kötü amaçlı artefaktların varlığını doğrular; gereksiz ve maliyetli aşırı tepkiyi önler.                                |
| **Scope the compromise)**                                                   | Host’un “patient zero” olup olmadığını ya da daha geniş bir saldırının parçası mı olduğunu ortaya çıkarır; saldırganın ne kadar ilerlediğini netleştirir.                                 |
| **Identify root cause**                                                     | Zafiyetin tam kaynağını (örn. yamalanmamış açık, zayıf parola, kimlik bilgisi hırsızlığı) belirleyerek yalnızca semptomları değil, asıl problemi gidermeyi sağlar.                        |
| **IOC toplama (Harvest Indicators of Compromise)**                          | Hash’ler, C2 alan adları, registry anahtarları ve kalıcılık yolları gibi göstergeleri çıkarır; diğer sistemlerde avlanmayı (threat hunting) mümkün kılar ve tespit kurallarını günceller. |
| **Kanıtı koruma (Preserve evidence)**                                       | RAM dökümleri ve disk imajları gibi adli açıdan geçerli (forensically sound) artefaktları toplayarak yasal, düzenleyici veya sigorta gereksinimlerini karşılar.                           |
| **İzolasyon ve temizlemeyi yönlendirme (Inform containment & eradication)** | Hangi servislerin izole edileceğini, hangi kalıcılık mekanizmalarının silineceğini ve hangi yamaların/parola sıfırlamalarının yapılacağını belirler; yeniden enfeksiyonu önler.           |
| **İş etkisini ölçme (Quantify business impact)**                            | Hassas veriye erişilip erişilmediğini veya değiştirilip değiştirilmediğini ortaya koyar; bildirim (disclosure) ve kurtarma önceliklerini şekillendirir.                                   |

*Uç Nokta Analizi – IR Sürecindeki Yeri*
1. **Tespit & Analiz (Detection & Analysis)**  
    Uç nokta analizi, yükseltilmiş (escalated) bir uyarı doğrulandıktan sonra başlar.
2. **Sınırlama & Temizleme (Containment & Eradication)**  
    Analizden elde edilen bulgular; host izolasyonu, zararlı yazılımın kaldırılması ve güvenlik yamalarının uygulanması gibi aksiyonları doğrudan yönlendirir.
3. **Kurtarma (Recovery)**  
    Sistemlerin yeniden üretim ortamına alınmadan önce tamamen temiz olduğunun doğrulanması, elde edilen adli kanıtlara dayanır.
4. **Öğrenilen dersler (Lessons Learned)**  
    Toplanan artefaktlar ve kök neden analizi, tespit mekanizmalarının ve güvenlik kontrollerinin iyileştirilmesine katkı sağlar.

*Endpoint Analizinin Ana Kategorileri:*

| Category                                             | Cevaplanan Temel Sorular                                                      | Ana Kanıtlar & Araçlar                                                                                                                                        |
| ---------------------------------------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Log Analysis**                                     | İşletim sistemi / EDR ne kaydetti?                                            | Windows Event / Sysmon, Linux `journalctl` / `auth.log`; SIEM üzerinden görüntülenir. Araçlar: EVTXtract, ELK, Splunk                                         |
| **Process & Execution-Tree Analysis**                | Hangi süreçler çalıştı ve hangi sırayla?                                      | Parent/child PID’ler, komut satırları, ebeveyn hash’leri. Araçlar: Process Explorer (canlı), EDR konsolu, KAPE, ProcDump (zaman çizelgeleri)                  |
| **Persistence & Autostart Analysis**                 | Zararlı yazılım yeniden başlatmalardan sonra nasıl kalıcılık sağlar?          | Registry Run anahtarları, scheduled tasks, services, WMI subscriptions; Linux’ta cron/systemd unit’leri. Araçlar: Autoruns, RegRipper, Velociraptor sorguları |
| **Memory (Volatile) Forensics**                      | RAM’de çalışan veya enjekte edilmiş ne var?                                   | In-memory DLL’ler, reflective loader’lar, LSASS içi kimlik bilgileri, encryption keys. Araçlar: Volatility, Rekall, Comae                                     |
| **File-System & Disk Forensics**                     | Hangi dosyalar oluşturuldu, değiştirildi veya silindi?                        | MFT, USN Journal, shadow copies, timestomp izleri. Araçlar: FTK Imager, Autopsy, Sleuth Kit                                                                   |
| **Registry / Configuration Hive Analysis (Windows)** | Sistem veya kullanıcı davranışını gösteren yapılandırma değişiklikleri neler? | RecentDocs, Shellbags, UserAssist, SAM değişiklikleri. Araçlar: RegRipper, hivex                                                                              |
| **User-Activity Artefact Analysis**                  | Kullanıcı ne açtı veya çalıştırdı?                                            | Jump Lists, LNK dosyaları, tarayıcı geçmişi, RDP cache, bash history                                                                                          |
| **Credential & Account Analysis**                    | Kimlik bilgileri sızdırıldı, oluşturuldu veya kötüye kullanıldı mı?           | Password hash’leri, keytab ticket’lar, yeni admin hesaplar; araçlar: Mimikatz çıktısı, SAM diffing, Kerberos logları                                          |
| **Binary / Malware Triage**                          | Payload ne yapıyor?                                                           | Hash tespiti, statik string analizi, sandbox çalıştırma; araçlar: Detect-It-Easy, PE-Studio, CyberChef, Any.Run                                               |
| **Driver & Kernel-Module Analysis**                  | Rootkit veya zararlı driver var mı?                                           | İmzalanmamış driver’lar, SSDT hook’ları, kernel callback’leri; araçlar: GMER, WinDbg, Kernel Detective                                                        |
| **Timeline Reconstruction (Super-Timeline)**         | Tüm artefaktlar ne zaman değişti?                                             | Log, dosya ve registry timestamp’lerinin birleşik görünümü; araçlar: Plaso, Timesketch                                                                        |
| **Live Response vs. Dead-Box Analysis**              | İnceleme sistemi çalışırken mi yoksa offline mı yapılmalı?                    | Live: Velociraptor, GRR; Dead-box: disk imajı alıp offline analiz. Seçim volatilite ve iş etkisine göre yapılır                                               |

Bu iki tablo şunu öğretir:
1. Bir olayın **izleri tek bir yerde olmaz**
2. Her katman farklı bir “gerçek parçası” taşır:
    - Loglar → “Ne oldu?”
    - Process’ler → “Ne çalıştı?”
    - Disk → “Ne değişti?”
    - RAM → “Şu an ne var?”
    - Kullanıcı artefact’ları → “Kim yaptı?”
    - Kernel/driver → “Sistem manipüle edildi mi?”

Bu tablolar, bir bilgisayarda gerçekleşen şüpheli ya da zararlı bir olayı anlamak için kullanılan endpoint adli analizinin tüm ana alanlarını özetler ve her katmanın saldırının farklı bir parçasını ortaya çıkardığını gösterir: loglar sistemde ne olduğunu, process ve execution tree hangi programların nasıl çalıştığını, persistence mekanizmaları saldırganın sistemi nasıl kalıcı hale getirdiğini, memory analizi RAM’de gizlenen veya sadece geçici çalışan kötü amaçlı kodları, disk ve dosya sistemi değişiklikleri kalıcı dosya izlerini, registry ve konfigürasyon değişiklikleri sistem davranışındaki manipülasyonları, user activity artefact’ları kullanıcının gerçekten ne yaptığını, credential analizi hesapların ele geçirilip geçirilmediğini, malware triage zararlı yazılımın ne yaptığını, kernel/driver analizi ise en derin seviyede rootkit benzeri gizlemeleri ortaya çıkarır; tüm bu veriler timeline reconstruction ile birleştirilerek olayın baştan sona kronolojik bir saldırı hikâyesi oluşturulur ve live vs dead-box analizi ile de incelemenin sistem çalışırken mi yoksa imaj üzerinden mi yapılacağı belirlenir.
##### Live Response vs Dead-Box:

Bir uç nokta (endpoint) inceleme altındayken, müdahale ekipleri iki farklı kanıt toplama stratejisi arasında seçim yapmak zorundadır.

**Canlı müdahale (live response)**, sistem hâlâ açıkken çalışan işlemler, RAM’de bulunan kötü amaçlı yazılımlar ve aktif ağ bağlantı noktaları gibi geçici (volatile) verileri toplar. Bu yöntem, doğası gereği uçucu olan kanıtların kaybolmasını engeller.

**Kapalı sistem adli bilişimi (dead-box forensics)** ise ana bilgisayarı kapatır ve diskin birebir bit kopyasını alarak mahkemede delil olarak kullanılabilecek, daha temiz bir analiz ortamı sağlar. Ancak bu yaklaşım, bellekte bulunan artefaktların kaybolmasına neden olur ve operasyonları kesintiye uğratabilir.

Hangi yaklaşımın ne zaman uygulanacağını bilmek veya ikisini birlikte nasıl kullanacağını anlamak, iş süreçlerine gereksiz zarar vermeden kritik delillerin toplanmasını sağlar.

*Live Box*

| **Aspect (Başlık)** | **Summary (Özet)**                                                                                                                                                                                                                                                                                                    |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Definition**      | Sistem kapatılmadan, çalışır durumdayken ajan veya scriptler kullanılarak uçucu (volatile) verilerin toplanması.                                                                                                                                                                                                      |
| **When to Use**     | • Aktif saldırı devam ediyorsa (beaconing / lateral movement)  • Kritik sistem kapatılamıyorsa• RAM, süreçler, ağ bağlantıları gibi uçucu veriler gerekiyorsa                                                                                                                                                         |
| **What It Entails** | 1. Live-response araçlarının çalıştırılması (Velociraptor, GRR, CrowdStrike RTR, PowerShell vb.)2. RAM dump, process list, DLL’ler, network connections, clipboard, in-memory registry, EVTX/SLogFile gibi logların toplanması 3. Artefact’ların hash’lenmesi, güvenli alana kopyalanması ve tüm adımların loglanması |
| **Advantages**      | • Kapanışta kaybolacak verileri korur • Hızlı containment (izolasyon / process kill) sağlar • Doğru yapıldığında düşük operasyonel kesinti                                                                                                                                                                            |
| **Trade-offs**      | • Delil değişikliği riski (timestamp, yeni dosyalar)• Zararlı yazılımın tepki verme ihtimali• Adli geçerlilik için sıkı prosedür gerektirir                                                                                                                                                                           |
*Dead-Box*

| **Aspect (Başlık)** | **Summary (Özet)**                                                                                                                                                                                                                                                                                                                            |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Definition**      | Sistem kapatıldıktan sonra yapılan delil toplama işlemidir. Genellikle disklerin veya hacimlerin birebir bit kopyası alınır ve statik medya üzerinde ölüm sonrası (post-mortem) analiz yapılır.                                                                                                                                               |
| **When to Use**     | • Tehdit kontrol altına alındığında veya sistem güvenle çevrimdışı bırakılabildiğinde• Yasal / düzenleyici gereklilikler “bozulmamış (pristine)” kopya gerektirdiğinde• Silinmiş dosyalar, timestomp’lar, slack space gibi derin disk artefaktlarının incelenmesi gerektiğinde                                                                |
| **What It Entails** | 1. Sistem güvenliyse kapatılır veya güç kesilir. 2. Diskler çıkarılır ya da güvenilir forensic medya ile boot edilir 3. FTK Imager, dd, Clonezilla gibi araçlarla tam disk/volume imajı alınır 4. Hash hesaplanır, write-once medyaya kaydedilir ve sadece-okunur şekilde analiz ortamına aktarılır (Autopsy, Sleuth Kit, EnCase, X-Ways vb.) |
| **Advantages**      | • Adli açıdan yüksek bütünlük (minimal değişiklik riski)  • Derin dosya sistemi ve slack space analizi sağlar• Zararlı yazılımın müdahale etme veya kendini yok etme ihtimali yoktur                                                                                                                                                          |
| **Trade-offs**      | • RAM-only malware ve canlı ağ durumu kaybolur • Sistem kesintisi operasyonları etkileyebilir • Disk imajlama yavaş ve yüksek depolama gerektirir                                                                                                                                                                                             |

*Aralarında seçim yapmak*

**1. Uçuculuk (Volatility) vs. İş Etkisi*
- Bellekteki veriler kritikse ve sistemin çalışmaya devam etmesi gerekiyorsa → önce **Live Response (canlı müdahale)**.
- Tehditler pasif durumdaysa veya sistem güvenli şekilde kapatılabiliyorsa → **Dead-Box (kapalı sistem incelemesi)** daha güvenlidir.

**2. Sınırlama (Containment) Aciliyeti**
- Süregelen bir C2 (Command and Control) iletişimi varsa: ağı izole et, RAM’i almak için canlı müdahale yap, ardından disk imajını al.
- Aktif iletişim yoksa: sistemi düzgün şekilde kapat ve **dead-box imajlama** sürecine geç.

**3. Yasal / Düzenleyici Gereksinimler**
- Bazı yargı bölgeleri, eksiksiz bir delil zinciri (chain of custody) için hem RAM yakalama (live capture) hem de dead-box disk imajlamayı tercih eder.

Live response, önce kaybolan verileri korur; dead-box imajlama ise kalıcı olan  şeyi saklar. Yetenekli bir olay müdahale uzmanı, hangisinin ne zaman kullanılacağını ya da ikisinin dikkatlice sıralanmış bir kombinasyonunun ne zaman uygulanacağını bilir.

Dead-box inceleme genellikle sistemi değiştirmemek, delil bütünlüğünü en yüksek seviyede korumak ve operasyonel riski azaltmak gerektiğinde tercih edilir; özellikle saldırının sona erdiği, RAM içeriğinin kritik olmadığı veya disk üzerindeki kalıcı izlerin (dosyalar, loglar, silinmiş veriler) daha önemli olduğu durumlarda kullanılır. Buna karşılık live response, RAM’deki uçucu verilerin (çalışan süreçler, ağ bağlantıları, oturum bilgileri) kritik olduğu ve saldırı hâlâ devam ettiği ya da hızlı müdahalenin gerekli olduğu senaryolarda öne çıkar.
#### Introductioın Log Analysis:

Bir ana bilgisayar/uç noktada (endpoint), günlük kayıtları (loglar) işletim sisteminin günlüğü gibidir. Her süreç başlatma işlemi, kullanıcı oturumu açma olayı, kayıt defteri (registry) değişikliği, çekirdek (kernel) hatası ve ağ bağlantısı zaman damgalı bir kayıt olarak tutulabilir.

Uç nokta log analizi; bu kayıtları arama, filtreleme, ilişkilendirme ve yorumlama sürecidir. Amaç, olay müdahalesi sırasında aşağıdaki beş soruya yanıt bulmaktır:

- Bu sistemde gerçekten kötü niyetli bir faaliyet gerçekleşti mi?
- Saldırı ne zaman başladı ve ne kadar ilerledi?
- Saldırgan sisteme nasıl sızdı ve kalıcılığını nasıl sağladı?
- Hangi kullanıcı hesapları, dosyalar veya veriler etkilendi?
- Ortamın geri kalanını ve diğer uç noktaları korumak için hangi somut göstergelerden (dosya hash’leri, IP adresleri, alan adları, kayıt defteri anahtarları vb.) yararlanabiliriz?

*Neden Kritik:*

- **En Erken ve En Düşük Maliyetli (En Kolay Erişilebilir) Kanıt:** Disk imajları veya bellek dökümlerinin (memory dump) aksine, loglar çoğu zaman sistemde zaten mevcut olur ve kolayca elde edilebilir.
- **Yüksek Sinyal-Gürültü Oranı:** Doğru şekilde ayrıştırılmış (parse edilmiş) Windows/Sysmon ve Linux denetim (audit) logları, az sayıda yanlış pozitif (false positive) üretirken **MITRE ATT&CK** teknikleriyle eşleştirilebilecek yüksek değerli olay kayıtları içerir.
- **Uç Nokta ile Ağ Olaylarını Birleştirme:** Süreç kimlikleri (Process ID/PID) ve ağ soketi (socket) olayları, uç noktadaki etkinliklerin güvenlik duvarı (firewall) veya saldırı tespit sistemi (IDS) uyarılarıyla ilişkilendirilmesini sağlar. Böylece saldırganın faaliyetlerine ilişkin daha bütüncül ve ayrıntılı bir olay akışı oluşturulabilir.
- **Hızlı IOC Genişletme:** Bir uç noktanın loglarından elde edilen yeni dosya hash'leri veya alan adları (domain), aynı göstergelerin binlerce diğer uç noktada proaktif olarak aranmasına (threat hunting) olanak tanır.

![Pasted image 20260628223030.png](subattachment/Pasted%20image%2020260628223030.png)![Pasted image 20260628223530.png](subattachment/Pasted%20image%2020260628223530.png)

**Log analizi**, belirsiz bir güvenlik uyarısını belirli bir uç noktaya (host) ilişkin net ve ayrıntılı bir olay anlatısına dönüştürür.

Bu nedenle, **uç nokta loglarını sorgulama, ilişkilendirme (correlation) ve yorumlama becerisinde uzmanlaşmak**, bir güvenlik olayına müdahale uzmanı (Incident Responder) için vazgeçilmez bir yetkinliktir. Bu beceri sayesinde ihlaller hızlı bir şekilde doğrulanabilir, kapsamları doğru biçimde belirlenebilir ve alınacak izolasyon (containment) önlemleri tahminlere veya sezgilere değil, somut kanıtlara dayandırılabilir.

*Yaygın Log Analiz Türleri:*

![Pasted image 20260628223833.png](subattachment/Pasted%20image%2020260628223833.png)
.
#### Log Analysis with Splunk: Investigating a Linux Intrusion

***Senaryo***

Mevcut logları **Splunk** platformu üzerinde analiz ederek bir **Linux sunucusundaki şüpheli etkinliğin kaynağını** belirlemeniz istenmektedir. Amacınız, sunucuda neler yaşandığını ortaya koyan bir olay akışı (story/timeline) oluşturmak ve elde ettiğiniz bulgulara dayanarak izlenmesi gereken sonraki adımları planlamaktır.

*Görevler*
1. Splunk üzerinde sorgular gerçekleştirerek potansiyel şüpheli veya kötü amaçlı etkinlikleri tespit edin.
2. Elde edilen log verilerine dayanarak, olayın analizini zorlaştırabilecek veya görünürlüğü azaltabilecek loglama eksikliklerini (logging gaps** belirleyin.
3. Log analizinden elde edilen bulgulara göre uygulanması gereken sonraki adımları planlayın. Bu adımlar, olayın kapsamını doğrulama, etkilenen sistemleri belirleme, delil toplama, olayın sınırlandırılması (containment) ve iyileştirme (remediation) faaliyetlerini içermelidir.

***Çözüm***

*Step 1 - Start the initial search in Splunk:*

Open up Splunk and type the following into the search bar to return all events for the Linux server:

`index=* host=linux01`
Make sure you set the time range to **All time**

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4741/2.png)

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4741/1.png)

We want to narrow down the type of logs we're looking at to only _syslog_ types. On the left-hand side, click on _sourcetype_ and then click _syslog_ to further filter the search.

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4741/3.png)

Next, we want to further narrow the search to only authentication/authorization logs (to begin with). Click on _source_ on the left, and then _/var/log/auth.log_ to filter even further.

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4741/4.png)

Look through the logs to see if you can identify anything "malicious".
You should see at least one entry referencing an account named **maliciousaccount**

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4741/5.png)

If you expand this event, you will notice that there is no individual field that references this account name. This would be our first identified hole in our logging that should be corrected.

However, we can still easily filter based on this account name. Simply click on **maliciousaccount** in the entry, and click on **Add to search** Alternatively, you can append maliciousaccount_to the end of the search query, so that it would look like this:

`index=* host=linux01 sourcetype=syslog source="/var/log/auth.log" maliciousaccount`

Either method will accomplish the same result

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4741/6.png)

Again, look through the log entries. We want to identify where this account came from. Who created it?
We can see an event where **newadmin** used the command **adduser** to create **maliciousaccount**

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4741/7.png)

Before you move on, look through the rest of the log entries to identify what **maliciousaccount** may have done and where this account may have logged in from.

After you have identified those items, let's adjust the search to see what **newadmin** has been doing, and where that account came from as well. Edit your search to look like the following:

`index=* host=linux01 sourcetype=syslog source="/var/log/auth.log" newadmin`

After this search completes, we should see several interesting entries:

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4741/8.png)

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4741/9.png)

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4741/10.png)

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4741/11.png)

These 4 entries begin to tell a story:

- The account labadmin created newadmin
- labadmin gave newadmin sudo permissions, by adding them to the sudo group
- labadmin then switched users to newadmin, and created the maliciousaccount account

This leads us to believe that the labadmin account has been compromised and the attacker was attempting to cover their tracks by creating chained users.

If we go back to the results for maliciousaccount, we can also see that this account successfully logged in to LINUX01 using SSH from 172.31.115.100, which is our domain controller!

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4741/12.png)

At this point, we have identified that there are several possible points of compromise:
- labadmin
- newadmin
- maliciousaccount
- DC01

*Step 2 - Identify any other suspicious activity related to maliciousaccount:*

Now, let's adjust our search timeframe to reflect anything within 5 minutes before and after  **maliciousaccount** logged in to the server. To do this, find that entry in the list and click on the **Time**. Adjust the filter to show +/- 5 minutes.

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4741/13.png)

Since we want to look at any  logs around that time, let's also remove **maliciousaccount** from the search query, so it should now look like this:

`index=* host=linux01 sourcetype=syslog source="/var/log/auth.log"`

Look through the resulting events and see if you can identify any additional useful information. Remember, the goal here is to gather **actionable** information.

We're not seeing a lot of new information here, so let's expand our search to show us other types of logs. Remove _source="/var/log/auth.log"_ from the search query. It should now look like this:

`index=* host=linux01 sourcetype=syslog`

We will naturally see a lot more unrelated data in our logs, since we have widened our search terms - this is expected and desired. We are trying to identify any other general information that can expand or support the story we are building.

If you don't see any additional information to support your efforts, try removing the **sourcetype** from the query as well. Let's also add in **maliciousaccount** to the query again. We're doing this because we've expanded the types of logs we're seeing, so we want to narrow down on that specific term again.

Your search query should now look like this:

`index=* host=linux01 maliciousaccount`

Not seeing any new information? Let's remove maliciousaccount from the query then. Remember, we're still narrowed down to logs within 5 minutes before and after the maliciousaccount logged in from DC01.

`index=* host=linux01`

We're still not overwhelemed by the logs at this point, because of that narrowed timeframe in the search. However, **NOW** we're seeing some interesting information:

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4741/14.png)

![Content Image](https://assets.ine.com/content/labs/ptp/BrianOlliff/VOD-4529/LAB-4741/15.png)

Saldırgan bunu oldukça açık bir şekilde gerçekleştirmiş, değil mi?

Bu noktaya kadar elde ettiğimiz log analizleri sonucunda aşağıdaki **olay zaman çizelgesini (timeline)** oluşturduk:

1. **labadmin** hesabı (muhtemelen ele geçirilmiş) **newadmin** adlı yeni bir kullanıcı hesabı oluşturdu.
2. **labadmin**, **newadmin** kullanıcısı olarak işlem yapmak için kullanıcı değiştirdi (su/sudo kullandı).
3. **newadmin**, daha sonra **maliciousaccount** adlı başka bir kullanıcı hesabı oluşturdu.
4. maliciousaccoun ,SSH üzerinden **DC01** sunucusundan **LINUX01** sistemine oturum açtı. Bu durum **DC01** sunucusunun da ele geçirilmiş olabileceğini göstermektedir.
5. maliciousaccount, **LINUX01** üzerinde bir tür kötü amaçlı yazılımı (malware) oluşturdu veya sisteme yükledi.

*Bu Bulgulara Göre Önerilen Sonraki Adımlar*
- **labadmin**, **newadmin** ve **maliciousaccount** hesaplarını derhal devre dışı bırakın.
- Bu hesaplardan hangilerinin meşru ve gerekli olduğunu değerlendirin. Gerekli hesapların parolalarını değiştirin ve güvenliklerini yeniden sağlayın.
- Mümkünse **DC01** sunucusunu ayrıntılı adli inceleme için ağdan izole edin (offline duruma alın). Bu işlem yalnızca ortamda yedek (redundant) etki alanı denetleyicileri (Domain Controller) bulunuyorsa yapılmalıdır.
- Eğer **DC01** ağdan ayrılamıyorsa, derhal ayrıntılı bir olay müdahalesi ve adli inceleme başlatılmalıdır.
- Aynı işlemler **LINUX01** için de uygulanmalıdır; çünkü sistemin kötü amaçlı yazılımla ele geçirilmiş olma ihtimali yüksektir.
#### Log Analysis Using Linux-Lab:

***Scenario***
Fancy commercial tools aren't always available for us to use when we want something out of a log file. Therefore, it is important to know how to write simple scripts to extract data and display it in a convenient format.

In this lab, you're presented with various log files from different services. You need to identify those files and extract fields from them.
Evidence can be found at **Desktop/Module8/Lab25/**. The evidence folder includes the following log files.

- file1.log
- file2.log
- file3.log

*Goals*
- Examine various log files with different tools and manipulate the output.

*What you will learn*
- Different important Linux server log files.
- Extracting certain pieces of information from a file.
- Manipulate the output and format it in a custom way.

 *Recommended tools*
- Cat
- Grep
- Cut
- Sort
- Awk

***Solution***

*TASK 1: LOG IDENTIFICATION*

We're going to start by examining the log file using the Linux "**more**" command. More is usually a more efficient command to use than cat because it allows you to scroll down through the text file you are viewing. This is convenient especially when you're viewing a very large file such as log files.

```
more file1.log
```

![Content Image](https://assets.ine.com/content/ptp/lab_25_log_analysis_using_linux_digital_forensics_logs_timelines/0.png)

The difference between **cat** and **more** is that cat displays the whole content of the terminal and exits.

That means that if you're working on a Linux distribution, you may not be able to scroll up to examine the start of the file. On the other hand, **more** displays part of the file and allows you to scroll down through it using the enter button.

From the **GET /** we can tell that this seems like a web server log file. The format and the fact that we didn't see the IIS banner at the beginning of the file suggests that this is probably an apache server.

The client IP address seems to be the first field in each record, followed by a timestamp when the request was submitted by the client and finally the browser's signature.

So, to solve this task, we need to display the first and last field of each record. We can do that by combining **cat**, **cut** and **sort** commands, as follows.

```
cat file1.log | cut -d " " -f 1,12 | sort -u
```

The previous command starts by using cat and redirecting the output to be the input for the cut command. We are using the cut command to cut each record using the space as a delimiter and to pick the 1st and the 12th fields up. Finally, we pipe the output to the sort command where we're asking it to display unique values only to avoid redundancy.

![Content Image](https://assets.ine.com/content/ptp/lab_25_log_analysis_using_linux_digital_forensics_logs_timelines/1.png)
*TASK 2: SPOT THE ATTACK*

Since this is a web server log, it makes perfect sense to check for the most well-known web applications attacks when editing search logs.

Let's display the contents of the log file and grep for the keywords that we know as associated with web attacks:

```
cat file1.log | grep script
```

![Content Image](https://assets.ine.com/content/ptp/lab_25_log_analysis_using_linux_digital_forensics_logs_timelines/2.png)

We can see the standard payload for the XSS attack appearing in multiple locations in the log file. The same happens when we grep for SQL injection-related keywords such as AND.

```
cat file1.log | grep AND
```

![Content Image](https://assets.ine.com/content/ptp/lab_25_log_analysis_using_linux_digital_forensics_logs_timelines/3.png)

We can see based-64 encoded SQL queries appearing in various locations in our log file which suggests that the web application was being tested for SQL injection vulnerabilities using some automated tool.

If you are familiar with web penetration testing, you'll recognize the name **SQLMAP** which appears in our log. SQL map is an SQL injection testing tool used by penetration testers and hackers to test and exploit SQL injection vulnerabilities.

The fact that it adds a signature to every request it makes can help us track it in other log files.

*TASK 3: LOG IDENTIFICATION*

Just like we did before we can do the same and examine the log file to try and determine its type.

```
cat file2.log
```

![Content Image](https://assets.ine.com/content/ptp/lab_25_log_analysis_using_linux_digital_forensics_logs_timelines/4.png)

It is not hard to determine what type of service this log file belongs to as we can see the term SSH appearing in multiple locations in the file.

To filter the server-client IP addresses, we can use the following AWK script (inside the **Desktop/Module8/Lab25/** directory.

```
awk -F "\t" '
BEGIN { printf "%-14s : %-3s | %8s : %8s\n","src_IP","src_port","dst_IP","dst_port" }
{ printf "%-10s : %3d | %10s : %3d\n", $3,$4,$5,$6} ' file2.log
```

Which will display the following output

![Content Image](https://assets.ine.com/content/ptp/lab_25_log_analysis_using_linux_digital_forensics_logs_timelines/5.png)

*TASK 4: LOG IDENTIFICATION*

Just as we did before, we can examine the file using a cat again.

```
cat file3.log
```

![Content Image](https://assets.ine.com/content/ptp/lab_25_log_analysis_using_linux_digital_forensics_logs_timelines/6.png)

Even though the output may seem confusing at first, we can see that this is an FTP log file.

We can tell that from the used commands, ports and addresses.

To analyze the file, we can create a similar script to the one we used before.

```
awk -F "\t" '
BEGIN { printf "%-14s : %-3s | %8s : %8s | %8s : %8s\n","src_IP","src_port","dst_IP","dst_port","user","pass" }
{ printf "%-10s : %3d | %10s : %3d | %8s : %8s\n", $3,$4,$5,$6,$7,$8} ' file3.log
```

After running the script, we get a list of IPs, ports, and credentials that were used.

![Content Image](https://assets.ine.com/content/ptp/lab_25_log_analysis_using_linux_digital_forensics_logs_timelines/7.png)
.
#### Windows Logging  Primer: 
##### Channels and Providers.
Bu bölüm, Windows günlükleme (logging) sisteminin nasıl çalıştığına dair teknik bir giriş sunacak; özellikle olay kanalları (event channels), log sağlayıcıları (log providers) ve veri toplama mekanizmaları gibi temel bileşenleri ayrıntılı şekilde ele alacaktır.

Ayrıca savunma tarafı için en kritik log kaynaklarını inceleyeceğiz: **Security, Sysmon, PowerShell, ScheduledTasks ve WMI-Activity kanalları**. Bu kanalların her biri sistem etkinliğini kaydetmede kendine özgü bir rol oynar ve birlikte kullanıldıklarında, Windows ortamlarında potansiyel kötü amaçlı davranışların kapsamlı bir görünümünü sağlarlar.

*Providers*
- Bir provider (sağlayıcı), log olaylarını (log events) üreten bir yazılım bileşenidir.
- Örnekler:
    - Microsoft-Windows-Security-Auditing
    - Microsoft-Windows-Sysmon
    - Microsoft-Windows-PowerShell
 Her provider, ürettiği olayların yapısını ve içeriğini kendisi tanımlar.

*Channels*
- Bir **channel (kanal)**, providerlardan gelen olayların yayımlandığı bir log akışıdır.
- Kanalı, belirli türde olayları bir araya getiren bir log dosyası veya kapsayıcı gibi düşünebilirsin. Bazı kanal kategorileri:

- **Admin (Yönetim):**  
    Sorun giderme için kullanılan, üst düzey operasyonel olayları içerir.
- **Operational (Operasyonel):**  
    Denetim ve izleme amacıyla kullanılan daha ayrıntılı logları içerir.
- **Analytic (Analitik):**  
    Yüksek hacimli, çok ayrıntılı olayları içerir; genellikle varsayılan olarak kapalıdır.
- **Debug (Hata ayıklama):**  
    Geliştiricilere yönelik, çok düşük seviyeli ayrıntıların bulunduğu logları içerir.

*Event Collection*
- Windows Event Forwarding (WEF) gibi mekanizmalar veya Nxlog, Winlogbeat gibi Syslog ajanları logları merkezi olarak toplar.
- Bu yapı, logların merkezi bir noktada birleştirilmesini sağlar.
- SIEM platformlarında gerçek zamanlı izleme ve korelasyon için oldukça faydalıdır.

---

***Key Channels:***

*1-Security Channel:*
**Path:**  
Event Viewer → Windows Logs → Security
**Provider:**  
Microsoft-Windows-Security-Auditing

**İçerdiği Log Türleri**
Security kanalı, aşağıdaki güvenlik odaklı olayları kaydeder:
- **Oturum açma girişimleri (Logon attempts):**
    - Event ID 4624 (başarılı oturum açma)
    - Event ID 4625 (başarısız oturum açma)
- **Yetki kullanımı (Privilege use):**
    - Event ID 4670+
- **Nesne erişimi (Object access):**
    - Örneğin dosya, registry erişimleri
    - Event ID 4663
- **Denetim politikası değişiklikleri ve hesap yönetimi:**
    - Audit Policy değişiklikleri
    - Kullanıcı/hesap yönetimi olayları

**Neden Önemlidir?**
Security kanalı, aşağıdaki saldırı davranışlarının tespitinde kritik rol oynar:
- Brute force saldırıları
- Yanal hareket (lateral movement)
- Yetki yükseltme (privilege escalation)

*2 - Sysmon Kanalı*
**Path:**  
Applications and Services Logs → Microsoft → Windows → Sysmon → Operational
**Provider:**  
Microsoft-Windows-Sysmon

**İçerdiği Loglar**
Sysmon kanalı, sistemdeki düşük seviyeli ve ayrıntılı aktiviteleri kaydeder:
- **Process creation (İşlem oluşturma):**
    - Event ID 1
- **Network connections (Ağ bağlantıları):**
    - Event ID 3
- **File creations (Dosya oluşturma):**
    - Event ID 11
- **Registry ve WMI aktiviteleri:**
    - Registry değişiklikleri
    - WMI sorguları ve olayları

**Neden Önemlidir?**
Sysmon, standart Windows loglarında bulunmayan zengin ve korele edilebilir veri sağlar.
- Şüpheli süreç davranışlarının tespiti
- Komuta-kontrol (C2) trafiğinin izlenmesi
- Kalıcılık (persistence) mekanizmalarının analiz edilmesi
- Detaylı saldırı zinciri (attack chain) analizi

 *3 - PowerShell Kanalı*
**Paths:**
- Windows PowerShell: Geleneksel PowerShell host olayları
- Microsoft-Windows-PowerShell/Operational: Script block logging, transcription ve module yükleme olayları

**Önemli Event ID’ler**
- **4104:** Script block logging (tam PowerShell kodunu gösterir)
- **4103:** Komut çalıştırma (command invocation)

**Neden Önemlidir?**
PowerShell kanalı, özellikle gelişmiş saldırı tekniklerinin tespitinde kritik rol oynar:
- Fileless malware (dosyasız zararlı yazılımlar) tespiti
- Living-off-the-Land (LotL) saldırılarının yakalanması
- PowerShell üzerinden gerçekleştirilen gizli komut ve script aktivitelerinin analiz edilmesi.

*4 - Scheduled Tasks Kanalı*
**Path:**  
Microsoft-Windows-TaskScheduler/Operational
**Provider:**  
Microsoft-Windows-TaskScheduler

 **Önemli Event ID’ler**
- **106:** Görev kaydı (task creation / registration)
- **200 / 201:** Görev başlatıldı (task started)
- **102:** Görev tamamlandı (task completed)

**Neden Önemlidir?**
Scheduled Tasks kanalı, zamanlanmış görevlerin yaşam döngüsünü izler ve özellikle saldırgan davranışlarının tespitinde önemlidir:
- Kalıcılık (persistence) mekanizmalarının oluşturulması
- Zararlı kodun belirli zamanlarda çalıştırılması
- Yetkisiz görev oluşturma ve planlı çalıştırma aktivitelerinin izlenmesi

*5 - WMI Activity Kanalı*
**Path:**  
Microsoft-Windows-WMI-Activity/Operational
**Provider:**  
Microsoft-Windows-WMI-Activity

**Önemli Event ID’ler**
- **5857 – 5861:** 
    WMI sorguları (queries), provider aktiviteleri ve consumer (tüketici) oluşturma işlemleri

**Neden Önemlidir?**
WMI Activity kanalı, Windows üzerinde gerçekleşen WMI (Windows Management Instrumentation) aktivitelerini kaydeder ve özellikle gelişmiş saldırı tekniklerinin tespitinde kritik rol oynar:
- Gizli keşif (reconnaissance) faaliyetlerinin tespiti
- Kalıcılık (persistence) mekanizmalarının izlenmesi
- Dosyasız ve düşük iz bırakan saldırıların (stealthy attacks) ortaya çıkarılması
- Gelişmiş tehdit aktörlerinin WMI üzerinden yürüttüğü komut ve kontrol aktivitelerinin analiz


*Bunlar Neden Önemlidir?*
- **Bağlamsal görünürlük (Contextual visibility):**  
    Her log kaynağı bulmacanın bir parçasını sunar. Birlikte kullanıldıklarında saldırganın davranışları daha net şekilde ortaya çıkar.
- **Tespit (Detection):**  
    PowerShell ve Sysmon kanallarından gelen olaylar, çoğu zaman uzlaşmanın (compromise) erken göstergelerini (Indicators of Compromise – IoC) sağlar.
- **Olay müdahalesi ve inceleme (Response & investigation):**  
    Yürütme zincirini (execution flow), yanal hareketi (lateral movement) izlemeye ve detaylı zaman çizelgeleri (timeline) oluşturmaya yardımcı olur.
- **Kalıcılık tespiti (Persistence detection):**  
    WMI, Scheduled Tasks ve Registry değişiklikleri, gizli arka kapıların (backdoors) tespitinde kritik alanlardır.

*Özetle:*
Windows loglama sistemi; sistemde neyin, ne zaman ve kim tarafından yapıldığını kaydeden katmanlı bir izleme yapısıdır. Bu yapıda **provider’lar** olayları üreten kaynaklardır (örneğin Security Auditing veya Sysmon), **channels** ise bu olayların toplandığı ve sınıflandırıldığı log akışlarıdır (Security, Operational gibi). Güvenlik açısından en önemli kanallar; giriş denemeleri ve yetki işlemlerini tutan **Security**, süreç ve ağ davranışlarını ayrıntılı veren **Sysmon**, komut ve script aktivitelerini izleyen **PowerShell**, zamanlanmış görevlerle kalıcılığı gösteren **Scheduled Tasks** ve WMI üzerinden gizli komut çalıştırmayı yakalayan **WMI Activity** kanallarıdır. Tüm bu kaynaklar tek başına sınırlı bilgi verirken birlikte kullanıldığında saldırganın sisteme girişinden kalıcılık kurmasına ve ağ içinde hareket etmesine kadar tüm davranış zincirini görünür hale getirir; böylece tespit, analiz ve müdahale mümkün olur.
##### Sysmon Essentials for IR and LAB Example:

**Sysmon (System Monitor)**, Microsoft'un **Sysinternals** araç paketinin bir parçası olan ücretsiz ve hafif bir sistem izleme aracıdır.

Sysmon, Windows'ta **arka planda bir servis (Windows Service)** olarak çalışan bir sistem izleme aracıdır. Kurulup yapılandırıldıktan sonra, çeşitli sistem olaylarını Windows Olay Günlüğü'ne (**Windows Event Log**) aşağıdaki konum altında kaydeder:

==Applications and Services Logs → Microsoft → Windows → Sysmon → Operational==

*Sysmon Nasıl Çalışır?*
1. **Kernel (çekirdek) sürücüsü**, süreç oluşturma (process creation), ağ bağlantısı (network connection), dosya yazma (file write) ve kayıt defteri (registry) değişiklikleri gibi kritik sistem çağrılarını (system calls) izler.
2. **Kullanıcı modu (user-mode) servisi**, yakalanan verileri işler, SHA-256 dosya özetlerini (hash) hesaplar ve isteğe bağlı olarak **coğrafi konum (geolocation)** ile **çalıştırılabilir dosya (image)** metadatalarını ekler.
3. Toplanan olaylar, **Event ID 1, 3, 11 ... 26** gibi numaralandırılmış kayıtlar olarak yayımlanır. Bu kayıtlar, XML tabanlı bir yapılandırma dosyası (`sysmon.exe -c config.xml`) kullanılarak filtrelenebilir; böylece gereksiz (noise) olaylar dahil edilebilir veya hariç tutulabilir.
4. ==Sysmon, kayıtlarını **standart Windows Event Log** altyapısına yazdığı için, bu loglar **WEF (Windows Event Forwarding)**, **Winlogbeat**, **Splunk Universal Forwarder (UF)** veya herhangi bir **SIEM** ajanı tarafından ek bir yapılandırmaya gerek kalmadan merkezi olarak toplanabilir.==

*Sysmon Neden Kullanılır?*
Sysmon, aşağıdaki amaçlarla yaygın olarak kullanılır:
- **Güvenlik izleme (Security Monitoring):**  
    SIEM ve EDR çözümlerinin sıklıkla kullandığı yüksek doğrulukta (high-fidelity) sistem telemetrisi sağlar.
- **Tehdit avcılığı (Threat Hunting):**  
    Araştırmacıların zararlı yazılımların davranışlarını süreç ağaçları (process trees), ağ aktiviteleri ve Registry değişiklikleri üzerinden takip etmesine olanak tanır.
- **Olay müdahalesi (Incident Response):**  
    Bir saldırının zaman çizelgesini (timeline) yeniden oluşturmayı sağlar; hangi işlemin, ne zaman ve hangi kullanıcı tarafından çalıştırıldığını gösterir.
- **Davranış analizi (Behavioral Analysis):**  
    Sistemde normal dışı (anomali) davranışları tespit ederek olası güvenlik ihlallerini belirlemeye yardımcı olur.
- **Adli bilişim incelemesi (Forensic Investigation):**  
    Ayrıntılı logları uzun süre saklayarak, saldırı gerçekleştikten uzun zaman sonra bile Uzlaşma Göstergeleri (Indicators of Compromise – IoCs) gibi önemli kanıtların ortaya çıkarılmasını sağlar.

*Sysmon Olay Müdahale (Incident Response) Ekipleri İçin Neden Değerlidir?*

1. **Görünürlük (Visibility):**  
    Sysmon, olay müdahale ekiplerine kernel hata ayıklaması (kernel debugging) yapmaya gerek kalmadan işletim sisteminin düşük seviyeli davranışlarını ayrıntılı şekilde görme imkânı sağlar.
2. **İlişkilendirilmiş Veriler (Correlated Data):**  
    Süreçler (processes), ağ aktiviteleri (network activity) ve Registry değişikliklerini birbirine bağlayarak saldırının nasıl gerçekleştiğini adım adım yeniden oluşturmayı kolaylaştırır.
3. **Hafif ve Özelleştirilebilir (Lightweight & Customizable):**  
    Düşük sistem kaynağı tüketir ve XML yapılandırmaları sayesinde gereksiz loglar filtrelenerek yalnızca önemli olaylar kaydedilebilir.
4. **Kalıcı Loglar (Persistent Logs):**  
    Bir saldırgan standart Windows loglarını silse bile, Sysmon logları önceden bir SIEM sistemine yönlendirilmişse kanıtlar korunmaya devam eder.
5. **Gelişmiş Tehditlerin Tespiti (Detection of Advanced Threats):**  
    PowerShell kullanımını, olağan dışı ebeveyn–çocuk süreç ilişkilerini (parent-child process relationships) ve yanal hareket (lateral movement) girişimleri gibi gelişmiş saldırı göstergelerini tespit edebilir.

*Key Event IDs for Sysmon to Know:* 

![Pasted image 20260701001900.png](subattachment/Pasted%20image%2020260701001900.png)

| Olay                       | Event ID |
| -------------------------- | -------- |
| Process Create             | 1        |
| File Creation Time Changed | 2        |
| Network Connection         | 3        |
| Process Terminated         | 5        |
| Driver Loaded              | 6        |
| Image Loaded               | 7        |
| CreateRemoteThread         | 8        |
| Raw Disk Access            | 9        |
| Process Access             | 10       |
| File Create                | 11       |
| Registry Event             | 12–14    |
| FileCreateStreamHash       | 15       |
| DNS Query                  | 22       |
###### Deploying Sysmon for Enhanced Threat Detection:

Bu laboratuvar, Windows sistemlerinde şüpheli aktiviteleri izlemek ve tespit etmek amacıyla Sysmon'un pratik olarak nasıl kurulacağını ve kullanılacağını öğretmek için tasarlanmıştır.

Bu laboratuvarda şunları öğreneceksiniz:
- Özel bir yapılandırma (custom configuration) ile **Sysmon'u kurmayı**,
- Kurulumun doğru çalıştığını doğrulamayı,
- ==**Atomic Red Team** kullanarak gerçek dünyadaki saldırı davranışlarını simüle etmeyi,==
- Ve Sysmon'un bu saldırılar sırasında oluşan **kritik adli bilişim (forensic) kanıtlarını** nasıl kaydettiğini görmeyi.

*Task 1: Locate the Tools*
**Objective**
Access the lab tools required to install and test Sysmon from the designated folder on the desktop.

**Steps**
1. Navigate to the **Desktop** on the Windows system.
2. Open the folder named: `Deploying Sysmon`
    

![Content Image](https://assets.ine.com/lab/learningpath/8bd5b7f1461d3176163b3b1fd18037c4d4bd0478c5434155759b309ed221f9ef.png)

1. Inside this folder, you will find multiple ZIP archives. To begin with, verify the presence of the following key items:
2. `Sysmon.zip`
3. `sysmon-config-master.zip`

![Content Image](https://assets.ine.com/lab/learningpath/a7ebf03eb4eff55f4c2ffcf6534698562d90dbbad037610bc78ba9b57a697d99.png)

Once you've located and confirmed all required files are present, you are ready to proceed to the next task: **installing Sysmon**.

*Task 2: Install Sysmon with Configuration*

**Objective**
Install `Sysmon` as a **Windows service** using the provided configuration file to enable enhanced system activity logging.

**Steps**
1. Extract the `Sysmon.zip` ZIP archive. In the extracted folder, you will find three Sysmon executables, in this case, the most appropriate installer is `Sysmon64.exe`.

![Content Image](https://assets.ine.com/lab/learningpath/f776edfc6701cb901ac3d8169147d8b45d1351353a1ad93055fcfdcf93f05549.png)

==Before installing Sysmon, you will need to extract the ZIP archive containing the custom Sysmon configuration file.==
1. Navigate back to the Deploying Sysmon folder and extract the `sysmon-config-master.zip` ZIP archive.

![Content Image](https://assets.ine.com/lab/learningpath/77302d5cbdfe660a685a29fe2c64d8a67aa4839be13b2d0dd6455a1699ffb788.png)

Inside the extracted folder, you will find the custom Sysmon config file: `sysmonconfig-export.xml`

![Content Image](https://assets.ine.com/lab/learningpath/f1f8a0743e94abb585ae3bcde2e53390029faf32656c318597ea1cb2bb378243.png)

Copy this file to the Sysmon folder you extracted earlier that contains the Sysmon installer.
1. Once you have copied the custom Sysmon configuration file in to the folder containing the Sysmon installer executable, open a PowerShell window in the folder.

This can be done by holding the **SHIFT key and right-clicking** inside the folder and clicking on the `Open PowerShell window here` option as shown in the following screenshot.

![Content Image](https://assets.ine.com/lab/learningpath/1b6f023bd649c1663cca75ccb0c863fbf7eff8b7c6a2dbf5dcead6b12da0ad2c.png)

1. Run the Sysmon installation command with the configuration file:

```
Sysmon64.exe -accepteula -i sysmonconfig-export.xml
```

accepteula: Accept EULA : End User License Agreement

![Content Image](https://assets.ine.com/lab/learningpath/969fc95aa0a151a702ce7d6ae70dfda7de89eb955d9ff9bef97becebe9529df8.png)

As shown in the preceding screenshot, you should see a confirmation message indicating Sysmon has been installed as a system service.
1. In order to verify that the Sysmon64 service is running, you can use the Windows Services utility to check the status of installed services.

As shown in the following screenshot, the Sysmon64 service should be in a "Running" state.

![Content Image](https://assets.ine.com/lab/learningpath/feb71707211f7c32fb12f30103bc8368b34d3ade8ef87f05024650968f6e94ce.png)

Once confirmed, proceed to Task 3 to verify logging.

*Task 3: Verify Sysmon is Logging*

**Objective**
Ensure that Sysmon is actively logging system events and writing them to the Windows Event Log.

**Steps**

1. Open **Event Viewer**:
2. Press `Windows + R`, type `eventvwr`, and press **Enter**.
3. In the left-hand panel, navigate to

```
Applications and Services Logs > Microsoft > Windows > Sysmon > Operational
```

![Content Image](https://assets.ine.com/lab/learningpath/22a7b0fe3c19961506caf8d3f21596a82ab3a876f212bdad5906405f110469d9.png)

1. Wait a few seconds for events to populate. You should start seeing event entries with IDs like:
2. **Event ID 1** – Process creation
3. **Event ID 3** – Network connection
4. **Event ID 11** – File creation

![Content Image](https://assets.ine.com/lab/learningpath/145a47186f3af9791d4cf85c3411818323dd3beb01de601d84bafdf9c06beaaa.png)

1. A good way to verify Sysmon logging is to execute a PowerShell command frequently used by attackers/threats for the purposes of Discovery:

```
whoami /priv
```

This command enumerates the working privilege set for the user you are currently using or have access to, in this case, the user account you have access to is the "Administrator" account.

As shown in the following screenshot, Sysmon logs this command and provides enhanced information that better contextualizes the event log.

![Content Image](https://assets.ine.com/lab/learningpath/ec4dfb4e3ef9b4a061c5283a0023fbb5d9082779632e72af7477dc98ac38197f.png)

**Confirmation**

If you see these events, Sysmon is working correctly and capturing system activity. You are now ready to simulate malicious activity in Task 4 using Atomic Red Team.

*Task 4: Setup Atomic Red Team & Run a Simulated Attack*

**Objectives**
- Prepare the Atomic Red Team testing environment to simulate adversary techniques on the Windows system.
- Use Atomic Red Team to simulate the creation of a Scheduled Task for purposes of persistence; a technique commonly seen in real-world compromises.
- Review Sysmon logs to identify evidence of the simulated attack, verifying detection.

==Red Canary tarafından geliştirilen **Atomic Red Team**, gerçek saldırı tekniklerini **küçük, güvenli ve tekrarlanabilir testler** halinde çalıştırmaya yarayan açık kaynaklı bir güvenlik test projesidir.==
==Amacı, savunma araçlarının (EDR, SIEM, antivirüs, Sysmon vb.) belirli saldırı tekniklerini algılayıp algılamadığını doğrulamaktır.==
==Bunu, MITRE ATT&CK çerçevesindeki tekniklere göre düzenlenmiş testlerle yapar.==

**Steps**

1. Open a PowerShell session with Administrative privileges and navigate to the following directory: `C:\AtomicRedTeam`

As shown in the following screenshot, inside the folder, you will find another folder called: `invoke-atomicredteam`. This folder contains the **Atomic Red Team** PowerShell module.

![Content Image](https://assets.ine.com/lab/learningpath/0b457ec4f7e72fb09c0b5a2fcd02057252ff9d8cdc0ae0ed9d9f3ce5529bbb79.png)

1. Navigate into the `invoke-atomicredteam` folder and import the module: `Invoke-AtomicRedTeam.psd1`.

```
Import-Module Invoke-AtomicRedTeam.psd1
```

![Content Image](https://assets.ine.com/lab/learningpath/b155f2c5af8994cc05ab7beb716c03b77a8020feab565a65727433eaa133b19b.png)

Once the module is imported and commands are visible, you're ready to execute an Atomic test to emulate/simulate adversarial activity.

1. Simulating Scheduled Task Creation (T1053.005)

In the same PowerShell session, run the folllowing command:

```
Invoke-AtomicTest T1053.005 -TestNumbers 1
```

![Content Image](https://assets.ine.com/lab/learningpath/884783006b200c3ef2decd939e5e93ab1e3ac5485536666eb25904341de20774.png)

==This Atomic Test will simulate the creation and deletion of a non-malicious Windows Scheduled Task.==
1. Review Sysmon logs to identify evidence of the simulated PowerShell execution, verifying detection.

Open **Event Viewer** again if not already open and navigate to:

```
Applications and Services Logs > Microsoft > Windows > Sysmon > Operational
```

Look for:

- **Event ID 1**: A `powershell.exe` process with a command line matching the atomic test.
- Parent process details and user context.

As shown in the following screenshot the Atomic Tes T1053.005 triggers Sysmon Event ID 1 and possibly 4698 in the Security log/Channel.

![Content Image](https://assets.ine.com/lab/learningpath/42b071fe038a9a26be963ff4a646e8d94a2086ee6ad9fe59dc98570dedbda114.png)

**Reflection Point**
Evaluate what Sysmon captured and consider how this information supports incident response and threat detection.

**Discussion Points**
- What specific details did Sysmon capture about the PowerShell execution?
    - Executable name, command line, hashes, user context, parent process, etc.
- How might this event help an incident responder?
- Would this activity be flagged by an EDR or SIEM?
- What additional events could help confirm or dismiss malicious intent?

 *Conclusion*
Understanding what Sysmon logs and how it relates to simulated adversary behavior is key to building an effective detection strategy. This reflection helps bridge tool output with real-world security use cases.

##### High-Value Windows Event IDs Every IR Should Know:

***Her Olay Müdahale Uzmanının Bilmesi Gereken Kritik Windows Event ID'leri***

Siber tehditlerin sürekli evrildiği günümüzde, Windows Event Log'ları (Olay Günlükleri) olay müdahale uzmanlarının elindeki en güçlü analiz araçlarından biridir. Bu günlükler; kullanıcı oturum açmalarından yetki değişikliklerine, süreç (process) çalıştırmalarından ağ erişimlerine kadar sistemde gerçekleşen olaylara ilişkin ayrıntılı görünürlük sağlar.

Ancak tipik bir Windows ortamında üretilen günlüklerin hacmi oldukça büyüktür ve bunların tamamını incelemek hem zaman alıcı hem de zordur. Bu nedenle, hangi Event ID'lerinin en kritik olduğunu bilmek, gereksiz kayıtlar arasından gerçekten önemli olayları hızlıca ayırt edebilmenin ve etkili bir olay müdahalesi gerçekleştirmenin anahtarıdır.

*Kimlik Doğrulama ve Oturum Açma Olayları*

| Event ID | Açıklama                                       | Neden Önemlidir                                                                                                                                            |
| -------- | ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **4624** | Başarılı oturum açma                           | Kimlerin sisteme giriş yaptığını ve nasıl giriş yaptığını anlamak için önemlidir (örnek: type 2 = yerel giriş, type 3 = ağ üzerinden giriş, type 10 = RDP) |
| **4625** | Başarısız oturum açma                          | Brute-force (kaba kuvvet) veya kimlik bilgisi doldurma (credential stuffing) saldırılarını tespit etmek için kullanılır                                    |
| **4648** | Açık kimlik bilgileri kullanılarak oturum açma | Genellikle pass-the-hash veya pass-the-ticket saldırılarında görülür                                                                                       |
| **4675** | SID filtreleme uygulandı                       | Kullanıcının eklenmiş SID’lerle oturum açma girişiminde bulunduğunu gösterebilir (ayrıcalık kötüye kullanımı şüphesi)                                      |

*Kullanıcı Hesabı ve Yetki Yönetimi*

|Event ID|Açıklama|Neden Önemlidir|
|---|---|---|
|**4720**|Kullanıcı hesabı oluşturuldu|Kalıcılık (persistence) sağlamak için oluşturulan olağandışı yeni hesapları tespit etmeye yardımcı olur|
|**4722**|Kullanıcı hesabı etkinleştirildi|Uzun süredir devre dışı olan hesapların yeniden aktif edilmesini gösterebilir|
|**4723, 4724**|Parola değiştirme / sıfırlama|Hesap ele geçirilmesi (account compromise) veya yatay hareket (lateral movement) belirtisi olabilir|
|**4732, 4756**|Kullanıcı güvenlik grubuna eklendi|Yetki yükseltme (privilege escalation) tespiti açısından kritiktir|
|**4670**|Bir nesnenin izinleri değiştirildi|Özellikle admin grupları gibi yüksek değerli nesnelerdeki izin değişiklikleri izlenmelidir|

*Servis ve Görev Zamanlama (Task Scheduling)*

|Event ID|Açıklama|Neden Önemlidir|
|---|---|---|
|**7045**|Yeni servis yüklendi|Kalıcılık (persistence) sağlamak için en sık kullanılan yöntemlerden biridir. Saldırganlar kötü amaçlı servisler kurarak sistemde sürekli çalışmayı hedefler.|
|**4697**|Servis kurulumu|Servis oluşturma/kurulum aktivitelerini izlemek için kullanılan başka bir olaydır. Şüpheli servis kurulumlarının tespitinde yardımcı olur.|
|**106 (Task Scheduler)**|Zamanlanmış görev oluşturuldu|Kalıcılık sağlamak veya zararlı yükü belirli aralıklarla çalıştırmak için kullanılır. Saldırganlar payload çalıştırmak için sıkça görev zamanlayıcıyı kullanır.|

*Nesne Erişimi ve Dosya Değişiklikleri*

| Event ID | Açıklama                                          | Neden Önemlidir                                                                                                                                                                |
| -------- | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **4663** | Bir nesneye erişildi                              | Hassas dosyalara veya kayıt defteri anahtarlarına erişimi izlemek için kullanılır. Ancak etkili sonuç almak için doğru denetim (auditing) ayarlarının yapılmış olması gerekir. |
| **4656** | Bir nesne için handle (erişim tanıtıcısı) istendi | Genellikle 4663 olayından önce gerçekleşir. Erişim girişimlerini tespit etmek için erken uyarı niteliği taşır.                                                                 |

*Oturum Kapatma ve Oturum Takibi:*

|Event ID|Açıklama|Neden Önemlidir|
|---|---|---|
|**4634**|Oturum kapatma (logoff)|4624 (başarılı logon) ile birlikte analiz edilerek oturum süresi ve kullanıcı aktivitesi korelasyonu yapılabilir|
|**4647**|Kullanıcı tarafından başlatılan oturum kapatma|Oturumun kullanıcı tarafından mı yoksa sistem tarafından mı kapatıldığını ayırt etmeye yardımcı olur|
|**4778, 4779**|RDP oturumu yeniden bağlanma / bağlantı kesilmesi|Uzak masaüstü (RDP) erişimlerini izlemek ve oturum hareketlerini takip etmek için kullanılır|

*Referanslar ve Kaynaklar*

- **Microsoft – “Appendix L: Events to Monitor”**  
    Kritik, yüksek ve orta öncelikli Windows Event ID’lerini içeren resmi Microsoft rehberidir. Active Directory (AD DS) planlama dokümantasyonu kapsamında, güvenlik açısından izlenmesi önerilen olayların kapsamlı bir listesini sunar.  
    [Microsoft Appendix L - Events to Monitor](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor?utm_source=chatgpt.com)
- **Ultimate Windows Security – Security Log Encyclopedia**  
    Windows Event ID’lerinin büyük çoğunluğunu kapsayan, detaylı açıklamalar ve bağlam bilgisi sunan kapsamlı bir güvenlik logları ansiklopedisidir. Olayların ne anlama geldiğini pratik örneklerle incelemek için sık kullanılan bir kaynaktır.  
    [Ultimate Windows Security - Security Log Encyclopedia](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/?utm_source=chatgpt.com)
##### Exporting Windows Event Logs with wevtutil:

**wevtutil**, Windows'ta komut satırından Olay Günlüklerini (Event Logs) yönetmek için kullanılan yerleşik bir araçtır (Windows Event Utility). Genellikle Komut İstemi (cmd) veya PowerShell üzerinden çalıştırılır.

*Ne işe yarar?*
- **Günlükleri görüntüleme/sorgulama:** Belirli olay günlüklerindeki (Application, System, Security vb.) kayıtları sorgulayabilirsiniz.
-   **Günlük listesini görme:** Sistemdeki tüm olay günlüklerinin listesini ve özelliklerini gösterir.
-   **Günlükleri dışa aktarma (export):** Bir günlüğü `.evtx` dosyası olarak dışa aktarabilirsiniz — özellikle sorun giderme veya arşivleme için kullanışlıdır.
-   **Günlükleri temizleme (clear-log):** Belirli bir günlüğün içeriğini temizler.
-   **Yapılandırma ayarlama:** Günlük boyutu, maksimum kapasite gibi ayarları değiştirebilirsiniz.
-   **Olay yayıncıları (publisher) hakkında bilgi:** Hangi uygulamaların/hizmetlerin hangi olay ID'lerini ürettiğini gösterir.

`wevtutil el` : Sistemdeki tüm olay günlüklerinin listesini gösterir.
`wevtutil epl System C:\yedek\system_log.evtx` :  System günlüğünü belirtilen konuma .evtx dosyası olarak dışa aktarır.
`wevtutil cl Application` : Application günlüğünü temizler (dikkatli kullanılmalı, geri alınamaz).
##### Parsing Windows Event Logs with EvtxECmd:

**EvtxECmd** (EvtxECmd.exe), Eric Zimmerman tarafından geliştirilen(EZ Toolsun bir parçası), dijital adli bilişim (digital forensics) ve olay inceleme (incident response) alanında yaygın olarak kullanılan ücretsiz bir açık kaynak araçtır. Windows Olay Günlüğü (.evtx) dosyalarını ayrıştırıp (parse) daha okunabilir ve analiz edilebilir formatlara (CSV, JSON, XML vb.) dönüştürmeye yarar.

*Ne işe yarar?*
- **.evtx dosyalarını okuma:** Windows'un yerleşik Event Viewer'ından çok daha hızlı ve esnek şekilde büyük hacimli olay günlüklerini işler.
- **Toplu analiz:** Tek bir günlük dosyası değil, bir klasördeki tüm .evtx dosyalarını aynı anda tarayabilir.
- **Zenginleştirilmiş çıktı (maps):** "Event Maps" adı verilen tanım dosyaları sayesinde, ham olay verilerini (event ID, XML alanları) daha anlamlı sütun başlıklarına çevirir (örneğin bir logon olayındaki kullanıcı adı, IP adresi gibi alanları otomatik çıkarır).
- **Zaman çizelgesi (timeline) oluşturma:** Adli analistlerin bir saldırı ya da olayın kronolojik akışını çıkarmasına yardımcı olur.
- **Filtreleme:** Belirli tarih aralığı, olay ID'si veya kaynağa göre filtreleme yapılabilir.

*Neden Event Viewer veya wevtutil yerine bu kullanılır?*
- Event Viewer binlerce kaydı incelemek için pratik değildir, yavaş kalır.
- wevtutil ham/temel sorgulama yapar ama analiz için uygun formatlanmış çıktı vermez.
- EvtxECmd, forensics ekiplerinin ihtiyaç duyduğu şekilde (SIEM'e aktarım, Excel/Timeline Explorer ile inceleme) veriyi hazırlar.

`EvtxECmd.exe -f "C:\Windows\System32\winevt\Logs\Security.evtx" --csv "C:\out" --csvf security.csv`

Bu komut Security.evtx dosyasını okuyup `security.csv` adıyla belirtilen klasöre ==CSV formatında aktarır. Bu CSV daha sonra genellikle Zimmerman'ın diğer aracı **Timeline Explorer** ile açılıp incelenir.==