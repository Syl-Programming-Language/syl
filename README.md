# SYL v2.655 · Bozok2027

[![CI](https://github.com/Syl-Programming-Language/syl/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Syl-Programming-Language/syl/actions/workflows/ci.yml)

**SYL**, Türkçe ve İngilizce komut sözcükleriyle küçük programları çalıştıran,
Python ile yazılmış deneysel bir yorumlayıcı ve yerel web çalışma ortamıdır.
`.syl` dosyalarını terminalde veya yerel HTTP sunucusunda çalıştırabilir;
`.bezeme` dosyalarındaki seçili Türkçe stil adlarını CSS'e dönüştürebilir.
Depoda ayrıca SYLAMBAR dosya deposu, başlangıç CMS'i, SYLSIR şifreleme
adaptörü ve SYLDAMGA görsel/QR prototipleri bulunur.

> **Önemli durum notu:** Bunlar tek parça, üretime hazır veya sınırsız bir
> platform değildir. SYL bir referans yorumlayıcıdır; CMS yerel prototiptir;
> SYLSIR anahtar yönetimi sağlamaz; SYLDAMGA kamera eşleşmesi benzerlik
> aramasıdır. Özelliklerin, testlerin, gerçek sınırların ve yol haritasının
> kaynakla eşleştirilen açıklaması için önce
> [docs/PROJE_DURUMU.md](docs/PROJE_DURUMU.md) dosyasını okuyun.

## Nereden başlamalı?

| Rehber | İçerik |
| --- | --- |
| [Belgeler indeksi](docs/README.md) | Rehberlerin okuma sırası ve kapsamı |
| [Proje durumu](docs/PROJE_DURUMU.md) | Gerçek özellik matrisi, mimari akış, avantajlar, sınırlar ve manuel test |
| [Kurulum](docs/KURULUM.md) | Linux/macOS/Windows yerel çalıştırma adımları |
| [Kalite ve testler](docs/KALITE_VE_TESTLER.md) | Otomatik HTTP testleri ve tarayıcı duman testi |
| [Ortak demo yayını](docs/DEMO_YAYINI.md) | Docker'sız Python yayını, gizli ayarlar ve 15 dakikalık sıfırlama |
| [Mimari](docs/mimari.md) | Dil motoru, web istekleri ve dosya yapısı |
| [CMS rehberi](docs/CMS_REHBERI.md) | Uygulanmış CMS ile gelecek hedeflerin ayrımı |
| [SYLDAMGA vizyonu](docs/SYLDAMGA_VIZYONU.md) | Süslemeli QR ile dHash kamera eşleşmesinin farkı |
| [Değişiklik kaydı](CHANGELOG.md) | Doğrulanmış kaynak değişiklikleri ve yayımlanmamış planlar |

## Hızlı başlangıç

Gereksinim: Python 3.10 veya üzeri. SYL çekirdeği ve yerel CMS standart
kütüphaneyle çalışır. SYLSIR AES-GCM ve SYLDAMGA QR PNG özelliklerini de
çalıştırmak için opsiyonel bağımlılıkları kurun:

```sh
python3 -m pip install -r requirements.txt
```

Bir terminal örneğini çalıştırın:

```sh
python3 syl_motor.py ornekler/merhaba.syl
```

Web vitrini başlatın:

```sh
python3 syl_motor.py ornek_site/anasayfa.syl
```

Varsayılan adres `http://127.0.0.1:8080` olur. Sunucu terminalde çalışmaya
devam eder; durdurmak için `Ctrl+C` kullanın. CMS örneğini `ornek_cms/`
dizininden başlatmak için [Kurulum rehberini](docs/KURULUM.md) izleyin.

## Bileşenler: ne yapar, ne yapmaz?

| Bileşen | Uygulanmış işlev | Gerçek sınır |
| --- | --- | --- |
| **SYL** | Türkçe/İngilizce sözdizimi, sınırlı ifadeler, değişken, koşul, döngü, fonksiyon, terminal çıktısı, `.syl` şablonları ve yerel web sunucusu | Python'un tamamı, native derleyici, işletim sistemi dili veya ölçülmüş hız üstünlüğü değildir |
| **`.bezeme`** | Seçili Türkçe CSS özellik adlarını CSS'e eşler | Tam CSS parser'ı/validator'ı değildir |
| **SYLAMBAR** | Bir `.ambar` dosyasında zlib sıkıştırmalı JSON tabloları, CRUD, atomik yazım ve süreç içi thread kilidi | İndeksli/dağıtık veritabanı veya çok süreçli ACID sistemi değildir |
| **CMS örneği** | Yerel kullanımda ilk kullanıcıya admin rolü; public demo modunda ortak editör hesapları, oturum/CSRF, içerik düzenleme, sınırlı medya ve 15 dakikalık sıfırlama | Üretim CMS değildir; kullanıcılar ortak içeriği görür, rol yönetimi/parola sıfırlama yoktur |
| **SYLSIR** | Python AES-GCM adaptörü; public demo modunda SYLAMBAR `.ambar` dosyasının diskte şifrelenmesi; vitrinde ayrı Web Crypto metin demosu | Anahtar kasası, anahtar kurtarma, TLS veya üretim anahtar yönetimi sağlamaz |
| **SYLDAMGA** | Süslemeli PNG içinde standart QR; ayrı olarak 64 bit dHash ile kamera benzerlik prototipi | QR'sız yeni bir kod standardı veya güvenilir görsel kimlik doğrulaması değildir |

Sınırlamaların ve teknik davranışın daha ayrıntılı açıklaması:
[docs/PROJE_DURUMU.md](docs/PROJE_DURUMU.md).

## SYL sözdizimi

Türkçe ve İngilizce anahtar sözcükler aynı programda kullanılabilir. Blokları
`BASLA` / `BITIR` veya `BEGIN` / `END` açıp kapatır; atama `<-` ile yapılır;
basit komutlar `;` ile biter.

| Türkçe | English | İşlev |
| --- | --- | --- |
| `TANIMLA` | `LET` | Değişken tanımla |
| `YAZDIR` | `PRINT` | Değer yazdır |
| `EGER` | `IF` | Koşul |
| `DEGILSE` | `ELSE` | Alternatif dal |
| `DONGU` | `LOOP` | Dizi üzerinde yinele |
| `FONKSIYON` | `FUNC` | Fonksiyon tanımla |
| `GERI_DON` | `RETURN` | Fonksiyondan değer döndür |
| `SAYFA` | `ROUTE` | Web rotası kaydet |

```syl
TANIMLA toplam <- 0;
DONGU sayi ICIN range(1, 4) BASLA
    EGER sayi > 1 BASLA
        toplam <- toplam + sayi;
    BITIR
BITIR
YAZDIR(toplam);
```

## Test ve yerel web kontrolü

```sh
python3 -m pip install -r requirements.txt
python3 -m unittest discover -s tests -v
python3 -m compileall -q syl_motor.py src tests
```

HTTP testleri geçici localhost sunucusu ve geçici veri dizini üzerinde gerçek
isteklerle API akışlarını kontrol eder; internetteki canlı yayını veya fiziksel
telefon kamerasını test etmez.

Tarayıcı duman testi için:

```sh
python3 syl_motor.py ornek_site/anasayfa.syl --no-browser --port 9000
```

Başka terminalden `curl -i http://127.0.0.1:9000/__health`,
`curl -i http://127.0.0.1:9000/` ve
`curl -i http://127.0.0.1:9000/gorunum.bezeme` komutlarını deneyin. Beklenen
yanıtlar sırasıyla sağlık metni, HTML ve CSS'tir. Etkileşimli özellikler ve
başarı ölçütleri [test rehberinde](docs/KALITE_VE_TESTLER.md) açıklanmıştır.

## Canlı ortak demo

GitHub Pages statik içerik sunar; Python CMS backend'i çalıştırmaz. Herkese
açık kayıt/giriş ve SYLAMBAR kullanımı için Python çalıştıran bir host gerekir;
Docker zorunlu değildir.
Public demo tüm katılımcılar için ortaktır ve hesapları, oturumları ve içeriği
15 dakikada bir sıfırlar. `.ambar` diskte AES-GCM ile şifrelenir; bu,
kullanıcılar arası gizlilik veya üretim güvenliği anlamına gelmez. Kurulum,
gizli ortam değişkenleri ve test adımları için
[Ortak demo yayını](docs/DEMO_YAYINI.md) rehberine bakın.

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/Syl-Programming-Language/syl)

## Güçlü yanlar ve güvenli kullanım

- Türkçe anahtar sözcüklerle öğrenme/prototipleme olanağı; İngilizce biçimlerle
  aynı örnekleri paylaşabilme.
- Çekirdek için ek Python paketi kurmadan küçük yerel örnekleri çalıştırma.
- Tek dosyalı, incelenebilir `.ambar` veri biçimi ve açık kaynak kod.
- SYL, web sunucusu ve CMS örneğinin birlikte denenebildiği başlangıç ortamı.

Bu avantajlar sınırsız kapasite, internette her yerde çalışma, üretim güvenliği
veya başka dillere göre hız garantisi değildir. Sunucu varsayılan olarak
`127.0.0.1` üzerinde çalışır; dış ağa açmayın. Üretim ortamı için bu prototipin
sağlamadığı HTTPS, dağıtım, anahtar yönetimi, yedekleme, tenant yalıtımı ve
güvenlik incelemesi ayrıca tasarlanmalıdır. Görsel dHash kimlik doğrulama
değildir; kamera erişimi HTTPS ve kullanıcı izni gerektirir.

## Depo düzeni

```text
src/syl/          Yorumlayıcı, SYLAMBAR, auth, SYLSIR ve SYLDAMGA modülleri
ornekler/         SYL dil ve veri deposu örnekleri
ornek_site/       İki dilli web vitrini ve tarayıcı demoları
ornek_cms/        Yerel CMS prototipi ve kurulum betikleri
docs/             Proje durumu, kurulum, mimari, test ve tasarım rehberleri
tests/            unittest tabanlı birim ve HTTP entegrasyon testleri
```

## Anahtar kelimeler

SYL programming language, Turkish programming language, Türkçe programlama dili,
Turkish-English interpreter, bilingual programming language, Python interpreter,
SYL web runtime, Docker CMS demo, shared CMS demo, SYLAMBAR JSON database,
SYLSIR AES-GCM encrypted storage, `.syl` files, `.bezeme` CSS, SYLDAMGA QR code,
dHash PWA camera matching, open-source programming language, Bozok2027.

## English summary

SYL is an experimental Python-based interpreter and local web runtime with
Turkish and English keywords. This repository also contains a compressed JSON
store, an AES-GCM adapter, two SYLDAMGA prototypes, and a Docker-ready shared
CMS demo whose accounts, sessions, and content reset every 15 minutes. The
demo is not a production service and no public host is configured by the repo.
See
[the project status guide](docs/PROJE_DURUMU.md) for verified features, tests,
architecture and limitations.

The project is distributed under the [MIT License](LICENSE).
