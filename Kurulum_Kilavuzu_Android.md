# ESOGÜ İlahiyat GANO Hesaplayıcı - Android Projesi Kurulum Kılavuzu

Bu dizin (`C:\Users\Elif\Desktop\Projelerim\gano\android`), çalışan web uygulamanızı (`index.html`) yerel bir Android WebView uygulaması olarak çalıştırmak için gerekli tüm kodları, kaynakları ve yapılandırmaları barındırmaktadır.

---

## 🛠️ Gerçekleştirilen Teknik Detaylar

1. **WebView Yapılandırması**: `MainActivity.kt` içinde JavaScript (`javaScriptEnabled`) ve yerel depolama (`domStorageEnabled`) aktifleştirildi. Böylece tarayıcıda çalışan tüm hesaplama mekanizmaları birebir uygulama içinde de çalışmaktadır.
2. **Dosya Seçici (PDF Transkript Yükleme) Desteği**: WebView'ın varsayılan olarak desteklemediği `<input type="file">` eylemi, `WebChromeClient.onShowFileChooser` aracılığıyla Android'in yerel dosya seçici penceresini açacak şekilde entegre edildi. Bu sayede transkript PDF dosyanızı sorunsuzca seçebilirsiniz.
3. **Mevcut Logo & Launcher İkonu**: `ogu_obs_app` içindeki başlatıcı logolar (mipmap kaynakları) projeye kopyalandı. Telefonunuza yüklendiğinde, aynı ESOGÜ logosuyla görünecektir.
4. **Varlık Yönetimi**: Çalışan `index.html` dosyanıza hiçbir şekilde dokunulmadı; bir kopyası otomatik olarak Android projesinin `app/src/main/assets/index.html` konumuna yerleştirildi.

---

## 🚀 Uygulamayı Telefona Yükleme ve Çalıştırma Adımları

### 1. Android Projesini Android Studio'da Açın
1. **Android Studio** uygulamasını bilgisayarınızda başlatın.
2. Açılış ekranında **Open** (Aç) seçeneğine tıklayın.
3. Şu dizini bulup seçerek onaylayın:
   `C:\Users\Elif\Desktop\Projelerim\gano\android`
4. Android Studio, gerekli Gradle yapılandırmalarını ve bağımlılıklarını otomatik olarak kuracaktır. Bu işlem ilk açılışta internet hızınıza bağlı olarak birkaç dakika sürebilir.

### 2. Telefonunuzu Bilgisayara Bağlayın ve Yükleyin
1. Android telefonunuzda **Geliştirici Seçenekleri** (Developer Options) ve **USB Hata Ayıklama** (USB Debugging) özelliklerini etkinleştirin.
2. Telefonunuzu USB kablosuyla bilgisayarınıza bağlayın.
3. Android Studio'nun üst kısmında bulunan cihaz listesinde kendi telefon modelinizin adını seçin.
4. Yanındaki yeşil **Run (Çalıştır / Play simgesi)** butonuna basın.
5. Uygulama derlenecek, paketlenecek ve doğrudan telefonunuza yüklenecektir!

İyi çalışmalar dileriz!
