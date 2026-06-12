# ProteinBar_Datathon2026
 
BTK Akademi & Google & Girişimcilik Vakfı işbirliğiyle düzenlenen **Datathon 2026** yarışması için hazırlanan çözüm reposu.
 
## Görev
 
Öğrencilerin akademik, teknik, proje ve mülakat süreçlerine ait verilerden yola çıkarak `career_success_score` (kariyer başarı skoru) tahmini yapan bir regresyon modeli geliştirmek. Değerlendirme metriği: **MSE**.
 
## Takım
 
| İsim |
|---|
| Büşra Dereli |
| Altyn Baktybekova |
| Rojin Topuz |
 
## İçindekiler
 
- `notebooks/` – EDA, ön işleme, modelleme adımları
- `data/` – train / test / sample_submission dosyaları
- `submissions/` – oluşturulan tahmin dosyaları
## Yaklaşım
 
- Eksik veri analizi ve koşullu/median doldurma stratejileri
- Kategorik değişkenler için encoding
- `mentor_feedback_text` alanı için TF-IDF tabanlı metin özellikleri
- LightGBM / XGBoost ile model eğitimi ve K-Fold cross-validation
