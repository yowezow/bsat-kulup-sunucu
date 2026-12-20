# Bilişim Kulübü duyuru sunucusu

Yhlas Ovezov · Port 8559

## Kurulum ve kontrol

0. **Depo** — GitHub'daki herkese açık depoyu Ubuntu'ya SSH ile aldım. Çalışma klasörüm `~/kulup-sunucu`.
1. **Makine** — Ubuntu'da 943 MiB bellek ve bir işlemci çekirdeği gördüm. Kök bölümün %64'ü doluydu. Makinenin yerel IP adresini `ip -br a` ile buldum.
2. **Klasör** — `ubuntu` kullanıcısını `kulup` grubuna ekledim. `/srv/kulup` için 775 izni verdim. Böylece sahip ve grup dosya oluşturabiliyor, diğerleri klasörü okuyup içine girebiliyor.
3. **Nginx** — Nginx'i IPv4 ve IPv6 üzerinden 8559 portunda dinleyecek şekilde ayarladım. Web kökünü `/srv/kulup` yaptım ve servisin açılışta başlamasını sağladım.
4. **Duyurular** — `duyuru.sh` her satırı bir duyuru olarak sayıyor ve güncelleme saatiyle birlikte HTML sayfasına yazıyor. Cron'a betiğin tam yolunu girdim. Beşinci duyuru bir sonraki çalışmada sayfaya eklendi.
5. **Ağ** — `ss` ile iki dinleme satırını gördüm. Mac'ten sanal makinenin IP adresine yaptığım isteğe Nginx `200 OK` yanıtı verdi.
6. **Günlükler** — Servisin durup yeniden başladığını systemd günlüğünde gördüm. Erişim günlüğünde ise hangi IP'nin hangi sayfayı istediğini ve yanıt kodunu kontrol ettim.
7. **Yedek** — Web klasörünü tarihli bir `.tar.gz` dosyasına yedekledim. Arşivi çıkarmadan içindeki `index.html` dosyasını listeledim.
8. **Teslim** — Betiği, duyuruları ve sekiz kanıtı Git ile takip ettim. SABİS dosyasını depodan ayrı tuttum.

## Yapay zekâ kullanımı

İlk dört adımı yaptıktan sonra Codex'ten dosyaları ve sunucuyu kontrol etmesini istedim. Codex beşinci duyuruyu ekleyip cron'u test etti, ağ ve günlük çıktılarını kaydetti, yedeği oluşturdu ve eksik adımları ayrı Git kayıtlarına ayırdı. README taslağını ve SABİS dosyasını da Codex hazırladı.
