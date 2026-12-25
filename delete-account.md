# Expira — Account & Data Deletion | Hesap ve Veri Silme

**App / Uygulama:** Expira (`com.expira.app.tr`)  
**Developer / Geliştirici:** AXENVOIR (Cemal Emre Özduran)  
**Support Email / Destek E-postası:** [axenvoir@yahoo.com](mailto:axenvoir@yahoo.com)  
**Privacy Policy / Gizlilik Politikası:** [https://axenvoir.github.io/](https://axenvoir.github.io/)

- [English](#english)
- [Türkçe](#türkçe)

---

## English

Expira can be used completely offline without creating an account. If you voluntarily signed in with your Google account to use **Cloud Backup & Sync** (Firebase Authentication + Cloud Firestore), you can permanently delete your Expira cloud account and all synced cloud data at any time using either of the methods below.

### Option 1: Delete Immediately Inside the App (Recommended)

1. Open **Expira** on your Android device.
2. Go to **Settings** → **Profile**.
3. Tap **Delete Cloud Account & Data**.
4. Confirm deletion in the confirmation dialog (if prompted for security, verify your Google sign-in).

Your Cloud Firestore profile, synced products, synced notes, and Expira Firebase Authentication account are deleted immediately.

### Option 2: Request Deletion via Web / Email (Without Reinstalling the App)

If you have already uninstalled Expira or cannot access the app:

1. Send an email to **[axenvoir@yahoo.com](mailto:axenvoir@yahoo.com)** from the Google account email address you used to sign in to Expira.
2. Use the subject line: **`Expira Account Deletion Request`**.
3. Specify whether you want:
   - **Full cloud account & data deletion** (deletes your Expira Firebase account and all Cloud Firestore data), or
   - **Partial cloud data deletion** (e.g., delete only synced products or only synced notes while keeping your account).

We verify ownership of the requesting email address and complete all web/email deletion requests within **7 business days**, sending you a confirmation email once completed.

### What Data Is Deleted vs. Retained

| Data Type | Action on Deletion | Retention Period |
| :--- | :--- | :--- |
| Expira Firebase Authentication account (UID, email, display name) | **Permanently deleted** | Immediate in-app / within 7 business days by email |
| Cloud Firestore profile (`users/{uid}`) | **Permanently deleted** | Immediate in-app / within 7 business days by email |
| Cloud Firestore synced products (`users/{uid}/products/*`) | **Permanently deleted** | Immediate in-app / within 7 business days by email |
| Cloud Firestore synced notes (`users/{uid}/notes/*`) | **Permanently deleted** | Immediate in-app / within 7 business days by email |
| Local device database (`skt_plus.db`), local photos, exported CSV/JSON files | **Stays on your device** (not controlled by our servers; clear app storage or uninstall Expira to remove) | Controlled by user |
| Google Play Billing purchase/subscription receipts | **Managed by Google Play** (Expira does not store payment info; Google Play retains transaction records for legal, tax, and fraud-prevention compliance; active subscriptions must be cancelled in Google Play → Payments & subscriptions) | Per Google Play policies |

---

## Türkçe

Expira hesap oluşturmadan tamamen çevrimdışı olarak kullanılabilir. **Bulut Yedekleme ve Eşitleme** (Firebase Authentication + Cloud Firestore) özelliğini kullanmak için kendi isteğinizle Google hesabınızla giriş yaptıysanız, Expira bulut hesabınızı ve eşitlenen tüm bulut verilerinizi aşağıdaki iki yöntemden biriyle istediğiniz zaman kalıcı olarak silebilirsiniz.

### 1. Seçenek: Uygulama İçinden Anında Silme (Önerilen)

1. Android cihazınızda **Expira** uygulamasını açın.
2. **Ayarlar** → **Profil** bölümüne gidin.
3. **Bulut Hesabını ve Verilerini Sil** düğmesine dokunun.
4. Onay penceresinde silme işlemini onaylayın (güvenlik gerekçesiyle istenirse Google oturumunuzu doğrulayın).

Cloud Firestore profiliniz, eşitlenen ürünleriniz, eşitlenen notlarınız ve Expira Firebase Authentication hesabınız anında ve kalıcı olarak silinir.

### 2. Seçenek: Uygulamayı Yeniden Yüklemeden Web / E-posta ile Silme Talebi

Uygulamayı kaldırdıysanız veya erişemiyorsanız:

1. Expira'da giriş yaptığınız Google hesabının e-posta adresinden **[axenvoir@yahoo.com](mailto:axenvoir@yahoo.com)** adresine e-posta gönderin.
2. Konu satırına **`Expira Hesap Silme Talebi`** yazın.
3. Talebinizde şunlardan hangisini istediğinizi belirtin:
   - **Tam hesap ve bulut verisi silme** (Expira Firebase hesabınız ve tüm Cloud Firestore verileriniz silinir), veya
   - **Kısmi bulut verisi silme** (ör. hesabınızı koruyarak yalnızca eşitlenen ürünlerin veya yalnızca eşitlenen notların silinmesi).

E-posta adresinin hesap sahipliği doğrulandıktan sonra silme işleminiz en geç **7 iş günü** içinde tamamlanır ve size onay e-postası gönderilir.

### Hangi Veriler Silinir, Hangileri Saklanır?

| Veri Türü | Silme İşlemi Sonucu | Saklama Süresi |
| :--- | :--- | :--- |
| Expira Firebase Authentication hesabı (UID, e-posta, görünen ad) | **Kalıcı olarak silinir** | Uygulamada anında / e-posta ile en geç 7 iş günü |
| Cloud Firestore profil belgesi (`users/{uid}`) | **Kalıcı olarak silinir** | Uygulamada anında / e-posta ile en geç 7 iş günü |
| Cloud Firestore eşitlenen ürünler (`users/{uid}/products/*`) | **Kalıcı olarak silinir** | Uygulamada anında / e-posta ile en geç 7 iş günü |
| Cloud Firestore eşitlenen notlar (`users/{uid}/notes/*`) | **Kalıcı olarak silinir** | Uygulamada anında / e-posta ile en geç 7 iş günü |
| Cihazdaki yerel veritabanı (`skt_plus.db`), yerel ürün fotoğrafları, dışa aktarılan CSV/JSON dosyaları | **Cihazınızda kalır** (sunucularımızda tutulmaz; kaldırmak için uygulama verilerini temizleyin veya uygulamayı silin) | Kullanıcının kontrolünde |
| Google Play Billing satın alma/abonelik kayıtları | **Google Play tarafından yönetilir** (Expira ödeme/kart bilgisi saklamaz; işlem kayıtları yasal/vergi uyumu için Google Play tarafından tutulur; aktif aboneliklerin iptali Google Play → Ödemeler ve abonelikler üzerinden yapılmalıdır) | Google Play politikalarına tabi |
