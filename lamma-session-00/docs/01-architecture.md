# التحليل والمعمارية

## التحليل
المواصفات متينة ماليا وأمنيا، لكنها كبيرة (أكثر من 50 جدولا و4 واجهات). لذلك يبنى MVP أولا: طلب → قبول → توصيل برمز OTP → تحصيل → تسوية.
خارج الـMVP: العروض، الولاء، المفضلة، التقييمات، SMS.

## المعمارية: Modular Monolith
```mermaid
flowchart TD
  U[زبون / مطعم / موصل / إدارة] --> N[Next.js: واجهات وخدمات خادم]
  N --> A[Supabase Auth]
  N --> DB[(PostgreSQL + RLS)]
  DB --> F[دوال مالية: دفتر قيد مزدوج]
  DB --> R[Realtime]
  N --> S[Storage]
  N --> M[Leaflet + خرائط OSM]
```
- القراءة تمر عبر RLS.
- الكتابة الحساسة (طلب، تغيير حالة، مال) عبر دوال PostgreSQL فقط، وليس UPDATE مباشرا.
- الدوال `SECURITY DEFINER` تتحقق من هوية المستخدم وتثبت `search_path`.
- الدفتر المالي في schema غير مكشوف للـAPI.

## هيكل المستودع
```
src/app/[locale]/(customer)   /
src/app/[locale]/restaurant
src/app/[locale]/courier
src/app/[locale]/admin
src/modules/{auth,catalog,orders,delivery,finance,notifications}
src/components/ui
src/lib/supabase
src/messages/{ar,fr}.json
supabase/migrations
supabase/tests            # pgTAP
tests/                    # unit + e2e
.github/workflows/ci.yml
docs/
```
