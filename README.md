# Graf: Komşuluk Matrisi vs Kenar Listesi

Bir grafın **aynı bağlantı bilgisini** iki farklı şekilde tutabildiğini canlı
gösteren interaktif tek dosyalık demo:

- **Komşuluk matrisi** — her olası düğüm çifti için 0/1
- **Kenar listesi** — sadece gerçekten var olan bağlantılar

Bir bağlantı eklediğinde/sildiğinde **graf görünümü, komşuluk matrisi ve kenar
listesi aynı anda** güncellenir; değişen hücre/satır kısa bir pulse animasyonuyla
vurgulanır. Üstteki şerit düğüm sayısını, kenar sayısını ve **yoğunluğu**
(`density = E / (n × (n−1))`) anlık hesaplar.

## Nasıl açılır?

Kurulum **gerekmez**. `index.html` dosyasına **çift tıkla** — tarayıcıda
(örn. Chrome, Edge, Firefox) doğrudan açılır. İnternet bağlantısı da gerekmez;
harici kütüphane/CDN kullanılmaz.

## Kullanım

- **Düğüm ekle:** Bir ad yazıp "Düğüm ekle" de — matris otomatik büyür.
- **Bağlantı ekle:** İki açılır listeden "Kimden → Kime" seç ve "Bağlantı ekle".
  Alternatif olarak grafikte önce kaynak düğüme, sonra hedef düğüme tıkla.
- **Bağlantı sil:** Üstteki "Bağlantı sil" ile, ya da kenar listesindeki ✕ ile.
- **Sıfırla:** Başlangıçtaki 7 düğümlü örnek sosyal ağa döner.

> Yönlü graf: `A → B` ile `B → A` farklı bağlantılardır (matriste farklı hücreler).

## Teknik

- Saf **HTML + CSS + JavaScript** (vanilla), tek dosya: `index.html`.
- Graf **SVG** ile çizilir; çerçeve/bağımlılık yoktur.
- `file://` olarak çalışır; GitHub Pages ile de yayınlanabilir (depo kökündeki
  `index.html` otomatik servis edilir).
