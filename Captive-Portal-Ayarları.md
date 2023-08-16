## Dosyaların yüklenmesi

- `monospot` dizinini `/usr/local/captiveportal/` altına kopyala
- `ln -s /usr/local/captiveportal/monospot/ /usr/local/www/monospot`
- `/usr/local/share/pfSense/menu` dizinine `pfSense-Monospot.xml` dosyasını kopyala

## Monospot devrede mi kontrolü
```
fetch https://raw.githubusercontent.com/monobilisim/pfsense-5651/master/bin/monospot-control.sh -o /sbin/monospot-control.sh
chmod +x /sbin/monospot-control.sh
/sbin/monospot-control.sh
```
1. System -> Packages -> Available Packages (/pkg_mgr.php) sayfasından “Cron” paketini kur
2. Services -> Cron (/packages/cron/cron.php) sayfasını açıp, yeni bir Cron ekliyoruz:
```
Minute: @reboot
hour-mday-month-wday: (boş)
who: root
command: /sbin/monospot-control.sh
```
## Hotspot ayarlarının yapılması

- pfSense Services menüsünden Hotspot bağlantısını açıp gereken konfigürasyon dosyalarının otomatik olarak oluşmasını sağla
- hotspot.ini dosyasını düzenleyip gerekli ayarları yap
- Ayarlar ekranından SMS, TC Kimlik veya Elle kullanıcı açma’yı seç
    - (Pasaportla giriş özelliği Elle kullanıcı açma bölümüne aktarıldı. Bunun için TC Kimlik ile birlikte Elle kullanıcı açma da etkinleştirilip Dil’den Kullanıcı adı alanının değiştirilmesi gerekiyor)
- Ayarlarda kurum adı ve rengini gir
- Dil kısmından değişmesi gereken ifade varsa değiştir (örn: “Kullanıcı adı” yerine “Pasaport No”)
- `/usr/local/captiveportal/monospot/assets/img` dizininde `captiveportal-logo.png` dosyasını değiştir

## Hotspot giriş ekranının devreye alınması

`/usr/local/captiveportal/index.php` düzenle. 289. satırın başına “//” koyup, hemen altına yeni bir satır ekle
```
//portal_reply_page($redirurl, "login",null,$clientmac,$clientip);
include 'monospot/captiveportal.php';
```
## SMS gönderme

sms dizinindeki farklı servis sağlayıcılar için uyarlanmış `sms.xxxxxxxx.php` dosyasının ismini `sms.php` olarak değiştirip anadizine taşı (bir üst dizin).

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