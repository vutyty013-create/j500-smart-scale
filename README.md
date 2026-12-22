# J-500 Smart Scale — Mini App & QR Code Studio

កម្មវិធីតាមដានទម្ងន់ និងវិភាគ BMI ស្តង់ដារអាស៊ី (ភាសាខ្មែរ) ដែលរចនាឡើងសម្រាប់ **ឯកជនភាព 100%**។

## 🔒 ឯកជនភាព (គ្មានម៉ាស៊ីនមេ / Zero Backend)
- ទិន្នន័យទម្ងន់ កម្ពស់ និងប្រវត្តិទាំងអស់ ត្រូវបានរក្សាទុក **តែក្នុងទូរស័ព្ទភ្ញៀវរៀងៗខ្លួន (`localStorage`)** ប៉ុណ្ណោះ។
- ប្រសិនបើបើកក្នុង Telegram Mini App ទិន្នន័យអាចសមកាលកម្មជាមួយ **Telegram CloudStorage ផ្ទាល់ខ្លួនរបស់ភ្ញៀវ** (ហើយភ្ញៀវអាចបិទទៅ `Local Only` ឬលុបទិន្នន័យទាំងអស់បានគ្រប់ពេល)។
- ម្ចាស់ម៉ាស៊ីន ឬអ្នកអភិវឌ្ឍន៍ **មិនមានម៉ាស៊ីនមេ និងមិនអាចមើលឃើញទិន្នន័យភ្ញៀវឡើយ។**

## 🌐 ទំព័រសំខាន់ៗ
- `index.html` — កម្មវិធី J-500 Smart Scale (Telegram Mini App / Mobile Web App)
- `qr.html` — កម្មវិធីបង្កើត & បោះពុម្ព **QR Code Poster** សម្រាប់ដាក់លើម៉ាស៊ីនស្កេន J-500 (ដំណើរការ Offline ដោយប្រើ `vendor/qrcode.js`)
- `assets/j500-qr.svg` & `assets/j500-qr.png` — ឯកសារ QR Code ដែលបានបង្កើតរួចស្រេចសម្រាប់តំណភ្ជាប់ GitHub Pages

## 📲 ការភ្ជាប់ជាមួយម៉ាស៊ីនស្កេន J-500 (Dynamic QR)
ម៉ាស៊ីនស្កេនអាចបង្កើត QR Code ដែលភ្ជាប់ទម្ងន់ & កម្ពស់ជា query parameters:

```text
https://vutyty013-create.github.io/j500-smart-scale/?w=62.5&h=168&m=01
```

ពេលភ្ញៀវស្កេន QR នេះ កម្មវិធីនឹងបំពេញទម្ងន់ & កម្ពស់ចូលក្នុងទូរស័ព្ទភ្ញៀវដោយស្វ័យប្រវត្តិ រួចលុប `?w=...&h=...` ចេញពី URL ភ្លាមដើម្បីឯកជនភាព។

## 🤖 ការភ្ជាប់ជាមួយ Telegram Bot (`@BotFather`)
1. បើក GitHub Pages (Settings → Pages → Branch: `main` / `/ (root)`)
2. តំណភ្ជាប់ HTTPS របស់អ្នកគឺ `https://vutyty013-create.github.io/j500-smart-scale/`
3. ទៅកាន់ `@BotFather` លើ Telegram → `/newbot` ឬ `/mybots` → **Bot Settings** → **Menu Button** / **Configure Mini App** រួចបិទភ្ជាប់ URL ខាងលើ។
4. កែប្រែ `PARTNER_TELEGRAM_URL` និង `STATIONS` ក្នុង `index.html` តាមព័ត៌មានពិតរបស់អ្នក។
