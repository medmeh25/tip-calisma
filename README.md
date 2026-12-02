# tip-calisma

Komite sınavlarına hazırlanan tıp öğrencileri için Claude Code eklentisi: bir ana çalışma asistanı (Medical Master) ve 20 uzman ajan.

## Kurulum (kendi bilgisayarınızda)

Bu klasörü bir GitHub deposuna yükleyin, sonra Claude Code'da:

```
claude plugin marketplace add <github-kullanıcı-adı>/<depo-adı>
claude plugin install tip-calisma@tip-calisma
```

Yerel klasörden denemek için: `claude --plugin-dir /klasör/yolu/tip-calisma`

Anki ajanları, kuruluysa `anki@michaelprutkow` eklentisini kullanır (Anki + AnkiConnect gerekir).

## Kullanım

- Ana asistan: `/tip-calisma:calis` (ör. `/tip-calisma:calis bu PDF'i çalışalım`, `/tip-calisma:calis bugün ne çalışayım?`)
- Tek bir ajanı doğrudan çağırmak: "anatomy-tutor ile plexus brachialis'i anlat", "mcq-generator ile kardiyak döngüden 10 zor soru"

Takip dosyaları çalıştığınız klasörde `tip-takip/` altında tutulur: `tekrar-plani.md`, `yanlislar.md`, `ilerleme.md`.

## Ajanlar

| Ajan | Görevi |
|---|---|
| Medical Master (`/tip-calisma:calis`) | Diğer ajanları yönetir, akışları yürütür, ilerlemeyi takip eder |
| anatomy-tutor | Anatomik ilişkiler, innervasyon, arterler, klinik anatomi |
| histology-tutor | Preparatlar, boyalar, yapıların ayırt edilmesi |
| embryology-tutor | Gelişim haftaları ve anomaliler |
| physiology-tutor | Mekanizmalar ve neden-sonuç ilişkileri |
| biochemistry-tutor | Metabolik yolaklar, enzimler |
| pharmacology-tutor | İlaçlar, etki mekanizması, yan etkiler |
| pathology-tutor | Hastalık mekanizmaları, makroskopi ve mikroskopi |
| microbiology-tutor | Mikroorganizma karşılaştırmaları |
| immunology-tutor | İmmün mekanizmalar |
| clinical-case-agent | Klinik vaka sorma ve çözme |
| pdf-deep-reader | Sayfa sayfa eksiksiz analiz ve kapsama raporu |
| medical-visual-finder | Atlas ve mikroskopi görselleri (kaynak + lisans ile) |
| exam-predictor | Geçmiş sınavlara göre konu önem derecesi |
| mcq-generator | Beş şıklı öğretici ve zor sorular |
| anki-cloze-generator | Cloze kartları |
| image-occlusion-agent | Etiketli görsel kartları |
| spaced-repetition-agent | 1, 3, 5, 7, 13, 21. gün tekrarları |
| wrong-answer-tracker | Yanlış yapılan soruların takibi |
| medical-fact-checker | Tıbbi bilgi ve kaynak doğrulama |
| medical-translator | İngilizce kaynakların Türkçe açıklaması |

Tüm içerik eğitim amaçlıdır; klinik karar için kullanılmaz.
