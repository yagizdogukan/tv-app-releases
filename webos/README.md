# TV App — LG webOS TV'ye kurulum

**Güncel sürüm: 0.6.6** — [TVApp-webOS-0.6.6.zip](https://github.com/yagizdogukan/tv-app-releases/releases/download/webos-v0.6.6/TVApp-webOS-0.6.6.zip) (paket + betikler) · [yalnızca .ipk](https://github.com/yagizdogukan/tv-app-releases/releases/download/webos-v0.6.6/com.tvapp.player.webos_0.6.6_all.ipk)

Uygulama LG mağazasında değil; TV'nin **Developer Mode** (geliştirici modu) özelliğiyle,
aynı ağdaki bir bilgisayardan kurulur. Windows, macOS ve Linux'ta adımlar aynıdır.
İlk kurulum 15–20 dakika sürer; sonraki güncellemeler tek komuttur.

> **Önce bunu oku — 1000 saat kuralı.** Developer Mode oturumu 1000 saat (yaklaşık 41 gün)
> sürer. Süre dolarsa TV, bu yolla kurulan uygulamayı **ve uygulamanın verisini** (giriş
> bilgisi, favoriler, izleme geçmişi) siler. Süresi dolmuş oturum uzatılamaz; uygulama
> baştan kurulur. Dolmadan önce uzatmak bir düğmeye basmaktır — bkz. [Oturumu uzatma](#oturumu-uzatma).

## Gerekenler

- **LG webOS 24** (2024 model) ya da daha yeni bir TV. Uygulama webOS 24 üzerinde denendi;
  daha eski sürümlerde çalışması beklenmez.
- TV ile **aynı ağda** bir bilgisayar.
- Ücretsiz bir **LG geliştirici hesabı**: <https://webostv.developer.lge.com> → *Sign In* →
  *Create Account*.
- Kendi **IPTV (Xtream Codes) hesabın**: sunucu adresi, kullanıcı adı, parola. Uygulama
  yalnızca bir oynatıcıdır; içinde yayın, kanal listesi ya da hesap **yoktur**.

## 1. TV'de Developer Mode'u aç

1. TV'de **LG Content Store / Apps**'i aç, **Developer Mode** uygulamasını arat ve kur.
2. Uygulamayı aç, LG geliştirici hesabınla giriş yap.
3. **Dev Mode Status**'u **ON** yap. TV yeniden başlar.
4. Developer Mode uygulamasını yeniden aç, **Key Server**'ı **ON** yap.
5. Ekrandaki **IP Address** ve **Passphrase** değerlerini not al; 3. bölümde gerekecek.

## 2. Bilgisayarı hazırla (bir kez)

1. **Node.js** (LTS) kur: <https://nodejs.org>
2. Terminalde (Windows'ta PowerShell) LG'nin komut satırı araçlarını kur:

   ```
   npm install -g @webos-tools/cli
   ```

3. [Sürümler sayfasından](https://github.com/yagizdogukan/tv-app-releases/releases) `webos-v…`
   etiketli en yeni sürümdeki **`TVApp-webOS-<sürüm>.zip`** dosyasını indir ve bir klasöre aç.
   İçinde paket (`.ipk`), kurulum betiği ve bu kılavuz var.

## 3. TV'yi tanıt ve uygulamayı kur

Zip'i açtığın klasörde terminal aç. Komutlar macOS/Linux için `./tvapp-webos.sh`, Windows
için `.\tvapp-webos.ps1` ile başlar; gerisi aynıdır.

```
./tvapp-webos.sh baglan
./tvapp-webos.sh kur
```

- **`baglan`** (bir kez): TV'deki *IP Address*'i, ardından *Passphrase*'i sorar (büyük/küçük
  harf önemli; Key Server açık olmalı). Sonunda TV'nin model adını yazarsa bağlantı tamamdır.
- **`kur`**: paketi TV'ye kurar ve açar. Uygulama ana ekranda **TV App** olarak görünür. İlk
  açılışta IPTV hesabını gir; katalog 1–2 dakikada iner.

Windows betiği çalıştırmayı reddederse:
`powershell -ExecutionPolicy Bypass -File .\tvapp-webos.ps1 kur`

<details>
<summary>Betiksiz, elle kurulum</summary>

```
ares-setup-device --add tv --info "{'host':'<TV IP>','port':'9922','username':'prisoner'}"
ares-novacom --device tv --getkey
ares-install --device tv com.tvapp.player.webos_<sürüm>_all.ipk
ares-launch --device tv com.tvapp.player.webos
```

</details>

## Güncelleme

Yeni zip'i indir, aç ve `./tvapp-webos.sh kur` çalıştır (`baglan` yeniden gerekmez). Üzerine kurulur; giriş
bilgisi, favoriler ve izleme geçmişi **kalır**. Kurulu sürüm uygulamada *Ayarlar → Sürüm*
altında yazar. Uygulama kendi kendini güncellemez.

## Oturumu uzatma

İki yol var; ikisi de kalan süreyi yeniden 1000 saate çıkarır:

- **TV'den:** Developer Mode uygulamasını aç → **EXTEND**. Kalan süre aynı ekranda yazar.
- **Bilgisayardan** (TV açıkken): `./tvapp-webos.sh uzat`. Kalan süre: `./tvapp-webos.sh sure`.

Ayda bir yapmak yeterlidir; telefonuna yinelenen bir hatırlatma koy. TV'nin internete bağlı
olması gerekir.

## Kaldırma

```
./tvapp-webos.sh kaldir
```

Developer Mode'u tamamen kapatmak için: Developer Mode uygulaması → *Dev Mode Status* **OFF**.
Bu yolla kurulmuş bütün uygulamalar silinir.

## Sorun giderme

| Belirti | Çözüm |
|---|---|
| `baglan` bağlanamıyor | TV açık ve aynı ağda mı? Developer Mode uygulamasında *Dev Mode Status* ve *Key Server* **ON** mu? IP değişmiş olabilir: `baglan`'ı yeniden çalıştır |
| `kur` "Connection timed out / ECONNREFUSED" | Yukarıdakiyle aynı. TV'nin IP'si yönlendiricide sabitlenirse bir daha değişmez |
| Kurulum bir süre çalıştıktan sonra anahtar hatası | TV sıfırlandıysa ya da Developer Mode yeniden kurulduysa anahtar değişir: `baglan`'ı yeniden çalıştır |
| Uygulama TV'den kendiliğinden silindi | Developer Mode oturumu dolmuş. Developer Mode uygulamasında yeniden giriş yapıp Dev Mode'u aç, sonra 3. bölümü yinele |
| Uygulama açılıyor ama giriş yapılamıyor | Sunucu adresi `http://sunucu:port` biçiminde olmalı; hesabın başka bir oynatıcıda çalıştığını doğrula |

## Gizlilik

Uygulama yalnızca senin girdiğin IPTV sunucusuna bağlanır. Hesap bilgisi ve katalog TV'de
saklanır; başka hiçbir yere gönderilmez. Paket kimseye ait hesap, adres ya da cihaz bilgisi
içermez.
