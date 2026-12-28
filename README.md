<div dir="rtl">

# پیش‌بینی قیمت آپارتمان در تهران با رگرسیون

*Tehran Apartment Price Prediction*

**دانشجو:** امین نوری (Amin Nouri)  
**استاد:** جناب دکتر مهدی باقری‌زاده (Dr. Mehdi Bagherizadeh)  
**درس:** یادگیری ماشین

## پروژه چیست؟

هدف، پیش‌بینی قیمت فروش آپارتمان در تهران از روی مشخصات آن است (مسئله‌ی رگرسیون). پروژه بر اساس فصل‌های ۱ تا ۱۰ کتاب *Hands-On Machine Learning with Scikit-Learn* انجام شده و چندین خانواده‌ی مدل را مقایسه می‌کند.

## داده

حدود ۳۵۰۰ آگهی فروش آپارتمان از دیوار (۳۴۷۹ ردیف؛ ۳۲۷۱ ردیف پس از حذف تکراری‌ها)، با ستون‌های متراژ، تعداد اتاق، پارکینگ، انباری، آسانسور، محله و قیمت.
منبع فایل: [ghobadian/house_price_regression](https://github.com/ghobadian/house_price_regression)

## مراحل کار

1. **کاوش و پاک‌سازی:** شناسایی آگهی‌هایی که قیمت به‌جای متراژ وارد شده و پر کردن مقادیر گم‌شده.
2. **پیش‌پردازش:** Pipeline با تبدیل لگاریتمی، ویژگی ساختگی «متراژ به ازای هر اتاق» و کدگذاری محله (One-Hot و Target Encoding).
3. **مدل‌سازی:** رگرسیون خطی، Ridge، Lasso، ElasticNet، SVR، درخت تصمیم، روش‌های جمعی (Random Forest، Boosting، Voting، Stacking) و شبکه‌ی عصبی Keras.
4. **کاهش ابعاد و خوشه‌بندی:** مقایسه‌ی محله‌ها با PCA، LLE و t-SNE و ساخت سطح‌های بازار با K-Means.
5. **تشخیص آگهی‌های مشکوک:** GMM، Isolation Forest، DBSCAN، LOF و One-Class SVM.

## نتایج (روی مجموعه‌ی آزمون، ۶۵۵ آگهی)

| مدل | RMSE (log) | R² | خطای درصدی میانه |
|---|---|---|---|
| Stacking (مدل نهایی، انتخاب با cross-validation) | 0.337 | 0.902 | 15.0% |
| Ridge | 0.357 | 0.890 | 14.9% |
| Gradient Boosting + سطح محله، آموزش بدون آگهی‌های مشکوک | 0.374 | 0.880 | 16.5% |
| Keras Wide & Deep | 0.489 | 0.794 | 18.8% |

**یافته‌های اصلی**

- متراژ به‌تنهایی حدود نیمی از تغییرات قیمت را توضیح می‌دهد و محله مهم‌ترین ویژگی است.
- روی این داده‌ی کوچک جدولی، شبکه‌ی عصبی از Stacking و Ridge ضعیف‌تر است.
- آگهی‌های خراب بخشی از خطای مدل را می‌سازند.

**محدودیت:** مدل‌های متعددی روی همین مجموعه‌ی آزمون مقایسه شده‌اند، پس عدد بهترین مدل کمی خوش‌بینانه است.

## نحوه‌ی اجرا

پیش‌نیاز: Python 3.10 یا بالاتر، Git و اینترنت (برای نصب کتابخانه‌ها و دریافت داده در اجرای اول).

**۱. دریافت پروژه**

```bash
git clone https://github.com/AminNoury/tehran-house-price-regression.git
cd tehran-house-price-regression
```

بدون Git: در صفحه‌ی GitHub گزینه‌ی **Code ← Download ZIP** را بزنید، فایل را از حالت فشرده خارج کنید و ترمینال را در همان پوشه باز کنید.

**۲. ساخت محیط و نصب کتابخانه‌ها**

Linux / macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**۳. اجرای نوت‌بوک**

```bash
jupyter notebook Tehran_House_Price_Regression.ipynb
```

در مرورگر از منوی **Run** گزینه‌ی **Run All Cells** را بزنید. اجرای کامل چند دقیقه طول می‌کشد.

در VS Code: افزونه‌های Python و Jupyter را نصب کنید، نوت‌بوک را باز کنید، از **Select Kernel** محیط `.venv` را انتخاب کنید و **Run All** بزنید.

**رفع مشکل**

- اگر `tensorflow` نصب نشد، آن را از `requirements.txt` حذف کنید. نوت‌بوک برای MLP از scikit-learn استفاده می‌کند و جست‌وجوی ابرپارامتر و Wide & Deep اجرا نمی‌شوند.
- اگر دریافت داده خطای `Connection refused` داد، تنظیم پروکسی سیستم را بررسی کنید.

</div>
