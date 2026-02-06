# Law of Large Numbers Simulation

This project demonstrates the **Law of Large Numbers**, a fundamental theorem in probability theory stating that as the number of trials increases, the sample mean converges to the expected value.
Using Python, randomly generated samples are analyzed to observe how averages stabilize over time. The project includes simulations, statistical analysis, and visualizations that clearly illustrate this convergence behavior.

---

## Key Objectives
- Simulate random sampling processes  
- Observe the convergence of sample means  
- Visualize statistical behavior with plots  
- Provide an intuitive understanding of probabilistic principles

## Technologies
- Python  
- NumPy  
- Matplotlib  
- Jupyter Notebook
--- 

# Turkish Description

## Proje Motivasyonu
Bu proje, Büyük Sayılar Yasası’nı (Law of Large Numbers) üstel dağılım kullanarak sayısal simülasyonlar aracılığıyla incelemektedir. Temel amaç, örneklem büyüklüğü arttıkça örnek ortalamasının beklenen değere yakınsadığını deneysel olarak göstermektir.
Tüm deneylerde **Exponential(λ = 1)** dağılımı kullanılmıştır. Bu dağılım asimetrik ve uzun sağ kuyruğa sahiptir; dolayısıyla küçük örneklemlerdeki varyasyonlar daha belirgin hale gelir. Beklenen değerin analitik olarak bilinmesi (**E[X] = 1**) simülasyon sonuçlarının doğrudan teorik değerle karşılaştırılmasını mümkün kılar.
İstatistiksel çıkarımın temel sorularından biri, güvenilir bir tahmin elde etmek için gerekli örneklem büyüklüğünün ne olduğudur. Bu çalışma, farklı örneklem boyutlarında örnek ortalamasının davranışını sistematik olarak inceleyerek bu soruya nicel bir çerçeve sunar.

Üstel dağılımın tercih edilme nedenleri:

- **Asimetri:** Uzun sağ kuyruk, küçük örneklemlerde ortaya çıkan oynaklığı görünür hale getirir.
- **Uygulama alanı:** Bekleme süreleri, olaylar arası geliş zamanları ve bozunma süreçleri gibi birçok gerçek dünya fenomenini modellemek için kullanılır.
- **Analitik açıklık:** Beklenen değer kapalı formda bilinmektedir (E[X] = 1/λ), bu da deneysel doğrulamayı kolaylaştırır.

---

## Teori

### Zayıf Büyük Sayılar Yasası
> Bağımsız ve özdeş dağılımlı (i.i.d.) X₁, X₂, …, Xₙ rastgele değişkenleri için, sonlu ortalama μ ile:
>
> X̄ₙ → μ  (n → ∞ iken)  (olasılıkta yakınsama)
Yani örnek ortalaması, örneklem büyüklüğü arttıkça olasılıkta beklenen değere yakınsar. Bu sonuç yalnızca simetrik veya normal dağılımlar için değil, sonlu ortalamaya sahip tüm dağılımlar için geçerlidir.



### Chebyshev Eşitsizliği

Yakınsamanın temel mekanizması Chebyshev eşitsizliği ile ifade edilir:
> P(|X̄ − μ| ≥ kσ/√n) ≤ 1/k²

Örneklem büyüklüğü arttıkça üst sınır küçülür; dolayısıyla örnek ortalamasının beklenen değerden büyük ölçüde sapma olasılığı azalır.



## Deneyler

### 1 — Küçük Örneklem Varyansı

**Soru:** Küçük bir örneklem (n = 5) ne kadar güvenilir bir tahmin üretir?

Deney 1000 kez tekrarlanmıştır. Her tekrar için Exponential(1) dağılımından 5 gözlem çekilmiş ve örnek ortalaması hesaplanmıştır. Ortalamaların histogramı geniş bir yayılım göstermekte olup yüksek varyansa işaret eder.

**Gözlem:** Küçük örneklemlerde rastlantısal dalgalanmalar tahmin üzerinde belirgin etkiye sahiptir.

![img.png](images/img.png)
---

### 2 — Yakınsama Davranışı

**Soru:** Örneklem büyüdükçe kümülatif ortalama nasıl değişir?

1000 gözlem üretilmiş ve her adımda kümülatif ortalama hesaplanmıştır. İlk gözlemlerde belirgin dalgalanmalar görülürken, örneklem büyüdükçe ortalama giderek stabilize olur ve teorik değere yaklaşır.

**Gözlem:** Artan veri miktarı, tahminin kararlılığını önemli ölçüde artırır.

![img_1.png](images/img_1.png)
---

### 3 — Varyansın Azalması

**Soru:** Örnek ortalamalarının yayılımı örneklem büyüklüğü ile nasıl ölçeklenir?

Her n ∈ {5, 20, 50, 200, 1000} için 1000 örnek ortalaması üretilmiş ve standart sapmalar hesaplanmıştır. Gözlenen azalışın σ/√n oranı ile uyumlu olduğu görülmüştür.

**Gözlem:** Tahmin belirsizliği örneklem büyüklüğünün karekökü ile ters orantılı olarak azalır.

![img_2.png](images/img_2.png)

---

### 4 — Aykırı Değerlerin Etkisi

**Soru:** Tekil ekstrem gözlemler örnek ortalamasını ne ölçüde etkiler?

n = 3 ve n = 1000 durumları karşılaştırıldığında, büyük örneklemlerin daha fazla aykırı değer içermesine rağmen ortalamanın teorik değere yakın kaldığı gözlemlenmiştir.

**Gözlem:** Örneklem büyüdükçe tekil gözlemlerin ortalama üzerindeki etkisi zayıflar.

![img_3.png](images/img_3.png)
---

### 5 — Chebyshev Sınırının Doğrulanması

**Soru:** Teorik olasılık sınırları deneysel olarak sağlanmakta mıdır?

k ∈ {1, 2, 3} ve n ∈ {5, 50, 500} için her konfigürasyonda 2000 tekrar yapılmış ve ihlal oranları hesaplanmıştır. Tüm durumlarda gözlenen oranların teorik n 1/k² üst sınırının altında kaldığı görülmüştür.

**Gözlem:** Simülasyon sonuçları teorik garanti ile tutarlıdır.

![img_4.png](images/img_4.png)
---

## Çıkarımlar

| Sonuç                                | Yorum                                                                 |
|--------------------------------------|-----------------------------------------------------------------------|
| **Küçük örneklemler yüksek varyans üretir**             | Tek bir tahmin genellikle güvenilir değildir.                         |
| **Örneklem büyüklüğü yapıyı ortaya çıkarır** | Rastlantısal dalgalanmalar azalır ve temel eğilim görünür hale gelir. |
| **Örnek ortalaması stabilize olur**            | Büyük Sayılar Yasası deneysel olarak gözlemlenir.                     |
| **Belirsizlik öngörülebilir şekilde azalır**               | Standart hata 1/√n oranında küçülür..                                 |


---









