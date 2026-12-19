# ClientPulse

SaaS müşteri davranışlarını analiz ederek müşteri kaybı (Churn) riskini tahmin etmeyi ve müşteri yönetimi süreçlerini desteklemeyi amaçlayan karar destek sistemi.

Proje, BM201 İleri Programlama dersi kapsamında 4 kişilik bir ekip tarafından geliştirilmiştir.

## Özellikler

- Parquet formatındaki müşteri verilerini yükleme ve doğrulama
- Makine öğrenmesi ile churn risk tahmini
- Öznitelik bazlı risk nedenleri (açıklanabilirlik)
- Risk nedenlerine (`reason_codes`) dayalı müşteri elde tutma önerileri
- Bildirim mekanizması
- PySide6 ile masaüstü arayüzü ve SQLite ile veri saklama

## Kullanılan Tasarım Desenleri

| Desen | Kullanıldığı yer |
|---|---|
| Singleton | `RiskPredictionService` |
| Decorator | `RiskProfileDecorator` |
| Strategy | Elde tutma aksiyonları |
| Observer | Bildirim sistemi |

## Gereksinimler

- **Python:** 3.12 veya 3.13 (sanal ortam `.venv` kullanımı önerilir)
- **Editör:** Visual Studio Code önerilir
- **Kütüphaneler:** `pandas`, `numpy`, `pyarrow`, `scikit-learn`, `PySide6`

`sqlite3` Python standart kütüphanesiyle gelir, ayrıca kurulması gerekmez.

## Veri Seti

Projede Hugging Face üzerinden alınan sentetik SaaS müşteri veri seti kullanılmaktadır.

- **Kaynak:** [`arti199919/synthetic-saas-churn-sample`](https://huggingface.co/datasets/arti199919/synthetic-saas-churn-sample)
- `data/users.parquet`: 5.000 müşteri kaydı
- `data/user_monthly.parquet`: 79.817 aylık müşteri kaydı (`user_id` ile `users` tablosuna bağlıdır)
- `data/schema.json` ve `data/meta.json`: şema ve meta veriler

> **Not:** Veri seti tamamen sentetiktir. Dosyalar proje klasöründeki `data/` dizininde bulunmalıdır.

## Kurulum

### 1. Projeyi indirme

```bash
git clone https://github.com/veratardan/ClientPulse.git
cd ClientPulse
```

### 2. Sanal ortam oluşturma ve etkinleştirme

**Windows (PowerShell):**

```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Kütüphaneleri yükleme

```bash
pip install pandas numpy pyarrow scikit-learn PySide6
```

## Uygulamayı Çalıştırma

Proje ana klasöründeyken:

**Windows (PowerShell):**

```powershell
$env:PYTHONPATH="src"; .\.venv\Scripts\python.exe src\main.py
```

**macOS / Linux:**

```bash
PYTHONPATH=src python src/main.py
```

## Testleri Çalıştırma

Veri doğrulama, veritabanı işlemleri, tasarım desenleri ve risk tahmin tutarlılığı birim testleriyle doğrulanır.

**Windows (PowerShell):**

```powershell
$env:PYTHONPATH="src"; .\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

**macOS / Linux:**

```bash
PYTHONPATH=src python -m unittest discover -s tests -v
```

## Proje Yapısı

```
ClientPulse/
├── data/        # Parquet veri dosyaları, şema ve meta bilgileri
├── src/         # Uygulama kaynak kodu (main.py burada)
├── tests/       # Birim testleri
└── README.md
```

## Geliştirme Ekibi ve Modül Dağılımı

- **Veri Altyapısı ve Ana Arayüz:** Parquet veri yükleme, doğrulama kuralları, `CustomerProfileBuilder`, SQLite veritabanı yönetimi ve PySide6 ana pencere altyapısı.
- **Makine Öğrenmesi Modelleme:** Churn tahmin modelinin eğitimi, değerlendirilmesi ve ilk `RiskDashboard` bileşeni.
- **Tahmin Servisi, Açıklanabilirlik ve Decorator:** `RiskPredictionService` (Singleton), öznitelik bazlı risk nedenleri, `RiskProfileDecorator`, ana ekran risk analizi kartı ve birim testleri.
- **Öneri ve Bildirim Sistemi:** Risk neden kodlarına (`reason_codes`) dayalı müşteri elde tutma aksiyonları ve bildirim mekanizması (*Strategy* & *Observer* desenleri).

## Lisans

Bu proje BM201 İleri Programlama dersi kapsamında eğitim amacıyla geliştirilmiştir; ticari amaç taşımaz.

---

**Ders:** BM201 İleri Programlama  
**GitHub:** https://github.com/veratardan/ClientPulse