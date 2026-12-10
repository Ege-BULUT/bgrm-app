# bgrm

Remove the background from a photo on your own computer or phone. Nothing is uploaded.

This is the desktop and Android app of [bgrm](https://bgrm.vercel.app). The website loads its model into the browser; the app gets it once, when you install it, and then works offline.

![bgrm on macOS: a cut-out cat on a transparent background](docs/result.png)

## Download

Get the latest version from [Releases](https://github.com/Ege-BULUT/bgrm-app/releases/latest).

| | File | Needs |
|---|---|---|
| macOS | `bgrm-…-mac-arm64.pkg` | Apple Silicon (M1 or later), macOS 13.4 or later |
| Windows | `bgrm-…-windows-x64-setup.exe` | 64-bit Windows 10 (1809) or later |
| Windows, no install | `bgrm-…-windows-x64-portable.zip` | the same |
| Android | `bgrm-…-android-arm64.apk` | 64-bit ARM phone, Android 8 or later, 6 GB of RAM or more |

The builds are not signed with a paid developer certificate yet, so your system asks before it opens them the first time:

- **macOS:** if the installer won't open, right-click it and choose Open. For the app, go to System Settings › Privacy & Security and click Open Anyway.
- **Windows:** SmartScreen says it "protected your PC". Click More info, then Run anyway.
- **Android:** allow your browser or file manager to install unknown apps when it asks.

## Two models on a computer, one on a phone

| | Fast | Accurate |
|---|---|---|
| Model | [BEN2](https://huggingface.co/onnx-community/BEN2-ONNX) | [BiRefNet](https://huggingface.co/onnx-community/BiRefNet-ONNX) |
| Size | 219 MB, included | 490 MB, optional |
| Good for | most photos | hair, fur and fine edges |
| Time for a 1 MP photo | about 4 s on an M1 GPU | about 3 times as long |

Only Fast comes with the app, so the download stays small and you can start right away. The installers have an **Also download the Accurate model** box, off by default. If you leave it off, the app offers the Accurate model the first time it opens. The download runs in the background, shows its speed and time left, and you can hide it or cancel it. Skip it and the Accurate switch stays grey; press it whenever you want the model.

Both run at 1024 × 1024 and need about 9 GB of memory without a GPU, more than a phone can give an app. The Android app therefore ships one model, [BiRefNet trained at 512 × 512](https://huggingface.co/onnx-community/BiRefNet_512x512-ONNX) (473 MB), which needs about 2.5 GB. Its edges are a little softer.

![The Accurate model offer](docs/accurate-model.png)

![Downloading the Accurate model](docs/downloading.png)

## What it does

- Drop a photo on the window, paste one with ⌘V / Ctrl+V, or open one. JPG, PNG, WebP, GIF, BMP and TIFF.
- Keeps the photo's full resolution and cleans the colour that the old background leaves on the edges.
- Transparent, white, black or coloured background, and a sticker outline.
- Copy the result (⌘C / Ctrl+C) or save it as a PNG (⌘S / Ctrl+S).
- English and Turkish, following your system language.
- Uses the GPU where it can: WebGPU on macOS, DirectML on Windows. Android runs on the CPU.

<img src="docs/android.png" alt="bgrm on Android" width="300">

## Where the models go

| | Fast | Accurate |
|---|---|---|
| macOS | inside `bgrm.app` | `/Library/Application Support/bgrm/models` (installer) or `~/Library/Application Support/bgrm/models` (app) |
| Windows | `models\` next to `bgrm.exe` | the same folder (installer) or `%LOCALAPPDATA%\bgrm\models` (app) |
| Android | inside the APK | not offered |

Every download is checked against its SHA-256 before it is used.

## Licences

The app is MIT licensed. BEN2 and both BiRefNet models are MIT licensed. Gabarito, Figtree and DM Mono are under the SIL Open Font License. ONNX Runtime is MIT licensed.

---

## Türkçe

bgrm, fotoğrafın arka planını kendi bilgisayarınızda ya da telefonunuzda siler; hiçbir şey yüklenmez. Son sürümü [Releases](https://github.com/Ege-BULUT/bgrm-app/releases/latest) sayfasından indirebilirsiniz.

Bilgisayarda uygulamayla yalnızca Hızlı model (BEN2, 219 MB) gelir. Kurulumdaki **Hassas modeli de indir** kutusu varsayılan olarak kapalıdır. Kutuyu işaretlemezseniz uygulama ilk açılışta Hassas modeli (BiRefNet, 490 MB) önerir. İndirme arka planda sürer, hızı ve kalan süreyi gösterir, gizlenebilir ya da iptal edilebilir. İki model de grafik işlemci olmadan yaklaşık 9 GB bellek ister; bu yüzden Android uygulamasında tek model vardır: 512 × 512'de eğitilmiş BiRefNet (yaklaşık 2.5 GB).

Kurulum dosyaları henüz ücretli bir geliştirici sertifikasıyla imzalı değildir. macOS'ta Sistem Ayarları › Gizlilik ve Güvenlik › Yine de Aç, Windows'ta Ek bilgi › Yine de çalıştır, Android'de bilinmeyen uygulamalara izin verin.
