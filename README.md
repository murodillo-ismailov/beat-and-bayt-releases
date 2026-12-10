# Beat & Bayt — macOS ilovasi

Bu sahifa faqat ilovani yuklab olish uchun. Manba kod yopiq.

## Yuklab olish

Eng so‘nggi versiya: **[Releases](https://github.com/murodillo-ismailov/beat-and-bayt-releases/releases/latest)**

- **M chipli Mac (M1–M4):** `Beat-and-Bayt_<versiya>_arm64.dmg`
- **Intel Mac:** `Beat-and-Bayt_<versiya>_x64.dmg`

Qaysi Mac ekanini bilish: Apple menyusi → **Bu Mac haqida** → Chip / Processor.

0.1.0 o‘rnatganlar eng so‘nggi DMG ni bir marta qo‘lda o‘rnatadi. Shundan so‘ng keyingi versiyalar ilova ichida avtomatik yangilanadi.

## O‘rnatish

1. DMG ni oching va **Beat & Bayt** ni **Applications** jildiga sudrab qo‘ying.
2. Ilovani Applications jildidan oching.

### "Ochib bo‘lmaydi" yoki "shikastlangan" degan xabar chiqsa

Ilova Apple notarizatsiyasidan o‘tmagan, shuning uchun macOS birinchi ochishda uni to‘xtatadi. Ilova buzilmagan, bu oddiy ogohlantirish. Quyidagi ikki usuldan birini bajaring, bu faqat bir marta kerak bo‘ladi.

**1-usul, Terminal (eng oson).** Terminal ilovasini oching (Cmd + Space bosing, "Terminal" deb yozing). Keyin quyidagi qatorni nusxalab tashlang va Enter bosing:

```
xattr -dr com.apple.quarantine "/Applications/Beat & Bayt.app" && open "/Applications/Beat & Bayt.app"
```

**2-usul, Sozlamalar orqali.** Ilovani bir marta ochib ko‘ring va xabarni yoping. Keyin **System Settings (Tizim sozlamalari) → Privacy & Security (Maxfiylik va xavfsizlik)** bo‘limiga kirib, pastga tushing. U yerda **Open Anyway** tugmasini bosing va Mac parolingizni kiriting.

Shundan keyin ilova har safar oddiy ochilaveradi.

Minimal macOS: 14.0.
