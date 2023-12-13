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
    ![image](https://github.com/monobilisim/monospot/assets/60673351/ae8652a4-dba2-4761-89e6-4581faee7127)
- Services menüsünden Monospot'u aç ve ayarlar ekranından SMS, TC Kimlik veya Elle kullanıcı açma’yı seç
    ![image](https://github.com/monobilisim/monospot/assets/60673351/da7b2e43-702e-44e6-8828-c434e40bf4ad)
    - (Pasaportla giriş özelliği Elle kullanıcı açma bölümüne aktarıldı. Bunun için TC Kimlik ile birlikte Elle kullanıcı açma da etkinleştirilip Dil’den Kullanıcı adı alanının değiştirilmesi gerekiyor)
- Ayarlarda kurum adı ve rengini gir
- Dil kısmından değişmesi gereken ifade varsa değiştir (örn: “Kullanıcı adı” yerine “Pasaport No”)
    
    ![image](https://github.com/monobilisim/monospot/assets/60673351/95f57160-ee07-4cba-807b-c36cdca3c50b)

- `/usr/local/captiveportal/monospot/assets/img` dizininde `captiveportal-logo.png` dosyasını değiştir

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