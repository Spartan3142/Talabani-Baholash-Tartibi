# Talaba Baholash Tizimi

Ushbu Flowgorithm blok-sxema dasturi (`Talabani_Baholash_Tartibi.fprg`) talabaning to'rtta baholash mezoni bo'yicha to'plagan ballarini kiritishni tekshiradi hamda umumiy ball, foiz va yakuniy bahoni hisoblab chiqaradi.

## Umumiy ma'lumot

- **Dastur nomi:** `Talaba Baholash Tizimi`
- **Format:** Flowgorithm (`.fprg`, fayl versiyasi `4.2`)
- **Til:** O'zbekcha (so'rovlar, xatolik xabarlari va natija)

## Baholash mezonlari

`Main` funksiyasi to'rtta butun sonli (`Integer`) ballni so'raydi va har birini ruxsat etilgan oraliqqa mos kelguncha `while` sikli orqali tekshiradi:

| O'zgaruvchi | Mezon | Ruxsat etilgan oraliq |
| --- | --- | --- |
| `davomat` | Davomat balli | `0` – `10` |
| `uyga` | Uyga vazifa balli | `0` – `15` |
| `amaliy` | Amaliy mashg'ulot balli | `0` – `25` |
| `test` | Test balli | `0` – `30` |

**Maksimal umumiy ball:** `80`

## Hisoblash va baholash mezoni

1. **Umumiy ball (`jami`):**
   ```text
   jami = davomat + uyga + amaliy + test
   ```
2. **Foiz (`foiz`):**
   ```text
   foiz = jami * 100.0 / 80.0
   ```
3. **Baho (`baho`):**

| Foiz (`foiz`) | Baho (`baho`) |
| --- | --- |
| `>= 86` | `A'lo` |
| `>= 71` va `< 86` | `Yaxshi` |
| `>= 56` va `< 71` | `Qoniqarli` |
| `< 56` | `Qoniqarsiz` |

## Natija namunasi

```text
Umumiy ball: 72, Foiz: 90%, Baho: A'lo
```

## Ishga tushirish tartibi

1. [Flowgorithm](http://www.flowgorithm.org/) dasturini o'rnating.
2. `Talabani_Baholash_Tartibi.fprg` faylini Flowgorithm'da oching.
3. **Run** tugmasini bosing (yoki `F5`) va so'ralgan to'rtta ballni kiriting.
