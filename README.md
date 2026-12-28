<div dir="rtl">

# پیش‌بینی قیمت آپارتمان در تهران با رگرسیون

*Tehran Apartment Price Prediction*

**دانشجو:** امین نوری (Amin Nouri)  
**استاد:** جناب دکتر مهدی باقری‌زاده (Dr. Mehdi Bagherizadeh)  
**درس:** یادگیری ماشین

## پروژه چیست؟

هدف، پیش‌بینی قیمت فروش آپارتمان در تهران از روی مشخصات آن است (مسئله‌ی رگرسیون). پروژه بر اساس فصل‌های ۱ تا ۱۰ کتاب *Hands-On Machine Learning with Scikit-Learn* انجام شده و چندین خانواده‌ی مدل را مقایسه می‌کند.

## داده

حدود ۳۵۰۰ آگهی فروش آپارتمان از دیوار (۳۴۷۹ ردیف)، با ستون‌های متراژ، تعداد اتاق، پارکینگ، انباری، آسانسور، محله و قیمت.
منبع فایل: [ghobadian/house_price_regression](https://github.com/ghobadian/house_price_regression)

## مراحل کار

1. **کاوش و پاک‌سازی:** شناسایی آگهی‌هایی که قیمت به‌جای متراژ وارد شده و پر کردن مقادیر گم‌شده.
2. **پیش‌پردازش:** Pipeline با تبدیل لگاریتمی، ویژگی ساختگی «متراژ به ازای هر اتاق» و کدگذاری محله (One-Hot و Target Encoding).
3. **مدل‌سازی:** رگرسیون خطی، Ridge، Lasso، ElasticNet، SVR، درخت تصمیم، روش‌های جمعی (Random Forest، Boosting، Voting، Stacking) و شبکه‌ی عصبی Keras.
4. **کاهش ابعاد و خوشه‌بندی:** مقایسه‌ی محله‌ها با PCA، LLE و t-SNE و ساخت سطح‌های بازار با K-Means.
5. **تشخیص آگهی‌های مشکوک:** GMM، Isolation Forest، DBSCAN، LOF و One-Class SVM.

## نتایج (روی مجموعه‌ی آزمون، ۶۹۶ آگهی)

| مدل | RMSE (log) | R² | خطای درصدی میانه |
|---|---|---|---|
| Gradient Boosting + سطح محله، آموزش بدون آگهی‌های مشکوک | 0.348 | 0.895 | 14.0% |
| Stacking | 0.357 | 0.889 | 15.3% |
| Ridge | 0.373 | 0.879 | 15.6% |
| Keras Wide & Deep | 0.494 | 0.788 | 18.7% |

**یافته‌های اصلی**

- متراژ به‌تنهایی حدود نیمی از تغییرات قیمت را توضیح می‌دهد و محله مهم‌ترین ویژگی است.
- روی این داده‌ی کوچک جدولی، شبکه‌ی عصبی از Ridge و Gradient Boosting ضعیف‌تر است.
- داده‌ی خراب سهم زیادی از خطای مدل دارد.

**محدودیت:** مدل‌های متعددی روی همین مجموعه‌ی آزمون مقایسه شده‌اند، پس عدد بهترین مدل کمی خوش‌بینانه است.

## نحوه‌ی اجرا

پیش‌نیاز: Python 3.10 یا بالاتر، Git و (برای دریافت داده) اینترنت. ابتدا ریپو را clone کنید و وارد پوشه‌ی آن شوید.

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

**در VS Code:** افزونه‌های Python و Jupyter را نصب کنید، نوت‌بوک را باز کنید، از **Select Kernel** محیط `.venv` را انتخاب کنید و **Run All** بزنید.

**در مرورگر:** دستور `jupyter notebook` را اجرا کنید.

اگر `tensorflow` روی نسخه‌ی Python شما نصب نشد، آن را از `requirements.txt` حذف کنید؛ نوت‌بوک برای فصل ۱۰ از مدل جایگزین scikit-learn استفاده می‌کند (نتایج آن بخش فرق خواهد داشت). Python 3.11 یا 3.12 هم گزینه‌ی مناسبی است.

فایل اصلی: `Tehran_House_Price_Regression.ipynb` (اجرای کامل چند دقیقه طول می‌کشد).

</div>
