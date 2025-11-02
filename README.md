# Asya Mutfağı Menü Filtreleme Uygulaması

Bu proje, temel web teknolojileri olan **Vanilla JavaScript (Saf JS), HTML ve CSS** kullanılarak geliştirilmiş dinamik bir restoran menüsü filtreleme uygulamasıdır. Kullanıcıların farklı kategorilerdeki (Kore, Japonya, Çin vb.) yemekleri kolayca filtrelemesine olanak tanır.

## Uygulamanın Ufak Bir Önizlemesi

![Web sitesinin önizlemesi](/img/preview.jpg)

---

## İçindekiler

- [Genel Bakış](#genel-bakış)
- [Özellikler](#özellikler)
- [Kullanılan Teknolojiler](#kullanılan-teknolojiler)
- [Çalışma Mantığı / Kod Yapısı](#çalışma-mantığı--kod-yapısı)
- [İletişim](#iletişim)

---

## Genel Bakış

Proje, menü verilerini JavaScript dizisi (`menu`) içinde tutar ve sayfa yüklendiğinde bu verileri kullanarak dinamik olarak filtreleme düğmelerini ve menü öğelerini oluşturur. Kullanıcı bir kategori düğmesine tıkladığında, yalnızca o kategoriye ait yemekler gösterilir. Uygulama, stil için **Bootstrap** ve özel CSS kullanır.

## Özellikler

- **Dinamik Menü Oluşturma:** Menü öğeleri, JavaScript'teki veri kaynağından okunarak otomatik olarak HTML'e dönüştürülür ve sayfaya eklenir.
- **Kategori Filtreleme:** Veri kaynağındaki benzersiz kategoriler (`Korea`, `Japan`, `China`) için dinamik olarak filtreleme düğmeleri oluşturulur.
- **Tek Tıkla Filtreleme:** Kullanıcı "All" (Tümü) veya belirli bir kategori düğmesine tıkladığında menü anında güncellenir.
- **Modern Tasarım:** Bootstrap ve özel `style.css` kullanılarak estetik ve okunaklı bir menü düzeni sağlanmıştır.
- **Saf JavaScript:** Herhangi bir kütüphane veya framework bağımlılığı olmadan, temel DOM manipülasyonları kullanılarak işlevsellik sağlanmıştır.

## Kullanılan Teknolojiler

- **HTML5:** Uygulamanın yapısal iskeleti.
- **Vanilla JavaScript (ES6+):** Menü verilerini işleme, filtreleme mantığı ve DOM manipülasyonu için.
- **CSS3:** Özel stiller ve görsel düzenlemeler için.
- **Bootstrap 5 (CDN):** Temel düzen, düğme ve genel stil için.

## Çalışma Mantığı / Kod Yapısı

1.  **`index.html`:** Sayfanın yapısını, başlığını ve menü öğelerinin yerleştirileceği ana konteynerleri (`section-center`) tanımlar. Ayrıca Bootstrap ve iki adet JavaScript dosyasını (`app.js` ve varsayılan olarak `menu.js` - menü verilerinin olduğu dosya) bağlar.
2.  **`style.css`:** Sayfanın arka planı, başlık fontları (`Great Vibes`, `Zilla Slab`) ve menü kartlarının (görsel boyutu, başlık stili) özel görünümünü ayarlar.
3.  **`app.js`:**
    - **Menü Verileri (`menu`):** Yemeklerin başlık, fiyat, kategori, görsel URL ve açıklama bilgilerini tutar.
    - **`showMenuItems(menuItems)` Fonksiyonu:** Verilen menü dizisini döngüye sokarak her bir yemek için HTML şablonu oluşturur ve `section-center` elementine ekler.
    - **`showMenuBtns()` Fonksiyonu:** Menü verisindeki benzersiz kategorileri bularak bunlar için filtre düğmelerini dinamik olarak oluşturur.
    - **Olay Dinleyicileri (Event Listeners):** Oluşturulan filtre düğmelerine tıklama olaylarını bağlayarak, tıklanan kategoriye göre menü öğelerini filtreler ve `showMenuItems` fonksiyonunu çağırır.

## İletişim

Can BOZ - [LinkedIn](https://www.linkedin.com/in/emrecanboz)
