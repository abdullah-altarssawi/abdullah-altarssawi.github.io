منصة الترساوي — حزمة نشر جاهزة على GitHub Pages
1) ارفع محتويات الفولدر ده كما هي على جذر الريبو (مش الفولدر نفسه).
2) من Settings → Pages اختار: Source = Deploy from a branch، Branch = main، Folder = / (root).
3) اللينك هيبقى https://<user>.github.io/<repo>/ — كل المسارات نسبية (./) فمفيش حاجة تتغير.
4) التطبيق بعد أول فتحة بيكاش نفسه (sw.js) ويفتح أوفلاين. لو حدّثت الملفات، غيّر رقم CACHE في sw.js.
5) الملفات: index.html · app.js · app.css · assets/ (خطوط وصور) · icons/ · manifest.webmanifest · sw.js · .nojekyll
