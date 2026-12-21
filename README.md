# ROI Brand Creator

[راهنمای فارسی](#راهنمای-فارسی)

A Persian-first, right-to-left tool for building a starter visual identity. Enter a brand name and choose an occupation or visual style, then turn a color or logo into a palette and preview Persian and Latin type together. It runs in the browser as a single HTML file.

## Run locally

Serve this folder with a static file server. With Python 3 installed, run the following command and open [localhost:8000](http://localhost:8000).

```sh
python -m http.server 8000 --bind 127.0.0.1
```

No build step, package installation, or API key is required. The interface is currently in Persian.

## What you can do

- Compare light, dark, and color-led palettes using a base color or colors extracted from a logo.
- Preview Persian and Latin font pairs with your own brand name and tagline, or search the included Google Fonts catalog.
- Use the advanced editor to adjust palette roles, check text contrast, and recolor selected areas of an image.
- Resume a draft in the same browser and export a palette PNG or an identity JSON file. The advanced editor also exports CSS, HEX, and RGB values.

## Storage and dependencies

On a standalone deployment, image processing and draft storage happen in the browser. Drafts are stored per site in local storage, and identity JSON can contain embedded image data. The sample account is a local preview. Real sign-in and account sync require a host integration via the `roi-identity-request` event.

Font previews request stylesheets and font files from Google Fonts when connected. The fonts are provided under their respective licenses. [Google Fonts](https://developers.google.com/fonts/)

## Contributing

Bug reports and pull requests are welcome. For a report, include your browser, device or viewport, the step where the problem occurs, and what you expected to happen. A sample with synthetic branding is enough to reproduce most issues.

## راهنمای فارسی

هویت‌ساز ROI یک ابزار مرورگری فارسی و راست‌به‌چپ برای ساخت هویت بصری اولیهٔ برند است. نام و شعار برند را وارد کنید، از رنگ یا لوگوی خودتان پالت بسازید و ترکیب فونت فارسی و لاتین را روی طرح ببینید.

۱. در صفحهٔ اول، اطلاعات برند و سبک را وارد کنید.

۲. در «رنگ و لوگو»، یک رنگ وارد کنید یا از تصویر رنگ بگیرید. سپس یکی از سه مسیر روشن، تیره و رنگ‌محور را انتخاب کنید.

۳. در «فونت»، جفت فونت را انتخاب کنید و از نتیجه خروجی PNG یا JSON بگیرید.

برای اجرای محلی، دستور بخش بالا را داخل همین پوشه اجرا کنید. پیش‌نویس در مرورگر همان دستگاه ذخیره می‌شود. نمایش فونت‌های وب به اینترنت نیاز دارد.


## License / مجوز

The project source code is available under the [MIT License](LICENSE). Fonts retain their respective licenses.

کد منبع پروژه تحت [مجوز MIT](LICENSE) منتشر شده است. فونت‌ها تابع مجوزهای خودشان هستند.
