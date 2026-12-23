# Football Detective

Gizli futbolcuyu ipuçlarından tahmin ettiğin günlük bir futbol oyunu. Tamamen statik bir site: `index.html`, `players.json` ve `privacy.html`.

## 1. Siteyi yayına al (GitHub Pages, ücretsiz)

0. Ücretsiz GitHub hesabında Pages sadece **Public** repolarda çalışır. Repo private ise önce **Settings** → **General** → en alttaki **Change visibility** → **Public** yap.
1. GitHub'da bu repoyu aç → **Settings** → **Pages**.
2. **Source** altında **Deploy from a branch** seç.
3. Branch olarak `main`, klasör olarak `/ (root)` seç ve **Save**'e bas.
4. 1-2 dakika sonra site şu adreste açılır: `https://KULLANICI-ADIN.github.io/football-detective/`

## 2. Kendi alan adını bağla (AdSense için gerekli)

Google AdSense, `github.io` gibi başkasına ait alan adlarını genelde onaylamaz. Bu yüzden yıllık yaklaşık 10 dolarlık bir alan adı almak gerekiyor (örnek: `footballdetective.com`).

1. Bir alan adı satıcısından (Namecheap, Cloudflare, GoDaddy gibi) alan adını al.
2. GitHub → **Settings** → **Pages** → **Custom domain** kısmına alan adını yaz.
3. Alan adı satıcısının DNS ayarlarına GitHub'ın verdiği kayıtları ekle (GitHub sayfası adım adım gösterir).
4. **Enforce HTTPS** kutusunu işaretle.

## 3. Google AdSense'e başvur

> AdSense hesabı açmak için **18 yaşından büyük** olmak gerekir. Küçüksen hesabı bir velinin açması gerekiyor.

1. https://adsense.google.com adresinden hesap aç ve sitenin alan adını ekle.
2. Google sana bir kod verecek (`<script async src="https://pagead2.googlesyndication.com/...`).
3. `index.html` dosyasında `ADSENSE` yazan ilk yorumu bul ve kodu hemen altına yapıştır.
4. Google sana bir `ads.txt` satırı verecek. Repoya `ads.txt` adında bir dosya ekleyip o satırı içine yapıştır.
5. Onay birkaç gün ile birkaç hafta sürebilir. Sitenin ziyaretçi alması onay şansını artırır.
6. Onaydan sonra AdSense'te reklam birimi oluştur ve kodunu `index.html` içindeki `adTop` ve `adBottom` kutularının içine yapıştır.
7. AdSense'te **Privacy & messaging** bölümünden Avrupa ziyaretçileri için onay mesajını aç (Google bunu ücretsiz sağlıyor).

## Alternatif: Oyun portalları

AdSense yerine oyunu CrazyGames gibi oyun portallarına da gönderebilirsin. Orada reklamları portal yönetir, gelirden pay alırsın. Alan adı gerekmez ama oyunun onaylanması gerekir.

## Veriyi güncellemek

Futbolcu listesi `players.json` dosyasında duruyor. Her satır şu sırayla bilgi taşır:
`[isim, mevki, detaylı mevki, uyruk, bayrak, doğum yılı, kulüp, güncel mi (1/0), ipucu, seviye (2 elle yazılmış, 1 ünlü, 0 diğer), Türk futbolu (1/0)]`
