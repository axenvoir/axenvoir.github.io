# Expira Privacy Policy | Expira Gizlilik Politikası

Last updated: December 25, 2026 | Son güncelleme: 25 Aralık 2026

**App / Uygulama:** Expira (`com.expira.app.tr`)  
**Developer / Geliştirici:** AXENVOIR (Cemal Emre Özduran)  
**Contact / İletişim:** [axenvoir@yahoo.com](mailto:axenvoir@yahoo.com)  
**Account & Data Deletion / Hesap ve Veri Silme:** [https://axenvoir.github.io/delete-account](https://axenvoir.github.io/delete-account)

- [English](#english)
- [Türkçe](#türkçe)

---

## English

### 1. Scope

This Privacy Policy applies to the **Expira** Android application (`com.expira.app.tr`), published by **AXENVOIR** (Cemal Emre Özduran), and describes how the current version handles data. Android, Google Play, Firebase, Google Mobile Ads, Google UMP, Open Food Facts, and your device backup or email providers are governed by their own privacy policies.

### 2. Data Stored Locally on Your Device

Expira can be used offline without creating an account. By default, Expira stores the following data locally on your device in its private Room database (`skt_plus.db`) and app preferences:

- **Inventory & Notes:** Product names, categories, expiration dates, quantities, minimum stock levels, storage locations, tags, optional local product photo references, notes (titles, contents, pinned state), and custom categories.
- **Preferences & Cosmetic Rewards:** App language, theme, dynamic color preference, onboarding state, local referral state, local support-reward point balance, and unlocked cosmetic color palettes.
- **Operational Markers (Excluded from Backup):** Reminder worker health flags, temporary ad-reward retry event IDs, ad-impression frequency counters, and temporary local crash-recovery markers (exception type and limited stack-frame details, read and removed on next startup).

Search queries entered in the app are processed only in memory on the active screen and are not stored as a search history.

### 3. Optional Google Sign-In & Cloud Sync (Firebase)

Signing in with Google is **optional**. If you choose to sign in via **Settings > Cloud Backup & Google Account**, Expira uses **Firebase Authentication** (with Android Credential Manager / Google Sign-In) and **Google Cloud Firestore** to back up and synchronize your inventory across devices.

When Cloud Sync is enabled, Expira collects and stores the following data in your private Cloud Firestore path (`users/{userId}`):

- **Account Info:** Firebase User ID (`userId`), Google account email address (`email`), and display name (`displayName`).
- **Synced User Content:** Product records (name, category, expiration date, quantity, minimum stock level, storage location, tags, timestamps) and notes (title, content, pinned state, timestamps).

**What is NOT uploaded to Cloud Firestore:** Optional product photos (`photoUri`), local crash markers, ad-consent preferences, and device-local feedback drafts are **not** uploaded to Cloud Firestore.

All communication with Firebase Authentication and Cloud Firestore is encrypted in transit using HTTPS/TLS. Firestore security rules restrict access so only the authenticated owner (`request.auth.uid == userId`) can read, write, or delete their cloud documents.

### 4. Camera, Barcode Scanning & Product Lookup

Expira requests the Android `CAMERA` permission only when you explicitly start **barcode scanning** or **product photo capture**.

- **Barcode Scanning:** Barcodes are detected on-device using **Google ML Kit Barcode Scanning**. Camera frames are not uploaded to Expira servers.
- **Online Product Name Lookup:** If a scanned barcode is not found in the app's built-in offline dictionary, Expira sends an HTTPS GET request containing only the scanned barcode string to the public **Open Food Facts API** (`https://world.openfoodfacts.org/api/v0/product/{barcode}.json`) to pre-fill the product name and category suggestion. No personal identifiers or account information are included in this request.
- **Product Photos:** Photos you capture for products are stored locally on your device and are not uploaded to Expira servers or Cloud Firestore.

### 5. Advertising & Privacy Choices (Google Mobile Ads & UMP)

Expira displays optional **Rewarded ads** as well as **Banner** and **Interstitial** ads for free-tier users using the **Google Mobile Ads Next-Gen SDK** and **Google User Messaging Platform (UMP) SDK**. Active Premium subscribers (and users with restored legacy ad-free entitlements) do not see ads.

- On app launch, Expira queries UMP for up-to-date privacy consent requirements. Where required by regional regulations (such as EEA/UK/Switzerland or applicable US state laws), UMP presents a consent form and provides access to **Settings > Support > Privacy options**.
- According to Google's published disclosure for the Google Mobile Ads Next-Gen SDK, the SDK may automatically collect and share:
  - **Approximate location** (inferred from IP address)
  - **App interactions** (such as app launches, taps, and ad video views)
  - **Diagnostics and performance data** (crash logs, launch time, hang rate, energy usage)
  - **Device or other IDs** (Android Advertising ID via `com.google.android.gms.permission.AD_ID`, App Set ID, and related identifiers)
- Google uses this data for advertising/marketing, analytics, and fraud prevention, security, and compliance. Data transmitted by the SDK is encrypted in transit via TLS.
- You can reset or limit your Android Advertising ID at any time in your Android device settings.

### 6. In-App Purchases & Subscriptions (Google Play Billing)

Expira offers optional **Expira Premium** subscriptions (monthly and yearly) and a one-time **Lifetime** purchase, as well as restoration of previously purchased legacy entitlements, through **Google Play Billing**.

- Payment processing, billing details, and subscription management are handled directly by Google Play under Google's terms and privacy policy.
- Expira receives only the purchase entitlement tokens and product identifiers required from Google Play Billing to unlock Premium features and remove ads. Expira does not collect or store payment card details.

### 7. Local Notifications, Backups & Export/Import

- **Local Notifications:** If you grant `POST_NOTIFICATIONS` permission, Expira schedules local expiration and low-stock reminders on your device using Android WorkManager. No remote push-notification server is used. Notifications are marked private so Android lock screens configured to hide sensitive content show generic text.
- **Android Backup & Device Transfer:** If enabled in your Android settings, Android Backup / Device Transfer may include `skt_plus.db` and selected preference files (`app_settings.xml`, `support_reward_preferences.xml`, `expira_referral_preferences.xml`, `theme_prefs.preferences_pb`). On Android 12 and later, cloud backup is automatically disabled if client-side encryption is unavailable.
- **CSV / JSON Export & Import:** When you export data as CSV or JSON, Android lets you choose the destination. Expira does not upload exported files to an Expira server.

### 8. Feedback & Diagnostics

If you use **Settings > Send Feedback & Diagnostics**, Expira creates a local support ticket (optionally including non-personal device/app diagnostics such as app version, Android version, device model, product count, locale, and recent local crash fragment) stored in non-backup app storage (`feedback_outbox`). This information is sent externally **only** if you choose to email it to [axenvoir@yahoo.com](mailto:axenvoir@yahoo.com) using your own email app.

### 9. Account & Data Deletion

You have full control over your data:

- **In-App Account & Cloud Data Deletion:** If you signed in with Google, open **Expira > Settings > Profile > Delete Cloud Account & Data**. Confirming immediately deletes all your synced products, notes, and profile document from Cloud Firestore and deletes your Expira Firebase Authentication account.
- **Web / Email Deletion Request (without reinstalling):** Visit our dedicated deletion page at [https://axenvoir.github.io/delete-account](https://axenvoir.github.io/delete-account) or email [axenvoir@yahoo.com](mailto:axenvoir@yahoo.com) with the subject `Expira Account Deletion Request`.
- **Local Device Data:** Delete items directly inside Expira, clear app storage in Android settings, or uninstall the app. Remember to remove any manually exported CSV/JSON files or Android backups separately if you no longer want them.

### 10. Children's Privacy

Expira is not directed to children under the age of 13 (or the equivalent minimum age in your jurisdiction). We do not knowingly collect personal data from children. If you believe a child has provided personal data through Cloud Sync, contact [axenvoir@yahoo.com](mailto:axenvoir@yahoo.com) and we will delete it promptly.

### 11. Contact & Updates

For privacy questions or data deletion requests, contact **AXENVOIR** at [axenvoir@yahoo.com](mailto:axenvoir@yahoo.com). We may update this policy as the app evolves; the latest version is always published at [https://axenvoir.github.io/](https://axenvoir.github.io/).

### Third-Party Privacy Resources

- [Google Privacy Policy](https://policies.google.com/privacy)
- [Firebase Privacy & Security](https://firebase.google.com/support/privacy)
- [Google Mobile Ads Next-Gen SDK Play Data Disclosure](https://developers.google.com/admob/android/next-gen/privacy/play-data-disclosure)
- [Google UMP SDK Privacy & Consent](https://developers.google.com/admob/android/next-gen/privacy)
- [Open Food Facts Terms & Privacy](https://world.openfoodfacts.org/terms-of-use)

---

## Türkçe

### 1. Kapsam

Bu Gizlilik Politikası, **AXENVOIR** (Cemal Emre Özduran) tarafından yayımlanan **Expira** Android uygulaması (`com.expira.app.tr`) için geçerlidir ve mevcut sürümün veri işleme uygulamalarını açıklar. Android, Google Play, Firebase, Google Mobile Ads, Google UMP, Open Food Facts ve cihaz yedekleme veya e-posta sağlayıcılarınız kendi gizlilik politikalarına tabidir.

### 2. Cihazınızda Yerel Olarak Saklanan Veriler

Expira hesap oluşturmadan çevrimdışı olarak kullanılabilir. Varsayılan olarak aşağıdaki veriler cihazınızdaki özel Room veritabanında (`skt_plus.db`) ve uygulama tercihlerinde saklanır:

- **Envanter ve Notlar:** Ürün adları, kategoriler, son kullanma tarihleri, miktar ve minimum stok seviyeleri, saklama yerleri, etiketler, isteğe bağlı yerel ürün fotoğrafı bağlantıları, notlar (başlık, içerik, sabitleme durumu) ve özel kategoriler.
- **Tercihler ve Kozmetik Ödüller:** Uygulama dili, tema, dinamik renk tercihi, ilk kurulum durumu, yerel davet durumu, yerel destek puanı bakiyesi ve açılmış kozmetik renk paletleri.
- **Yedekleme Dışı İşletimsel İşaretler:** Hatırlatıcı çalışanı sağlık işareti, geçici reklam ödülü tekrar-deneme kimliği, reklam gösterim sıklığı sayaçları ve geçici yerel çökme kurtarma işareti (hata türü ve sınırlı çağrı yığını özeti; bir sonraki açılışta okunur ve temizlenir).

Uygulama içi arama metinleri yalnızca açık olan ekranda bellekte işlenir ve arama geçmişi olarak saklanmaz.

### 3. İsteğe Bağlı Google ile Giriş ve Bulut Eşitleme (Firebase)

Google ile giriş yapmak **isteğe bağlıdır**. **Ayarlar > Bulut Yedekleme ve Google Hesabı** bölümünden giriş yapmayı seçerseniz Expira, envanterinizi cihazlar arasında yedeklemek ve eşitlemek için **Firebase Authentication** (Android Credential Manager / Google Sign-In) ve **Google Cloud Firestore** kullanır.

Bulut eşitleme etkinleştirildiğinde aşağıdaki veriler yalnızca size ait Cloud Firestore yolunda (`users/{userId}`) saklanır:

- **Hesap Bilgileri:** Firebase Kullanıcı Kimliği (`userId`), Google hesabı e-posta adresi (`email`) ve görünen ad (`displayName`).
- **Eşitlenen Kullanıcı İçerikleri:** Ürün kayıtları (ad, kategori, son kullanma tarihi, miktar, minimum stok seviyesi, saklama yeri, etiketler, zaman damgaları) ve notlar (başlık, içerik, sabitleme durumu, zaman damgaları).

**Cloud Firestore'a YÜKLENMEYEN veriler:** İsteğe bağlı ürün fotoğrafları (`photoUri`), yerel çökme kayıtları, reklam rızası tercihleri ve yerel geri bildirim taslakları Cloud Firestore'a yüklenmez.

Firebase Authentication ve Cloud Firestore ile tüm iletişim aktarım sırasında HTTPS/TLS ile şifrelenir. Firestore güvenlik kuralları, belgelere yalnızca oturum açmış hesap sahibinin (`request.auth.uid == userId`) erişebilmesini ve silebilmesini zorunlu kılar.

### 4. Kamera, Barkod Tarama ve Ürün Bilgisi Sorgulama

Expira, Android `CAMERA` iznini yalnızca siz **barkod tarama** veya **ürün fotoğrafı çekme** işlemini başlattığınızda ister.

- **Barkod Tarama:** Barkodlar **Google ML Kit Barcode Scanning** kullanılarak cihaz üzerinde taranır; kamera görüntüleri Expira sunucularına gönderilmez.
- **Çevrimiçi Ürün Adı Sorgulama:** Taranan barkod uygulamanın yerleşik çevrimdışı sözlüğünde bulunamazsa, ürün adı ve kategori önerisi getirmek amacıyla yalnızca barkod numarası HTTPS üzerinden kamuya açık **Open Food Facts API** (`https://world.openfoodfacts.org/api/v0/product/{barcode}.json`) servisine gönderilir. Bu istekte hiçbir kişisel veri veya hesap kimliği yer almaz.
- **Ürün Fotoğrafları:** Ürünler için çektiğiniz fotoğraflar yalnızca cihazınızda yerel olarak saklanır; Expira sunucularına veya Cloud Firestore'a yüklenmez.

### 5. Reklamlar ve Gizlilik Tercihleri (Google Mobile Ads ve UMP)

Expira, ücretsiz kullanım planındaki kullanıcılara **Google Mobile Ads Next-Gen SDK** ve **Google User Messaging Platform (UMP) SDK** aracılığıyla isteğe bağlı **Ödüllü (Rewarded)** reklamların yanı sıra **Banner** ve **Geçiş (Interstitial)** reklamları gösterebilir. Aktif Premium aboneleri (veya geri yüklenmiş reklamsız kullanım hakkına sahip kullanıcılar) reklam görmez.

- Uygulama açılışında UMP üzerinden güncel gizlilik rızası gereksinimleri sorgulanır. Bölgenizdeki yasal düzenlemeler gerektiriyorsa UMP rıza formu gösterilir ve **Ayarlar > Destek > Gizlilik tercihleri** üzerinden tercihlerinizi güncelleyebilirsiniz.
- Google'ın Mobile Ads Next-Gen SDK için yayımladığı veri açıklamasına göre SDK aşağıdaki verileri otomatik olarak toplayıp paylaşabilir:
  - **Yaklaşık konum** (IP adresinden türetilen)
  - **Uygulama etkileşimleri** (uygulama açılışları, dokunmalar, reklam video görüntülemeleri)
  - **Tanılama ve performans verileri** (çökme günlükleri, açılış süresi, takılma oranı, enerji kullanımı)
  - **Cihaz veya diğer kimlikler** (`com.google.android.gms.permission.AD_ID` izniyle Android Reklam Kimliği, App Set ID ve ilişkili tanımlayıcılar)
- Google bu verileri reklam/pazarlama, analiz ve sahtekârlığı önleme, güvenlik ve uyumluluk amaçlarıyla kullanır; aktarım sırasında TLS ile şifreler.
- Android cihaz ayarlarından reklam kimliğinizi dilediğiniz zaman sıfırlayabilir veya sınırlandırabilirsiniz.

### 6. Uygulama İçi Satın Alımlar ve Abonelikler (Google Play Billing)

Expira, **Google Play Billing** üzerinden isteğe bağlı **Expira Premium** abonelikleri (aylık ve yıllık), tek seferlik **Ömür Boyu (Lifetime)** satın alım ve önceki satın alımları geri yükleme olanağı sunar.

- Ödeme işlemleri, faturalandırma ve abonelik yönetimi doğrudan Google Play tarafından, Google'ın koşulları ve gizlilik politikası kapsamında gerçekleştirilir.
- Expira yalnızca Premium haklarını etkinleştirmek ve reklamları kaldırmak için gereken satın alma doğrulama bilgilerini alır; kredi kartı veya ödeme aracı bilgisi toplamaz ve saklamaz.

### 7. Yerel Bildirimler, Yedekleme ve Dışa/İçe Aktarma

- **Yerel Bildirimler:** `POST_NOTIFICATIONS` iznini verirseniz Expira, Android WorkManager ile cihazınızda yerel son kullanma tarihi ve düşük stok bildirimleri planlar. Uzaktan bildirim sunucusu kullanılmaz. Bildirimler gizli içerik olarak işaretlenir.
- **Android Yedekleme ve Cihaz Aktarımı:** Cihaz ayarlarınızda etkinse Android yedekleme/aktarım özelliği `skt_plus.db` ve seçili tercih dosyalarını (`app_settings.xml`, `support_reward_preferences.xml`, `expira_referral_preferences.xml`, `theme_prefs.preferences_pb`) dahil edebilir. Android 12 ve sonrasında istemci tarafı şifreleme desteklenmiyorsa bulut yedeklemesi otomatik olarak devre dışı bırakılır.
- **CSV / JSON Dışa ve İçe Aktarma:** Dışa aktardığınız dosyaların kaydedileceği hedefi Android üzerinden siz seçersiniz; Expira bu dosyaları kendi sunucusuna yüklemez.

### 8. Geri Bildirim ve Tanılama

**Ayarlar > Geri Bildirim ve Günlük Gönder** özelliğini kullandığınızda Expira yerel bir destek kaydı oluşturur (isteğe bağlı olarak uygulama sürümü, Android sürümü, cihaz modeli, ürün sayısı, dil ve son yerel çökme özeti gibi kişisel olmayan tanılama bilgileriyle birlikte) ve yedeklenmeyen `feedback_outbox` klasöründe tutar. Bu bilgiler yalnızca siz kendi e-posta uygulamanızla [axenvoir@yahoo.com](mailto:axenvoir@yahoo.com) adresine göndermeyi seçerseniz dışarı aktarılır.

### 9. Hesap ve Veri Silme

Verileriniz üzerinde tam kontrole sahipsiniz:

- **Uygulama İçinden Hesap ve Bulut Verilerini Silme:** Google ile giriş yaptıysanız **Expira > Ayarlar > Profil > Bulut Hesabını ve Verilerini Sil** adımlarını izleyin. Onayladığınızda Cloud Firestore'daki tüm eşitlenen ürünleriniz, notlarınız, profil belgeniz ve Expira Firebase Authentication hesabınız anında ve kalıcı olarak silinir.
- **Web / E-posta ile Silme Talebi (uygulamayı yeniden yüklemeden):** Özel hesap silme sayfamızı ziyaret edin: [https://axenvoir.github.io/delete-account](https://axenvoir.github.io/delete-account) veya `Expira Hesap Silme Talebi` konusuyla [axenvoir@yahoo.com](mailto:axenvoir@yahoo.com) adresine e-posta gönderin.
- **Cihazdaki Yerel Veriler:** Verileri uygulama içinden silebilir, Android ayarlarından uygulama depolamasını temizleyebilir veya uygulamayı kaldırabilirsiniz. Dışa aktardığınız CSV/JSON dosyalarını veya Android yedeklerini artık istemiyorsanız ayrıca silin.

### 10. Çocukların Gizliliği

Expira 13 yaşın altındaki çocuklara yönelik tasarlanmamıştır. Çocuklardan bilerek kişisel veri toplamıyoruz. Bir çocuğun Bulut Eşitleme üzerinden kişisel veri paylaştığını düşünüyorsanız [axenvoir@yahoo.com](mailto:axenvoir@yahoo.com) adresinden bize ulaşın; ilgili kayıtları derhal silelim.

### 11. İletişim ve Politika Değişiklikleri

Gizlilik sorularınız veya veri silme talepleriniz için **AXENVOIR** ile [axenvoir@yahoo.com](mailto:axenvoir@yahoo.com) adresinden iletişime geçebilirsiniz. Bu politika uygulama güncellendikçe yenilenebilir; güncel sürüm her zaman [https://axenvoir.github.io/](https://axenvoir.github.io/) adresinde yayımlanır.

### Üçüncü Taraf Gizlilik Kaynakları

- [Google Gizlilik Politikası](https://policies.google.com/privacy)
- [Firebase Gizlilik ve Güvenlik](https://firebase.google.com/support/privacy)
- [Google Mobile Ads Next-Gen SDK Veri Açıklaması](https://developers.google.com/admob/android/next-gen/privacy/play-data-disclosure)
- [Google UMP SDK Gizlilik ve Rıza Bilgileri](https://developers.google.com/admob/android/next-gen/privacy)
- [Open Food Facts Kullanım Koşulları ve Gizlilik](https://world.openfoodfacts.org/terms-of-use)
