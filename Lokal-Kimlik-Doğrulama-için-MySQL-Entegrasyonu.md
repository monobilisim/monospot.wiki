## PHP için MySQL eklentisi kurulumu

pfSense 2.0 için:

32-bit: pkg_add [http://ftp.freebsd.org/pub/FreeBSD/releases/i386/8.4-](http://ftp.freebsd.org/pub/FreeBSD/releases/i386/8.4-)RELEASE/packages/Latest/php52-mysqli.tbz  
64-bit: pkg_add [http://ftp.freebsd.org/pub/FreeBSD/releases/amd64/8.4-](http://ftp.freebsd.org/pub/FreeBSD/releases/amd64/8.4-)RELEASE/packages/Latest/php52-mysqli.tbz

pfSense 2.1.2 için:

32-bit: [http://ftp.freebsd.org/pub/FreeBSD/releases/i386/8.4-](http://ftp.freebsd.org/pub/FreeBSD/releases/i386/8.4-)RELEASE/packages/Latest/php53-mysqli.tbz  
64-bit: [http://ftp.freebsd.org/pub/FreeBSD/releases/amd64/8.4-](http://ftp.freebsd.org/pub/FreeBSD/releases/amd64/8.4-)RELEASE/packages/Latest/php53-mysqli.tbz

1. php53-mysqli.tbz’yi 7-zip ile açıp, içindeki mysqli.so dosyasını /usr/local/lib/php/20090626 klasörüne kopyalıyoruz.
2. chmod +x /usr/local/lib/php/20090626/mysqli.so
3. /usr/local/etc/php/extensions.ini dosyasına “extension=mysqli.so” satırını ekliyoruz.

Not: pfSense 2.1.2 php 5.3.28 ile geliyor ve hali hazırda mysql.so barındırıyor.

## Captive Portal değişiklikleri

Aşağıdaki dosyalar eklenecek:

- MySQL erişim bilgilerini ve sorguyu içeren dosya
    - pronext/captiveportal_custom.php
- Hotspot giriş formunu oluşturan dosya
    - pronext/views/layout/captiveportal_custom.html.php

Ayarlar sayfasındaki “Özel Alanlar” kısmına kullanıcı girişinde kontrol edilecek alanlara uygun isimler eklenecek:
```
number|TC Kimlik / Pasaport No
room|Oda No
```
Dil ayarlarından eklenen özel alanların İngilizce karşılıkları girilecek.

Not: Başka kurulumlarda özel alanlara “number” ve “room“dan farklı isim verilmişse yeni eklenen dosyaların bu isimler kullanılacak şekilde güncellenmesi gerekir.