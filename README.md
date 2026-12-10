# 📊 Scientific Research Output in Europe (2026) / Avrupa'da Bilimsel Araştırma Çıktısı (2026)

[English](#english) | [Türkçe](#türkçe)

---

## English

A thematic cartography and spatial data visualization series analyzing **2026 scientific research output across European countries** using OpenAlex scholarly metadata and QGIS.

### 🗺️ Maps Overview

#### 1. Total Scientific Publications (2026)
Absolute volume of scholarly works published in 2026 by country.

![Total Publications in Europe 2026](maps/EN/1_Total_Publications_EN.png)

#### 2. Publications per 1 Million Inhabitants (2026)
Population-normalized scientific output highlighting research intensity across smaller and larger nations.

![Per Capita Publications in Europe 2026](maps/EN/2_Per_Capita_1M_EN.png)

#### 3. Year-over-Year Publication Growth (2025 vs. 2026)
Annual percentage change in research output compared to the previous year.

![Annual Change in Europe 2026](maps/EN/3_Annual_Change_EN.png)

### 📁 Repository Structure

```text
europe-scientific-output-2026/
├── data/
│   ├── europe_scientific_output_2026.csv   # Processed OpenAlex metrics & population figures
│   └── ne_50m_admin_0_countries.zip        # Natural Earth 1:50m country boundaries
├── maps/
│   ├── EN/                                 # English exports (PNG, PDF, and combined atlas)
│   └── TR/                                 # Turkish exports (PNG, PDF, and combined atlas)
├── qgis/
│   ├── europe_scientific_output.qgz        # Self-contained QGIS project file
│   └── europe_print_layout.qpt             # Cartographic print layout template
├── LICENSE                                 # MIT License
└── README.md
```

### 🛠️ Data Sources & Methodology

* **Bibliometric Data:** Publication counts (2025–2026) retrieved via the [OpenAlex](https://openalex.org/) API (snapshot date: December 9, 2026).
* **Administrative Boundaries:** [Natural Earth](https://www.naturalearthdata.com/) — [1:50m Admin 0 – Countries](https://www.naturalearthdata.com/downloads/50m-cultural-vectors/) (`ne_50m_admin_0_countries`).
* **Population Data:** Country population figures used for per-capita normalization (1M inhabitants).
* **Coordinate Reference System:** ETRS89-extended / LAEA Europe (**EPSG:3035**) for equal-area cartographic representation across Europe.
* **GIS Software:** [QGIS](https://qgis.org/) (the `.qgz` file in `qgis/` is linked via relative paths to `data/`, allowing direct offline opening).

---

## Türkçe

OpenAlex akademik yayın verileri ve QGIS kullanılarak **Avrupa ülkelerinin 2026 yılı bilimsel araştırma çıktısını** inceleyen tematik kartografya ve mekansal veri görselleştirme serisi.

### 🗺️ Haritalara Genel Bakış

#### 1. Toplam Bilimsel Yayın Sayısı (2026)
Ülkelere göre 2026 yılında yayımlanan toplam akademik çalışma miktarı.

![Avrupa Toplam Bilimsel Yayın 2026](maps/TR/1_Toplam_Makale_TR.png)

#### 2. 1 Milyon Kişi Başına Düşen Yayın Sayısı (2026)
Nüfusa göre normalize edilmiş bilimsel çıktı; küçük ve büyük nüfuslu ülkeler arasındaki araştırma yoğunluğunu ortaya koyar.

![Avrupa Kişi Başı Bilimsel Yayın 2026](maps/TR/2_Kisi_Basi_1M_TR.png)

#### 3. Yıllık Yayın Değişimi (2025 – 2026)
Bir önceki yıla kıyasla bilimsel yayın üretimindeki yıllık yüzdelik değişim oranı.

![Avrupa Yıllık Bilimsel Yayın Değişimi 2026](maps/TR/3_Yillik_Degisim_TR.png)

### 📁 Depo Yapısı

```text
europe-scientific-output-2026/
├── data/
│   ├── europe_scientific_output_2026.csv   # İşlenmiş OpenAlex verileri ve nüfus değerleri
│   └── ne_50m_admin_0_countries.zip        # Natural Earth 1:50m ülke sınırları
├── maps/
│   ├── EN/                                 # İngilizce çıktılar (PNG, PDF ve birleştirilmiş atlas)
│   └── TR/                                 # Türkçe çıktılar (PNG, PDF ve birleştirilmiş atlas)
├── qgis/
│   ├── europe_scientific_output.qgz        # Bağımsız çalışabilen QGIS proje dosyası
│   └── europe_print_layout.qpt             # Kartografik baskı düzeni şablonu
├── LICENSE                                 # MIT Lisansı
└── README.md
```

### 🛠️ Veri Kaynakları ve Metodoloji

* **Bibliyometrik Veri:** 2025–2026 yayın sayıları [OpenAlex](https://openalex.org/) API üzerinden alınmıştır (veri çekim tarihi: 9 Aralık 2026).
* **İdari Sınırlar:** [Natural Earth](https://www.naturalearthdata.com/) — [1:50m Admin 0 – Countries](https://www.naturalearthdata.com/downloads/50m-cultural-vectors/) (`ne_50m_admin_0_countries`).
* **Nüfus Verisi:** 1 milyon kişi başına düşen yayın oranını hesaplamak için kullanılan ülke nüfus verileri.
* **Koordinat Referans Sistemi:** Avrupa genelinde eşit alanlı (equal-area) kartografik gösterim için ETRS89-extended / LAEA Europe (**EPSG:3035**).
* **CBS Yazılımı:** [QGIS](https://qgis.org/) (`qgis/` klasöründeki `.qgz` dosyası `data/` klasörüne göreceli yollarla bağlıdır; doğrudan çevrimdışı olarak açılabilir).

---

## Author / Yazar

**Uygar Aral** — Geomatics Engineering Student, Kocaeli University / Harita Mühendisliği Öğrencisi, Kocaeli Üniversitesi  

* **Portfolio:** [uygararal.github.io](https://uygararal.github.io)
* **Email:** [uygar.aral@proton.me](mailto:uygar.aral@proton.me)
* **Bluesky:** [@uygararal.bsky.social](https://bsky.app/profile/uygararal.bsky.social)
* **Reddit:** [u/Separate_Working5961](https://www.reddit.com/user/Separate_Working5961/)
* **Lemmy:** [@General_Kenobi@lemmy.world](https://lemmy.world/u/General_Kenobi)
