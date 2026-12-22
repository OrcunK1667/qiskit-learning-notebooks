# 🌌 qiskit-learning-notebooks

[![Qiskit](https://img.shields.io/badge/Qiskit-2.x-6929C4?style=for-the-badge&logo=qiskit&logoColor=white)](https://qiskit.org/)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-a78bfa?style=for-the-badge)](LICENSE)
[![Language: Turkish](https://img.shields.io/badge/Dil-T%C3%BCrk%C3%A7e-f472b6?style=for-the-badge)](#)

Güncel **Qiskit v2.x** (`qiskit >= 2.0`, `qiskit-aer >= 0.17`) standartlarıyla sıfırdan kuantum hesaplama (quantum computing) öğreten, **bilimsel olarak doğrulanmış**, **tamamen Türkçe** ve **koyu/mor temalı görsellerle zenginleştirilmiş** Jupyter Notebook eğitim serisi.

> **Neden bu repo?**
> İnternetteki pek çok Qiskit kaynağı hâlâ kullanımdan kaldırılmış `0.x` API'sini (`execute()`, `Aer.get_backend()` vb.) kullanır. Bu serideki tüm örnekler modern **`Statevector`**, **`Operator`**, **`AerSimulator`** ve **`StatevectorSampler` (V2)** yapılarıyla yazılmış, yerel ortamda çalıştırılmış ve tüm devre çizimleri, Bloch küreleri ve histogramlar doğrudan `.ipynb` dosyalarının içine gömülü (rendered) olarak kaydedilmiştir.

---

## 📚 İçindekiler

| # | Notebook | Konular | Görseller & Pratik | Colab |
| :-: | :--- | :--- | :--- | :-: |
| **01** | [01_giris_ve_tek_kubit.ipynb](01_giris_ve_tek_kubit.ipynb) | `QuantumCircuit`, `\|0⟩` / `\|1⟩` durumları, `X`, `Y`, `Z`, `H`, `S`, `T` kapıları, $2\times 2$ matrisler | `qc.draw('mpl')`, Bloch küreleri, `Operator` doğrulaması, Sıra Sende alıştırması | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/OrcunK1667/qiskit-learning-notebooks/blob/main/01_giris_ve_tek_kubit.ipynb) |
| **02** | [02_superpozisyon_ve_olcum.ipynb](02_superpozisyon_ve_olcum.ipynb) | Süperpozisyon, faz & olasılık genlikleri, Born kuralı, `measure()`, `AerSimulator`, `StatevectorSampler` (V2) | Shot yakınsama analizi, çoklu `plot_histogram`, Sıra Sende alıştırması | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/OrcunK1667/qiskit-learning-notebooks/blob/main/02_superpozisyon_ve_olcum.ipynb) |
| **03** | [03_dolaniklik_ve_cok_kubit.ipynb](03_dolaniklik_ve_cok_kubit.ipynb) | Tensor çarpımı ($\otimes$), little-endian sıralama, `CNOT`, `CZ`, `SWAP`, 4 Bell durumu ($\|\Phi^\pm\rangle, \|\Psi^\pm\rangle$) | $4\times 4$ matris doğrulama, 4'lü Bell histogram paneli, GHZ Sıra Sende | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/OrcunK1667/qiskit-learning-notebooks/blob/main/03_dolaniklik_ve_cok_kubit.ipynb) |
| **04** | [04_mini_algoritmalar.ipynb](04_mini_algoritmalar.ipynb) | Kuantum Rastgele Sayı Üreteci (QRNG) ve adım adım Deutsch Algoritması (4 oracle + faz geri tepmesi) | 1-bit & 8-bit QRNG dağılımı, Deutsch devreleri & tek-shot doğrulama grafiği | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/OrcunK1667/qiskit-learning-notebooks/blob/main/04_mini_algoritmalar.ipynb) |

---

## 🚀 Hızlı Kurulum (Yerel Ortam)

### 1. Repoyu klonlayın
```bash
git clone https://github.com/OrcunK1667/qiskit-learning-notebooks.git
cd qiskit-learning-notebooks
```

### 2. Sanal ortam oluşturup etkinleştirin
**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Bağımlılıkları kurun
```bash
pip install -r requirements.txt
```

### 4. Jupyter Lab'i başlatın
```bash
jupyter lab
```

---

## ☁️ Google Colab'da Açma

Bilgisayarınıza hiçbir şey kurmadan doğrudan tarayıcıda çalıştırmak için:

1. Yukarıdaki **Open in Colab** rozetine tıklayın.
2. Notebook içindeki ilk kod hücresinin üstünde gerekirse şu komutu çalıştırarak güncel paketleri kurun:
   ```python
   !pip install -q qiskit qiskit-aer matplotlib pylatexenc
   ```
3. `Shift + Enter` ile hücreleri sırayla çalıştırarak deneyin!

---

## 🧪 Doğrulanmış Sürümler

Bu repodaki tüm notebook'lar aşağıdaki ortamda uçtan uca çalıştırılmış ve **0 hata** ile doğrulanmıştır:

- **Python:** `3.12.8`
- **Qiskit:** `2.5.1`
- **Qiskit Aer:** `0.17.2`
- **Matplotlib:** `3.11.0`
- **pylatexenc:** Kurulu (LaTeX/MPL devre çizimleri için)

### Eski Qiskit 0.x → Güncel Qiskit 2.x Referans Tablosu

| Eski (`0.x` - Kullanılmıyor ❌) | Güncel (`1.x / 2.x` - Bu Repoda ✅) |
| :--- | :--- |
| `from qiskit import Aer, execute` | `from qiskit_aer import AerSimulator` |
| `execute(qc, Aer.get_backend('qasm_simulator'), shots=1024)` | `sim = AerSimulator(); sim.run(transpile(qc, sim), shots=1024)` |
| `Sampler()` (V1) | `from qiskit.primitives import StatevectorSampler` (V2) |
| `execute(qc, Aer.get_backend('statevector_simulator'))` | `from qiskit.quantum_info import Statevector; Statevector.from_instruction(qc)` |

---

## 🎨 Görsel Tasarım Standardı

Her notebook ortak bir **koyu/mor gece teması** kullanır:
- Arka plan: `#0f0e17` • Panel yüzeyi: `#181629`
- Ana vurgu: `#a78bfa` (lavanta mor) • Yardımcı vurgular: `#7c3aed`, `#38bdf8`, `#34d399`, `#f472b6`
- Her bölüm sonunda öğrencinin kendini deneyebileceği bir **Sıra Sende** mini alıştırması ve `<details>` içinde gizlenebilir çözüm bulunur.

---

## 🤝 Katkıda Bulunma

Yeni notebook fikirleri, anlatım iyileştirmeleri veya hata bildirimleri için **Issue** açabilir ya da **Pull Request** gönderebilirsiniz.

## 📄 Lisans

Bu proje [MIT Lisansı](LICENSE) altında lisanslanmıştır.
