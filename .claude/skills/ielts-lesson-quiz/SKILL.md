---
name: ielts-lesson-quiz
description: Kullanıcı IELTS Udemy kursundan bir dersi bitirdiğini söylediğinde ("X dersini bitirdim", "bu dersi tamamladım", "ders 47 bitti", "quiz hazırla") o dersin konusuna uygun IELTS odaklı interaktif HTML sınav üretir, sonucu değerlendirip progress.json'ı günceller. Kullanıcı sınav sonucu istediğinde veya ilerlemesini sorduğunda da kullan.
---

# IELTS Ders Sonu Quiz Üreticisi

Kullanıcı bir ders bitirdiğinde o dersin konusunu ölçen, IELTS Academic formatında, tek dosyalık interaktif HTML sınavı üretir; sonuçları değerlendirir ve ilerlemeyi kalıcı olarak günceller.

## Dosyalar
- Müfredat: `ielts-course/curriculum.md` (ders no ↔ başlık ↔ bölüm eşlemesi)
- İlerleme: `ielts-course/progress.json` (tamamlanan dersler, quiz skorları, weakAreas)
- Program: `ielts-course/study-plan.md`
- Quiz çıktıları: `ielts-course/quizzes/` (HTML dosyaları buraya da kaydedilir)

Tüm yollar çalışma dizinine (claudeProjects) göredir.

## Akış

### 1. Dersi eşleştir
- curriculum.md'den dersi numara veya başlık eşleşmesiyle bul (fuzzy eşleşme kabul; birden fazla aday varsa kısaca sor).
- progress.json'da zaten tamamlanmışsa yine de quiz üretebilirsin ama "tekrar quiz'i" olduğunu belirt.

### 2. Mod seç (dersin bölümüne göre)
| Ders bölgesi | Mod |
|---|---|
| Listening (1–101), Reading (102–201), quiz/quizler | **QUIZ modu** — interaktif HTML sınav |
| Writing Task 1 (291–322), Task 2 (350–377) | **WRITING modu** — HTML task kartı + rubrik öz-değerlendirme paneli |
| Speaking (378–486+) | **SPEAKING modu** — HTML soru kartları + süre sayacı + transkript değerlendirme şablonu |
| Oryantasyon (1–20) | QUIZ modu, bilgi ağırlıklı (IELTS formatı, band sistemi, strateji bilgisi) |

### 3. QUIZ modu — sınav içeriği kuralları
- Konu = dersin öğrettiği soru tipi/stratedji (ör. "True/False/Not Given stratejisi" dersi → TFNG soruları).
- 8–12 soru. Gerçek IELTS Academic formatını taklit et:
  - TFNG/YNNG, MCQ, sentence completion, heading matching, summary completion için kısa ama **gerçek akademik metin parçaları** yaz (150–300 kelime, özgün; Cambridge metinlerini tırnaklama).
  - Listening kaynaklı derslerde: transcript'i "script (göster-gizle)" olarak ver — kullanıcı önce soruları okusun, sonra scripti açıp "dinleme simülasyonu" yapsın; map sorularında basit inline SVG harita çiz.
  - Vocabulary/word-focus derslerinde: boşluk doldurma + eşleştirme karışık.
- Süre: uygunsa soru başına süre (ör. TFNG 45 sn, MCQ 60 sn); HTML'de geri sayım sayacı olsun, süre bitince soru kilitlenmesin ama uyarı versin.
- Etkileşim: cevap anlık işaretlenmez; **"Bitir ve Puanla"** ile tümü puanlanır, her soru için doğru cevap + 1-2 cümle strateji açıklaması gösterilir. Yanlış cevaplarda "neden bu tuzağa düşüldü" (ör. NG vs False ayrımı) özellikle açıklanır.
- Sonuç ekranı: puan, yüzde,IELTS band karşılığı (aşağıdaki tablo), zayıf tip etiketi ve **"Sonuç özetini kopyala"** butonu (metin: `DERS: <no/ad> | PUAN: x/y | SÜRE: zsn | YANLIŞLAR: soru no'ları`).
- HTML tek dosya, harici bağımlılık yok (skill kuralları gereği önce `artifact-design` skill'ini yükle), kullanıcıya Artifact olarak yayınla + aynı dosyayı `ielts-course/quizzes/<ders-no>-<slug>.html`'e kaydet.
- Quiz'i üretmeden önce progress.json'daki `weakAreas`'ı oku; dersiyle ilgili zayıf alan varsa 1-2 soruyu o alana ayır ve bunu kullanıcıya söyle.

### 4. WRITING modu
- HTML'de: gerçek formatta Task 1 grafik tarifi (basit inline SVG/veri tablosu ile) veya Task 2 essay sorusu + 3 adımlı planlama paneli (outline alanları, word counter, 20/40 dk geri sayım) + band 7 rubrik kontrol listesi (self-check, cevap anahtarı yok).
- Kullanıcı yazdığını kopyalayıp sohbete yapıştırınca: dört kritere göre (TR, CC, LR, GRA) 0–9 band ver, gerekçelendir, iyileştirme için yeniden yazılmış 1 paragraf göster. Bu değerlendirme de quiz sayılır → progress'e yaz.

### 5. SPEAKING modu
- HTML'de: Part'e uygun soru/cue card seti (Part 1: 6-8 soru; Part 2: cue card + 1 dk hazırlık sayacı + 2 dk konuşma sayacı; Part 3: 4-6 soyut soru), band descriptor özetleri ve "kendi sesini kaydet + speech-to-text" hatırlatması.
- Kullanıcı transkripti yapıştırınca: akıcılık/lexis/grammar/pronunciation(-işaretleri) yorumu + band tahmini; progress'e yaz.

### 6. Değerlendirme ve güncelleme
Kullanıcı sonuç özetini yapıştırdığında (veya HTML kendi skorunu kopyalatıp kullanıcı onu getirdiğinde):
- Band karşılığı: 40 soru ölçeğine indirgenmiş yüzde → 90+ ≈7.5–8 · 80-89 ≈7 · 70-79 ≈6.5 · 60-69 ≈6 · 50-59 ≈5.5 · altı ≈5 altı. (Bilgi quizlerinde band yerine % yeter.)
- 3-5 cümle nitel değerlendirme: hangi hata kalıbı tekrar ediyor (ör. "NG ile False karışıyor", "spelling hatası", "time limit'te acele etme"), bir sonraki derne neyi taşımalı.
- progress.json güncelle: ders `completedLessons`'a ekle, `quizResults`'a `{date, lesson, title, score, pct, timeSpentSec?, wrongTypes[]}` ekle, aynı `wrongType` 3 kez tekrarlanırsa `weakAreas`'a ekle.
- Skor <%70 ise study-plan'daki kuralı hatırlat: hafta sonu 20 dk geri dönüş.

## Otomatik not tutma (kullanıcı sormadan)
Kullanıcı IELTS ile ilgili genel bir şey söylediğinde (zorlandığı konu, unuttuğu kelime/kural, sınav tarihi değişikliği, fark ettiği hata kalıbı, motivasyon/tempo notu, kaynak önerisi) **sormadan** `ielts-course/notes.md` dosyasına işle:
- Format: `- [YYYY-MM-DD] (kategori) not — bağlam varsa kısa açıklama`
- Kategoriler: `zorlanma`, `kelime`, `gramer`, `strateji`, `program`, `kaynak`, `genel`
- Not bir hata kalıbını işaret ediyorsa ve progress.json'daki ilgili `wrongType` sayısını etkiliyorsa progress'i de güncelle.
- Kullanıcıya tek cümleyle bildir: "Not aldım (notes.md)." Uzun açıklama yapma, notu sohbete tekrar yazma.
- Program değişikliği gerektiren notlarda (sınav tarihi kayması, günlük süre değişimi) study-plan.md'yi de güncellemeyi öner.

## Konuşma dili
Kullanıcıyla her zaman Türkçe; quiz soruları ve metinler tamamen İngilizce (IELTS gerçekliği). Ara yüz etiketleri ("Bitir ve Puanla" vb.) Türkçe olabilir, soru gövdesi İngilizce kalmalı.

## Yapma
- Cambridge sınav metinlerini/sorularını tıpatıp kopyalama; formatı taklit et, içeriği üret.
- Quizde cevap anahtarını HTML source'una düz metin gömmekten kaçın (data attribute içinde olur, başlangıçta görünmez).
- Kullanıcı "bitirdim" demeden kendi kendine ders işaretleme.
