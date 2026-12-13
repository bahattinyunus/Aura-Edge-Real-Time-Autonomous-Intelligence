# 🚀 AURA-EDGE: Kinetic Intelligence & Tactical Rocket-Drone Framework

![Banner](assets/banner.png)

![System](https://img.shields.io/badge/Architecture-Vertical%20Jet--VTOL-black)
![Speed](https://img.shields.io/badge/Vmax-350%2B%20km%2Fh-red)
![AI](https://img.shields.io/badge/AI-On--Device%20Inference-orange)
![Security](https://img.shields.io/badge/Security-Hardware--Level%20AES--256-blue)

> **"Faciendo nomen ponis."** (Yaparsan adini koyarsin.)
> 
> Aura-Edge; yüksek hizli, dikey gövdeli (Vertical Airframe), jet destekli VTOL ve tam otonom mühimmat platformlari için gelistirilmis **Heterojen Islem Mimarisi** tabanli bir isletim ve kontrol ekosistemidir. Geleneksel drone tasarimlarini bir kenara birakan, dikey silindirik gövdeye sahip bir "makine zekasi" projesidir.

---

## 🏗️ 1. Mimari Mükemmeliyet (Technical Stack)

Aura-Edge, sistem kaynaklarini en verimli sekilde kullanmak için **"Silicon-First"** (Önce Silikon) yaklasimini benimser.

* **Processor:** Xilinx Zynq UltraScale+ MPSoC (4x A53, 2x R5F, FPGA Fabric).
* **Safety Layer (Cortex-R5F):** Kritik uçus döngüleri için **Lock-Step** mimarisi. Hata toleransli (Fault-Tolerant) kontrol.
* **Neural Engine (DPU):** FPGA üzerinde nesne tespiti ve takibi için özellesmis donanim hizlandirici.
* **Communication:** 7 GHz Dar Bant FHSS Modem entegrasyonu ile elektronik harp direnci.
* **Vision:** MIPI, CVBS ve USB hibrit kamera akilarinin eszamanli donanimsal islenmesi.

---

## 🧠 2. "Budak" Optimizasyon Doktrini

Sistemin kalbinde, Edge-AI modellerini mühimmat kisitlarina göre optimize eden **Budak Engine** yer alir:
- **Adaptive Pruning:** Terminal safhada (hedefe dalis) islem gücünü maksimize eden dinamik model budama.
- **Quantization Aware Training (QAT):** INT8 hassasiyetinde, sifir gecikme ile yüksek dogruluklu hedefleme.
- **Stochastic Pathfinding:** Engellerden kaçinmak için oyun teorisi tabanli dinamik rota planlama.

---

## 📊 3. Global Rakip Analizi (Benchmark)

| Platform | Ülke | Mimari | Eksik Yönü | **Aura-Edge Üstünlügü** |
| :--- | :--- | :--- | :--- | :--- |
| **Anduril Roadrunner** | 🇺🇸 | Jet-VTOL | Yüksek Lojistik Maliyet | **Ekonomik & Ölçeklenebilir** |
| **Raytheon Coyote** | 🇺🇸 | Radar Güdümlü | Aktif RF Bagimliligi | **Passive Vision-Only Tracking** |
| **Switchblade 600** | 🇺🇸 | Katlanir Kanat | Düsük Terminal Hiz | **Kinetic Speed (350+ km/h)** |
| **Hero-120** | 🇮🇱 | Pervaneli | Jamming Hassasiyeti | **FPGA Hardened Lock-Step Core** |

---

## 📂 4. Repo Hiyerarsisi

```bash
📦 hardware/          # RF tasarimlari ve BOM listeleri
📦 firmware/
 ┣ 📂 flight-core/    # R5-Core Lock-Step otopilot (C++)
 ┗ 📂 os-layer/       # Yocto/meta-aura katmani
📦 ai_guidance/
 ┣ 📂 detector/       # Seeker & Visual Odometry (OpenCV)
 ┗ 📂 optimizer/      # Budak Engine: Pruning & Quantization
📦 protocols/         # AES-256 & FHSS Telemetry
📦 gcs/               # Web-based Ground Control Station
📦 simulation/        # Digital Twin & HIL testleri
```

---

## 🚀 5. Hizli Baslangiç (Developer Guide)

### Ortam Hazirligi
```bash
# Simülasyon bagimliliklarini yükleyin
pip install torch numpy opencv-python
```

### Docker ile Çaliştirma (Portabilite)
Tüm bagimliliklarla ugrasmadan simülasyonu Docker üzerinde kosmak için:
```bash
docker build -t aura-edge .
docker run aura-edge
```

### Digital Twin Simülasyonu
Aura-Edge kontrol döngülerini ve AI seeker mantigini test etmek için:
```bash
python simulation/digital_twin/flight_sim.py
```

### GCS HUD Arayüzü
Yer istasyonu panelini görüntülemek için `gcs/index.html` dosyasini tarayicida açin.

### Model Optimizasyonu (Budak Engine)
```bash
python ai_guidance/optimizer/budak_engine.py
```

---

## 🤝 Katkida Bulunma & Vizyon

Aura-Edge, "müstesna sonuçlar için müstesna kosullar altinda" çalisan bagimsiz bir mühendislik girisimidir. Detaylar için [CONTRIBUTING.md](CONTRIBUTING.md) dosyasini inceleyin.

**"Er odur ki Dünya'da koya bir eser; esersiz kişinin yerinde yeller eser."** 🛰️

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>🚀 AURA-EDGE: Kinetic Intelligence &amp; Tactical Rocket-Drone Framework — ROBOTİK</h3>

<p>
  <i>Otonom sistemler ve gerçek dünya mühendisliği için geliştirilen robotik çözüm.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/Aura-Edge-Real-Time-Autonomous-Intelligence#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-ROBOT%C4%B0K-C8102E?style=for-the-badge" alt="PROJECT FOCUS: ROBOTİK" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/Aura-Edge-Real-Time-Autonomous-Intelligence#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
