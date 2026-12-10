# علاقات قاعدة البيانات
```mermaid
erDiagram
  profiles ||--o{ user_roles : has
  profiles ||--o{ customer_addresses : has
  restaurants ||--o{ restaurant_branches : has
  restaurants ||--o{ restaurant_staff : employs
  restaurants ||--o{ products : sells
  products ||--o{ product_variants : has
  products ||--o{ product_addons : has
  cities ||--o{ delivery_zones : has
  delivery_zones ||--o{ zone_pricing : priced
  profiles ||--o{ orders : places
  restaurant_branches ||--o{ orders : receives
  orders ||--|{ order_items : contains
  orders ||--|| order_financials : snapshot
  orders ||--o{ order_status_history : logs
  orders ||--o{ order_assignments : assigned
  orders ||--o| courier_collections : collects
  ledger_transactions ||--|{ ledger_entries : balances
  ledger_accounts ||--o{ ledger_entries : posts
```
## قواعد
- UUID، `timestamptz`، والمبالغ `integer` بالدينار.
- العمولة تخزن بنقاط الأساس (1500 = 15%) في إعدادات، ثم تنسخ في الطلب.
- التقريب المقترح: `commission = (subtotal*bps + 5000)/10000`، والمطعم = subtotal − commission.
- القيود المرحلة: لا UPDATE ولا DELETE، والتصحيح بقيد عكسي.

## جداول ناقصة في المواصفات (مقترحة)
`commission_rules`، `restaurant_zones`، `order_delivery_codes` (رمز مجزأ مع عداد محاولات)، `approval_requests`.

## قيود مثال 2000 + 400
| الحدث | مدين | دائن |
|---|---|---|
| تسليم وتحصيل | نقد لدى الموصل 2400 | مستحق المطعم 1700، عمولة المنصة 300، مستحق الموصل 400 |
| تسليم النقد كاملا | صندوق المنصة 2400 | نقد لدى الموصل 2400 |
| دفع الموصل | مستحق الموصل 400 | صندوق المنصة 400 |
| دفع المطعم | مستحق المطعم 1700 | صندوق المنصة 1700 |

التسوية الصافية (يحتفظ الموصل بـ400) لا تفعل إلا باتفاق مكتوب مسجل.
