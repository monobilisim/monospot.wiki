## PHP için MSSQL eklentisi kurulumu (pfSense 2.1)

32-bit:  
pkg_add -rfi [http://ftp.freebsd.org/pub/FreeBSD/releases/i386/8.4-](http://ftp.freebsd.org/pub/FreeBSD/releases/i386/8.4-)RELEASE/packages/Latest/php53-mssql.tbz  
pkg_add -rfi [http://ftp.freebsd.org/pub/FreeBSD/releases/i386/8.4-](http://ftp.freebsd.org/pub/FreeBSD/releases/i386/8.4-)RELEASE/packages/Latest/pcre.tbz  
pkg_add -rfi [http://ftp.freebsd.org/pub/FreeBSD/releases/i386/8.4-](http://ftp.freebsd.org/pub/FreeBSD/releases/i386/8.4-)RELEASE/packages/Latest/libxml2.tbz  
pkg_add -rfi [http://ftp.freebsd.org/pub/FreeBSD/releases/i386/8.4-](http://ftp.freebsd.org/pub/FreeBSD/releases/i386/8.4-)RELEASE/packages/Latest/freetds-msdblib.tbz  
touch /etc/php_dynamodules/php-mssql

64-bit:  
pkg_add -rfi [http://ftp.freebsd.org/pub/FreeBSD/releases/amd64/8.4-](http://ftp.freebsd.org/pub/FreeBSD/releases/amd64/8.4-)RELEASE/packages/Latest/php53-mssql.tbz  
pkg_add -rfi [http://ftp.freebsd.org/pub/FreeBSD/releases/amd64/8.4-](http://ftp.freebsd.org/pub/FreeBSD/releases/amd64/8.4-)RELEASE/packages/Latest/pcre.tbz  
pkg_add -rfi [http://ftp.freebsd.org/pub/FreeBSD/releases/amd64/8.4-](http://ftp.freebsd.org/pub/FreeBSD/releases/amd64/8.4-)RELEASE/packages/Latest/libxml2.tbz  
pkg_add -rfi [http://ftp.freebsd.org/pub/FreeBSD/releases/amd64/8.4-](http://ftp.freebsd.org/pub/FreeBSD/releases/amd64/8.4-)RELEASE/packages/Latest/freetds-msdblib.tbz  
touch /etc/php_dynamodules/php-mssql

## freetds.conf Ayarı

- cp /usr/local/etc/freetds.conf.dist /usr/local/etc/freetds.conf
- freetds.conf’a ekle:
```
[SQLSERVER]
host = MSSQL_IP
port = MSSQL_PORT
tds version = 8.0
```
- MSSQL_IP yerine MSSQL’in IP adresi gelecek
- MSSQL_PORT yerine MSSQL’in Port adresi gelecek

## Captive Portal değişiklikleri

- Aşağıdaki dosyalar eklenecek:
    - MSSQL erişim bilgilerini ve sorguyu içeren dosya
        - monospot/captiveportal_custom.php
    - Hotspot giriş formunu oluşturan dosya
        - monospot/views/layout/captiveportal_custom.html.php
- Ayarlar sayfasındaki “Özel Alanlar” kısmına kullanıcı girişinde kontrol edilecek alanlara uygun isimler eklenecek:
```
number|TC Kimlik / Pasaport No
room|Oda No
```
- Dil ayarlarından eklenen özel alanların İngilizce karşılıkları girilecek.

Not: Başka kurulumlarda özel alanlara “number” ve “room“dan farklı isim verilmişse yeni eklenen dosyaların bu isimler kullanılacak şekilde güncellenmesi gerekir.