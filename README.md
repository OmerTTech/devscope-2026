# DevScope 2026 — "AI Əsrində Developer"

**Stack Overflow Developer Survey 2026** məlumatları əsasında AI-ın developer peşəsinə təsirini 9 paneldə göstərən data analytics layihəsi.

**N = 28.941 iştirakçı · 109 ölkə** — xam məlumat 39 sütunlu CSV.

| Excel versiyası | Power BI versiyası |
|:---:|:---:|
| ![Excel infografik](DevScope_2026_Excel.png) | ![Power BI dashboard](DevScope_2026-PBIX.png) |
| Faiz əsaslı 9 panel | Eyni məlumatla Power BI dashboardı |

---

## Əsas nəticələr

| # | Göstərici | Nəticə | Məxrəc (N) |
|---|-----------|--------|------------|
| 1 | AI alətlərindən istifadə edən developerlər | **91,3%** | 28.941 |
| 2 | 6+ il təcrübəsi olanlarda AI istifadəsi | **94,0%** | 13.779 |
| 3 | Professional təcrübəsi olmayanlarda AI istifadəsi | 81,3% | 1.635 |
| 4 | Ən çox istifadə olunan alət — Anthropic Claude Code | **34,0%** | 19.167 |
| 5 | İkinci — GitHub Copilot | 15,1% | 19.167 |
| 6 | AI-ın yazdığı koda etimad edənlər (tam + əsasən) | **16,1%** | 10.124 |
| 7 | AI koduna heç etimad etməyənlər | 19,9% | 10.124 |
| 8 | Ən geniş yayılmış dil — Python | 62,7% | 28.941 |
| 9 | JavaScript / SQL | 61,3% / 50,8% | 28.941 |
| 10 | Gələcəkdə daha çox kod gözləyənlər | **60,0%** | 19.924 |
| 11 | Daha az kod gözləyənlər | 8,2% | 19.924 |
| 12 | Ən çox iştirakçı: ABŞ / Hindistan / Almaniya | 2.657 / 2.583 / 1.890 | 28.941 |

> Məxrəclər fərqlidir, çünki bütün suallar hamıya verilməyib: etimad sualına
> 10.124, iş yükü sualına 9.799, gözlənti sualına 19.924, "ən çox istifadə etdiyin
> alət" sualına 19.167 nəfər cavab verib. Boş cavablar məxrəcə daxil edilmir və
> hər panelin altında həmin panelin N-i yazılıb.

---

## Fayllar

| Fayl | Nə |
|------|-----|
| `devscope_2026.csv` | Təmizlənmiş məlumat dəsti — 28.941 sətir × 39 sütun |
| `DevScope_2026.pbix` | Power BI dashboardı — bütün hesablamalar və ölçülər |
| `DevScope_2026-PBIX.png` | Power BI versiyasının ekran görüntüsü |
| `DevScope_2026_Excel.png` | Excel-də hazırlanmış infografik |
| `DevScope_2026_LinkedIn.md` | LinkedIn paylaşımı üçün mətn |

---

## Metodologiya

1. **Yükləmə** — xam sorğu məlumatı (39 sütun) yükləndi, sütun tipləri və boş
   cavablar yoxlanıldı.
2. **Təmizləmə** — kateqorik cavablar vahid yazılışa gətirildi (boşluq/simvol
   fərqləri), `<em>` kimi HTML qalıqları təmizləndi.
3. **Çoxseçimli suallar** — "istifadə etdiyin dillər" kimi çoxseçimli suallar ayrı
   0/1 sütunlarına bölündü: `uses_python`, `uses_javascript`, `uses_typescript`,
   `uses_java`, `uses_csharp`, `uses_cpp`, `uses_go`, `uses_rust`, `uses_php`,
   `uses_sql`. Faiz hesablanarkən məxrəc bütün cavab verənlər götürüldü.
4. **Qruplaşdırma** — təcrübə (`code_yrs`), yaş (`age_range`), ölkə (`country`),
   AI istifadəsi (`ai_user`) üzrə kəsişmələr hesablandı.
5. **Yuvarlaqlaşdırma** — bütün faizlər bir onluğa yuvarlaqlaşdırılıb; yuvarlaqlaşmadan
   yaranan fərq ±0,1 faiz bəndindən böyük deyil.
6. **Vizuallaşdırma** — eyni məlumat dəsti ilə iki versiya: Excel-də panel-panel
   infografik və Power BI dashboardı.

**Alətlər:** Microsoft Excel (təmizləmə, faiz hesablamaları, infografik) ·
Power BI Desktop (dashboard).

---

## Rəqəmləri yoxlamaq

### Excel-də

`devscope_2026.csv` faylını Data → From Text/CSV ilə açın. `ai_user` sütununda
1 = AI aləti istifadə edir, 0 = etmir. `=AVERAGE(ai_user)` → **0,913**.
`ai_trust` sütununda `COUNTIF` ilə payları, `code_yrs` üzrə isə `AVERAGEIFS` ilə
təcrübə qruplarını yoxlaya bilərsiniz.

### Power BI-da

`DevScope_2026.pbix` faylını açın — Data görünüşündə bütün sütunlar, Report
görünüşündə isə 9 panel və onların ölçüləri var.

### Sürətli yoxlama skripti (istəyə bağlı — layihədə Python istifadə olunmayıb)

```python
import csv

rows = list(csv.DictReader(open("devscope_2026.csv", encoding="utf-8")))

print(len(rows))                                        # 28941
print(len(rows[0]))                                     # 39
print(round(100 * sum(r["ai_user"] == "1" for r in rows) / len(rows), 1))  # 91.3
```

---

## Mənbə və lisenziya

- **Məlumat:** Stack Overflow Developer Survey 2026 — [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)
  lisenziyası ilə yayımlanır. Bu repoda məlumat dəsti yalnız təhlil məqsədi ilə
  verilib; istifadə edərkən mənbəyi göstərin.
- **Hesablamalar, qrafiklər və mətn:** Ömər Tapdıqov.

## Müəllif

**Ömər Tapdıqov** — Bakı Biznes Universiteti, VSA fənni üzrə layihə.
Müəllim: Ramin Kazımov.
