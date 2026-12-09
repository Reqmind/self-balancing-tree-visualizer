# 🌲 Tree Visualizer: Self-Balancing Trees

**AVL**, **Red-Black** ve **B-Tree** veri yapılarını adım adım, animasyonlu olarak gösteren interaktif bir web uygulaması.
Ekleme, silme, arama, rotasyon ve dolaşma (traversal) işlemlerini canlı izleyebilir, her adımda ilgili pseudo-code satırını görebilir ve yapay zekâ asistanına ağaçla ilgili soru sorabilirsiniz.

![HTML](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![D3.js](https://img.shields.io/badge/D3.js-v7-F9A03C?logo=d3dotjs&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-AI-8E75B2?logo=googlegemini&logoColor=white)

---

## ✨ Özellikler

### 🌳 Desteklenen ağaçlar
| Ağaç | Açıklama |
|------|----------|
| **AVL Tree** | Denge faktörü (balance factor) ile kendini dengeleyen ikili arama ağacı. LL, RR, LR ve RL rotasyonları görselleştirilir. |
| **Red-Black Tree** | Renk kuralları ve rotasyonlarla dengelenen ikili arama ağacı. Renk değiştirme (recolor) ve rotasyon adımları gösterilir. |
| **B-Tree** | Minimum derecesi `t = 2` olan çok yollu arama ağacı. Düğüm bölünmesi (split) ve birleştirme (merge) adımları gösterilir. |

### ⚙️ İşlemler
- **Insert / Delete / Search:** Her işlem adımlara bölünür ve sırayla canlandırılır.
- **Hızlı ekleme:** `Balanced`, `Ascending` (dengesiz girdi ile rotasyonları görmek için), `Random ×8` ve `Clear`.
- **AVL rotasyon demosu:** LL, RR, LR ve RL rotasyonlarını tek tıkla uygulayın.
- **Traversal:** Inorder, Preorder, Postorder ve Level-order dolaşmaları animasyonlu olarak gösterilir.

### ⏯️ Adım adım oynatma
- İleri ve geri adım, oynat ve duraklat.
- Ayarlanabilir animasyon hızı (0.15 s ile 2 s arası).
- Her adımda tuval üzerinde açıklama kutusu ve işlem günlüğü (log).

### 📚 Öğretici paneller (sağ panel)
| Panel | İçerik |
|-------|--------|
| 📋 **Pseudo Code** | Seçili ağacın algoritması. Çalışan adıma karşılık gelen satırlar vurgulanır. |
| 📊 **Big O** | Her ağaç için zaman ve alan karmaşıklığı tablosu. |
| 💬 **Sohbet** | Gemini destekli yapay zekâ asistanı. Ağacın güncel durumunu (düğüm sayısı, yükseklik, inorder dizisi) bilerek Türkçe yanıt verir. |
| 🕰️ **History** | Ağacın anlık görüntülerini (snapshot) kaydedin ve geri yükleyin. Her işlemden sonra otomatik kayıt alınır, son 20 kayıt saklanır. |

### 🎨 Arayüz
- Karanlık ve aydınlık tema (tercih `localStorage` içinde saklanır).
- Metrikler: düğüm sayısı, yükseklik, rotasyon sayısı ve işlem sayısı.
- Renk açıklaması: yeni düğüm, rotasyondaki düğüm, arama yolu ve bulunan düğüm.
- Hızlı ekleme ve geçmişten geri yükleme sonrası ağaç ekrana otomatik olarak sığdırılır.

---

## 🚀 Kurulum ve çalıştırma

Proje saf HTML, CSS ve JavaScript ile yazılmıştır. Derleme adımı veya paket kurulumu gerekmez. D3.js CDN üzerinden yüklenir.

### 1. Depoyu klonlayın

```bash
git clone https://github.com/Reqmind/self-balancing-tree-visualizer.git
```

```bash
cd self-balancing-tree-visualizer/self-balancing-tree-visualiser
```

### 2. `config.js` dosyasını oluşturun

Yapay zekâ asistanı Google Gemini API'sini kullanır. API anahtarı `config.js` dosyasında tutulur ve bu dosya `.gitignore` ile depo dışında bırakılmıştır. `tree.html` ile aynı klasörde şu içerikle bir `config.js` oluşturun:

```js
const CONFIG = {
  GEMINI_API_KEY: 'BURAYA_API_ANAHTARINIZI_YAZIN'
};
```

Ücretsiz bir anahtarı [Google AI Studio](https://aistudio.google.com/app/apikey) üzerinden alabilirsiniz.

> ⚠️ `config.js` dosyası olmadan uygulama açılmaz, çünkü `tree.js` başlarken `CONFIG` nesnesini okur. Sohbet özelliğini kullanmayacaksanız anahtar alanını boş bırakabilirsiniz (`GEMINI_API_KEY: ''`).

### 3. Uygulamayı açın

Projeyi yerel bir sunucuyla açmanız önerilir:

- **VS Code:** [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) eklentisiyle `tree.html` dosyasını açın (proje ayarlarında port `5501` olarak tanımlıdır).
- **Python:**

  ```bash
  python3 -m http.server 5501
  ```

  Ardından tarayıcıda `http://localhost:5501/tree.html` adresine gidin.

---

## ⌨️ Klavye kısayolları

| Tuş | İşlev |
|-----|-------|
| `Enter` (değer kutusunda) | Değeri ekle |
| `→` | Sonraki adım |
| `←` | Önceki adım |
| `Space` | Oynat / Duraklat |
| `Enter` (sohbet kutusunda) | Mesaj gönder (`Shift + Enter` yeni satır ekler) |

---

## 📁 Proje yapısı

```
self-balancing-tree-visualizer/
└── self-balancing-tree-visualiser/
    ├── tree.html     # Arayüz iskeleti: header, kenar çubuğu, tuval ve sağ paneller
    ├── tree.css      # Temalar (dark/light), düzen ve animasyon stilleri
    ├── tree.js       # Ağaç sınıfları, D3 çizimi, adım motoru, paneller, Gemini entegrasyonu
    ├── config.js     # (git dışında) Gemini API anahtarı
    └── .gitignore
```

### `tree.js` içindeki ana parçalar
- `AVLTree`, `RBTree`, `BTree`: her işlemde görselleştirme için bir adım listesi (`_steps`) üreten ağaç sınıfları.
- `render()`: ağacı D3.js ile SVG üzerine çizer ve adımlara göre düğümleri vurgular.
- `queueSteps()`, `stepForward()`, `stepBack()`, `togglePlay()`: adım adım oynatma motoru.
- `renderPseudoCode()`, `renderBigO()`: öğretici panelleri doldurur.
- `sendChatMessage()`: ağacın güncel durumunu bağlam olarak ekleyip Gemini API'sine istek gönderir.
- `saveSnapshot()`, `restoreSnapshot()`: `localStorage` tabanlı geçmiş sistemi.

---

## 🔒 Güvenlik notu

API anahtarı tarayıcı tarafında kullanıldığı için sayfayı açan herkes tarafından görülebilir. Bu yapı yerel kullanım ve demo için uygundur. Uygulamayı herkese açık olarak yayınlayacaksanız Gemini isteklerini küçük bir backend veya proxy üzerinden yapın ya da anahtarınıza Google Cloud konsolundan alan adı ve kota kısıtlaması ekleyin.

---

## 🛣️ Geliştirme fikirleri
- B-Tree için derecenin (`t`) arayüzden seçilebilmesi
- Splay Tree, Treap gibi yeni ağaç türleri
- Ağacı PNG veya SVG olarak dışa aktarma
- Arayüz için dil seçeneği (TR / EN)

---

## 🤝 Katkı

Katkılarınızı bekliyoruz. Bir *issue* açabilir veya *pull request* gönderebilirsiniz:

1. Depoyu fork'layın.
2. Yeni bir dal oluşturun: `git checkout -b ozellik/yeni-ozellik`
3. Değişikliklerinizi commit'leyin: `git commit -m "Yeni özellik eklendi"`
4. Dalınızı push'layın: `git push origin ozellik/yeni-ozellik`
5. Bir Pull Request açın.
