# CSS Card Component

Bu proje, saf HTML ve CSS kullanılarak oluşturulmuş bir **kart (card) bileşenini** içermektedir. Kart, içerik görüntüleme ve "Devamını Oku / Daha Az Göster" toggle butonları ile etkileşim sağlar.

---

## Özellikler

- **Responsive ve Dinamik Boyut:**  
  Kart `height: auto` ve `min-height: 100px` ile içerik uzunluğuna göre otomatik boyutlanır.

- **Hover Efekti:**  
  Kart üzerine gelindiğinde `border-radius` ve `box-shadow` ile görsel bir animasyon uygulanır.

- **Toggle İçerik Gösterimi:**  
  - Checkbox ve label kullanılarak **saf CSS ile** içerik açma / kapama yapılır.  
  - `-webkit-line-clamp` kullanılarak başlangıçta text satır sayısı sınırlandırılır.  
  - Buton üzerindeki yazı (Devamını Oku / Daha Az Göster) toggle ile değişir.

- **Buton Konumlandırması:**  
  Buton `position: absolute; bottom: 10px; right: 10px;` ile kartın sağ-alt köşesinde sabitlenmiştir.  
  Bu sayede içerik uzasa bile buton kartın alt kısmında kalır.

---

## Kullanılan Teknolojiler

- **HTML5**
  - Semantik elementler: `<section>`, `<h3>`, `<p>`, `<label>`  
  - Checkbox ile toggle mantığı  

- **CSS3**
  - Flexbox (`display: flex; flex-direction: column`)  
  - `-webkit-line-clamp` ile satır sınırlaması  
  - Hover efektleri (`transition`, `box-shadow`, `border-radius`)  
  - Absolute konumlandırma (`position: absolute; bottom/right`)  
  - Pseudo-class selectorlar: `:hover`, `:checked`  

- **No JavaScript**
  - Tüm etkileşimler saf CSS ile sağlanmıştır.

---

## Kullanım

1. HTML ve CSS dosyalarını projeye ekleyin (`card5.css`).  
2. Kartın içeriğini `<h3>` ve `<p>` ile doldurun.  
3. Toggle buton için `<input type="checkbox">` ve `<label>` kullanın.  

---

## Görsel Özet

- Başlangıçta sadece bir satır gösterilir.  
- "Devamını Oku" butonuna basıldığında tüm içerik görünür.  
- Buton alt sağda sabittir ve toggle durumuna göre yazı değişir.

---

## Notlar

- Firefox desteği için `line-clamp` özelliği sınırlıdır, gerekirse `max-height + overflow: hidden` alternatifi kullanılabilir.  
- Kart renkleri ve boyutları CSS üzerinden kolayca değiştirilebilir.