## OpenSSL Ayarları, log_browser, logimza-imzala.sh ve dhcptibduzenle.sh kurulumu

setup.conf içerisinde SSL sertifikasının sahiplik bilgilerini düzenlemek gerekiyor.
```sh
fetch https://raw.githubusercontent.com/monobilisim/pfsense-5651/master/setup.conf
```
```sh
fetch https://raw.githubusercontent.com/monobilisim/pfsense-5651/master/setup.sh
sh setup.sh
```


- `log_browser.ini` dosyasında sayfaya girmesi engellenecek kullanıcı grubunu ayarla (default = user)
## Log İmzalama Betiğinin Devreye Alınması

1. System -> Package Manager -> Available Packages (/pkg_mgr.php) sayfasından “Cron” paketini kur
![image: cron package](https://github.com/monobilisim/monospot/assets/60673351/64618b71-f2a6-40e8-8253-feeef58d01b8)
![cron package confirm](https://github.com/monobilisim/monospot/assets/60673351/291d5c9e-965f-4e78-8027-a071eedd432f)
2. Services -> Cron (/packages/cron/cron.php) sayfasını açıp, yeni bir Cron ekliyoruz:
    ```
    Minute: 59
    Hour: 23
    mday-month-wday: *
    who: root
    command: /sbin/logimza-imzala.sh
    ```
    ![image: cron add](https://github.com/monobilisim/monospot/assets/60673351/454f6bd7-c33b-4eae-815d-5bb35c2b460b)
    ![image: cron add confirm](https://github.com/monobilisim/monospot/assets/60673351/0e83abc3-51a8-430c-9467-f824b9cda257)
## İmzalanan Logların Logbrowser ile Doğrulanması 
Log browser sayfasindan imzalanan loglar doğrulanabilir.
1. Status -> 5651 Loglar
![image: Log browser](https://github.com/monobilisim/monospot/assets/60673351/d6879a66-76e7-4bca-9baa-bb46b2ae8f96)
2. Açılan dosya tarayıcısından kontrol etmek istediğiniz tarihi seçip, istediğiniz log'u kontrol edebilirsiniz.
![image: Log browser date](https://github.com/monobilisim/monospot/assets/60673351/51a0cfbd-313e-4c50-807e-cf849af0a4cd)
![image: Log browser check](https://github.com/monobilisim/monospot/assets/60673351/83e7ae74-197a-49f8-be86-7e7b29ba2386)


