# ACTES CRM — دليل الاستيراد والمتابعة (Handoff)

هذا المستودع وحده يحتوي كل شيء: الكود + البيانات + نسخة البوت + القواعد.

## عند استيراد المشروع من GitHub إلى مشروع Lovable جديد
1. فعّل Lovable Cloud، ثم أنشئ الجداول من `data/backup/_schema.json`.
2. استرجع البيانات: `bun scripts/import-data.mjs` (يقرأ `data/backup/*.json`).
3. أنشئ حاويات التخزين `catalogs` و `crm-attachments` (خاصة).
4. أضف الأسرار: `DASHBOARD_PASSWORD`, `BOT_INGEST_SECRET`, `FLOW_PIN`.
5. اربط الموصلات: GitHub و n8n.
6. أنشئ جدولي النسخ اليومي على `/api/public/jobs/github-backup` (body `{"group":"chat"}` الساعة 2 و `{"group":"other"}` الساعة 3).
7. وجّه بوت n8n (`n8n/actes-whatsapp-bot-*.json`) إلى رابط المشروع المنشور الجديد. المفاتيح داخل نسخة البوت مخفية (`__REDACTED_*__`) — البوت الحي في n8n يحتفظ بها.

## أين القواعد والقرارات
- `AGENTS.md` و `src/lib/AGENTS.md` و `scripts/AGENTS.md`: كل القواعد التقنية (التطبيق ↔ البوت يتغيران معاً).
- `src/lib/formulas.ts`: المعادلات (17 لوح/استرنج هاي فولتج، DC 80 م/استرنج، AC 4 م/إنفرتر، جداول مقاطع AC، إنفرتر 12 بدون كابل AC).
- `src/lib/storage.ts`: أنظمة التخزين (M1D بأصناف راك/طقم خاصة).

## آخر حالة
- البيانات في `data/backup/` محدّثة تلقائياً يومياً في هذا المستودع نفسه.
- آخر أعمال: كتالوجات M1D و ReefMagic تُرسل مع عرض السعر؛ قائمة التخزين في البوت تعرض كل الخيارات؛ تصحيح الرجوع بـ 00.
- تحديث دايا: خمس سلاسل إلى أحدث ملفات رسمية مطابقة؛ تفاصيل الموديلات والمصادر في `data/deye-datasheet-refresh.md`، مع نسخ الملفات والأغلفة المؤرخة في `data/storage/catalogs/`.
