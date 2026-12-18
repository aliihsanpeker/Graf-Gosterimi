# Graf Gösterimi — İnteraktif Demolar

Bu depoda, kurulum gerektirmeyen **iki ayrı tek dosyalık** interaktif demo var:

| Demo | Dosya | Konu |
|------|-------|------|
| 1 | [`index.html`](index.html) | Komşuluk matrisi **vs** kenar listesi — aynı bağlantı bilgisi, iki temsil |
| 2 | [`join-vs-graph.html`](join-vs-graph.html) | "k adımda kime ulaşırım?" — SQL join patlaması **vs** graf BFS verimliliği |

Her ikisi de saf vanilla HTML/CSS/JS'tir, aynı "Graph Analytics" temasını paylaşır
ve dosyaya çift tıklanıp tarayıcıda açılır. Demo 2'nin üstündeki bağlantıdan
Demo 1'e geri dönülebilir.

---

## Demo 1 — Komşuluk Matrisi vs Kenar Listesi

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

### Teknik

- Saf **HTML + CSS + JavaScript** (vanilla), tek dosya: `index.html`.
- Graf **SVG** ile çizilir; çerçeve/bağımlılık yoktur.
- `file://` olarak çalışır; GitHub Pages ile de yayınlanabilir (depo kökündeki
  `index.html` otomatik servis edilir).

---

## Demo 2 — SQL Join Patlaması vs Graf BFS

Demo 1'in devamı, ama **farklı bir konu:** aynı küçük ağ üzerinde
*"başlangıç düğümünden k adımda kimlere ulaşılır?"* sorusunu **üç yöntemle**
canlı simüle edip karşılaştırır. Burada vurgu temsil değil, **verimlilik**:

1. **Düz SQL (join):** Her adımda tüm yolları bir adım uzatır, aynı kişiye giden
   farklı yolları **ayrı ayrı** sayar (tekrar kontrolü yok) → yol sayısı patlar.
2. **Tekrarı ayıklayan SQL:** Aynı join'i yapar ama her adım sonunda ulaşılanları
   **DISTINCT**'ler → kişi başına 1 kez; toplam düğüm sayısını asla geçmez.
3. **Graf (BFS):** Bir **ziyaret edildi** kümesi tutar; bir düğüm bir kez
   ziyaret edildiyse tekrar işlenmez. Yöntem 2 ile aynı sonuca ulaşır.

"Bir adım ilerlet" ile (en fazla 5 adım) üç sayaç yan yana büyür; animasyonlu
çubuk grafik düz SQL'in diğerlerini nasıl gölgede bıraktığını gösterir. Bir yan
panelde düz SQL'in o adımda ürettiği yollar listelenir ve **aynı kişiye birden
çok yoldan ulaşıldığı** somut olarak görülür.

> Küçük ölçekte görülen bu fark, gerçek Higgs/Pokec verisinde devasa boyutlara
> çıkar: 5 adımda düz SQL ≈ 927 milyon yol üretirken yalnızca ≈ 1,1 milyon farklı
> kişiye ulaşılır.

Açmak için `join-vs-graph.html` dosyasına çift tıklamak yeterli (kurulum yok).
