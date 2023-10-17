## SMS ile Kimlik Doğrulamanın Aktifleştirilmesi
- `/usr/local/captiveportal/monospot/sms` dizinindeki farklı servis sağlayıcılar için uyarlanmış `sms.xxxxxxxx.php` dosyasının ismini `sms.php` olarak değiştirip anadizine taşı (bir üst dizin) ve dosyaya gerekli API erişim bilgilerini gir.
- Services > Monospot sayfasından "Ayarlar" sayfasını açın

    ![image](https://github.com/monobilisim/monospot/assets/60673351/c01f701d-0e35-4e4d-9064-541fdfad49d0)
- "SMS ile şifre gönderimi" ayarını açın ve istediğiniz ayarları yapın

    ![image](https://github.com/monobilisim/monospot/assets/60673351/18eb1aed-b438-46d7-9b5c-72657037460e)

    ![image](https://github.com/monobilisim/monospot/assets/60673351/46b8f4fb-9e81-4c92-a8ac-4d2e5ed03481)
- Yaptığınız değişiklikleri Kaydetmek için "Kaydet" butonuna basmayı unutmayın.
### Yurtdışı SMS gönderimini açma

- `views/layout/captiveportal.html.php` 44. satırda **maxlength=“10”** ifadesi silinir
- `assets/js/captiveportal.js` 36. satırda **== 10** yerine **>= 10** yazılır
- `captiveportal.php` 80. satırda **== 10** yerine **>= 10** yazılır
