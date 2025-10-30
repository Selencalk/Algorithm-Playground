# Algorithm Playground 🎮

Bu proje, çeşitli algoritma örneklerini içeren interaktif bir Python uygulamasıdır. Konsol menüsü üzerinden farklı algoritmaları test edebilir ve çalıştırabilirsiniz.

## 📋 İçerik

Proje aşağıdaki algoritmaları içermektedir:

1. **K'ıncı En Küçük Elemanı Bulma** - Bir listede k'ıncı en küçük elemanı bulur
2. **En Yakın Çifti Bulma** - Toplamı hedef sayıya en yakın olan çifti bulur
3. **Tekrar Eden Elemanları Bulma** - Bir listedeki tekrar eden elemanları tespit eder
4. **Matris Çarpımı** - İki matrisi çarpar
5. **Kelime Frekansı** - Bir metin dosyasındaki kelimelerin frekansını hesaplar
6. **En Küçük Değeri Bulma** - Recursive yöntemle listede en küçük değeri bulur
7. **Karekök Fonksiyonu** - Newton-Raphson yöntemiyle karekök hesaplar (recursive)
8. **En Büyük Ortak Bölen** - Euclidean algoritması ile EBOB bulur (recursive)
9. **Asal Sayı Kontrolü** - Bir sayının asal olup olmadığını kontrol eder (recursive)
10. **Fibonacci Hesabı** - Tail recursion ile optimize edilmiş Fibonacci sayısı hesaplar

## 🚀 Kurulum

### Gereksinimler

- Python 3.x
- `console-menu` kütüphanesi

### Kütüphane Kurulumu

```bash
pip install console-menu
```

## 💻 Kullanım

Programı çalıştırmak için:

```bash
python main.py
```

Program başladığında interaktif bir menü görünecektir. Ok tuşlarıyla istediğiniz algoritmayı seçip Enter tuşuna basarak çalıştırabilirsiniz.

### Örnek Kullanım

#### K'ıncı En Küçük Eleman
```
k değerini giriniz: 3
Listeyi boşluklarla ayırarak giriniz: 7 10 4 3 20 15
3. en küçük eleman: 7
```

#### En Yakın Çift
```
Hedef sayıyı giriniz: 16
Listeyi boşluklarla ayırarak giriniz: 10 22 28 29 30 40
En yakın çift: (10, 22)
```

#### Fibonacci
```
Fibonacci sayısının sırasını giriniz: 10
10. Fibonacci sayısı: 34
```

## 🔍 Algoritma Detayları

### Recursive (Özyinelemeli) Algoritmalar

Projede birçok algoritma recursive yöntemle uygulanmıştır:

- **En Küçük Değer**: Liste elemanları üzerinde recursive arama
- **Karekök**: Newton-Raphson iterasyonu ile recursive yaklaşım
- **EBOB**: Euclidean algoritmasının recursive implementasyonu
- **Asal Kontrolü**: Recursive bölen kontrolü
- **Fibonacci**: Tail recursion optimizasyonu ile verimli hesaplama

### Optimizasyonlar

- Fibonacci fonksiyonu tail recursion kullanarak optimize edilmiştir
- Karekök hesaplama Newton-Raphson yöntemi ile hızlı yakınsama sağlar
- Sıralama gerektiren algoritmalar Python'ın built-in `sort()` metodunu kullanır

## 📁 Proje Yapısı

```
Algorithm Playground/
│
├── main.py          # Ana program dosyası
└── README.md        # Bu dosya
```

## 🛠️ Geliştirme

Yeni algoritmalar eklemek için:

1. İlgili fonksiyonu yazın
2. `ana_menu()` fonksiyonundaki menü listesine ekleyin
3. İlgili `elif` bloğunu ekleyerek kullanıcı girişlerini alın ve sonucu yazdırın

## 📝 Notlar

- Matris çarpımı işleminde matrisler Python liste formatında girilmelidir (örn: `[[1,2],[3,4]]`)
- Kelime frekansı fonksiyonu için dosya yolu tam yol olarak verilebilir
- Recursive fonksiyonlar çok büyük değerler için stack overflow hatası verebilir

## 🤝 Katkıda Bulunma

Bu proje bir algoritma öğrenme alanıdır. Yeni algoritma örnekleri eklemek veya mevcut olanları geliştirmek için katkıda bulunabilirsiniz.

## 📄 Lisans

Bu proje eğitim amaçlı geliştirilmiştir.

---

**İyi Kodlamalar! 🚀**

