# Postlar-layklar-sxemasiga-denormalizatsiyani-ataylab-qo-llash
Quyida `foydalanuvchilar`, `postlar` va `layklar` sxemasi asosida **normallashtirilgan poydevor**, **denormalizatsiya (`layklar_soni` + trigger)**, **`MATERIALIZED VIEW`**, hamda denormalizatsiya qachon oqlanishi va qachon qilmaslik kerakligi haqidagi to'liq PostgreSQL yechimi keltirilgan.

---

### 1. Normallashtirilgan poydevor va `COUNT` so'rovi

Boshlang'ich holatda layk soni alohida ustunda saqlanmaydi — har safar `layklar` jadvalidan `COUNT(*)` orqali hisoblanadi. `layklar` jadvalida `(foydalanuvchi_id, post_id)` kompozit `PRIMARY KEY` bir foydalanuvchining bitta postga bir martadan ortiq layk bosishini taqiqlaydi.

```sql
CREATE TABLE foydalanuvchilar (
    id              BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    foydalanuvchi   VARCHAR(80) NOT NULL UNIQUE,
    yaratilgan_vaqt TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE postlar (
    id              BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    muallif_id      BIGINT NOT NULL REFERENCES foydalanuvchilar(id) ON DELETE CASCADE,
    sarlavha        VARCHAR(200) NOT NULL,
    matn            TEXT NOT NULL,
    yaratilgan_vaqt TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE layklar (
    foydalanuvchi_id BIGINT NOT NULL REFERENCES foydalanuvchilar(id) ON DELETE CASCADE,
    post_id          BIGINT NOT NULL REFERENCES postlar(id) ON DELETE CASCADE,
    yaratilgan_vaqt  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (foydalanuvchi_id, post_id)
);

-- Normallashtirilgan holatdagi COUNT so'rovi:
-- Har bir post bo'yicha haqiqiy layklar sonini layklar jadvalidan hisoblaydi.
SELECT
    p.id AS post_id,
    p.sarlavha,
    COUNT(l.foydalanuvchi_id) AS layklar_soni
FROM postlar p
LEFT JOIN layklar l ON l.post_id = p.id
GROUP BY p.id, p.sarlavha
ORDER BY p.id;

```

---

### 2. Denormalizatsiya: `layklar_soni` ustuni va `INSERT`/`DELETE` triggeri

Ko'p o'qiladigan postlar lentasida (`feed`) har safar `layklar` jadvalini `GROUP BY` / `COUNT` qilish o'rniga `postlar.layklar_soni` ustunini qo'shamiz va uni o'sha tranzaksiyada trigger orqali yangilaymiz.

```sql
-- ============================================================================
-- DENORMALIZATSIYA 1: postlar.layklar_soni + TRIGGER
-- Asoslovchi shart: Postlar lentasi juda ko'p o'qiladi (read-heavy), har bir
-- post kartochkasida layk soni ko'rsatiladi va katta jadvallarda takroriy
-- COUNT/JOIN o'qishni tezlashtirish talab etiladi.
-- Qabul qilinadigan yaxlitlik riski: Ma'lumot ikki joyda (layklar satrlari va
-- postlar.layklar_soni) turadi. Trigger o'sha tranzaksiyada ishlasa ham,
-- cheklov/migratsiya/xato yoki eski ma'lumot migratsiyasida kesh qiymati
-- haqiqiy qatorlar sonidan tafovut qilib qolish (drift) ehtimoli mavjud;
-- vaqti-vaqti bilan audit/reconcile qilish talab etiladi.
-- ============================================================================

ALTER TABLE postlar
    ADD COLUMN layklar_soni BIGINT NOT NULL DEFAULT 0 CHECK (layklar_soni >= 0);

-- Mavjud ma'lumotlar bo'lsa, boshlang'ich keshni sinxronlash:
UPDATE postlar p
SET layklar_soni = (
    SELECT COUNT(*) FROM layklar l WHERE l.post_id = p.id
);

CREATE OR REPLACE FUNCTION fn_sync_post_layklar_soni()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        UPDATE postlar
        SET layklar_soni = layklar_soni + 1
        WHERE id = NEW.post_id;
        RETURN NEW;
    ELSIF TG_OP = 'DELETE' THEN
        UPDATE postlar
        SET layklar_soni = GREATEST(layklar_soni - 1, 0)
        WHERE id = OLD.post_id;
        RETURN OLD;
    END IF;
    RETURN NULL;
END;
$$;

CREATE TRIGGER trg_layklar_insert_delete
AFTER INSERT OR DELETE ON layklar
FOR EACH ROW
EXECUTE FUNCTION fn_sync_post_layklar_soni();

```

---

### 3. Og'irroq agregat uchun `MATERIALIZED VIEW` va `REFRESH`

Foydalanuvchi olgan jami layklar soni (bir nechta `JOIN` va `GROUP BY` talab qiluvchi analitik/reyting agregati) real vaqtda har soniya yangilanishi shart bo'lmagan hisobot uchun `MATERIALIZED VIEW` ko'rinishida saqlanadi.

```sql
-- ============================================================================
-- DENORMALIZATSIYA 2: MATERIALIZED VIEW (foydalanuvchi bo'yicha jami layklar)
-- Asoslovchi shart: Bir nechta jadvalni birlashtiruvchi og'irroq agregat
-- hisob-kitob (qimmat skanerlash) va real vaqt bo'lmagan (near-real-time /
-- davriy yangilanadigan) reyting yoki hisobot sahifasi.
-- Qabul qilinadigan yaxlitlik riski: Materialized view — bu "muzlatilgan"
-- (stale) kesh. REFRESH bajarilmaguncha yangi qo'yilgan yoki o'chirilgan
-- layklar ko'rinmaydi (vaqtinchalik eskirgan/noaniq natija).
-- ============================================================================

CREATE MATERIALIZED VIEW mv_foydalanuvchi_jami_layklar AS
SELECT
    f.id AS foydalanuvchi_id,
    f.foydalanuvchi,
    COUNT(p.id) AS postlar_soni,
    COALESCE(SUM(p.layklar_soni), 0) AS jami_olingan_layklar
FROM foydalanuvchilar f
LEFT JOIN postlar p ON p.muallif_id = f.id
GROUP BY f.id, f.foydalanuvchi;

-- CONCURRENTLY rejimida o'qishni bloklamasdan yangilash uchun unikal indeks:
CREATE UNIQUE INDEX idx_mv_foydalanuvchi_jami_layklar_id
    ON mv_foydalanuvchi_jami_layklar (foydalanuvchi_id);

-- Yangilash (REFRESH):
-- 1) Oddiy (qayta hisoblash):
REFRESH MATERIALIZED VIEW mv_foydalanuvchi_jami_layklar;

-- 2) O'qish so'rovlarini bloklamasdan yangilash (unikal indeks mavjud bo'lganda):
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_foydalanuvchi_jami_layklar;

```

---

### 4. Qachon denormalizatsiya QILMASLIK kerak?

```sql
-- ============================================================================
-- QACHON DENORMALIZATSIYA QILMASLIK KERAK?
-- 1. Loyiha boshida (MVP / erta bosqich): Real yuklama va sekin so'rovlar
--    hali o'lchanmagan bo'lsa, murakkablik va kesh tafovuti xavfini ortiqcha
--    qo'shish o'rniga toza normallashtirilgan sxemadan boshlash kerak.
-- 2. Indeks yoki so'rovni optimallashtirish yetarli bo'lganda: To'g'ri B-tree/
--    composite indeks, pagination yoki query tuning muammoni hal qilsa,
--    denormalizatsiya shart emas ("premature denormalization" dan saqlaning).
-- 3. Moliyaviy, buxgalteriya yoki huquqiy/maxfiy ma'lumotlarda: Balans,
--    hisob-kitob, audit izi yoki shaxsiy/huquqiy jihatdan qat'iy aniq bo'lishi
--    shart ma'lumotlarda keshlangan nusxa tafovuti jiddiy xatolarga olib
--    keladi — bunday joylarda manba yozuvlar asosida aniq hisob/tranzaksiya
--    ustunlik qiladi.
-- ============================================================================

```
