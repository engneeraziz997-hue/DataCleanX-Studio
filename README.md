```markdown
<div align="center">

# ⚡ DataCleanX Studio

<p align="center">
  <b>منصة ذكية لتنظيف البيانات، وتحليلها، وإنشاء التصورات التفاعلية</b>
</p>

<p align="center">
  <a href="#-حول-المشروع">حول المشروع</a> •
  <a href="#-البنية-التقنية">البنية التقنية</a> •
  <a href="#-الميزات-الرئيسية">الميزات الرئيسية</a> •
  <a href="#-التشغيل-السريع">التشغيل السريع</a> •
  <a href="#-هيكل-المستودع">هيكل المستودع</a> •
  <a href="#-الأمان-والأداء">الأمان والأداء</a> •
  <a href="#-الرخصة">الرخصة</a>
</p>

![Python Version](https://img.shields.io/badge/Python-3.12%2B-blue?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-1.30%2B-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-5.18%2B-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0%2B-150458?style=flat-square&logo=pandas&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Production--Ready-brightgreen?style=flat-square)

</div>

---

## 💡 حول المشروع

**DataCleanX Studio** هو مساحة عمل مفتوحة المصدر عالية الأداء لتحليل البيانات وتنظيفها، صُممت لمحللي البيانات، والمهندسين، والباحثين، والشركات.

يوفر التطبيق واجهة ويب تفاعلية متكاملة للتعامل مع ملفات Excel (`xlsx`، `xls`)، و`CSV`، و`JSON`، و`Parquet`. يمكن للمستخدمين تنفيذ تعويض القيم المفقودة بنقرة واحدة، وإزالة التكرارات، وتوحيد النصوص، وإجراء التحليل الاستكشافي للبيانات (`EDA`)، وهندسة الخصائص، وتصدير التقارير بتنسيق احترافي.

---

## 🛠️ البنية التقنية والتقنيات المستخدمة

تم بناء التطبيق باستخدام تقنيات مفتوحة المصدر حديثة ومناسبة للإنتاج:

| الفئة | التقنية | الوصف |
| :--- | :--- | :--- |
| **اللغة الأساسية** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) | محرك معالجة البيانات والخوارزميات الأساسي |
| **إطار واجهة الويب** | ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) | إطار عمل تفاعلي حديث لتطبيقات الويب بلغة Python |
| **معالجة البيانات** | ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) | معالجة متجهة عالية الأداء للبيانات |
| **الحوسبة الإحصائية** | ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white) | اكتشاف القيم الشاذة، الاستيفاء، والتوزيعات الإحصائية |
| **التصورات البيانية** | ![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white) ![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white) | رسوم بيانية تفاعلية ثنائية وثلاثية الأبعاد ولوحات تنفيذية `2x2` |
| **محركات Excel والملفات** | **OpenPyXL / XlsxWriter / SheetJS** | تنسيق ملفات Excel الأصلية، تعدد الأوراق، وتحليل الملفات |
| **التصميم والمظهر** | **Vanilla CSS3 / Glassmorphism** | نظام تصميم داكن مخصص مع خطوط Google (`Tajawal`) |
| **الأمان والتخزين المؤقت** | **Streamlit Cache & Regex Engine** | تخزين مؤقت في الذاكرة عبر `@st.cache_data` وتعقيم حقن الصيغ |

---

## ✨ الميزات الرئيسية

### 🧩 1. مجموعة تنظيف البيانات وتعويض القيم
- **التعويض الذكي التلقائي بنقرة واحدة:** ملء الخلايا الرقمية المفقودة تلقائياً بالوسيط (`Median`) والنصية بالمنوال (`Mode`).
- **التعويض حسب المجموعات (`Group-By Imputation`):** تعويض القيم المفقودة في عمود مستهدف بناءً على إحصاءات المجموعات لعمود فئوي آخر.
- **إزالة التكرارات:** اكتشاف وحذف الصفوف المكررة تماماً عبر كامل الأعمدة أو أعمدة محددة.
- **توحيد النصوص:** إزالة المسافات الزائدة، ضبط حالة الأحرف، حذف الرموز الخاصة، والبحث والاستبدال عبر التعابير النمطية (`Regex`).
- **معالجة القيم الشاذة:** اكتشاف القيم الشاذة باستخدام خوارزميات `IQR` أو `Z-score` مع خيارات الاقتطاع (`Clipping`) أو الحذف.

### 📊 2. الأثر البصري والمقارنة
- **مخطط ما قبل وبعد التنظيف:** عرض مقارنة بصرية لعدد الخلايا المفقودة قبل التنظيف وبعده.
- **معاينة مزدوجة:** استعراض البيانات الخام جنباً إلى جنب مع المخرجات بعد التنظيف.

### 📈 3. رسوم بيانية ولوحات تفاعلية نابضة بالحياة
- **5 سمات لونية عصرية:** تبديل فوري للسمات (`Vivid Neon`، `Cyberpunk`، `Sunset`، `Emerald`، `Midnight Galaxy`).
- **لوحة تنفيذية `2x2`:** عرض تنفيذي متزامن من 4 مخططات (`Bar`، `Histogram`، `Donut`، `Box Plot`).
- **أنواع متعددة من الرسوم البيانية:** أعمدة، خطي، مساحي، مبعثر، دائري/حلقي، شجري (`Treemap`)، شمسي (`Sunburst`)، مدرج تكراري، ومصفوفة تشتت (`SPLOM`).

### ⚙️ 4. هندسة الخصائص والتحليل الاستكشافي
- **الأعمدة المحسوبة:** تنفيذ العمليات الحسابية (الضرب، القسمة، الجمع، الطرح) بين الخصائص الرقمية.
- **استخراج خصائص التاريخ والوقت:** استخراج السنة، الشهر، اليوم، يوم الأسبوع، والربع السنوي تلقائياً من حقول التاريخ.
- **صحة البيانات والرؤى:** درجات جودة تلقائية، مصفوفة القيم المفقودة، خريطة الارتباط الحرارية (`Correlation Heatmap`)، والإحصاءات الوصفية.

---

## 💻 التشغيل السريع

لتشغيل **DataCleanX Studio** محلياً على جهازك:

```bash
# استنساخ المستودع
git clone [https://github.com/engneeraziz997-hue/DataCleanX-Studio.git](https://github.com/engneeraziz997-hue/DataCleanX-Studio.git)

# الانتقال إلى مجلد المشروع
cd DataCleanX-Studio

# تثبيت التبعيات
pip install -r requirements.txt

# تشغيل التطبيق
streamlit run app.py

```

سيفتح التطبيق تلقائياً في المتصفح على العنوان `http://localhost:8501`.

### تطبيق ويب مستقل

بدلاً من ذلك، يمكنك فتح ملف [`index.html`](index.html) مباشرة في أي متصفح ويب دون الحاجة لتثبيت أي حزم Python.

---

## 📁 هيكل المستودع

```text
DataCleanX-Studio/
├── app.py                      # التطبيق الرئيسي لـ Streamlit
├── index.html                  # تطبيق الويب المستقل
├── requirements.txt            # تبعيات Python
├── README.md                   # التوثيق العام
├── sample_dataset.csv          # ملف بيانات CSV تجريبي
├── sample_dataset.json         # ملف بيانات JSON تجريبي
├── .streamlit/
│   └── config.toml             # إعدادات السمة الداكنة الحديثة
└── modules/
    ├── __init__.py             # ملف تعريف حزمة Python
    ├── sample_data.py          # مولّد البيانات التجريبية
    ├── data_loader.py          # قارئ البيانات متعدد الصيغ ومعقّم الأمان
    ├── cleaner.py              # تعويض القيم وهندسة الخصائص
    ├── analyzer.py             # التحليل الاستكشافي والإحصاءات
    ├── visualizer.py           # لوحات الألوان والتصورات التفاعلية
    └── exporter.py             # مصدّر البيانات الثنائية المعقّمة أمنياً

```

---

## 🔒 الأمان والأداء

* **الحماية من استنزاف الذاكرة (`Memory DoS Protection`):** فرض حد أقصى لحجم الملف `50MB` لضمان استقرار الخادم.
* **الحد من حقن الصيغ (`Formula Injection Mitigation`):** إزالة المحارف الاستهلالية الضارة (`=`، `+`، `-`، `@`) عند التصدير.
* **التخزين المؤقت للأداء:** استخدام `@st.cache_data` لحساب الإحصاءات ومصفوفات الارتباط بسرعة فورية.

---

## 📄 الرخصة

يُوزّع هذا المشروع بموجب رخصة **MIT**. راجع ملف `LICENSE` لمزيد من المعلومات.
