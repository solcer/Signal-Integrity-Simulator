# Signal Integrity Simulator

An interactive 3D simulator that shows what happens when a fast voltage edge travels along a PCB trace: how it propagates, reflects, rings, and how termination tames it. It runs entirely in the browser, in **English and Turkish**.

**Live page:** https://solcer.github.io/Signal-Integrity-Simulator/ · [Türkçe açıklama](#türkçe)

![Signal Integrity Simulator](docs/screenshot.png)

## What you can do

- Watch the edge move along a trace inside a real-looking PCB. Denser particles mean higher voltage, faster particles mean higher current.
- Compare terminations: none, series, parallel, Thevenin, AC (RC) and short circuit.
- Change rise time, trace length, dielectric constant, line impedance, driver resistance and termination values.
- Measure delay, rise time and ringing on an oscilloscope with two draggable cursors, and drag a probe along the trace.
- Read the calculation behind each moment, written out with your own numbers.

## Running it

Download `index.html` and open it in a browser. The 3D library and the font are inside the file, so it works offline.

Use the EN / TR switch at the top right to change language. The choice is remembered. To open a given language directly, add `#en` or `#tr` to the address.

To embed it in another page:

```html
<iframe src="https://solcer.github.io/Signal-Integrity-Simulator/#en" width="100%" height="900" style="border:0" title="Signal Integrity Simulator"></iframe>
```

## The model

Lossless line, 1 V step, ideal parts. Reference results for a 15 cm trace, εr 4, 50 Ω line, 20 Ω driver and 1 ns edge:

| Termination | Result |
|---|---|
| Open end | 1.43 V peak, 43% overshoot, 1.00 ns delay, 4.00 ns ringing period |
| Series 30 Ω | 1.00 V peak, no overshoot |
| Parallel 50 Ω | 0.71 V, 14.3 mA steady current |
| Thevenin 100/100 Ω | 0.86 V high, 0.14 V idle |

Electron drift and particle counts are exaggerated for illustration. The page lists all simplifications. It does not model line loss, crosstalk or real driver behaviour, so use it to build intuition, not to sign off a design.

## Files

| File | Contents |
|---|---|
| `index.html` | The complete simulator in one file, works offline |
| `src/index.html` | The same page without the embedded library and font, easier to read and edit |

Third-party parts: [three.js](https://threejs.org) 0.147.0 (MIT) and the [Saira](https://fonts.google.com/specimen/Saira) typeface (SIL Open Font License 1.1).

---

## Türkçe

Hızlı bir gerilim kenarının PCB hattında nasıl ilerlediğini, yansıdığını, çınladığını ve sonlandırmanın bunu nasıl önlediğini gösteren etkileşimli 3B simülatör. Tamamen tarayıcıda çalışır, arayüzü **İngilizce ve Türkçedir**.

**Türkçe aç:** https://solcer.github.io/Signal-Integrity-Simulator/#tr

### Neler yapabilirsiniz

- Kenarın, gerçek görünümlü bir PCB'nin içindeki hatta ilerleyişini izleyin. Sıklaşan tanecikler gerilimin, hızlanan tanecikler akımın arttığını gösterir.
- Sonlandırmaları karşılaştırın: yok, seri, paralel, Thevenin, AC (RC) ve kısa devre.
- Yükselme süresini, hat boyunu, yalıtkan sabitini, hat empedansını, sürücü direncini ve sonlandırma değerlerini değiştirin.
- Osiloskopta iki imleçle gecikmeyi, yükselme süresini ve çınlamayı ölçün, probu hat boyunca sürükleyin.
- O an geçerli hesabı, girdiğiniz sayılarla yazılmış olarak görün.

### Çalıştırma

`index.html` dosyasını indirip tarayıcıda açın. 3B kütüphanesi ve yazı tipi dosyanın içindedir, internet gerekmez. Dili sağ üstteki EN / TR düğmesinden değiştirebilirsiniz. Seçiminiz hatırlanır.

### Model

Kayıpsız hat, 1 V basamak, ideal parçalar. Elektron kayması ve tanecik sayıları anlatım için abartılmıştır. Basitleştirmelerin tamamı sayfada yazar. Hat kaybı, crosstalk ve gerçek sürücü davranışı modellenmez. Simülatör sezgi kazanmak içindir, tasarım onayı için kullanılmamalıdır.
