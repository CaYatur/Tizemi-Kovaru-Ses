# Tizemi & Kovaru: sesler

[English](README.en.md)

**[Tarayıcıda dene: bir cümle yaz, onlar söylesin](https://cayatur.github.io/Tizemi-Kovaru-Ses/?tr)**

Tizemi ve Kovaru'nun konuşan ve şarkı söyleyen sesleri. Hiçbir insanın kaydı ya da eğitilmiş bir model kullanılmadı: ses, gırtlak darbesi, formant süzgeçleri ve gürültüyle kodda sıfırdan üretilir.

- **Tizemi**: parlak ve çevik. Cümle sonunda küçük bir yukarı kırılma, sesin üstünde ince bir parıltı.
- **Kovaru**: alçak ve sakin. Hafif nefesli, altında kendi sesinin bir oktav pesi.

Her birinin adını söylediği üç notalık bir imzası var: `sesler/*/imza.wav`.

## Kullanım

`motor.mjs` tek dosyadır, bağımlılığı yoktur, tarayıcıda ve Node'da çalışır.

```js
import { writeFileSync } from 'node:fs';
import { konus, soyle, wav } from './motor.mjs';

writeFileSync('selam.wav', wav(konus('Merhaba, ben Tizemi!', 'tizemi', 'neseli')));
// şarkı: [hece, MIDI notası, vuruş]
writeFileSync('sarki.wav', wav(soyle([['ge', 57, 1], ['ce', 60, 1], ['bi', 59, 1], ['zim', 57, 2]], 'kovaru', 100)));
```

Tarzlar: `normal`, `neseli`, `sakin`, `coskulu`, `uzgun`, `fisilti`.

Karakterler: [Tizemi](https://cayatur.github.io/Tizemi/?tr), [Kovaru](https://cayatur.github.io/Kovaru/?tr). Bu seslerle tarayıcıda şarkı yapmak için: [Hece](https://cayatur.github.io/Hece/).

## Sınırlar

Yalnızca Türkçe okur. Kurallı ses üretimi olduğu için insan gibi değil, bir karakter gibi duyulur. Her söz ilk dinleyişte tam anlaşılmayabilir; uzun cümlelerde bu daha belirgindir. Ayarları yaparken anlaşılırlığı ölçmek için bir konuşma tanıma programı kullanıldı; ses üretiminde yer almaz.

## Dosyalar

- `motor.mjs`: ses motoru
- `sesler/`: hazır örnekler, metinleri `metadata.csv` içinde
- `index.html`: deneme sayfası (`npx serve .` ile yerelde açılır)

Sesler [Hugging Face](https://huggingface.co/CaYatur/Tizemi-Kovaru)'te de var.

## Lisans

Kod: MIT. Sesler ve ses ayarları: CC BY 4.0, "Tizemi & Kovaru, Çağan Turgut". Çizimler: CC BY 4.0. Geist yazı tipi: [OFL](assets/OFL-Geist.txt). Ayrıntı: [LICENSE.md](LICENSE.md).
