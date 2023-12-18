# Hoşgeldiniz

Monospot, pfSense tabanlı SMS'li Hotspot yazılımı olarak PHP tabanlı olarak geliştirildi. 
Bu depodaki ve Wiki'deki yer alan adımlar pfSense 2.7.0 ve üzeri ile test edilmiştir.
Monospot, pfSense'in Captive Portal modülünde kimlik doğrulamayı üzerine alarak, oldukça esnek bir yapı sunmaktadır.
Kimlik doğrulama süreçlerinde PHP'nin bütün imkânları kullanılabilir, Microsoft SQL, MySQL, OracleDB vb. veritabanlarına bağlantı kurulabilir.

**Kurulum Belgeleri**

[[1) Monospot Kurulumu]]

[[2) SMS ile Kimlik Doğrulama]]

**İlave Yapılandırmalar**

[[Log İmzalama İşlemleri]]

Aşağıdaki belgeler henüz pfSense 2.7.0 ve üzerinden denenmemiş ve GitHub'taki yeni Wiki'ye henüz aktarılmamıştır:
  - Lokal Kimlik Doğrulama için MSSQL Entegrasyonu
    - https://bitbucket.org/mono/monospot/wiki/Lokal_Kimlik_Do%C4%9Frulama_i%C3%A7in_MSSQL_Entegrasyonu
  - Lokal Kimlik Doğrulama için MySQL Entegrasyonu
    - https://bitbucket.org/mono/monospot/wiki/Lokal_Kimlik_Do%C4%9Frulama_i%C3%A7in_MySQL_Entegrasyonu
  - Lokal Kimlik Doğrulama için Oracle Entegrasyonu
    - https://bitbucket.org/mono/monospot/wiki/Lokal_Kimlik_Do%C4%9Frulama_i%C3%A7in_Oracle_Entegrasyonu
  - Sniffer Kurulumu İşlemleri
    - https://bitbucket.org/mono/monospot/wiki/Sniffer_Kurulum_%C4%B0%C5%9Flemleri

OpenSSL zaman damgası işlemleri https://github.com/monobilisim/log_browser ve https://github.com/monobilisim/pfsense-5651 adresindeki depolara da dayanmaktadır.