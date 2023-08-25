## OpenSSL Ayarları, log_browser, logsigner.sh ve dhcptibduzenle.sh kurulumu

- Script dosyası çekilerek ilk çalıştırmada setup.conf'u çek
```sh
fetch https://raw.githubusercontent.com/monobilisim/pfsense-5651/master/setup.sh
sh setup.sh
```

- Script dosyasını düzenle ve tekrardan scripti çalıştır.
```sh
vi setup.conf
sh setup.sh
```
- `/usr/local/www/log_browser/log_browser.ini` dosyasında sayfaya girmesi engellenecek kullanıcı grubunu ayarla (default = user)

## İmzalanan Logların Logbrowser ile Doğrulanması 
Log browser sayfasindan imzalanan loglar doğrulanabilir.
1. Status -> 5651 Gunluk Tarayicisi
![image: Log browser](https://github.com/monobilisim/monospot/assets/62564400/31c9589e-16cc-40ea-aa95-66367851e1ca)
2. Açılan dosya tarayıcısından kontrol etmek istediğiniz tarihi seçip, istediğiniz log'u kontrol edebilirsiniz.
![image: Log browser date](https://github.com/monobilisim/monospot/assets/60673351/51a0cfbd-313e-4c50-807e-cf849af0a4cd)
![image: Log browser check](https://github.com/monobilisim/monospot/assets/60673351/83e7ae74-197a-49f8-be86-7e7b29ba2386)


