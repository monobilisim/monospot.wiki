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
    - "Enable Captive Portal" kutucuğunu işaretleyin, ve "Interfaces" kısmında LAN'ı seçin.  
    - Giriş yapıldıktan sonra yönlendirmek istrediğiniz bir site varsa, "After authentication Redirection URL" kısmına ekleyin.  
    - "MAC Filtering" özelliğini devre dışı bırakın.  
    - "Authentication" kısmından, "Authentication Server" olarak "Local Database" seçin.
    ![image](https://github.com/monobilisim/monospot/assets/60673351/ae8652a4-dba2-4761-89e6-4581faee7127)  
    ![image](https://github.com/monobilisim/monospot/assets/60673351/05c7365d-d49d-480d-8a8e-87a370defb2c)  
    ![image](https://github.com/monobilisim/monospot/assets/60673351/5726f99b-5950-43ab-a37b-ce3001dbbfa3)  
    ![image](https://github.com/monobilisim/monospot/assets/60673351/14ac8053-8952-4a84-813e-4f9fe161e01b)  
    ![image](https://github.com/monobilisim/monospot/assets/60673351/54b4d05f-6600-4d40-aeb7-d555b1edc94a)  
    ![image](https://github.com/monobilisim/monospot/assets/60673351/8fccb79d-6b61-4937-9174-10b1a26f689c)  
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