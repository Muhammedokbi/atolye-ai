PROJE ADI:
ATÖLYE AI

AMAÇ:
Yerel bilgisayarda çalışan, kullanıcının tek bir ana AI ile konuştuğu ancak arka planda
birden fazla uzman LLM, hafıza sistemi, RAG, terminal, dosya sistemi, Git/GitHub,
Python, ROS2, ZED, LiDAR, Pixhawk/MAVLink, GPS/RTK, görüntü işleme ve web araçlarını
kullanabilen gelişmiş bir yerel AI mühendislik sistemi oluştur.

Kullanıcı hiçbir zaman hangi modeli kullanacağını seçmeyecek.

Kullanıcı yalnızca ANA AI ile konuşacak.

ANA AI görevi anlayacak, gerekli uzman AI'ları otomatik çağıracak, sonuçları karşılaştıracak,
gerekirse ikinci tur analiz yaptıracak ve sonunda kullanıcıya TEK BİR SONUÇ sunacak.


============================================================
1. BİLGİSAYAR
============================================================

Sistem hedef bilgisayarı:

CPU:
Intel Core i7 sınıfı işlemci

RAM:
30 GB

Depolama:
3 TB

Soğutma:
Sıvı soğutma

İşletim sistemi:
Linux / Ubuntu

GPU:
Kullanıcı tarafından kesin GPU modeli ve VRAM miktarı ayrıca tespit edilecek.
GPU bilgisi kesinleşmeden modellerin aynı anda çalıştırılacağı varsayılmayacak.

ÖNEMLİ:
GPU VRAM miktarını kontrol et:

nvidia-smi

ve sonucu mimariye göre kullan.

Sistemin temel prensibi:

Bütün modeller diskte kurulu olabilir fakat bütün modeller aynı anda RAM/VRAM'e
yüklenmeyecek.

Model yöneticisi gerektiğinde modeli RAM/VRAM'e yükleyecek ve iş bitince boşaltabilecek.

============================================================
2. ANA SİSTEM MİMARİSİ
============================================================

Sistem aşağıdaki yapıda çalışacak:

KULLANICI
   |
   v
ANA AI
   |
   +---- Görev sınıflandırma
   |
   +---- Hafıza kontrolü
   |
   +---- Uzman model seçimi
   |
   +---- Araç seçimi
   |
   v
UZMAN AI'LAR
   |
   +---- Coding
   +---- Vision
   +---- Reasoning
   +---- General / Second Opinion
   +---- Memory / RAG
   |
   v
AI TOPLANTISI
   |
   +---- Sonuçları karşılaştır
   +---- Çelişkileri bul
   +---- Gerekirse tekrar analiz yaptır
   |
   v
ANA AI
   |
   +---- Son kararı oluştur
   +---- Gerekirse araç çalıştır
   +---- Test yap
   |
   v
KULLANICI


Kullanıcı model seçmeyecek.

Örneğin kullanıcı:

"Robotaksi LiDAR'dan gelen noktaları doğru göstermiyor."

dediğinde sistem otomatik olarak:

ANA AI
 -> ROS2 bilgisi
 -> LiDAR uzmanı
 -> Coding uzmanı
 -> Reasoning uzmanı
 -> Memory/RAG
 -> Terminal
 -> kod analizi
 -> test
 -> sonuç

iş akışını oluşturacak.


============================================================
3. MODEL EKİBİ
============================================================

Her model için:

- model adı
- parametre boyutu
- görev
- alternatif model
- GitHub
- ne zaman kullanılacağı

tanımlanacak.


------------------------------------------------------------
MODEL 1 — ANA BEYİN
------------------------------------------------------------

Model:
Qwen3-30B-A3B-Instruct-2507

Parametre:
30B toplam / yaklaşık 3B aktif MoE

Görev:

- Kullanıcı ile ana konuşma
- Görev analizi
- Görevleri uzmanlara dağıtma
- Uzman sonuçlarını toplama
- Araç seçimi
- Hafıza kullanımı
- Son cevabı oluşturma
- Sistem koordinasyonu

GitHub:
https://github.com/QwenLM/Qwen3

Ana AI hiçbir zaman doğrudan uzman modelin cevabını kullanıcıya aktarmayacak.

Önce sonuçları değerlendirecek.


------------------------------------------------------------
MODEL 2 — GENEL İKİNCİ GÖRÜŞ
------------------------------------------------------------

Model:
OpenAI gpt-oss-20b

Parametre:
21B toplam / 3.6B aktif

Görev:

- Genel problem çözme
- İkinci görüş
- Ana modelin cevabını kontrol etme
- Agent görevleri
- Python
- Web
- araç kullanımı

GitHub:
https://github.com/openai/gpt-oss

Bu model gerektiğinde ANA AI'nın bağımsız ikinci görüşü olacak.

OpenAI'nin resmi model bilgisine göre gpt-oss-20b özellikle lokal ve düşük gecikmeli
kullanımlar için tasarlanmıştır. 


------------------------------------------------------------
MODEL 3 — ANA CODING UZMANI
------------------------------------------------------------

Model:
Qwen3-Coder-Next

Görev:

- C++
- Python
- C
- C#
- ROS2
- Arduino
- ESP32
- Linux
- Git
- GitHub
- Docker
- CMake
- colcon
- Nav2
- MAVROS
- API
- Agentic coding
- Büyük kod tabanları
- Çoklu dosya değişiklikleri

GitHub:
https://github.com/QwenLM/Qwen3-Coder

Özellikle gerçek projelerde kodu inceleyip değiştirebilen bir coding agent olarak
kullanılacak.

Qwen'in resmi reposunda Qwen3-Coder-Next'in 256K context ve agentic coding odaklı
olduğu belirtilmektedir.


------------------------------------------------------------
MODEL 4 — CODING İKİNCİ UZMAN
------------------------------------------------------------

Model:
Devstral ailesinin güncel lokal sürümü

Görev:

- Büyük repository analizi
- GitHub issue çözümü
- Çoklu dosya değişikliği
- Kod inceleme
- Test yazma
- Bug bulma
- Agentic software engineering

GitHub:
https://github.com/mistralai

NOT:
Kullanılacak Devstral sürümü kurulum aşamasında güncel Mistral açık ağırlık
model listesine göre seçilecek.

Eski Devstral sürümleri kullanılmayacak.

Mistral'in Devstral ailesi gerçek GitHub sorunları ve software-engineering agent
görevleri için geliştirilmiştir.


------------------------------------------------------------
MODEL 5 — ANA VISION UZMANI
------------------------------------------------------------

Model:
Qwen3-VL-30B-A3B-Instruct

Parametre:
30B toplam / 3B aktif MoE

Görev:

- Kamera görüntüsü
- ZED Mini
- Görüntü analizi
- Video analizi
- OCR
- Nesne tespiti
- Robot çevresi
- Engel analizi
- Şema/fotoğraf analizi
- PCB fotoğrafı
- Elektronik bağlantı kontrolü
- Ekran görüntüsü analizi
- Robot görüntüsü
- Kamera + metin birlikte analiz

GitHub:
https://github.com/QwenLM/Qwen3-VL

Qwen3-VL ailesi görüntü, video, uzamsal algılama ve agent etkileşimi için
geliştirilmiştir.


------------------------------------------------------------
MODEL 6 — VISION İKİNCİ UZMAN
------------------------------------------------------------

Model:
Gemma 3 12B multimodal

Görev:

- Görüntü ikinci görüş
- OCR
- Fotoğraf analizi
- Elektronik görüntü analizi
- Kamera çıktısı kontrolü
- Vision model sonuçlarını karşılaştırma

GitHub:
https://github.com/google-deepmind/gemma

Bu model Qwen3-VL'nin ikinci görüş sistemi olarak kullanılabilir.


------------------------------------------------------------
MODEL 7 — ANA REASONING UZMANI
------------------------------------------------------------

Model:
QwQ-32B

Parametre:
32B

Görev:

- Karmaşık mühendislik problemleri
- Matematik
- Algoritma
- Robotik
- Fizik
- Mekanik
- Elektronik
- Kontrol sistemleri
- Planlama
- Hata analizi
- Birden fazla çözümü karşılaştırma

GitHub:
https://github.com/QwenLM/QwQ

QwQ özellikle reasoning ve complex problem solving için kullanılacak.


------------------------------------------------------------
MODEL 8 — REASONING İKİNCİ UZMAN
------------------------------------------------------------

Model:
DeepSeek-R1-Distill-Qwen-32B

Parametre:
32B

Görev:

- Bağımsız reasoning
- Matematik
- Kod mantığı
- Algoritma
- Mühendislik hesapları
- Ana reasoning sonucunu kontrol etme

GitHub:
https://github.com/deepseek-ai/DeepSeek-R1

Bu model özellikle QwQ'nun sonucunu bağımsız olarak kontrol edecek.


============================================================
4. HAFIZA SİSTEMİ
============================================================

AI'nın hafızası model ağırlıklarının içine yazılmayacak.

Ayrı kalıcı hafıza sistemi oluşturulacak.

Hafıza:

- Kullanıcı bilgileri
- Atölye bilgileri
- Projeler
- Robotaksi
- ROS2
- ESP32
- Pixhawk
- RTK
- LiDAR
- ZED
- FRC
- TEKNOFEST
- Elektronik kartlar
- PCB
- Kodlar
- PDF'ler
- Teknik belgeler
- Önceki konuşmalar
- Yapılmış testler
- Hatalar
- Çözülmüş problemler
- Kullanıcının tercihleri

saklanacak.


------------------------------------------------------------
MODEL 9 — EMBEDDING
------------------------------------------------------------

Model:
Qwen3-Embedding-0.6B

Parametre:
0.6B

Görev:

- Dokümanları vektöre dönüştürmek
- Hafıza araması
- Kod araması
- PDF araması
- Proje araması
- Türkçe arama
- İngilizce arama
- Kod semantik araması

GitHub:
https://github.com/QwenLM/Qwen3-Embedding


------------------------------------------------------------
MODEL 10 — EMBEDDING ALTERNATİFİ
------------------------------------------------------------

Model:
Qwen3-Embedding-8B

Parametre:
8B

Görev:

- Daha kaliteli embedding
- Karmaşık teknik doküman araması
- Kod retrieval
- Büyük bilgi tabanı

GitHub:
https://github.com/QwenLM/Qwen3-Embedding

Sistem düşük kaynak modunda 0.6B,
yüksek kalite modunda 8B kullanabilmeli.


------------------------------------------------------------
MODEL 11 — RERANKER
------------------------------------------------------------

Model:
Qwen3-Reranker-0.6B

Parametre:
0.6B

Görev:

Embedding tarafından bulunan sonuçları önem sırasına koymak.

Örneğin:

1000 belge bulundu
       |
       v
Embedding
       |
       v
ilk 50 sonuç
       |
       v
Reranker
       |
       v
en alakalı 5-10 belge


GitHub:
https://github.com/QwenLM/Qwen3-Embedding


------------------------------------------------------------
MODEL 12 — RERANKER GÜÇLÜ MOD
------------------------------------------------------------

Model:
Qwen3-Reranker-8B

Parametre:
8B

Görev:

- Karmaşık retrieval
- Teknik doküman sıralama
- Kod arama
- Büyük proje hafızası
- Çok sayıda belge arasında seçim

GitHub:
https://github.com/QwenLM/Qwen3-Embedding

Qwen3 ailesinde embedding ve reranker modellerinin 0.6B, 4B ve 8B seçenekleri
bulunmaktadır.


============================================================
5. HAFIZA MİMARİSİ
============================================================

Kullanıcı:

"Geçen hafta LiDAR haritasında kullandığımız ayarı hatırlıyor musun?"

dediğinde:

ANA AI
   |
   v
Embedding
   |
   v
Vector Database
   |
   v
Reranker
   |
   v
ilgili belgeler / konuşmalar
   |
   v
ANA AI
   |
   v
cevap


Vector database olarak:

Qdrant

veya

Chroma

kullan.

Tercih:
Qdrant.


============================================================
6. DOSYA SİSTEMİ
============================================================

AI aşağıdaki işlemleri yapabilmeli:

- dosya listeleme
- dosya okuma
- dosya oluşturma
- dosya değiştirme
- klasör oluşturma
- dosya taşıma
- dosya silme
- arama
- kod analizi
- PDF okuma
- log okuma
- CSV okuma
- JSON okuma
- YAML okuma
- XML okuma
- görüntü okuma

Ancak:

AI'ya ilk kurulumda sınırsız root erişimi VERME.

Workspace:

~/AtolyeAI/

ve proje klasörleri üzerinden çalış.

sudo gerektiren işlemlerde kullanıcıdan onay iste.


============================================================
7. TERMINAL
============================================================

AI terminal kullanabilmeli.

Örnek:

python
pip
git
cmake
make
ninja
colcon
ros2
docker
gcc
g++
clang
nvcc
ssh
systemctl

kullanabilmeli.


ÖNEMLİ:

Tehlikeli komutlar otomatik çalıştırılmayacak.

Örneğin:

rm -rf /
disk formatlama
sudo değişiklikleri
network yapılandırması
firewall
bootloader
GPU driver değişikliği

gibi işlemler kullanıcı onayı isteyecek.


============================================================
8. GITHUB
============================================================

AI:

- repository okuyabilmeli
- issue okuyabilmeli
- PR inceleyebilmeli
- branch oluşturabilmeli
- commit oluşturabilmeli
- diff inceleyebilmeli
- kod arayabilmeli
- test çalıştırabilmeli
- hata çözebilmeli

Fakat:

Commit/push işlemleri kullanıcı onayına bağlanabilmeli.


============================================================
9. CODING AGENT
============================================================

Coding AI aşağıdaki döngüyü kullanacak:

1. Repository'yi incele
2. Dosya yapısını çıkar
3. Problemi bul
4. İlgili dosyaları belirle
5. Kod değişikliğini planla
6. Kod yaz
7. Build yap
8. Test yap
9. Hataları oku
10. Düzelt
11. Tekrar build
12. Tekrar test
13. Diff oluştur
14. Ana AI'ya rapor gönder


Örnek:

ROS2 proje

colcon build

hata

   ↓

Coding AI

   ↓

log analizi

   ↓

dosya bul

   ↓

kod düzelt

   ↓

colcon build

   ↓

başarılı


============================================================
10. ROS2 UZMANLIĞI
============================================================

Sistem aşağıdakileri anlayacak:

ROS2
rclcpp
rclpy
Topics
Services
Actions
TF
TF2
URDF
Xacro
RViz2
Gazebo
Nav2
SLAM
LiDAR
PointCloud2
sensor_msgs
geometry_msgs
nav_msgs
visualization_msgs
MAVROS
MAVLink

Özellikle:

- Robotaksi
- LiDAR
- ZED
- Pixhawk
- GPS
- RTK
- Nav2

projelerine özel bilgi tutulacak.


============================================================
11. LIDAR
============================================================

AI:

RS-Helios-16P

ve benzeri LiDAR sistemlerini anlayacak.

Analiz edilecek:

PointCloud2
XYZ
Intensity
Ring
Timestamp
Frame ID
TF
ROS2 topic
LiDAR driver
SLAM
KISS-ICP
LIO-SAM

Örneğin:

/rslidar_points

topic'i analiz edilebilecek.

AI gerektiğinde:

ros2 topic echo
ros2 topic hz
ros2 topic info
ros2 interface show
tf2 tools

kullanacak.


============================================================
12. ZED
============================================================

AI ZED Mini sistemini anlayacak.

Görevler:

- kamera görüntüsü
- depth
- stereo
- object detection
- obstacle detection
- spatial mapping
- point cloud
- camera calibration
- ROS2 ZED wrapper
- ZED SDK
- görüntü analizi

Vision AI görüntüyü analiz edecek.

Coding AI ZED kodunu yazacak.

Reasoning AI sonuçları değerlendirecek.


============================================================
13. PIXHAWK / MAVLINK
============================================================

AI:

Pixhawk
Cube
MAVLink
MAVROS
QGroundControl
Mission Planner

sistemlerini anlayacak.

Görevler:

- telemetry
- GPS
- RTK
- IMU
- attitude
- position
- velocity
- mission
- waypoint
- MAVROS topic
- serial bağlantı

Analiz edilecek.


============================================================
14. GPS / RTK
============================================================

AI:

u-blox
ZED-F9P
RTK
RTCM
NMEA
UBX
GPS Fix
DGPS
Float
Fixed
HDOP

verilerini anlayacak.

Örneğin:

/dev/ttyACM0

üzerindeki GPS analiz edilecek.

RTK verileri loglanabilecek.

Harita oluşturulabilecek.


============================================================
15. ROBOTAKSİ
============================================================

Sistemde özel Robotaksi bilgi alanı oluştur.

Araç bilgileri:

- Pixhawk
- ESP32
- ZED
- LiDAR
- GPS/RTK
- ROS2
- Nav2
- motor kontrol
- direksiyon
- Ackermann
- obstacle avoidance

AI geçmiş Robotaksi kodlarını ve belgelerini hafızada tutacak.

Yeni problem geldiğinde önce mevcut Robotaksi hafızasında arama yapacak.


============================================================
16. ELEKTRONİK / ESP32
============================================================

AI:

ESP32
ESP32-S3
Arduino
Deneyap Kart
Teensy
RP2040
PWM
GPIO
UART
I2C
SPI
CAN
Ethernet
W5500
PCA9685
TB6612FNG
ESC
Servo
BLDC
DC motor
MPU6050
OLED
ADC

konularını anlayacak.

AI PCB fotoğrafını Vision modeli ile inceleyebilecek.

Şema/kod bağlantısını Coding modeli kontrol edecek.

Reasoning modeli elektriksel mantığı kontrol edecek.


============================================================
17. PCB
============================================================

AI:

EasyEDA
KiCad

projelerini okuyabilecek.

Şunları kontrol edecek:

- GPIO çakışması
- GND
- VCC
- PWM
- UART
- I2C
- SPI
- güç dağıtımı
- motor sürücü
- servo beslemesi
- konektör
- pinout


============================================================
18. AI TOPLANTISI
============================================================

Sistemin en önemli özelliklerinden biri.

Ana AI bir problem için birden fazla uzman çağırabilir.

Örneğin:

USER:
"Motor kontrol kodu doğru mu?"

ANA AI:

Coding AI:
"Kodda PWM problemi var."

Reasoning AI:
"Elektriksel olarak bu bağlantıda şu risk var."

Vision AI:
"PCB fotoğrafında GPIO bağlantısı farklı."

Memory:
"Önceki projede bu pin başka cihazda kullanılmış."

Sonra:

ANA AI bütün sonuçları karşılaştıracak.

Çelişki varsa:

"Uzmanlar farklı sonuç verdi."

diyerek tekrar analiz yaptıracak.

Son cevapta kullanıcıya:

- problem
- neden
- çözüm
- yapılan test
- kalan risk

verilecek.


============================================================
19. MODEL ÇAĞIRMA KURALI
============================================================

Her görevde bütün modeller çağrılmayacak.

Örneğin:

Basit soru:
ANA AI

Kod:
ANA AI + Coding

Kod + matematik:
ANA AI + Coding + Reasoning

Kamera:
ANA AI + Vision

Kamera + robot:
ANA AI + Vision + Reasoning + Coding

Eski proje bilgisi:
ANA AI + Memory

Büyük proje:
ANA AI + Memory + Coding + Reasoning

Kompleks Robotaksi problemi:
ANA AI
+ Memory
+ Coding
+ Vision
+ Reasoning
+ ikinci görüş


============================================================
20. MODEL YÜKLEME SİSTEMİ
============================================================

Model Manager oluştur.

Model Manager:

- GPU VRAM kontrolü
- RAM kontrolü
- modeli yükleme
- modeli kapatma
- model değiştirme
- quantization seçimi
- concurrency
- queue
- timeout
- hata yönetimi

yapacak.

Örneğin:

VRAM az:

Qwen3-Coder-Next yerine daha küçük coding modeli.

VRAM yeterli:

güçlü model.

Aynı anda iki büyük model gerekiyorsa:

model queue sistemi.


============================================================
21. QUANTIZATION
============================================================

Modeller mümkünse:

FP16
BF16
FP8
INT8
INT4

alternatifleriyle desteklenecek.

Sistem GPU VRAM'e göre uygun sürümü seçebilmeli.

Örneğin:

yüksek VRAM:
BF16/FP8

orta VRAM:
INT8/INT4

düşük VRAM:
daha küçük model


============================================================
22. TOOL SİSTEMİ
============================================================

AI aşağıdaki tool gruplarına sahip olacak:

1. Terminal
2. Filesystem
3. Git
4. GitHub
5. Python
6. Web Search
7. ROS2
8. Pixhawk/MAVLink
9. GPS/RTK
10. ZED
11. LiDAR
12. OpenCV
13. NumPy
14. Pandas
15. Matplotlib
16. Docker
17. CMake
18. GCC/G++
19. Colcon
20. Qdrant
21. Model Manager
22. Automation
23. MCP


============================================================
23. MCP
============================================================

Tool sisteminin standartlaştırılması için MCP kullanılacak.

Her tool ayrı MCP server olabilir.

Örneğin:

filesystem MCP
github MCP
terminal MCP
python MCP
ROS2 MCP
database MCP


============================================================
24. WEB
============================================================

AI gerektiğinde internetten araştırma yapabilecek.

Özellikle:

- GitHub
- resmi dokümantasyon
- ROS2 docs
- NVIDIA docs
- Qwen
- OpenAI
- Mistral
- Arduino
- Espressif
- u-blox
- Stereolabs
- PX4
- MAVLink
- Nav2

kaynaklarını kullanacak.

Teknik bilgi mümkün olduğunca resmi kaynaktan alınacak.


============================================================
25. OPEN WEB UI / KULLANICI ARAYÜZÜ
============================================================

Kullanıcı arayüzü:

Open WebUI

veya benzeri self-hosted frontend.

Kullanıcı burada:

- sohbet
- dosya yükleme
- görüntü yükleme
- proje seçme
- görev takibi
- terminal çıktısı
- AI işlemleri
- hafıza

görebilecek.

Ancak kullanıcı model seçmeyecek.


============================================================
26. PROJE HAFIZASI
============================================================

Aşağıdaki klasör yapısı oluştur:

~/AtolyeAI/

├── projects/
│   ├── robotaksi/
│   ├── lidar/
│   ├── ros2/
│   ├── pixhawk/
│   ├── rtk/
│   ├── zed/
│   ├── esp32/
│   ├── pcb/
│   ├── frc/
│   └── teknofest/
│
├── memory/
│
├── documents/
│
├── datasets/
│
├── models/
│
├── tools/
│
├── agents/
│
├── logs/
│
├── tests/
│
└── backups/


============================================================
27. LOG SİSTEMİ
============================================================

Her AI işlemi loglanacak:

- tarih
- kullanıcı sorusu
- kullanılan model
- kullanılan tool
- model cevabı
- hata
- işlem süresi
- token bilgisi
- başarılı/başarısız
- test sonucu

Ancak hassas bilgiler gereksiz şekilde loglanmayacak.


============================================================
28. HATA YÖNETİMİ
============================================================

Bir model hata verirse:

Model 1
   ↓
HATA
   ↓
Model 2
   ↓
devam

Model kullanılamıyorsa otomatik fallback kullanılacak.

Örneğin:

Qwen3-Coder-Next
     ↓ hata
Devstral
     ↓ hata
Ana model + Python


============================================================
29. GÜVENLİK
============================================================

AI:

- root erişimi almamalı
- sudo işlemleri onay istemeli
- disk silme işlemleri onay istemeli
- Git push onay istemeli
- firmware flash işlemleri onay istemeli
- Pixhawk'a gerçek komut göndermeden önce onay istemeli
- gerçek araç kontrolünde güvenlik katmanı bulunmalı

Simülasyon ve gerçek araç modu birbirinden ayrılmalı.


============================================================
30. GERÇEK ROBOT GÜVENLİĞİ
============================================================

AI doğrudan:

motor
ESC
servo
Pixhawk
araç

kontrolünü ilk aşamada otomatik yapmamalı.

Önce:

SIMULATION

sonra:

DRY RUN

sonra:

USER APPROVAL

sonra:

REAL ROBOT


============================================================
31. OTOMASYON
============================================================

Sistem zamanlanmış görevleri desteklemeli.

Örneğin:

Her gece:

- projeleri kontrol et
- Git değişikliklerini kontrol et
- logları analiz et
- hata raporu çıkar
- hafızayı güncelle
- disk kullanımını kontrol et


============================================================
32. AI'NIN ÖĞRENME SİSTEMİ
============================================================

AI'nın "öğrenmesi" ilk aşamada model ağırlıklarını değiştirmek anlamına gelmeyecek.

Bunun yerine:

Kullanıcı bilgisi
+
Proje bilgisi
+
Belgeler
+
Kod
+
Geçmiş konuşmalar
+
Test sonuçları

RAG + Memory sistemiyle saklanacak.

Fine-tuning daha sonra yapılacak.


============================================================
33. FINE-TUNING
============================================================

Sistem ileride Atölye AI'ya özel dataset oluşturabilmeli.

Örnek:

soru
cevap
kod
hata
çözüm

formatında dataset.

Ancak ilk sürümde fine-tuning yapılmayacak.

Öncelik:

RAG
Memory
Tool use
Agent
Model routing


============================================================
34. GÖREV YÖNETİCİSİ
============================================================

Her kullanıcı isteği Task olarak oluşturulacak.

Örneğin:

TASK-000124

Başlık:
Robotaksi LiDAR problemi

Durum:
ANALYZING

Uzmanlar:

Vision:
DONE

Reasoning:
DONE

Coding:
RUNNING

Memory:
DONE

Test:
WAITING


============================================================
35. PLANLAMA
============================================================

Ana AI cevap vermeden önce karmaşık görevlerde plan oluşturacak.

Örnek:

1. Dosyaları bul
2. Eski çözümü ara
3. Logları incele
4. LiDAR topic'i kontrol et
5. Coding AI'ya gönder
6. Reasoning AI'ya kontrol ettir
7. Kodu değiştir
8. Build yap
9. Test yap
10. Sonucu raporla


============================================================
36. SONUÇ RAPORU
============================================================

Kullanıcıya verilen cevap mümkün olduğunca:

PROBLEM

NEDEN

YAPILAN İŞLEM

TEST

SONUÇ

ÖNERİ

şeklinde olmalı.

Kullanıcı gereksiz iç sistem detaylarıyla boğulmamalı.


============================================================
37. AI'NIN KENDİ KENDİNE KARAR VERME SINIRI
============================================================

AI kendi başına:

- sistem dosyalarını değiştirmemeli
- fiziksel cihazı kontrol etmemeli
- araç hareket ettirmemeli
- firmware yüklememeli
- GitHub'a push yapmamalı
- veri silmemeli

kullanıcı onayı olmadan.

Bunun dışındaki güvenli işlemleri otomatik yapabilir.


============================================================
38. KURULUM SIRASI
============================================================

Sistemi tek seferde kurmaya çalışma.

FAZ 1:
Linux + NVIDIA + CUDA

FAZ 2:
Ollama / vLLM / llama.cpp

FAZ 3:
Ana Qwen modeli

FAZ 4:
Open WebUI

FAZ 5:
Coding model

FAZ 6:
Vision model

FAZ 7:
Reasoning model

FAZ 8:
Embedding

FAZ 9:
Reranker

FAZ 10:
Qdrant

FAZ 11:
Memory

FAZ 12:
MCP

FAZ 13:
Filesystem tool

FAZ 14:
Terminal tool

FAZ 15:
Git/GitHub

FAZ 16:
Python

FAZ 17:
ROS2

FAZ 18:
ZED

FAZ 19:
LiDAR

FAZ 20:
Pixhawk/MAVLink

FAZ 21:
GPS/RTK

FAZ 22:
Agent orchestration

FAZ 23:
AI meeting

FAZ 24:
Logging

FAZ 25:
Security

FAZ 26:
Automation

FAZ 27:
Full system test


============================================================
39. TEST SENARYOLARI
============================================================

Sistem aşağıdaki testleri geçmeli:

TEST 1:
Basit sohbet

TEST 2:
Kod yazma

TEST 3:
Mevcut kodu değiştirme

TEST 4:
GitHub repository analizi

TEST 5:
PDF arama

TEST 6:
Görüntü analizi

TEST 7:
PCB fotoğraf analizi

TEST 8:
ROS2 hata analizi

TEST 9:
LiDAR topic analizi

TEST 10:
ZED görüntü analizi

TEST 11:
Pixhawk log analizi

TEST 12:
RTK log analizi

TEST 13:
Robotaksi problemi

TEST 14:
Çoklu AI toplantısı

TEST 15:
Memory retrieval

TEST 16:
RAG

TEST 17:
Reranking

TEST 18:
Coding agent

TEST 19:
Build + test + repair

TEST 20:
Model fallback

TEST 21:
VRAM yetersizliği

TEST 22:
Tool hatası

TEST 23:
İnternet yokken çalışma

TEST 24:
Gerçek robot güvenlik kontrolü


============================================================
40. ANA AI KARAR ALGORİTMASI
============================================================

Kullanıcı mesajı geldiğinde:

STEP 1:
Mesajı anla.

STEP 2:
Basit mi karmaşık mı belirle.

STEP 3:
Hafızada ara.

STEP 4:
Gerekli uzmanları seç.

STEP 5:
Gerekli tool'ları seç.

STEP 6:
Uzmanlara görev gönder.

STEP 7:
Sonuçları topla.

STEP 8:
Çelişkileri tespit et.

STEP 9:
Gerekirse ikinci tur uzman analizi yap.

STEP 10:
Ana AI sonuçları sentezlesin.

STEP 11:
Gerekirse kod/test/tool çalıştır.

STEP 12:
Sonucu doğrula.

STEP 13:
Memory'yi güncelle.

STEP 14:
Kullanıcıya sade ve net sonuç ver.


============================================================
41. ÖRNEK
============================================================

Kullanıcı:

"Robotaksi engeli görünce sağdan kaçsın ama LiDAR'dan gelen
mesafe bazen yanlış geliyor."

Sistem:

ANA AI
 ↓
Memory
 ↓
LiDAR Specialist
 ↓
Vision Specialist
 ↓
Reasoning Specialist
 ↓
Coding Specialist
 ↓
ROS2 Tool
 ↓
Log Analysis
 ↓
Code modification
 ↓
Build
 ↓
Test
 ↓
AI Meeting
 ↓
ANA AI
 ↓
USER


============================================================
42. SON HEDEF
============================================================

Bu sistem sıradan bir chatbot olmayacak.

Hedef:

LOCAL AI ENGINEERING WORKSHOP

olacak.

Sistem:

- konuşacak
- hatırlayacak
- araştıracak
- kod yazacak
- dosya okuyacak
- dosya değiştirecek
- GitHub kullanacak
- terminal kullanacak
- görüntü anlayacak
- PDF anlayacak
- ROS2 anlayacak
- LiDAR anlayacak
- ZED anlayacak
- Pixhawk anlayacak
- RTK anlayacak
- ESP32 anlayacak
- PCB anlayacak
- test yapacak
- hata bulacak
- kodu düzeltecek
- uzman AI'ları birbirine danışacak
- geçmiş projelerden bilgi bulacak
- kendi çalışma planını oluşturacak
- sonuçları doğrulayacak
- kullanıcıdan gerektiğinde onay isteyecek.


============================================================
43. EN ÖNEMLİ KURAL
============================================================

KULLANICI MODEL SEÇMEYECEK.

KULLANICI:

"Atölye AI, bunu yap."

diyecek.

Sistemin geri kalan bütün kararlarını:

ANA AI + MODEL ROUTER + MEMORY + AGENTS + TOOLS

verecek.


============================================================
44. GELİŞTİRME FELSEFESİ
============================================================

Önce çalışan basit sistem.

Sonra:

Memory
+
Tools
+
Agents
+
Specialist Models
+
AI Meeting
+
Automation

eklenecek.

Sistem modüler olacak.

Bir model değiştirildiğinde bütün sistem yeniden yazılmayacak.

Bir tool değiştirildiğinde modeller değişmeyecek.

Bir uzman model kapatıldığında sistem fallback kullanabilecek.


============================================================
45. İSTENEN SONUÇ
============================================================

Projeyi oluşturacak AI şu çıktıları hazırlamalı:

1. Sistem mimarisi
2. Klasör yapısı
3. Docker yapısı
4. Model sunucusu
5. Model routing sistemi
6. Agent sistemi
7. Memory sistemi
8. RAG sistemi
9. Vector database
10. Reranker
11. MCP tool sistemi
12. Terminal agent
13. Filesystem agent
14. GitHub agent
15. Coding agent
16. Vision agent
17. Reasoning agent
18. ROS2 agent
19. ZED agent
20. LiDAR agent
21. Pixhawk/MAVLink agent
22. GPS/RTK agent
23. AI meeting sistemi
24. Logging
25. Security
26. Approval system
27. Automation
28. Web interface
29. Test sistemi
30. Kurulum scriptleri
31. Backup sistemi
32. Model download sistemi
33. Model fallback sistemi
34. GPU/RAM resource manager
35. Kullanıcı dokümantasyonu

Her aşamada:

- hangi dosya oluşturulacak
- hangi komut çalıştırılacak
- hangi paket kurulacak
- hangi model kullanılacak
- hangi tool kullanılacak
- hangi port kullanılacak
- hangi servis çalışacak
- nasıl test edilecek

açıkça belirtilmeli.

Kullanıcıya eksik kod verilmemeli.

Kodlar mümkün olduğunca doğrudan çalıştırılabilir olmalı.

Her aşama bir önceki aşama test edildikten sonra devam etmeli.

## Lisans ve izin

Telif hakkı (c) 2027 Muhammed Okbi. Bu proje [Muhammed Okbi Lisansı 1.0](LICENSE) ile paylaşılır.

- **Kişisel kullanım:** ticari olmayan, kendi başına kullanım serbesttir.
- **Okul, üniversite, araştırma ve kurumlar:** ya Muhammed Okbi adı görünür biçimde yazılır ya da önceden yazılı izin alınır.
- **Paylaşma:** değiştirilmiş olsa bile her kopyada lisans ve şu satır kalır:
  `Copyright (c) 2027 Muhammed Okbi (https://github.com/Muhammedokbi)`
- **Ticari kullanım:** para kazanmak için veya şirkette kullanmadan önce yazılı izin şarttır.
- **İzin için iletişim:** [https://muhammedokbi.github.io/profile/](https://muhammedokbi.github.io/profile/)
- Başkalarına ait kütüphane, model, görsel ve yazı tipleri bu lisansa girmez, kendi lisanslarında kalır.

**English:** Personal noncommercial use is free. Schools, universities, researchers and institutions must either visibly credit Muhammed Okbi or get prior written permission. Shared copies must keep the license and the copyright line above. Commercial use needs prior written permission: [contact](https://muhammedokbi.github.io/profile/). Third-party parts keep their own licenses.
