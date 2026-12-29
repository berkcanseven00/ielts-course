# IELTS Course — Claude Code IELTS Çalışma Sistemi

Udemy IELTS Academic (Band 7) kursunu Claude Code ile takip eden kişisel bir çalışma sistemi: müfredat, 8 haftalık program, ilerleme takibi ve her ders sonunda interaktif HTML quiz üreten bir Claude Code skill'i.

## İçerik

| Dosya | Açıklama |
|---|---|
| `curriculum.md` | Kursun tam müfredatı — ders no ↔ başlık ↔ bölüm eşlemesi |
| `study-plan.md` | 8 haftalık Academic Band 7 çalışma programı (günlük rutin + haftalık plan) |
| `progress.json` | İlerleme takibi: tamamlanan dersler, quiz skorları, zayıf alanlar |
| `notes.md` | Otomatik tutulan çalışma notları (zorlanma, kelime, gramer, strateji…) |
| `quizzes/` | Üretilen quiz HTML dosyaları |
| `.claude/skills/ielts-lesson-quiz/SKILL.md` | Claude Code skill'i — ders bitince quiz/sınav üretir, sonucu değerlendirir, ilerlemeyi günceller |

## Nasıl çalışır

1. `ielts-course/` klasörünü içeren bir çalışma dizininde Claude Code açılır.
2. Skill, `.claude/skills/ielts-lesson-quiz/` altında otomatik yüklenir.
3. Bir ders bitirildiğinde **"ders 47 bitti"** / **"bu dersi bitirdim"** demek yeterli:
   - Listening/Reading dersleri → interaktif HTML quiz (süre sayacı, anlık puanlama, IELTS band karşılığı)
   - Writing dersleri → task kartı + band 7 rubrik self-check
   - Speaking dersleri → cue card seti + süre sayaçları + transkript değerlendirme
4. Sonuç yapıştırılınca `progress.json` güncellenir; tekrar eden hata kalıpları `weakAreas`'a işlenir ve sonraki quizlere taşınır.

## Kurulum

```bash
git clone <repo-url>
# klasörü Claude Code çalışma dizininin altına yerleştir:
#   <çalışma-dizini>/ielts-course/
#   <çalışma-dizini>/.claude/skills/ielts-lesson-quiz/SKILL.md
```

`ielts-course` klasörü ile `.claude/skills` klasörü aynı çalışma dizininin altında olmalı (skill, yolları çalışma dizinine göre çözüyor).

## Gereksinimler
- Claude Code (skill desteğiyle)
- Tarayıcı (quizler tek dosyalık HTML, harici bağımlılık yok)
