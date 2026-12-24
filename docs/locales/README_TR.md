<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/logo-dark.svg">
  <img src="../../assets/logo.svg" width="120" alt="Letterboxd-Munfollow">
</picture>

# Letterboxd-Munfollow

**Letterboxd'da seni geri takip etmeyenleri bul, sonra toplu olarak takipten çık, engelle veya engeli kaldır. Tarayıcı konsolunda çalışır, kurulum yok, şifre yok.**

[![Lisans: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-A78BFA?style=for-the-badge&logo=gnu&logoColor=white)](../../LICENSE)
[![Sürüm](https://img.shields.io/github/v/release/Miabeyefendi/Letterboxd-Munfollow?style=for-the-badge&color=F59E0B&label=version)](https://github.com/Miabeyefendi/Letterboxd-Munfollow/releases/latest)
[![Platform](https://img.shields.io/badge/Browser_Console-1E293B?style=for-the-badge&logo=googlechrome&logoColor=white)](#-kurulum)
[![Durum](https://img.shields.io/badge/status-active-22C55E?style=for-the-badge)](#)
[![Yazar](https://img.shields.io/badge/by-Miabeyefendi-0EA5E9?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Miabeyefendi)

[English](../../README.md) · **Türkçe** · [Español](./README_ES.md) · [简体中文](./README_ZH.md) · [Русский](./README_RU.md)

[Kurulum](#-kurulum) · [Özellikler](#-öne-çıkanlar) · [Kullanım](#-hızlı-başlangıç) · [Ayarlar](#️-yapılandırma) · [Değişiklikler](../../CHANGELOG.md)

<a href="https://github.com/Miabeyefendi/Letterboxd-Munfollow/releases/latest">
  <img src="../../assets/btn-download.svg" height="52" alt="En son sürümü indir">
</a>
<a href="../../CHANGELOG.md">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/btn-changelog-dark.svg">
    <img src="../../assets/btn-changelog.svg" height="52" alt="Değişiklikler">
  </picture>
</a>

</div>

---

## ✨ Öne çıkanlar

- **Hiçbir şey kurulmuyor, hiçbir şey paylaşılmıyor** - tek bir script, kendi tarayıcı konsoluna, zaten giriş yapmış olduğun sayfada. Eklenti yok, exe yok, kimseye verilen şifre yok.
- **Takip listeni beş şekilde ayır** - herkes, geri takip etmeyenler, karşılıklılar, seni takip edip senin etmediğin hayranlar, ve engellediklerin.
- **Toplu takipten çıkma, engelleme, engel kaldırma ve takip etme** - istediğin satırları seç, işlemi bir kez çalıştır.
- **Ban önleyici tempolama** - her işlem arasında alt ve üst sınırı ayarlanabilir rastgele bekleme, ayrıca her N işlemde bir belirlediğin süre kadar otomatik mola.
- **Canlı istatistik** - takip edilen, takipçi, geri takip etmeyen, karşılıklı, hayran, engelli, seçili ve tamamlanan işlem sayacı.
- **TXT olarak dışa aktarma** - işlem yapmadan önce filtrelenmiş listeyi kaydet.
- **Üç dilde arayüz** - İngilizce, Türkçe ve İspanyolca, panelin içinden değiştirilir.
- **Kullanıcı adı otomatik algılanır** - zaten bir profil sayfasındaysan script alanı senin için doldurur.

---

## 📦 Kurulum

### Gereksinimler

| | |
|---|---|
| Tarayıcı | Masaüstünde Chrome, Edge veya Firefox |
| Hesap | Giriş yapmış olduğun bir Letterboxd hesabı |
| Kurulum | Yok. Bu tek dosyalık bir konsol scripti. |

![JavaScript](https://img.shields.io/badge/JavaScript-1E293B?style=for-the-badge&logo=javascript&logoColor=A78BFA)
![Letterboxd](https://img.shields.io/badge/Letterboxd-1E293B?style=for-the-badge&logo=letterboxd&logoColor=A78BFA)

### Scripti al

[`letterboxd-unfollow-check.js`](../../src/core/letterboxd-unfollow-check.js) dosyasını aç ve tamamını kopyala. Programın tamamı bu.

<details>
<summary><b>Klonlamayı mı tercih edersin?</b></summary>

```bash
git clone https://github.com/Miabeyefendi/Letterboxd-Munfollow.git
```

Scriptin derleme adımı ve bağımlılığı yok. `.js` dosyasını aç, içeriğini kopyala.

</details>

---

## 🚀 Hızlı başlangıç

1. [letterboxd.com](https://letterboxd.com/) adresine git ve giriş yap.
2. Konsolu aç. Chrome ve Edge'de `F12` veya `Ctrl + Shift + J`, Firefox'ta `Ctrl + Shift + K`. Mac'te `Cmd + Option + J`.
3. Scriptin tamamını yapıştır ve Enter'a bas.
4. Kontrol paneli sayfada belirir. **Start Scan** düğmesine bas.

Script `letterboxd.com` dışında hiçbir yerde çalışmayı reddediyor, yanlış sayfada yapıştırırsan hiçbir şey olmaz.

Tarama bittiğinde sayılar ve kullanıcı listesi gelir. Bir filtre seç, istediğin satırları işaretle, sonra bir işlem çalıştır. Onaylamadan hiçbir şey olmaz.

> **İlk toplu işlemden önce tempolama ayarlarını oku.** Varsayılanlar bilerek yavaş. Hesapları işaretlettiren şey aracın kendisi değil, kısa sürede yüzlerce istek yapmak.

---

## ⚙️ Yapılandırma

Her şey panelden ayarlanır, dosyada hiçbir şey düzenlenmez.

| Grup | Ayar | Ne yapar |
|---|---|---|
| Settings | Username | Kimin takip listesinin taranacağı. Mümkünse URL'den doldurulur. |
| Filters | Filter type | Tümü, geri takip etmeyenler, karşılıklılar, hayranlar, engelliler |
| Filters | Sort direction | A'dan Z'ye veya Z'den A'ya |
| Anti-Ban | Min delay | İşlemler arası rastgele beklemenin alt sınırı, saniye |
| Anti-Ban | Max delay | Aynı beklemenin üst sınırı |
| Anti-Ban | Auto pause | Bu kadar işlemden sonra mola ver |
| Anti-Ban | Pause duration | Molanın süresi, saniye |

**Tempolama, sade haliyle.** Script her işlemden önce `min delay` ile `max delay` arasında rastgele bir süre bekler, `auto pause` kadar işlem tamamlandığında ise `pause duration` boyunca tamamen durur. Gecikmeleri düşürmek aracı daha iyi yapmaz, sadece daha az insana benzetir.

---

## 📖 Belgeler

- [**Değişiklikler**](../../CHANGELOG.md) - her sürümde ne değişti
- [**Katkıda bulunma**](../../CONTRIBUTING.md) - nasıl değişiklik gönderilir
- [**Güvenlik**](../../SECURITY.md) - zafiyet nasıl özel olarak bildirilir

---

## ❓ Sık sorulanlar

<details>
<summary><b>Bu hesabımı bandırır mı?</b></summary>

Bir insandan hızlı hareket eden her araç fark edilebilir. Bu araç kendini rastgele gecikmeler ve planlı molalarla insan hızında tutuyor ama hiçbir tempolama garanti değildir. Gecikmeleri cömert tut, küçük gruplar halinde çalış ve kısa aralıklarla tekrar tekrar çalıştırma. Riski sen üstleniyorsun, Sorumluluk Reddi'ne bak.

</details>

<details>
<summary><b>Şifremi vermem gerekiyor mu?</b></summary>

Hayır, verse de kullanamaz. Script zaten giriş yapmış olduğun sayfanın içinde çalışıyor ve o oturumu kullanıyor, tıpkı düğmelere kendin tıklaman gibi. Kimlik bilgilerini asla görmez ve hiçbir üçüncü tarafa hiçbir şey göndermez.

</details>

<details>
<summary><b>Karşılıklı ile hayran arasındaki fark ne?</b></summary>

Karşılıklı, seni takip eden ve senin de takip ettiğin kişidir. Hayran, seni takip eden ama senin geri takip etmediğin kişidir. "Geri takip etmeyen" ise bunun tersi: sen takip ediyorsun, o etmiyor.

</details>

<details>
<summary><b>Panel açılmadı.</b></summary>

`letterboxd.com` üzerinde olduğundan ve konsolun hata vermediğinden emin ol. Bazı tarayıcılar yapıştırılan kodu kabul etmeden önce konsola bir kez `allow pasting` yazmanı istiyor.

</details>

<details>
<summary><b>Toplu engellemeyi geri alabilir miyim?</b></summary>

Evet, engellenmiş kullanıcıları seç ve **Unblock Selected** kullan. Engelleme yine de buradaki en sert işlem, bu yüzden script çalıştırmadan önce ayrı bir onay istiyor.

</details>

<details>
<summary><b>Yarısında durdu.</b></summary>

Sekmeyi kapatmak veya yenilemek çalışmayı bitirir. Tamamlanmış işlemler tamamlanmış kalır. Yeniden tara, liste güncel durumu gösterir.

</details>

---

## 🤝 Katkıda bulunma

Katkılar memnuniyetle karşılanır. Önce [CONTRIBUTING.md](../../CONTRIBUTING.md) ve [CODE_OF_CONDUCT.md](../../CODE_OF_CONDUCT.md) dosyalarını oku. Katkıda bulunarak eserini AGPL-3.0 altında lisanslamayı kabul edersin.

<div align="center">
<a href="https://github.com/Miabeyefendi/Letterboxd-Munfollow/issues/new?template=bug_report.yml">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/btn-report-bug-dark.svg">
    <img src="../../assets/btn-report-bug.svg" height="52" alt="Hata bildir">
  </picture>
</a>
<a href="https://github.com/Miabeyefendi/Letterboxd-Munfollow/stargazers">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/btn-star-dark.svg">
    <img src="../../assets/btn-star.svg" height="52" alt="Bu depoya yıldız ver">
  </picture>
</a>
</div>

---

## 🛡️ Güvenlik

Bir zafiyet mi buldun? Halka açık issue açma. [SECURITY.md](../../SECURITY.md) dosyasındaki özel süreci izle.

---

## 📜 Lisans

Letterboxd-Munfollow; [NOTICE](../../NOTICE) dosyasındaki ek şartlarla birlikte **GNU Affero General Public License v3.0 (AGPL-3.0)** altında lisanslanmıştır. Kısaca:

- Eksiksiz kaynak kodu AGPL-3.0 altında erişilebilir tuttuğun sürece (barındırılan, SaaS veya ağ kullanımı dahil, AGPL Bölüm 13) ve aşağıdaki yazar atfını koruduğun sürece bu eseri **ücretsiz** kullanabilir, inceleyebilir, değiştirebilir, dağıtabilir ve hatta para kazanabilirsin.
- Bu eseri kapalı kaynaklı veya tescilli bir üründe kullanmak ya da kapalı bir SaaS olarak çalıştırmak için **ayrı, yazılı bir ticari lisans** gerekir; royalti veya gelir payı içerebilir. Bkz. [NOTICE](../../NOTICE), Bölüm 8; benimle iletişime geç.

### Atıf (zorunlu)

AGPL-3.0 Bölüm 7(b) uyarınca aşağıdaki atıf; bu projenin her kopyasında, fork'unda veya dağıtımında görünür ve değiştirilmeden korunmalıdır:

> **Miabeyefendi (Mustafa İhsan Albayrak)** - https://github.com/Miabeyefendi

### Sorumluluk reddi

Bu yazılım, hiçbir garanti olmaksızın "olduğu gibi" sunulur. Tamamen kendi riskinle çalıştırırsın ve kendi kullanımından, etkileştiği herhangi bir üçüncü taraf platformun (özellikle Letterboxd) kullanım koşullarına uymak dahil, yalnızca sen sorumlusun. Letterboxd bu projeyle bağlı veya onu onaylamış değildir; adı ve ticari markaları sahibine aittir. Yazar; hesap yasakları, veri kaybı veya başka herhangi bir zarardan, uygulanabilir yasanın izin verdiği azami ölçüde sorumlu değildir. Tam şartlar [LICENSE](../../LICENSE) ve [NOTICE](../../NOTICE) dosyalarındadır.

---

## 📬 İletişim

- GitHub: [@Miabeyefendi](https://github.com/Miabeyefendi)
- Ticari lisanslama veya gelir paylaşımı için GitHub profilim üzerinden bana ulaş.

<div align="center">
<br/>
<img src="../../assets/divider.svg" width="100%" height="3" alt="">
<br/>
<sub><b><a href="https://github.com/Miabeyefendi">Miabeyefendi</a></b> tarafından yapıldı</sub>
</div>
