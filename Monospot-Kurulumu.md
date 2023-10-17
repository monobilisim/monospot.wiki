## Dosyaların yüklenmesi
```
fetch https://raw.githubusercontent.com/monobilisim/monospot/master/monospot-setup.sh
sh monospot-setup.sh
```
- Çekilen monospot-setup.conf dosyası ihtiyaca göre düzenlenir ve tekrardan .sh dosyası çalıştırılır.
```
vi monospot/monospot-setup.conf    
sh monospot-setup.sh
```

## Hotspot ayarlarının yapılması

- pfSense Services menüsünden Captive Portal bağlantısını açıp, hotspot adında hotspot oluştur ve gerekli ayarları yap.
- Services menüsünden Monospot'u aç ve ayarlar ekranından SMS, TC Kimlik veya Elle kullanıcı açma’yı seç
    - (Pasaportla giriş özelliği Elle kullanıcı açma bölümüne aktarıldı. Bunun için TC Kimlik ile birlikte Elle kullanıcı açma da etkinleştirilip Dil’den Kullanıcı adı alanının değiştirilmesi gerekiyor)
- Ayarlarda kurum adı ve rengini gir
- Dil kısmından değişmesi gereken ifade varsa değiştir (örn: “Kullanıcı adı” yerine “Pasaport No”)
- `/usr/local/captiveportal/monospot/assets/img` dizininde `captiveportal-logo.png` dosyasını değiştir

## SMS gönderme

`/usr/local/captiveportal/monospot/sms` dizinindeki farklı servis sağlayıcılar için uyarlanmış `sms.xxxxxxxx.php` dosyasının ismini `sms.php` olarak değiştirip anadizine taşı (bir üst dizin) ve dosyaya gerekli API erişim bilgilerini gir.

## Yurtdışı SMS gönderimini açma

- `views/layout/captiveportal.html.php` 44. satırda **maxlength=“10”** ifadesi silinir
- `assets/js/captiveportal.js` 36. satırda **== 10** yerine **>= 10** yazılır
- `captiveportal.php` 80. satırda **== 10** yerine **>= 10** yazılır

## Kısıtlı kullanıcı grubu için erişim izni verme

Sadece Monospot’a ve/veya 5651 Loglar’a erişecek bir pfSense kullanıcı oluşturmak için

- /etc/inc/priv/priv.defs.inc dosyasının sonunda `$priv_rmvd = array();` satırından önce aşağıdaki satırlar eklenir:
```
$priv_list['page-services-captiveportal'] = array();
$priv_list['page-services-captiveportal']['name'] = gettext("WebCfg - Services: Monospot");
$priv_list['page-services-captiveportal']['descr'] = gettext("Allow access to the 'Services: Monospot' page.");
$priv_list['page-services-captiveportal']['match'] = array();
$priv_list['page-services-captiveportal']['match'][] = "monospot*";
```
```
$priv_list['page-status-logbrowser'] = array();
$priv_list['page-status-logbrowser']['name'] = gettext("WebCfg - Status: 5651 Loglar");
$priv_list['page-status-logbrowser']['descr'] = gettext("Allow access to the 'Status: 5651 Loglar' page.");
$priv_list['page-status-logbrowser']['match'] = array();
$priv_list['page-status-logbrowser']['match'][] = "log_browser*";
```
- pfSense’te System -> User Manager -> Groups’tan yeni bir grup oluşturulur, Assigned Privileges bölümünde Add butonuna tıklanarak Monospot ve/veya 5651 Loglar eklenir. Bu grup için kullanıcı oluşturulur.