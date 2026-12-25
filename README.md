# nocOS

**Android teypler için araç ana ekranı · A car home screen for Android head units**

[⬇️ APK indir / Download APK](https://github.com/TheNoctique/NocOS/releases/latest)

[Türkçe](#türkçe) · [English](#english)

---

## Türkçe

nocOS, Android tabanlı araç teyplerinin ana ekranını sade ve büyük yazılı bir araç ekranına çevirir.

### Özellikler
- Saat, tarih ve seçtiğin marka logosu
- GPS kartı: hız, rakım, mesafe, en yüksek hız ve yön
- OBD kartı: USB veya Bluetooth ELM327 uyumlu adaptörle devir, su sıcaklığı, akü voltajı ve daha fazlası
- Motor arıza kodlarını okuma ve silme
- Müzik kartı: çalan şarkı, kapak görseli ve kontrol tuşları
- CarPlay uygulamalarını (ZLink, TLink, CarLink vb.) ana ekrandan açma
- Kartları ve uygulamaları taşıyarak kendi düzenini kurma

### Dokunma hareketleri
Ana ekranda:

| Hareket | Ne yapar |
|---|---|
| İki parmakla sağa / sola | Ses |
| İki parmakla yukarı / aşağı | Ekran parlaklığı |
| Tek parmakla sola | Tüm uygulamalar |
| Boş yere uzun basma | Ayarlar |
| Boş yere çift dokunma | Ekran koruyucu |

### Kurulum
1. Android 7.0 veya üstü bir cihaz gerekir.
2. [Son sürümden](https://github.com/TheNoctique/NocOS/releases/latest) `NocOS_v1.1.apk` dosyasını indir ve teybe aktar.
3. Dosyayı aç. Android sorarsa bu kaynaktan yüklemeye izin ver.
4. nocOS'u aç ve kullanmak istediğin özelliklerin izinlerini ver.

### Hangi izin ne için?
| İzin | Neden |
|---|---|
| Konum | GPS kartı |
| Bluetooth | OBD adaptörü |
| Bildirim erişimi | Çalan şarkının bilgisi |
| Üstte gösterme | Kenardan kaydırma hareketi ve CarPlay geçiş ekranı |
| Sistem ayarlarını değiştirme | Ekran parlaklığı |
| Depolama | Cihazdaki görselleri okumak, örneğin kendi logon |

Reklam ve üyelik yok. Kapak görselini bulmak için çalan şarkının adı iTunes ve YouTube'da aranır.

### Bilmen gerekenler
- OBD, uygulamanın önceki sürümünde gerçek araçta kullanılıyor. Herkese açık sürümdeki yeni bağlantı kodu ve CarPlay geçiş ekranı henüz araçta denenmedi; teybine göre farklı davranabilir.
- Bazı teypler sesi kendi donanımından yönetir; bu cihazlarda ses hareketi çalışmayabilir.
- Ekrandaki hız ve motor verileri bilgi amaçlıdır, aracın kendi göstergelerini esas al.
- Arıza kodunu silmek arızayı gidermez. Silmeden önce kodları not et.
- Ayarları araç dururken yap. Kullanım sorumluluğu sana aittir.

Sorun bulursan [Issues](https://github.com/TheNoctique/NocOS/issues) bölümüne teyp modelini ve Android sürümünü yaz.

---

## English

nocOS turns the home screen of Android car head units into a clean dashboard with large, easy to read text.

### Features
- Clock, date and the car brand logo you choose
- GPS card: speed, altitude, distance, top speed and heading
- OBD card: RPM, coolant temperature, battery voltage and more, with an ELM327 compatible USB or Bluetooth adapter
- Read and clear engine trouble codes
- Music card: current song, cover art and playback buttons
- Open CarPlay apps (ZLink, TLink, CarLink and others) from the home screen
- Move cards and apps around to build your own layout

The app interface is in Turkish.

### Touch gestures
On the home screen:

| Gesture | Action |
|---|---|
| Two fingers right / left | Volume |
| Two fingers up / down | Screen brightness |
| One finger left | All apps |
| Long press on an empty area | Settings |
| Double tap on an empty area | Screensaver |

### Installation
1. You need a device with Android 7.0 or later.
2. Download `NocOS_v1.1.apk` from the [latest release](https://github.com/TheNoctique/NocOS/releases/latest) and copy it to the head unit.
3. Open the file. If Android asks, allow installation from this source.
4. Open nocOS and grant the permissions for the features you want to use.

### What are the permissions for?
| Permission | Reason |
|---|---|
| Location | GPS card |
| Bluetooth | OBD adapter |
| Notification access | Information about the current song |
| Display over other apps | Edge swipe gesture and CarPlay transition screen |
| Modify system settings | Screen brightness |
| Storage | Reading images on the device, such as your own logo |

No ads and no account. To find cover art, the name of the current song is searched on iTunes and YouTube.

### Please note
- OBD is in use in a real car with an earlier version of the app. The new connection code and the CarPlay transition screen in the public release have not been tested in a car yet, and may behave differently on your head unit.
- Some head units control the volume in their own hardware, so the volume gesture may not work on them.
- Speed and engine data are for information only. Always rely on the car's own instruments.
- Clearing a trouble code does not repair the fault. Write the codes down before you clear them.
- Change settings only while parked. You use the app at your own risk.

Found a problem? Open an [issue](https://github.com/TheNoctique/NocOS/issues) with your head unit model and Android version.

---

<sub>nocOS bağımsız bir projedir. Araç markaları ve Apple CarPlay ile resmi bağlantısı yoktur; adlar ve logolar sahiplerine aittir. · nocOS is an independent project. It is not affiliated with any car manufacturer or with Apple; names and logos belong to their owners.</sub>
