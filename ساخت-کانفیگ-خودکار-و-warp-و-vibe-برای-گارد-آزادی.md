<div align="right" dir="rtl">

### **کانفیگ خودکار گارد آزادی چیست؟**  

کانفیگ خودکار گارد آزادی، یک فایل پیکربندی است که معمولاً بر روی وب سرور آپلود می‌شود. کاربران می‌توانند با وارد کردن **نشانی (URL)** این فایل در برنامه، **فرآیند پیکربندی خودکار** را فعال کنند.  

هنگام اتصال به اینترنت آزاد، برنامه این فایل را دریافت کرده و **بر اساس ارائه‌دهنده خدمات اینترنتی (ISP) کاربر، تنظیمات مناسب را انتخاب و اعمال می‌کند**. این فرآیند به کاربران امکان می‌دهد **بدون نیاز به انجام تنظیمات دستی، به اینترنت آزاد متصل شوند**.

### ساخت کانفیگ 
کانفیگ های خودتان رو آماده کنید!
خب اول از همه دو نوع کانفیگ پشتیبانی میشود یک warp و دو vibe
اول نام سرویس و سپس کانفیگ
نمونه کانفیگ وایب:
<div align="left" dir="ltr">
vibe,;,vless://192.168.1.1,....
</div>
نمونه کانفیگ وارپ:
<div align="left" dir="ltr">
warp,;,gool=true&scan=true&endpoint=188.5.1.5
</div>
و بصورت زیر در یک فایل json قرار میدهید با نام isp


<div align="left" dir="ltr">
<pre>
<code>
{
    "PUBLIC": [],
    "MCI": [
        "warp,;,gool=true&scan=true#WARP | GOOL",
        "vibe,;,vless:///"
    ],
    "IRANCELL": [
        "warp,;,gool=true&scan=true#WARP | GOOL",
        "vibe,;,vless:///"
    ],
    "RIGHTEL": [
        "warp,;,gool=true&scan=true#WARP | GOOL",
        "vibe,;,vless:///"
    ],
    "PISHGAMAN": [
        "warp,;,gool=true&scan=true#WARP | GOOL",
        "vibe,;,vless:///"
    ],
    "TCI": [
        "warp,;,gool=true&scan=true#WARP | GOOL",
        "vibe,;,vless:///"
    ],
    "other": [
        "warp,;,gool=true&scan=true#WARP | GOOL",
        "vibe,;,vless:///"
    ]
}
</code>
</pre>
</div>
برای هر ISP باید کانفیگ های خودتون رو تعریف کنید اگر کانفیگ رو داخل public قرار دهید برای همه ISP ها تست میشود در آخر و به لیست سرور ها نیز اضافه میشود.

</div>
