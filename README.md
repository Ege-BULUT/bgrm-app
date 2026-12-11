# bgrm

Remove the background from a photo on your own computer or phone. Nothing is uploaded.

This is the desktop and Android app of [bgrm](https://bgrm.vercel.app). The website loads its model into the browser; the app downloads the models you pick the first time it opens, and then works offline.

![bgrm on macOS: a cut-out cat on a transparent background](docs/result.png)

## Download

Get the latest version from [Releases](https://github.com/Ege-BULUT/bgrm-app/releases/latest).

| | File | Needs |
|---|---|---|
| macOS | `bgrm-mac-arm64.pkg` | Apple Silicon (M1 or later), macOS 13.4 or later |
| Windows | `bgrm-windows-x64-setup.exe` | 64-bit Windows 10 (1809) or later |
| Windows, no install | `bgrm-windows-x64-portable.zip` | the same |
| Android | `bgrm-android-arm64.apk` | 64-bit ARM phone, Android 8 or later, 6 GB of RAM or more |

The builds are not signed with a paid developer certificate yet, so your system asks before it opens them the first time:

- **macOS:** if the installer won't open, right-click it and choose Open. For the app, go to System Settings › Privacy & Security and click Open Anyway.
- **Windows:** SmartScreen says it "protected your PC". Click More info, then Run anyway.
- **Android:** allow your browser or file manager to install unknown apps when it asks.

## Two models, downloaded inside the app

No model comes inside the app, so the download is small (about 26 MB on a Mac or a phone). The first time it opens, the app offers both models: download one or both, at the same time if you like, and watch each one's progress, speed and time left. Once one is ready you can start; switch between Fast and Accurate at the bottom of the window whenever you want. A model you haven't downloaded stays grey there, and pressing it offers the download.

| | Fast | Accurate |
|---|---|---|
| Computer | [BEN2](https://huggingface.co/onnx-community/BEN2-ONNX), 219 MB | [BiRefNet](https://huggingface.co/onnx-community/BiRefNet-ONNX), 490 MB |
| Phone | [BiRefNet lite, 512 × 512](https://huggingface.co/studioludens/birefnet-lite-512), 98 MB | [BiRefNet, 512 × 512](https://huggingface.co/onnx-community/BiRefNet_512x512-ONNX), 473 MB |
| Good for | most photos | hair, fur and fine edges |

The computer models run at 1024 × 1024 and need about 9 GB of memory without a GPU, more than a phone can give an app. The phone models run at 512 × 512 and need about 2.3 and 2.8 GB; their edges are a little softer.

![First launch: download a model to get started](docs/first-launch.png)

![Downloading the Accurate model](docs/downloading.png)

## What it does

- Drop a photo on the window, paste one with ⌘V / Ctrl+V, or open one. JPG, PNG, WebP, GIF, BMP and TIFF.
- Crop, rotate or mirror the photo before the cut, then press Remove the background (or Enter). The same buttons work on the result; there the crop frame starts around the subject, so trimming the empty space around it is one press. Nothing is resampled: whole pixels move.
- Touch up the result with a brush that paints the photo back (+) or erases (−), and a smart lasso: draw a loop around a part, and with + the model looks at that part again and keeps what it finds inside it; with − everything inside the loop goes. The photo shows faintly under the cut-out while you work. Undo with ⌘Z / Ctrl+Z, apply with Enter.
- Keeps the photo's full resolution and cleans the colour that the old background leaves on the edges.
- Transparent, white, black or coloured background, and a sticker outline.
- Copy the result (⌘C / Ctrl+C) or save it as a PNG (⌘S / Ctrl+S).
- English and Turkish, following your system language.
- Uses the GPU where it can: WebGPU on macOS, DirectML on Windows. Android runs on the CPU.

![Before the cut: crop, rotate or mirror the photo](docs/edit.png)

![Touching up the result with the brush](docs/touch.png)

<img src="docs/android.png" alt="bgrm on Android" width="300">

## Where the models go

| | |
|---|---|
| macOS | `~/Library/Application Support/bgrm/models` |
| Windows | `%LOCALAPPDATA%\bgrm\models` |
| Android | the app's private storage |

Every download is checked against its SHA-256 before it is used, and an interrupted one resumes where it stopped. Models that version 1.0 installed are still found, so an update doesn't download them again.

## Licences

The app is MIT licensed. BEN2 and the BiRefNet models are MIT licensed. Gabarito, Figtree and DM Mono are under the SIL Open Font License. ONNX Runtime is MIT licensed.

---

## Türkçe

bgrm, fotoğrafın arka planını kendi bilgisayarınızda ya da telefonunuzda siler; hiçbir şey yüklenmez. Son sürümü [Releases](https://github.com/Ege-BULUT/bgrm-app/releases/latest) sayfasından indirebilirsiniz.

Uygulamanın içinde model gelmez, bu yüzden indirmesi küçüktür (Mac'te ve telefonda yaklaşık 26 MB). İlk açılışta iki modeli de sunar: birini ya da ikisini, istersen aynı anda indir; her birinin ilerlemesini, hızını ve kalan süresini izle. Biri hazır olunca başlayabilirsin, Hızlı ile Hassas arasında pencerenin altından istediğin zaman geçiş yaparsın. Fotoğrafı kesmeden önce kırpabilir, döndürebilir ya da aynalayabilirsin; aynı düğmeler sonuçta da çalışır ve orada kırpma çerçevesi konunun etrafından başlar, çevredeki boşluğu tek dokunuşla kırparsın. Sonucu fırçayla rötuşlayabilirsin: + fotoğrafı geri boyar, − siler. Akıllı kementle bir parçanın çevresini çiz: + ile model o parçaya yeniden bakar ve içinde bulduğunu korur, − ile içindeki her şey silinir. Bilgisayarda Hızlı BEN2 (219 MB), Hassas BiRefNet (490 MB); telefonda belleğe göre seçilmiş BiRefNet lite 512 (98 MB) ve BiRefNet 512 (473 MB).

Kurulum dosyaları henüz ücretli bir geliştirici sertifikasıyla imzalı değildir. macOS'ta Sistem Ayarları › Gizlilik ve Güvenlik › Yine de Aç, Windows'ta Ek bilgi › Yine de çalıştır, Android'de bilinmeyen uygulamalara izin verin.
