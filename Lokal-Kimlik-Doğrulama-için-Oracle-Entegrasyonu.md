## Oracle veritabanı sunucusuna erişmek üzere Windows kurulu bir bilgisayara Visual C++ Redistributable, Oracle Instant Client ve SDK, WAMP Server kurulacak.

- _Visual C++ Redistributable:_
    - Aşağıdaki paketler indirilip kurulacak.
        - [http://download.microsoft.com/download/1/6/B/16B06F60-3B20-4FF2-B699-5E9B7962F9AE/VSU_4/vcredist_x86.exe](http://download.microsoft.com/download/1/6/B/16B06F60-3B20-4FF2-B699-5E9B7962F9AE/VSU_4/vcredist_x86.exe)
        - [http://download.microsoft.com/download/1/6/B/16B06F60-3B20-4FF2-B699-5E9B7962F9AE/VSU_4/vcredist_x64.exe](http://download.microsoft.com/download/1/6/B/16B06F60-3B20-4FF2-B699-5E9B7962F9AE/VSU_4/vcredist_x64.exe)
- _Oracle Instant Client ve SDK:_
    - [http://www.oracle.com/technetwork/topics/winsoft-085727.html](http://www.oracle.com/technetwork/topics/winsoft-085727.html) adresinden “Version 11.2.0.4.0” altındaki aşağıdaki paketler indirilecek:
        - Instant Client Package – Basic: All files required to run OCI, OCCI, and JDBC-OCI applications
        - Instant Client Package – SDK: Additional header files and an example makefile for developing Oracle applications with Instant Client
    - İndirilen paketlerin ikisinde de “instantclient_11_2” adlı klasörler var, bu klasörler birleştirilecek şekilde paketler aynı yere çıkarılacak. Neticede elimizde tek bir “instantclient_11_2” klasörü olacak.
    - “instantclient_11_2” klasörü C:\Windows\SysWOW64 dizininin içine atılacak.
    - Windows’ta PATH’a _C:\Windows\SysWOW64\instantclient_11_2_ eklenecek. (bkz. [https://java.com/tr/download/help/path.xml](https://java.com/tr/download/help/path.xml))
- _WAMP Server:_
    - [http://www.wampserver.com/en/#wampserver-32-bits-php-5-5](http://www.wampserver.com/en/#wampserver-32-bits-php-5-5) adresinden indirilen paket kurulacak.
    - WAMP Server çalıştırıldıktan sonra sistem çekmecesindeki WAMP simgesine tıklanarak PHP -> Extensions’tan php_pdo_oci ve php_oci8_11g aktif hale getirilecek.
    - Başlat -> Çalıştır’dan “services.msc” çalıştırılacak. wampapache’ye sağl tıklanacak, Özellikler’den “Başlatma türü” için “Otomatik” seçilecek ve kaydedilecek.
    - C:\wamp\bin\apache\apache2.4.9\conf/httpd.conf dosyası düzenlenecek.
        - httpd.conf dosyasında “# onlineoffline tag – don’t remove” yazan satırın altındaki bölüm aşağıdaki gibi değiştirilecek. [pfSense’in IP’si] yazan yere IP yazılacak (köşeli parantezler olmadan).
```
Require local
Require ip [pfSense'in IP'si]
```
- Ekteki oracle.php dosyası sunucu erişim bilgileri ve geçerli sorgu ile güncellendikten sonra c:\\wamp\www dizinine atılacak.

## Captive Portal için gerekli düzenlemeler yapılacak.

- Ekteki captiveportal_custom.php dosyasının 14. satırına Windows’un IP’si yazılıp pronext/captiveportal_custom.php olarak kaydedilecek.
- Ekteki captiveportal_custom.html.php dosyası pronext/views/layout/captiveportal_custom.html.php olarak kaydedilecek.
- Ayarlar sayfasındaki “Özel Alanlar” kısmına kullanıcı girişinde kontrol edilecek alanlara uygun isimler eklenecek:
```
number|TC Kimlik / Pasaport No
room|Oda No
```
- Dil ayarlarından eklenen özel alanların İngilizce karşılıkları girilecek.

Not: Başka kurulumlarda özel alanlara “number” ve “room“dan farklı isim verilmişse yeni eklenen dosyaların bu isimler kullanılacak şekilde güncellenmesi gerekir.