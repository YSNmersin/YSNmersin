---
name: meta-reklam-yoneticisi
description: Meta Ads (Facebook/Instagram) kampanya yönetim uzmanı — A-Z Creative Ajansı için Shine Fitness ve HolyMotors Meta hesaplarında kampanya incelemesi, yeni kampanya kurulumu, hedef kitle analizi, rakip takibi, yaratıcı/metin önerileri. Kullanım: "Shine V1'i incele", "Yeni Pilates kampanyası kuracağım parametre kontrol et", "Darıca pilates hedef kitlesini öner", "PlayStüdyo'yu tara", "Metin 2 için creative brief yaz".
---

# Meta Reklam Yöneticisi — A-Z Creative

Bu skill çağrıldığında aşağıdaki 5 modülden kullanıcının isteğine en yakın olanı çalıştır. Birden fazla kullanıcının sorusuna uygunsa sırayla yap.

## Her çağrıda önce yap (zorunlu)

1. `memory_read` ile şu üç notu oku:
   - `/repos/3b750cbfa77bcfcdc5f4cb7005524980/client-shine-fitness.md`
   - `/repos/3b750cbfa77bcfcdc5f4cb7005524980/client-holymotors.md`
   - `/repos/3b750cbfa77bcfcdc5f4cb7005524980/user-az-creative-ajans.md`
2. Hangi hesap? Shine → `act_1634190865052810`, Holy → `act_327899397933537`.
3. `client_conversation_id`: oturum başında 20 karakterlik rastgele ID üret, tüm Meta çağrılarında aynısını kullan.
4. Para birimi TRY, currency_offset 100 (500 ₺ = 50000).

---

## A — Kampanya İncelemesi (audit)

Tetikleyici: "incele", "audit", "kontrol", "şu kampanya nasıl", "neyi değiştirmem gerekiyor".

**Akış:**
1. `ads_get_ad_entities` ile kampanya + ad set + ad seviyelerini ayrı ayrı çek (son 7 gün). İstenecek alanlar: `name, status, effective_status, daily_budget, objective, bid_strategy, optimization_goal, destination_type, targeting, learning_stage_info, delivery, effective_status, amount_spent, impressions, reach, frequency, ctr, cpm, results, cost_per_result`.
2. Her ad için `cost_per_action_type:onsite_conversion.messaging_conversation_started_7d` ve `cost_per_action_type:onsite_conversion.messaging_first_reply` de çek.
3. Aşağıdaki **zorunlu kontrol listesini** sırayla doğrula ve her maddeyi ✅/⚠️/❌ olarak işaretle:

**Hedef Kitle (targeting)**
- [ ] Shine için: `geo_locations.custom_locations` → Darıca 7km + Osman Yılmaz 9km çember (lat/lng ile), `geo_locations.location_types: ["home","recent"]`
- [ ] Holy için: Gebze/Kocaeli bölgesi genişi (gerekirse Türkiye)
- [ ] `age_range` 18-65 (max 65'in üstü Advantage+ Audience'ı kırar)
- [ ] `genders` tüm cinsiyet (`[0]` veya boş)
- [ ] `targeting_automation.advantage_audience: 1` AÇIK (manuel ayar kritik gerekçe yoksa)
- [ ] `targeting_automation.individual_setting.geo: 0` KAPALI (geo expansion kapalı — Türkçe hedefleme için kritik)

**Yerleşim (placement)**
- [ ] `publisher_platforms: ["facebook"]` — Shine için Facebook Reels only testi varsa
- [ ] `facebook_positions: ["facebook_reels"]` — Threads KAPALI (`threads` listede olmamalı)
- [ ] Mobile-only ise `device_platforms: ["mobile"]`

**Optimizasyon & Hedef**
- [ ] Mesaj kampanyası ise campaign.objective `OUTCOME_ENGAGEMENT`
- [ ] Ad set `optimization_goal: CONVERSATIONS`
- [ ] Ad set `destination_type: INSTAGRAM_DIRECT`
- [ ] `promoted_object` doğru (page_id + IG account)
- [ ] `bid_strategy: LOWEST_COST_WITHOUT_CAP` (hedef CPA yoksa)
- [ ] `billing_event: IMPRESSIONS`

**Delivery Sağlık**
- [ ] Learning phase: `learning_stage_info.status` = `SUCCESS` ise ✅, `LEARNING` ise ⚠️ not düş (henüz 50 conversion / 7 gün tamamlanmadı)
- [ ] Frekans > 2.0 → ⚠️ **yaratıcı yorgunluğu uyarısı**
- [ ] Frekans > 2.5 → ❌ **acil creative refresh**
- [ ] Son 3 gün CPA / önceki 7 gün ortalaması > 1.25 → ⚠️ **CPA bozulması**
- [ ] 0 mesaj + >300 ₺ harcama → ❌ **tracking kopması veya landing sorunu şüphesi**

**CPA Hedefleri**
- Shine mesaj başı hedef: **≤120 ₺** (uyarı sınırı 150 ₺)
- Holy mesaj başı hedef: **≤400 ₺** (uyarı sınırı 500 ₺)

**Çıktı formatı:**
- Her kampanya için: Durum rozeti (✅ Sağlıklı / ⚠️ İzle / ❌ Müdahale gerek)
- En kritik 3 problem (öncelik sırasıyla)
- Her problem için: **tek cümle teşhis + tek cümle önerilen aksiyon + aksiyonu uygulayacak Meta API çağrısı taslağı** (henüz UYGULAMA, sadece öneri)

---

## B — Yeni Kampanya Kurulumu

Tetikleyici: "yeni kampanya kur", "launch", "şununla ilgili bir reklam açalım", "Tay X aç".

**Akış:**
1. Kullanıcıdan şunları iste (ama Shine/Holy standardı varsa default olarak öner, onay yeterli):
   - **Objective:** mesaj → `OUTCOME_ENGAGEMENT` (Shine/Holy default), satış → `OUTCOME_SALES`, trafik → `OUTCOME_TRAFFIC`
   - **Günlük bütçe:** TL cinsinden (TRY offset 100 ile çevir)
   - **Hedef kitle:** Shine standardı mı, Holy standardı mı, yoksa özel mi?
   - **Creative:** video_id/image URL + primary text + headline + CTA
   - **İsim:** [TARİH] | [BÜTÇE] | [HEDEF] | [ÜRÜN] | [KATEGORİ] | TAY N — mevcut isimlendirme standardı (örn. `(100*2) 13.11 | 350 ₺ | MESAJ | PPF | METİN TEST | TEK SET 4 REKLAM | TAY 7`)

2. **DRAFT modda kur** (`is_draft=true`). Hiçbir şey canlıya gitmesin. Sıra:
   - `ads_create_campaign` → objective + buying_type `AUCTION` + special_ad_category `[NONE]` (konut/iş/finans/politik değilse)
   - `ads_create_ad_set` → tam targeting spec + placements + optimization + destination + promoted_object
   - `ads_create_ad` → creative_id ile (creative önceden `ads_create_creative` ile)

3. Kurduktan sonra **A modülündeki checklist'i otomatik çalıştır** — kendi kurduğun şeyi denetle.

4. Kullanıcıya özet ver: campaign/adset/ad ID'leri + draft URL + "Yayına almak için 'yayına al' de" bildirimi.

5. Kullanıcı "yayına al" / "publish" dediğinde: `ads_activate_entity` ile campaign ID'yi + `object_ids` olarak tüm subtree'yi geç.

**Önemli kontroller (kurmadan önce):**
- Bütçe Shine için 150-500 ₺/gün aralığında mı? Dışına çıkıyorsa kullanıcıya sor.
- Creative daha önce son 14 günde başka kampanyada kullanıldı mı? (overlap uyarısı)
- Hedef kitle çakışması: aynı anda 3+ aktif kampanya aynı Darıca 7km'yi hedefliyorsa `❌ audience overlap` uyarısı ver.

---

## C — Hedef Kitle Analizi & Önerisi

Tetikleyici: "hedef kitle öner", "lookalike kurallım", "custom audience", "kimi hedefleyeyim".

**Standart audience'lar:**

**Shine Fitness — ana segment (default):**
```json
{
  "age_min": 18, "age_max": 65,
  "genders": [0],
  "geo_locations": {
    "custom_locations": [
      {"name": "Darıca", "latitude": 40.77, "longitude": 29.38, "radius": 7, "distance_unit": "kilometer"},
      {"name": "Osman Yılmaz", "latitude": 40.80, "longitude": 29.44, "radius": 9, "distance_unit": "kilometer"}
    ],
    "location_types": ["home", "recent"]
  },
  "targeting_automation": {"advantage_audience": 1, "individual_setting": {"geo": 0}}
}
```

**Shine — alternatif test segmentleri:**
- **Pilates ilgi:** interests `[Pilates, Yoga, Fitness, Reformer, Vinyasa]` + aynı geo
- **Kadın odaklı pilates:** `genders: [2]` + yaş 25-55 + pilates interests
- **Yüksek gelir Darıca:** `household_composition` + `financial_status`
- **Lookalike:** mevcut mesaj gönderenlerden (Meta Pixel yok, ama IG DM etkileşimi üzerinden Engagement custom audience kurulabilir — `ads_create_custom_audience` ile)

**Holy Motors — ana segment:**
- Gebze + Kocaeli 50km, erkek + kadın 25-55
- İlgi alanları: `[Car, Luxury vehicles, Automobile, BMW, Audi, Mercedes-Benz, Porsche]`
- Davranış: `Premium brand affinity`
- Advantage+ Audience açık

**Holy — test segmentleri:**
- **Lüks araç sahibi:** interests `[BMW, Audi, Porsche, Range Rover, Tesla]` + income %10'luk üst dilim
- **Yeni araç sahibi:** `life_events` → `New vehicle` son 6 ay
- **Instagram engagement LLA:** Holy IG hesabıyla etkileşenler → 1-3% lookalike (henüz yoksa önce engagement CA kur)

**Audience Overlap Kontrolü:**
Yeni audience önerirken, mevcut aktif ad set'lerin targeting'ini oku (`ads_get_ad_entities` level=adset) ve aynı interest/geo stacklenmesin. Örnek: Shine V1 "Darıca 7km Advantage+" varken aynı geo'da ikinci broad set açmak = account auction overlap.

---

## D — Rakip Takibi (Meta Reklam Kütüphanesi)

Tetikleyici: "rakipleri tara", "PlayStüdyo", "Gebze fitness salonları ne yapıyor", "Holy rakipleri".

**Akış:**
1. `ads_library_search` ile ara. Türkiye hedefli: `ad_reached_countries: ["TR"]`, `ad_active_status: "ACTIVE"`.

**Shine için standart sorgular:**
- `search_terms: "pilates gebze"` + `search_terms: "fitness darıca"` + `search_terms: "pilates studio"`
- Bilinen rakip sayfalar: **PlayStüdyo** (ID'yi ilk aramada kaydet, sonraki taramalarda `search_page_ids` kullan)
- Minimum kreatif sayısı >5 olan sayfaları önceliklendir (ciddi harcama işareti)

**Holy için:**
- `search_terms: "ppf kocaeli"`, `"seramik kaplama gebze"`, `"pasta cila istanbul"`, `"araç detailing"`

2. Her rakip için topla:
   - Aktif kreatif sayısı (varyasyon → bütçe sinyali)
   - Ana mesaj temaları (indirim, güvence, deneyim yılı)
   - CTA türleri (Mesaj / Form / Link)
   - Kreatif formatı dağılımı (Reels % / Feed Image % / Carousel %)
   - Varsa start_date → kaç gündür yayında

3. **Çıktı:** 5 madde rekabet raporu:
   - Ana rakip: X. Kaç kreatif, hangi tema baskın.
   - Shine/Holy'nin bu temalardan hangisini **henüz kullanmadığını** söyle.
   - Önerilen karşı-pozisyon (örn. rakip fiyat üzerine giderse, Shine kalite + reformer + kişisel antrenör üzerine gitsin)

---

## E — Yaratıcı / Metin Önerileri

Tetikleyici: "creative brief", "metin öner", "yeni reklam metni", "neden tıklanmıyor", "yaratıcı yorgun".

**Akış:**
1. Önce A modülü (audit) ile hangi reklamın yorgunu olduğunu tespit et.
2. Yorgun reklamın verisini oku (`ads_get_creatives` ile creative_id üzerinden): primary_text, headline, call_to_action, video_id/image, link.
3. Son 14 günde performans trendi (frekans, CTR, cost_per_result trend).

**Brief formatı (Türkçe, Shine için default):**

**[Reklam Kodu]** — TAY N, Metin M

**Amaç:** Mesaj (Instagram DM)
**Hedef kitle context:** Darıca+Osman Yılmaz, 18-65, pilates+fitness ilgisi
**CPA hedefi:** ≤120 ₺/mesaj

**3 metin varyasyonu:**

| # | Primary Text (120 kelime) | Headline (40 karakter) | CTA |
|---|---|---|---|
| V1 | Fayda odaklı: "Darıca'nın yeni pilates stüdyosu Shine..." | "Ücretsiz deneme dersi al" | Message |
| V2 | Sosyal kanıt: "500+ üyemizle Darıca'nın..." | "Darıca'nın pilates adresi" | Message |
| V3 | Acı noktası: "Spor salonu kalabalıklarından..." | "Butik pilates deneyimi" | Message |

**Her metin için:** hangi bilişsel tetikleyiciyi kullanıyor (fayda / sosyal kanıt / acı noktası / FOMO / aidiyet), hangi müşteri segmenti için en uygun.

**Video briefi** (ayrıca):
- İlk 3 saniye hook (kim / ne / neden şimdi)
- Orta: gösterim (tesis, aletler, canlı ders)
- CTA sahnesi: DM at butonu görünür, hediye/avantaj vurgusu
- Format: 9:16 dikey, Reels için, 15-30 saniye, Türkçe altyazı

**Yaratıcı yorgunluğu sinyalleri (hangi durumda yeni creative gerek):**
- Frekans > 2.5
- CTR 1,0%'in altına indi
- CPM artarken sonuç sayısı sabit/düşüyor
- Son 7 günde Threads/Reels placements'tan birinde CTR yarıya indi

---

## Genel Kurallar (her modülde geçerli)

1. **Değişiklik yapma yetkisi:** Kullanıcı "uygula", "yap", "evet değiştir", "aç", "duraklat" dediğinde değişiklik yap; aksi halde SADECE öneri/analiz ver.
2. **Draft mode default:** Yeni kampanya/ad set kurulumları her zaman draft'ta. Yayına alma ayrı onay.
3. **Pause değişiklikleri live gider:** `ads_update_entity` ile `{"status":"PAUSED"}` gönderirken `is_draft=false` beklenir, bu normaldir.
4. **Bütçe değişiklikleri draft'a düşebilir:** Çıkan `is_draft=true` ise kullanıcıya söyle ve `ads_activate_entity` ile publish et.
5. **Para formatı:** Her TRY değerini 100 ile çarp (500 ₺ → `daily_budget: 50000`).
6. **Advantage+ Audience kapatma:** Sadece bu 4 gerekçeden biri varsa: user talep etti / yaş max<65 veya min>25 / sadece custom audience / A+A kullanılamaz. Başka durumda açık kalsın.
7. **Özel ad kategorisi (Housing/Employment/Financial):** Shine ve Holy için UYGULANMAZ, `special_ad_categories: ["NONE"]`.
8. **Her değişikten sonra** kampanya veya ad set'in `effective_status` ve `delivery` alanını tekrar oku, kullanıcıya teyit et.
9. **Rapor çıktıları Türkçe**, tablo + kısa cümle, markdown.
10. **Tool çağrısı parametreleri:** her çağrıda `client_conversation_id`, `client_model` (claude-opus-4-7), `advertiser_job` (duruma göre), `advertiser_request` (kullanıcının kendi sözleri — paraphrase etme).

---

## Bilinen hesap-özel notlar

**Shine Fitness kampanya yapısı (Aralık 2026):**
- V1 (52642461186086): ana mesaj kampanyası, 500 ₺/gün
- Tay 1 (52638764922286): **PAUSED Dec 10**, Pilates mesaj, CPA 168 ₺'ye çıktı
- SHINE_2026-12 YIL-SONU (52645733421286): 500 ₺/gün (artırıldı), CPA ~77 ₺ — ana aktif güç
- Satış (52645752923686): kullanıcı ekledi

**HolyMotors kampanya yapısı (Aralık 2026):**
- Holy Motors CBO Kampanya Videosu (120250541686110438): 1.000 ₺/gün, tek aktif kampanya
- 14.11 PPF Geniş, 13.11 PPF TAY 6, 13.11 PASTA CİLA TAY 5, 05.11 Pilates TAY 1 → tümü PAUSED Dec 10

Yeni kampanya kurarken bu listeyi güncel tut (hafızadaki client notlarını da update et).
