## httpry Kurulumu
```
ln -s /lib/libpcap.so.8 /lib/libpcap.so.7
fetch https://dl.dropboxusercontent.com/u/66522917/pfsense/httpry/bin/httpry -o /usr/local/bin/httpry
fetch https://dl.dropboxusercontent.com/u/66522917/pfsense/httpry/etc/rc.d/httpry -o /usr/local/etc/rc.d/httpry
fetch https://dl.dropboxusercontent.com/u/66522917/pfsense/httpry/sbin/httpry-logrotation -o /sbin/httpry-logrotation
chmod +x /usr/local/bin/httpry /usr/local/etc/rc.d/httpry /sbin/httpry-logrotation
/usr/local/etc/rc.d/httpry start
```
- `/usr/local/etc/rc.d/httpry` dosyasındaki `httpry_flags` değerinde ethernet veya port değeri belirlenebilir:
    - Örnek: `-i em1 -f timestamp,source-ip,source-mac,dest-ip,method,host,request-uri,user-agent -d -q -o /var/log/httpry.log tcp dst port 80`

## httpry Yapılandırması

- Services -> Cron (/packages/cron/cron.php) sayfasını açıp, yeni bir Cron ekliyoruz:
```
Minute: 0
Hour: 0
mday-month-wday: *
who: root
command: /sbin/httpry-logrotation
```
- System -> Packages -> Available Packages sayfasından “Shellcmd” paketini yüklüyoruz.
- Services -> Shellcmd sayfasından aşağıdaki komutu ekliyoruz:
```
Command: /usr/local/etc/rc.d/httpry start
Type: shellcmd
```
Not: /var/log/httpry.log dosyasına sniff kayıtları tutulmakta.

## İkinci bir httpry servisinin çalıştırılması

- `cp /usr/local/bin/httpry /usr/local/bin/httpry_em0` (em0 ilgili ethernet adı ile değiştirilecek)
- `fetch https://dl.dropboxusercontent.com/u/66522917/pfsense/httpry/etc/rc.d/httpry_em0 -o /usr/local/etc/rc.d/httpry_em0` (/usr/local/etc/rc.d/httpry_em0 kısmındaki em0 ilgili ethernet adı ile değiştirilecek
- `chmod +x /usr/local/etc/rc.d/httpry_em0` (em0 ilgili ethernet adı ile değiştirilecek)
- `/usr/local/etc/rc.d/httpry_em0` (em0 ilgili ethernet adı ile değiştirilecek) dosyası içinde geçen tüm em0 ifadeleri ilgili ethernet adı ile değiştirilecek.
- `/usr/local/etc/rc.d/httpry_em0 restart` (em0 ilgili ethernet adı ile değiştirilecek) komutu ile ilgili ethernet için sniffer işlemi başlatılacak.

Not: `/sbin/logimza-imzala.sh` dosyası `/usr/local/etc/rc.d/httpry_em0` içinde belirtilen `/var/log/httpry_em0.log` dosyasını imzalanacak şekilde güncellenmelidir. Bunun için log dosyası tam yolu ile birlikte `files` kısmına eklenmelidir.