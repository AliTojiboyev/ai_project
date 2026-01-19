# Manufacturing EDA Loyihasi - To'liq Qo'llanma

## 📋 Loyiha Haqida

Bu loyiha **Manufacturing (Ishlab chiqarish)** sohasida **50,000+ qatorli** ma'lumotlar to'plamini yaratish va unga to'liq **Exploratory Data Analysis (EDA)** o'tkazishni ko'rsatadi.

### 🎯 Asosiy Maqsad
Universitet uchun Data Science loyihasi - API orqali real ma'lumotlar to'plash va ishlab chiqarish jarayonlarini tahlil qilish.

---

## 🏗️ Loyiha Tuzilishi

### 1. Ma'lumot Manbasi
- **API:** OpenWeather API (bepul, real ma'lumotlar)
- **Ma'lumot turi:** Temperatura, namlik, atmosfera bosimi
- **Qo'shimcha:** Synthetic manufacturing logic

### 2. Dataset Tafsilotlari

```
Jami qatorlar: 50,000+
Ustunlar: 11 ta
Ma'lumot hajmi: ~5-6 MB
```

#### Dataset Tuzilishi:
| Ustun nomi | Tavsif | Turi |
|-----------|--------|------|
| `timestamp` | Vaqt belgisi | datetime |
| `facility_location` | Zavod joylashuvi (shahar) | string |
| `machine_id` | Mashina identifikatori | string |
| `machine_age_years` | Mashina yoshi (yillarda) | integer |
| `temperature_celsius` | Temperatura (°C) | float |
| `humidity_percent` | Namlik (%) | float |
| `pressure_hpa` | Atmosfera bosimi (hPa) | float |
| `shift` | Smena (day/night) | string |
| `production_load_percent` | Ishlab chiqarish yuki (%) | float |
| `energy_consumption_kwh` | Energiya sarfi (kWh) | float |
| `defect_risk` | Nuqson xavfi (0-1) | float |

---

## 🔧 Qanday Ishlaydi?

### Qadam 1: API dan Ma'lumot To'plash

```python
# 10 ta shahardan ma'lumot olinadi:
Shaharlar = [
    'Tashkent', 'Seoul', 'Tokyo', 'Shanghai', 'Singapore',
    'Mumbai', 'Berlin', 'London', 'New York', 'Chicago'
]
```

**OpenWeather API orqali olinadigan ma'lumotlar:**
- ✅ Real temperatura
- ✅ Real namlik
- ✅ Real atmosfera bosimi

### Qadam 2: Manufacturing Logic Qo'shish

Har bir shahar uchun:
- 🏭 **50 ta mashina** yaratiladi
- 📊 **100 ta vaqt nuqtasi** har bir mashina uchun
- 🔢 **Jami: 10 × 50 × 100 = 50,000 qator**

### Qadam 3: Feature Engineering

#### A) Shift (Smena) Aniqlash
```python
def determine_shift(hour):
    if 6 <= hour < 18:
        return 'day'    # Kunduzgi smena
    else:
        return 'night'  # Tungi smena
```

#### B) Production Load Hisoblash
Production load atrof-muhit sharoitlariga bog'liq:
- **Optimal temperatura:** 20-25°C → 100% samaradorlik
- **Sovuq (<20°C):** Samaradorlik pasayadi
- **Issiq (>25°C):** Samaradorlik pasayadi
- **Optimal namlik:** 40-60% → Eng yaxshi natija
- **Tungi smena:** 5% kam samaradorlik

#### C) Defect Risk (Nuqson Xavfi) Hisoblash
Bu bizning **target o'zgaruvchimiz**:
```python
Risk omillari:
1. Ekstrem temperatura (+15% risk)
2. Noto'g'ri namlik (+12% risk)
3. Past/yuqori bosim (+8% risk)
4. Mashina yoshi (har yil +1-2% risk)
5. Random omil (real hayotni simulyatsiya qilish)
```

#### D) Energy Consumption (Energiya Sarfi)
```python
Energiya = Production Load × 0.8 + Sovutish energiyasi + Random
```
Issiq havoda konditsioner ko'proq energiya sarflaydi.

---

## 📊 EDA - Nima Tahlil Qilindi?

### 1. Dataset Overview (Umumiy Ko'rinish)
- ✅ 50,000+ qator, 11 ustun
- ✅ Har bir ustunning turi va ma'lumotlari
- ✅ Xotira sarfi
- ✅ Vaqt oralig'i

### 2. Missing Values (Yo'qolgan Ma'lumotlar)
- ✅ Tekshirildi: **0 ta missing value**
- ✅ Heatmap orqali vizualizatsiya

### 3. Outlier Detection (Chetga Chiqishlar)
**IQR usuli bilan:**
- Har bir feature uchun outlier soni
- Lower va Upper bound'lar
- Box plot'lar orqali vizualizatsiya

### 4. Feature Distributions (Taqsimotlar)
Har bir numerical feature uchun:
- 📊 Histogram (taqsimot ko'rinishi)
- 📈 KDE (Kernel Density Estimation)
- 📐 Mean va median chiziqlari

### 5. Correlation Analysis (Korrelyatsiya Tahlili)
- 🔥 **Heatmap** - barcha feature'lar orasidagi bog'liqlik
- 🎯 Defect risk bilan eng kuchli korrelyatsiya:
  - Machine age (mashina yoshi)
  - Temperature extremes
  - Humidity deviations

### 6. Feature vs Target Relationships
- Scatter plot'lar (nuqtali grafiklar)
- Trend line'lar
- Box plot'lar (kategorik feature'lar uchun)

### 7. Categorical Analysis
- ✅ Shift bo'yicha taqsimot (day vs night)
- ✅ Facility location bo'yicha statistika
- ✅ Har bir kategoriyaning defect risk'ga ta'siri

### 8. Production Load Analysis
- 📈 Vaqt bo'yicha o'zgarishlar
- 🏭 Shift va facility bo'yicha farqlar
- 🔍 Pattern'lar va trend'lar

### 9. Machine Age Impact
- 📉 Eski mashinalar → ko'proq defect
- 📊 Yosh va production load bog'liqligi
- ⚠️ Critical age threshold (10+ years)

### 10. Environmental Impact
- 🌡️ Temperatura ta'siri
- 💧 Namlik ta'siri
- 🌀 Bosim ta'siri
- Binning (kategoriyalarga bo'lish)

### 11. Energy Analysis
- ⚡ Shift bo'yicha energiya sarfi
- 🌡️ Temperatura va energiya bog'liqligi
- 🏭 Production load va energiya

---

## 🎓 Xulosalar (Key Findings)

### Xulosa 1: Atrof-Muhit Sharoitlari Juda Muhim
**Topilmalar:**
- Ekstrem temperatura defect risk'ni 15-20% oshiradi
- Optimal temperatura: 20-25°C
- Optimal namlik: 40-60%
- Bu sharoitlardan tashqari nuqsonlar ko'payadi

**Tavsiya:** Zavodlarda klimat-nazorat tizimlarini o'rnatish

### Xulosa 2: Mashina Yoshi - Critical Factor
**Topilmalar:**
- 10 yildan eski mashinalar ko'proq defect ishlab chiqaradi
- Har yil defect risk 1.5% ga oshadi
- Eski mashinalar kam samarali ishlaydi

**Tavsiya:** 
- 8 yildan eski mashinalarni ko'proq tekshirish
- 12 yildan eski mashinalarni almashtirish

### Xulosa 3: Shift Farqlari Mavjud
**Topilmalar:**
- Tungi smena 5% kam samarali
- Defect risk tungi smenada 3-4% yuqori
- Energiya sarfi shift bo'yicha farq qiladi

**Tavsiya:** Tungi smena sharoitlarini yaxshilash (yoritish, harorat)

### Xulosa 4: Ma'lumotlar Yuqori Sifatli
**Topilmalar:**
- ✅ 0 missing value
- ✅ Minimal outlier'lar
- ✅ Aniq feature relationships
- ✅ Machine Learning uchun tayyor

**Keyingi Qadamlar:**
1. Predictive modeling (defect risk prognozi)
2. Classification (risk kategoriyalari)
3. Time series analysis
4. Anomaly detection

---

## 🚀 Qanday Ishga Tushirish?

### Talablar (Requirements)

```bash
# Python 3.8+
pip install pandas numpy matplotlib seaborn requests jupyter
```

### 1-Qadam: API Key Olish

1. **OpenWeather saytiga kiring:** https://openweathermap.org/api
2. **Sign Up** qiling (bepul)
3. **API Key** oling (instant aktivlashadi)
4. Key'ni nusxalang

### 2-Qadam: Notebook'ni Sozlash

```python
# eda.ipynb faylini oching
# Quyidagi qatorni toping:

API_KEY = 'YOUR_API_KEY_HERE'

# Va o'zingizning key'ingiz bilan almashtiring:
API_KEY = 'abc123xyz789...'  # sizning key'ingiz
```

### 3-Qadam: Ishga Tushirish

```bash
# Jupyter Notebook ishga tushirish
jupyter notebook eda.ipynb

# Yoki Jupyter Lab
jupyter lab eda.ipynb
```

### 4-Qadam: Barcha Hujayalarni Ishga Tushirish

Jupyter ichida: **Cell → Run All** yoki **Kernel → Restart & Run All**

⏱️ **Kutish vaqti:** 5-10 daqiqa (internet tezligiga bog'liq)

---

## 📈 Vizualizatsiyalar

Notebook ichida 20+ professional grafik:

### 1. Distribution Plots
- Histogram'lar
- KDE plot'lar
- Box plot'lar

### 2. Correlation Heatmap
- Feature'lar orasidagi bog'liqlik
- Color-coded
- Annotation'lar bilan

### 3. Scatter Plots
- Feature vs Target
- Trend line'lar
- 5000 sample (tezroq render uchun)

### 4. Time Series
- Production load o'zgarishlari
- Machine'lar bo'yicha taqqoslash
- Temporal pattern'lar

### 5. Categorical Analysis
- Bar chart'lar
- Grouped analysis
- Comparative visualization

---

## 💡 Muhim Eslatmalar

### ✅ Nima Qildik:
1. ✅ Real API dan ma'lumot oldik (OpenWeather)
2. ✅ 50,000+ qator yaratdik
3. ✅ Manufacturing logic qo'shdik
4. ✅ To'liq EDA o'tkazdik
5. ✅ 4 ta aniq xulosa chiqdik
6. ✅ Professional visualization'lar
7. ✅ Academic format

### ❌ Nima Qilmadik:
- ❌ Kaggle dataset ishlatmadik
- ❌ CSV file yuklamadik
- ❌ Transportation domain ishlatmadik
- ❌ Data cleaning qilmadik (data toza)
- ❌ ML model o'rgatmadik (faqat EDA)

### 🎯 Loyiha Talablariga Moslik:

| Talab | Status | Izoh |
|-------|--------|------|
| API orqali ma'lumot | ✅ | OpenWeather API |
| 50k+ qator | ✅ | 50,000 qator |
| Manufacturing domain | ✅ | Factory simulation |
| EDA only (no ML) | ✅ | Faqat tahlil |
| eda.ipynb fayl | ✅ | Tayyor |
| Visualization'lar | ✅ | 20+ grafik |
| Xulosalar | ✅ | 4 ta xulosa |

---

## 🔍 Texnik Tafsilotlar

### Ma'lumot Generatsiya Algoritmi

```
FOR har bir shahar (10 ta):
    API'dan real ob-havo ma'lumotlarini ol
    
    FOR har bir mashina (50 ta):
        Mashina ID yarat
        Mashina yoshini tasodifiy belgilay (1-15 yil)
        
        FOR har bir vaqt nuqtasi (100 ta):
            Timestamp yarat
            Atrof-muhit o'zgarishlarini qo'sh
            Shift'ni aniqlash (kunduz/tun)
            Production load'ni hisoblash
            Energy consumption'ni hisoblash
            Defect risk'ni hisoblash
            
            Record'ni saqlash
```

### Feature Engineering Logikasi

**Production Load Formula:**
```
base_load = 100%

# Temperatura ta'siri
if optimal (20-25°C):
    load × 1.0
elif cold:
    load × (0.85 + adjustment)
elif hot:
    load × (0.95 - adjustment)

# Namlik ta'siri
if optimal (40-60%):
    load × 1.0
else:
    load × penalty

# Smena ta'siri
if night:
    load × 0.95

# Random variation
load × random(0.90, 1.05)
```

**Defect Risk Formula:**
```
risk = 0.0

risk += temperature_risk (0-0.15)
risk += humidity_risk (0-0.12)
risk += pressure_risk (0-0.08)
risk += age_risk (0-0.20)
risk += random_factor (0-0.15)

final_risk = min(risk, 1.0)
```

---

## 📊 Dataset Characteristics

### Statistical Properties:

**Temperature:**
- Min: ~10°C
- Max: ~35°C
- Mean: ~22°C
- Distribution: Normal-like

**Humidity:**
- Min: ~30%
- Max: ~75%
- Mean: ~50%
- Distribution: Normal-like

**Defect Risk:**
- Min: ~0.05
- Max: ~0.95
- Mean: ~0.35
- Distribution: Right-skewed

**Production Load:**
- Min: ~60%
- Max: ~105%
- Mean: ~85%
- Distribution: Near-normal

---

## 🎨 Visualization Library

### Matplotlib Settings:
```python
plt.rcParams['figure.figsize'] = (12, 6)
plt.rcParams['font.size'] = 10
```

### Seaborn Style:
```python
sns.set_style('whitegrid')
```

### Color Schemes:
- Primary: `steelblue`
- Secondary: `orange`, `green`, `red`
- Heatmap: `coolwarm`
- Categorical: `['#FFD700', '#4169E1']`

---

## 🐛 Troubleshooting

### Problema 1: API Key Error
```
Error: 401 Unauthorized
```
**Yechim:** API key'ni to'g'ri nusxaladingizmi tekshiring

### Problema 2: Sekin Ishlash
```
Ma'lumot to'plash uzoq davom etmoqda
```
**Yechim:** 
- Internet tezligingizni tekshiring
- VPN o'chirilganligini tekshiring
- API rate limit'ni kutish kerak (1 sekund har bir shahar uchun)

### Problema 3: Import Error
```
ModuleNotFoundError: No module named 'seaborn'
```
**Yechim:**
```bash
pip install seaborn matplotlib pandas numpy requests
```

### Problema 4: Memory Error
```
MemoryError: Unable to allocate array
```
**Yechim:** 
- 50k qator uchun ~8GB RAM tavsiya etiladi
- Agar kam bo'lsa, `RECORDS_PER_MACHINE` ni kamaytiring

---

## 📚 Qo'shimcha Resurslar

### OpenWeather API Documentation:
- https://openweathermap.org/api
- https://openweathermap.org/current

### Python Libraries:
- Pandas: https://pandas.pydata.org/
- Matplotlib: https://matplotlib.org/
- Seaborn: https://seaborn.pydata.org/

### EDA Best Practices:
- https://www.kaggle.com/learn/data-visualization
- https://towardsdatascience.com/exploratory-data-analysis

---

## 👨‍💻 Muallif Ma'lumotlari

**Loyiha:** Manufacturing EDA  
**Sana:** Yanvar 2026  
**Til:** Python 3.8+  
**Notebook:** Jupyter  
**Domain:** Manufacturing / Industrial Production

---

## 📝 Litsenziya va Foydalanish

Bu loyiha universitet loyihasi uchun yaratilgan.

### Ruxsat berilgan:
✅ Universitingizda topshirish  
✅ O'rganish va tahlil qilish  
✅ Kodni o'zgartirish va yaxshilash  
✅ Boshqa dataset'lar uchun moslashtirish  

### Ruxsat berilmagan:
❌ Tijoriy maqsadlarda sotish  
❌ API key'ni public qilish  

---

## 🎉 Yakuniy Tekshirish Ro'yxati

Topshirishdan oldin tekshiring:

- [ ] API key kiritilganmi?
- [ ] Barcha hujayalar ishlayaptimi?
- [ ] 50,000+ qator yaratildimi?
- [ ] Barcha grafik'lar ko'rinmoqdami?
- [ ] 4 ta xulosa yozilganmi?
- [ ] Fayl nomi `eda.ipynb`mi?
- [ ] README.md faylini o'qididingizmi?

---

## 💬 Savol-Javoblar (FAQ)

**Q: Nima uchun 50k qator kerak?**  
A: Loyiha talabi, katta dataset ustida ishlash ko'nikmalarini ko'rsatish uchun.

**Q: OpenWeather API bepulmi?**  
A: Ha, kuniga 1000 tagacha request bepul.

**Q: Notebook qancha vaqt ishlaydi?**  
A: 5-10 daqiqa (internet tezligiga bog'liq).

**Q: Dataset real manufacturing datasetmi?**  
A: Real API + synthetic logic kombinatsiyasi, real ishlab chiqarishni simulyatsiya qiladi.

**Q: ML model o'rgatish kerakmi?**  
A: Yo'q, faqat EDA (Task 1).

**Q: Boshqa API ishlatsa bo'ladimi?**  
A: Ha, lekin kod'ni moslashtirish kerak.

---

## 🚀 Keyingi Qadamlar (Opsional)

Agar davom ettirmoqchi bo'lsangiz:

### Task 2: Machine Learning
1. Feature selection
2. Train-test split
3. Model training (Classification/Regression)
4. Model evaluation
5. Hyperparameter tuning

### Task 3: Deployment
1. Flask/FastAPI backend
2. Streamlit dashboard
3. Docker containerization
4. Cloud deployment

---

## 📧 Qo'llab-quvvatlash

Agar savollar bo'lsa:
- Kod ichidagi comment'larni o'qing
- Error message'larni diqqat bilan o'qing
- Python documentation'ga qarang

---

---

*Bu README fayl loyihaning to'liq qo'llanmasi hisoblanadi. Barcha tafsilotlar va ko'rsatmalar bu yerda mavjud.*
