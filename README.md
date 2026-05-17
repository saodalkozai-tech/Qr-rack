# QR Database

تطبيق ويب لإدارة سجلات QR مع:
- توليد ومسح QR
- حفظ محلي (Local-first)
- مزامنة سحابية مع API (افتراضيًا Neon عبر الخادم الحالي)
- لوحة تحكم للمسؤول
- حقول إضافية ديناميكية (10 حقول) قابلة للتسمية

## المحتويات
- [نظرة عامة](#نظرة-عامة)
- [التقنيات](#التقنيات)
- [البنية](#البنية)
- [التشغيل المحلي](#التشغيل-المحلي)
- [متغيرات البيئة](#متغيرات-البيئة)
- [أوامر المشروع](#أوامر-المشروع)
- [المصادقة والصلاحيات](#المصادقة-والصلاحيات)
- [المزامنة السحابية](#المزامنة-السحابية)
- [إعدادات الربط السحابي من لوحة التحكم](#إعدادات-الربط-السحابي-من-لوحة-التحكم)
- [كيفية الربط السحابي خطوة بخطوة](#كيفية-الربط-السحابي-خطوة-بخطوة)
- [النشر على IP محلي](#النشر-على-ip-محلي)
- [واجهات API](#واجهات-api)
- [نموذج البيانات](#نموذج-البيانات)
- [أكواد SQL جاهزة](#أكواد-sql-جاهزة)
- [الطباعة](#الطباعة)
- [الاختبارات](#الاختبارات)
- [ملاحظات أمنية مهمة](#ملاحظات-أمنية-مهمة)
- [ملاحظات تشغيلية](#ملاحظات-تشغيلية)
- [مقترحات تطوير](#مقترحات-تطوير)

## نظرة عامة
التطبيق يعتمد نمط **Local-first**:
1. عند الإضافة/المسح يتم الحفظ فورًا في `localStorage`.
2. إذا كانت المزامنة السحابية مفعلة، يتم إرسال البيانات إلى API السحابي.
3. عند دخول المستخدم، تتم مزامنة السجلات مع السحابة وتوحيد الحالة.

هذا يضمن استمرار العمل حتى عند ضعف الشبكة، مع مزامنة لاحقة عند توفر الاتصال.

## التقنيات
- Frontend:
  - React 19 + TypeScript
  - Vite
  - Wouter
  - Tailwind CSS + Radix UI
  - html5-qrcode, qrcode.react
- Backend:
  - Express 5 + TypeScript
  - Drizzle ORM + PostgreSQL (Neon)
  - express-session
  - Zod للتحقق من الطلبات
- Testing:
  - Node test runner (`node:test`) + `tsx`

## البنية
```text
client/                 واجهة المستخدم
  src/
    components/         مكونات UI والـ QR والـ Auth
    pages/              Home / Scan / Generate
    lib/                queryClient + cloud-sync
server/                 API وتهيئة الخادم
  routes.ts             المصادقة + إدارة المستخدمين + QR APIs
  db.ts                 اتصال قاعدة البيانات
  auth.ts               Hash/Verify لكلمات المرور
shared/                 schemas المشتركة (Drizzle + Zod)
```

## التشغيل المحلي
1. تثبيت الحزم:
```bash
npm install
```

2. ضبط متغيرات البيئة (راجع القسم أدناه).

3. تشغيل المشروع:
```bash
npm run dev
```

4. فتح التطبيق:
- `http://localhost:5000`

## متغيرات البيئة
مطلوبة/مهمة:
- `PORT`:
  - افتراضي: `5000`
- `SESSION_SECRET`:
  - مفتاح جلسات الخادم
  - في الإنتاج يجب أن يكون قويًا وعشوائيًا
- `DEFAULT_ADMIN_PASSWORD`:
  - كلمة مرور حساب `admin` عند الإنشاء الأول فقط
  - في الإنتاج يجب ضبطها بقيمة قوية (لا يمكن أن تكون `admin`)
- `DATABASE_URL`:
  - رابط اتصال PostgreSQL/Neon
  - إذا كان غير موجود، APIs السحابية الخاصة بـ QR ترجع `503` (وتستمر النسخة المحلية بالعمل)
- `TRUST_PROXY`:
  - يحدد إن كان الخادم يعمل خلف Reverse Proxy (مثل Render/Nginx/Cloudflare)
  - في بيئات الاستضافة السحابية اجعله `true` لتحسين التعامل مع IP والجلسات
  - افتراضيًا: `false`

مثال:
```bash
PORT=5000
SESSION_SECRET=change-me-very-strong
DEFAULT_ADMIN_PASSWORD=change-me-very-strong
DATABASE_URL=postgres://...
TRUST_PROXY=true
```

### Production .env Example
استخدم مثالًا مشابهًا في الإنتاج (غيّر القيم قبل الاستخدام):
```bash
NODE_ENV=production
PORT=10000
SESSION_SECRET=replace-with-a-long-random-secret
DEFAULT_ADMIN_PASSWORD=replace-with-a-strong-admin-password
DATABASE_URL=postgresql://USER:PASSWORD@HOST/DB?sslmode=require
TRUST_PROXY=true
```

## أوامر المشروع
- تشغيل التطوير:
```bash
npm run dev
```
- بناء الإنتاج:
```bash
npm run build
```
- تشغيل بعد البناء:
```bash
npm start
```
- فحص TypeScript:
```bash
npm run check
```
- اختبارات:
```bash
npm test
```

## المصادقة والصلاحيات
- تسجيل الدخول يتم عبر:
  - `POST /api/auth/login`
- جلسة المستخدم:
  - `GET /api/auth/session`
- تسجيل الخروج:
  - `POST /api/auth/logout`

صلاحيات:
- المستخدم العادي:
  - إدارة سجلاته فقط
- المسؤول (Admin):
  - فتح لوحة التحكم
  - إدارة المستخدمين:
    - `GET /api/admin/users`
    - `POST /api/admin/users`
    - `PATCH /api/admin/users/:username`
    - `DELETE /api/admin/users/:username`

ملاحظة:
- يتم إنشاء حساب `admin` تلقائيًا عند التهيئة الأولى إذا لم يكن موجودًا.
- كلمة المرور الابتدائية تُقرأ من `DEFAULT_ADMIN_PASSWORD` (وفي التطوير فقط يمكن أن تكون `admin`).
- في أول تسجيل دخول للحساب الافتراضي، يطلب النظام تغيير كلمة المرور إجباريًا قبل المتابعة.

## المزامنة السحابية
مسارات QR:
- `GET /api/qr`
- `POST /api/qr`
- `PATCH /api/qr/:id`
- `DELETE /api/qr/:id`
- `POST /api/qr/sync`

السلوك:
- المالك (`owner`) يؤخذ من جلسة المستخدم على الخادم.
- التطبيق لا يعتمد على `owner` القادم من العميل لتحديد الصلاحية.
- `sync` يقوم بعمل upsert للعناصر ثم إعادة القائمة المحدثة.
- إعدادات التطبيق (App Config) وإعدادات الطباعة وسجل النشاطات والثيم/اللغة تُحفظ أيضًا في قاعدة البيانات عبر:
  - `GET /api/app/state`
  - `PUT /api/app/state` (للمسؤول)

## إعدادات الربط السحابي من لوحة التحكم
داخل لوحة التحكم > **إعدادات التطبيق** > **إعدادات الربط السحابي**:
- `تفعيل المزامنة السحابية`
- `Cloud Provider` (Neon / Supabase / Firebase / Appwrite / AWS API Gateway / Cloudflare Workers / Custom)
- `API Base URL (optional)`
- `نوع المصادقة` (`none` / `x-api-key` / `bearer` / `custom`)
- `Auth Token / API Key`
- `Custom Header Name` (عند اختيار `custom`)
- `DATABASE_URL / Connection String (reference)`

كيف تُستخدم:
- إذا كانت المزامنة معطلة: لا تُنفذ طلبات سحابية.
- إذا `API Base URL` موجود: تُرسل الطلبات إليه بدل المسارات المحلية.
- إذا `API Key` موجود: يُرسل header باسم `x-api-key`.
- `databaseUrl` هنا مرجعي داخل الواجهة فقط، ولا يغير متغيرات بيئة الخادم تلقائيًا.

## كيفية الربط السحابي خطوة بخطوة
### الهدف
تفعيل مزامنة التطبيق مع قاعدة بيانات سحابية (Neon) عبر خادم المشروع.

### 1) تجهيز قاعدة بيانات Neon
1. أنشئ مشروع/Database في Neon.
2. انسخ رابط الاتصال الكامل (`Connection String`) بصيغة:
```text
postgresql://USER:PASSWORD@HOST/DB?sslmode=require&channel_binding=require
```

### 2) ضبط متغير البيئة على الخادم
ضع الرابط في متغير البيئة `DATABASE_URL` قبل تشغيل المشروع.

Windows PowerShell:
```powershell
$env:DATABASE_URL="postgresql://..."
$env:SESSION_SECRET="change-me-strong"
$env:DEFAULT_ADMIN_PASSWORD="change-me-strong-admin"
$env:TRUST_PROXY="true"
npm run dev
```

Linux/macOS:
```bash
export DATABASE_URL='postgresql://...'
export SESSION_SECRET='change-me-strong'
export DEFAULT_ADMIN_PASSWORD='change-me-strong-admin'
export TRUST_PROXY='true'
npm run dev
```

مهم:
- بدون `DATABASE_URL` ستعمل النسخة المحلية، لكن مسارات QR السحابية ستُرجع `503`.

### 3) (اختياري) إنشاء الجداول يدويًا
يمكنك استخدام أكواد SQL في قسم **أكواد SQL جاهزة** داخل هذا الملف.
أو الاعتماد على الإنشاء التلقائي الموجود داخل الخادم.

### 4) تفعيل الربط من لوحة التحكم
من لوحة التحكم:
1. ادخل إلى **إعدادات الربط السحابي**.
2. فعل خيار **تفعيل المزامنة السحابية**.
3. اترك `Cloud Provider` = `neon` (أو أي اسم وصفي).
4. إذا كان الخادم نفسه يستضيف API اترك `API Base URL` فارغًا.
5. إذا كنت تستخدم API خارجيًا ضع رابطه في `API Base URL`.
6. ضع `API Key` فقط إذا كانت واجهتك الخارجية تتطلبه.

### 5) التحقق من نجاح الربط
1. افتح لوحة التحكم.
2. راقب **حالة التزامن**:
   - `متصل`: الربط ناجح.
   - `جاري الفحص`: النظام يفحص الاتصال.
   - `غير متصل`: مشكلة اتصال أو إعداد.
   - `معطل`: المزامنة متوقفة من الإعدادات.
3. أنشئ سجل QR جديد ثم حدث الصفحة وتأكد بقاء البيانات.

### 6) سيناريو API خارجي (اختياري)
إذا كان لديك Backend مستقل:
- `API Base URL`: مثال `https://api.example.com`
- يجب أن يوفر نفس المسارات:
  - `/api/auth/*`
  - `/api/qr*`
- إذا احتجت مفتاح وصول:
  - ضع قيمته في `API Key`
  - سيتم إرساله في header: `x-api-key`

### 7) أخطاء شائعة وحلول سريعة
- `503 Neon sync is unavailable`:
  - السبب: `DATABASE_URL` غير مضبوط أو خاطئ.
- `401 Unauthorized`:
  - السبب: لا توجد جلسة صالحة، أعد تسجيل الدخول.
- `تعذر الوصول إلى خدمة المزامنة`:
  - السبب غالبًا `API Base URL` غير صحيح أو الخادم متوقف.

## واجهات API
### Auth
1. `POST /api/auth/login`
- body:
```json
{ "username": "admin", "password": "admin" }
```
- response:
```json
{ "username": "admin", "displayName": "المسؤول", "isAdmin": true }
```

2. `GET /api/auth/session`
- 200 إذا جلسة فعالة، 401 إذا لا يوجد تسجيل دخول

3. `POST /api/auth/logout`
- 204 عند النجاح

4. `POST /api/auth/change-password`
```json
{ "currentPassword": "admin", "newPassword": "StrongPass123" }
```

### Admin Users
1. `GET /api/admin/users`
2. `POST /api/admin/users`
```json
{ "username": "user1", "password": "1234", "displayName": "User One" }
```
3. `PATCH /api/admin/users/:username`
```json
{ "displayName": "New Name", "password": "new-pass" }
```
4. `DELETE /api/admin/users/:username`

### QR
1. `GET /api/qr`
2. `POST /api/qr`
3. `PATCH /api/qr/:id`
4. `DELETE /api/qr/:id`
5. `POST /api/qr/sync`
```json
{
  "items": [
    {
      "id": "abc",
      "type": "generated",
      "content": "12345",
      "name": "Item A",
      "category": "Rack 1",
      "location": "Room A",
      "notes": "note",
      "owner": "ignored-server-side",
      "date": "2026-01-01T10:00:00.000Z",
      "metadata": { "field1": "v1" }
    }
  ]
}
```

## نموذج البيانات
### users
- `id` (uuid string)
- `username` (unique)
- `password` (hashed)
- `display_name`
- `is_admin`

### qr_items
- `id`
- `type` (`scanned` | `generated`)
- `content`
- `name`
- `category`
- `location`
- `notes`
- `image_data_url` صورة الراك مخزنة كـ Data URL مضغوطة
- `owner`
- `date` (timestamptz)
- `metadata` (jsonb) لحقولك العشرة الإضافية

## أكواد SQL جاهزة
### 1) تهيئة الامتدادات
```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
```

### 2) إنشاء الجداول
```sql
CREATE TABLE IF NOT EXISTS users (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  username text NOT NULL UNIQUE,
  password text NOT NULL,
  display_name text,
  is_admin boolean NOT NULL DEFAULT false
);

CREATE TABLE IF NOT EXISTS qr_items (
  id text PRIMARY KEY,
  type text NOT NULL CHECK (type IN ('scanned', 'generated')),
  content text NOT NULL,
  name text,
  category text,
  location text,
  notes text,
  image_data_url text,
  owner text NOT NULL REFERENCES users(username) ON UPDATE CASCADE ON DELETE CASCADE,
  date timestamptz NOT NULL,
  updated_at timestamptz NOT NULL DEFAULT now(),
  metadata jsonb
);

CREATE TABLE IF NOT EXISTS app_state (
  key text PRIMARY KEY,
  value jsonb NOT NULL DEFAULT '{}'::jsonb,
  updated_at timestamptz NOT NULL DEFAULT now()
);
```

### 3) ترقية جدول موجود (Migration سريع)
```sql
ALTER TABLE users ADD COLUMN IF NOT EXISTS display_name text;
ALTER TABLE users ADD COLUMN IF NOT EXISTS is_admin boolean NOT NULL DEFAULT false;
ALTER TABLE qr_items ADD COLUMN IF NOT EXISTS updated_at timestamptz NOT NULL DEFAULT now();
ALTER TABLE qr_items ADD COLUMN IF NOT EXISTS image_data_url text;
```

### 4) فهارس الأداء
```sql
CREATE INDEX IF NOT EXISTS idx_qr_items_owner ON qr_items(owner);
CREATE INDEX IF NOT EXISTS idx_qr_items_owner_updated_at ON qr_items(owner, updated_at DESC);
CREATE INDEX IF NOT EXISTS idx_qr_items_owner_date ON qr_items(owner, date DESC);
```

### 5) دوال مساعدة لـ RLS (اعتمادًا على GUC)
هذه الدوال تعتمد على ضبط القيمتين في كل طلب من التطبيق:
- `app.current_user` = اسم المستخدم الحالي
- `app.is_admin` = `true/false`

```sql
CREATE OR REPLACE FUNCTION app_current_user()
RETURNS text
LANGUAGE sql
STABLE
AS $$
  SELECT nullif(current_setting('app.current_user', true), '');
$$;

CREATE OR REPLACE FUNCTION app_is_admin()
RETURNS boolean
LANGUAGE sql
STABLE
AS $$
  SELECT coalesce(current_setting('app.is_admin', true)::boolean, false);
$$;
```

### 6) تفعيل RLS
```sql
ALTER TABLE qr_items ENABLE ROW LEVEL SECURITY;
ALTER TABLE app_state ENABLE ROW LEVEL SECURITY;
```

### 7) سياسات RLS
```sql
DROP POLICY IF EXISTS qr_items_select_policy ON qr_items;
DROP POLICY IF EXISTS qr_items_insert_policy ON qr_items;
DROP POLICY IF EXISTS qr_items_update_policy ON qr_items;
DROP POLICY IF EXISTS qr_items_delete_policy ON qr_items;

CREATE POLICY qr_items_select_policy
ON qr_items
FOR SELECT
USING (owner = app_current_user() OR app_is_admin());

CREATE POLICY qr_items_insert_policy
ON qr_items
FOR INSERT
WITH CHECK (owner = app_current_user() OR app_is_admin());

CREATE POLICY qr_items_update_policy
ON qr_items
FOR UPDATE
USING (owner = app_current_user() OR app_is_admin())
WITH CHECK (owner = app_current_user() OR app_is_admin());

CREATE POLICY qr_items_delete_policy
ON qr_items
FOR DELETE
USING (owner = app_current_user() OR app_is_admin());

DROP POLICY IF EXISTS app_state_select_policy ON app_state;
DROP POLICY IF EXISTS app_state_write_policy ON app_state;

CREATE POLICY app_state_select_policy
ON app_state
FOR SELECT
USING (true);

CREATE POLICY app_state_write_policy
ON app_state
FOR ALL
USING (app_is_admin())
WITH CHECK (app_is_admin());
```

### 8) إدخال مسؤول ابتدائي
ملاحظة: كلمة المرور هنا مثال فقط، في التطبيق الحقيقي يجب أن تكون `hashed`.
```sql
INSERT INTO users (username, password, display_name, is_admin)
VALUES ('admin', 'CHANGE_ME_HASHED', 'المسؤول', true)
ON CONFLICT (username) DO NOTHING;
```

### 9) استعلامات تشغيلية متوافقة مع RLS
جلب سجلات المستخدم الحالي:
```sql
SELECT *
FROM qr_items
ORDER BY date DESC;
```

حفظ/تحديث سجل (Upsert + Last-Write-Wins) - نسخة جاهزة للتنفيذ في محرر SQL:
```sql
INSERT INTO qr_items (
  id, type, content, name, category, location, notes, image_data_url, owner, date, updated_at, metadata
)
VALUES (
  'item-001',
  'generated',
  'Rack-42',
  'Server Label',
  'Rack-A',
  'DC-1',
  'Initial import',
  null,
  app_current_user(),
  now(),
  now(),
  '{"field1":"value1","field2":"value2"}'::jsonb
)
ON CONFLICT (id) DO UPDATE SET
  type = EXCLUDED.type,
  content = EXCLUDED.content,
  name = EXCLUDED.name,
  category = EXCLUDED.category,
  location = EXCLUDED.location,
  notes = EXCLUDED.notes,
  image_data_url = EXCLUDED.image_data_url,
  owner = EXCLUDED.owner,
  date = EXCLUDED.date,
  updated_at = EXCLUDED.updated_at,
  metadata = EXCLUDED.metadata
WHERE EXCLUDED.updated_at >= qr_items.updated_at;
```

نفس الاستعلام للتطبيق (Prepared Statement باستخدام معاملات):
```sql
INSERT INTO qr_items (
  id, type, content, name, category, location, notes, image_data_url, owner, date, updated_at, metadata
)
VALUES (
  $1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12
)
ON CONFLICT (id) DO UPDATE SET
  type = EXCLUDED.type,
  content = EXCLUDED.content,
  name = EXCLUDED.name,
  category = EXCLUDED.category,
  location = EXCLUDED.location,
  notes = EXCLUDED.notes,
  image_data_url = EXCLUDED.image_data_url,
  owner = EXCLUDED.owner,
  date = EXCLUDED.date,
  updated_at = EXCLUDED.updated_at,
  metadata = EXCLUDED.metadata
WHERE EXCLUDED.updated_at >= qr_items.updated_at;
```

حذف سجل:
```sql
DELETE FROM qr_items
WHERE id = $1;
```

حذف سجل (نسخة جاهزة في محرر SQL):
```sql
DELETE FROM qr_items
WHERE id = 'item-001';
```
```

### 10) مهم عند التنفيذ في التطبيق
حتى تعمل سياسات RLS كما هو متوقع، يجب على الخادم ضبط GUC لكل طلب قبل الاستعلامات، مثال:
```sql
SELECT set_config('app.current_user', 'admin', true);
SELECT set_config('app.is_admin', 'true', true);
```

## الطباعة
- تم اعتماد طباعة آمنة بدون `document.write`.
- لا يوجد تحميل JS خارجي من CDN أثناء الطباعة.
- يدعم طباعة بيانات الحقول الإضافية (إن وُجدت).

## الاختبارات
- يوجد اختبار تكاملي API أساسي:
  - حماية مسارات QR بدون تسجيل دخول
  - نجاح تسجيل الدخول
  - سلوك `sync` عند غياب `DATABASE_URL`

تشغيل:
```bash
npm test
```

## ملاحظات أمنية مهمة
- غيّر كلمة مرور `admin` الافتراضية فورًا في بيئة الإنتاج.
- استخدم `SESSION_SECRET` قوي وعشوائي.
- اضبط `DEFAULT_ADMIN_PASSWORD` بقيمة قوية في الإنتاج قبل أول تشغيل.
- فعّل HTTPS في الإنتاج.
- إذا استخدمت `API Base URL` خارجيًا، أضف سياسات CORS و`x-api-key`/JWT حسب بيئتك.

## النشر على IP محلي
يمكنك مشاركة التطبيق داخل نفس الشبكة المحلية (LAN) كالتالي:

1. شغّل التطبيق:
```bash
npm run dev
```

2. اعرف عنوان جهازك المحلي:
```powershell
ipconfig
```
ابحث عن `IPv4 Address` في محول `Wi-Fi` أو `Ethernet` (مثال: `192.168.68.107`).

3. افتح التطبيق من نفس الجهاز:
```text
http://127.0.0.1:5050
```

4. افتح التطبيق من أي جهاز آخر على نفس الشبكة:
```text
http://YOUR_LOCAL_IP:5050
```
مثال:
```text
http://192.168.68.107:5050
```

5. إذا لم يعمل من جهاز آخر، افتح المنفذ في Windows Firewall (PowerShell كمسؤول):
```powershell
netsh advfirewall firewall add rule name="QR-Database-5050" dir=in action=allow protocol=TCP localport=5050
```

6. للتحقق أن الخادم يستمع على جميع الواجهات:
```powershell
netstat -ano | findstr :5050
```
يجب أن ترى `0.0.0.0:5050` بحالة `LISTENING`.

## النشر على Render
يمكن نشر الـ Backend (Express API + Static build) على Render عبر `render.yaml` المرفق.

1. ارفع المشروع إلى GitHub (فرع رئيسي).
2. من Render:
   - `New +` > `Blueprint`
   - اختر نفس المستودع
   - سيقرأ Render ملف `render.yaml` تلقائيًا
3. اضبط المتغيرات الإلزامية في الخدمة:
   - `DATABASE_URL`
   - `SESSION_SECRET`
   - `DEFAULT_ADMIN_PASSWORD`
   - `TRUST_PROXY=true`
4. بعد أول نشر، خذ رابط الخدمة (مثال: `https://your-service.onrender.com`).
5. في لوحة تحكم التطبيق:
   - اجعل `API Base URL` = رابط Render
   - احفظ الإعدادات

ملاحظة:
- إذا كانت الواجهة منشورة على Firebase، هذا الربط يفعّل `/api/*` عبر Render بدل Firebase Functions.

## ملاحظات تشغيلية
- التطبيق يبقى يعمل محليًا حتى عند توقف السحابة.
- عند عودة الاتصال، المزامنة تعيد توحيد البيانات.
- إعدادات الربط السحابي محفوظة داخل `app_config` في `localStorage`.

## مقترحات تطوير
1. إضافة Rate Limit على `POST /api/auth/login`.
2. إضافة سياسة تعارض واضحة (مثل `updatedAt` + last-write-wins على مستوى الحقل).
3. تشفير النسخ الاحتياطية JSON أو حمايتها بكلمة مرور.
4. توسيع الاختبارات لتغطية Admin CRUD وتعارضات المزامنة.
