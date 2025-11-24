# Smart Equation Editor 📐🧪

محرر ذكي للمعادلات الرياضية والكيميائية مع دعم الذكاء الاصطناعي

## المميزات ✨

### 📊 محرر الرياضيات
- محرر رياضيات متقدم مع LaTeX
- معاينة مباشرة للمعادلات
- شريط أدوات مع رموز رياضية شائعة
- دعم كامل لجميع رموز LaTeX

### 🧪 محرر الكيمياء
- محرر كيمياء متقدم
- **جدول دوري كامل (118 عنصر)** مع ألوان مميزة
- تنسيق تلقائي للمعادلات الكيميائية
- رموز كيميائية خاصة (→, ⇌, ↑, ↓)

### 🤖 الذكاء الاصطناعي
- اقتراحات ذكية للمعادلات
- دعم OpenAI API (اختياري)
- اقتراحات محلية للاستخدام بدون API
- واجهة سهلة لإدخال API Key

### 💾 الحفظ والتحميل
- حفظ المعادلات محلياً (LocalStorage)
- تحميل المعادلات المحفوظة
- إدارة المعادلات (حذف/تحميل)

### 📄 التصدير
- تصدير المعادلات إلى PDF
- دعم كامل للعربية في PDF

### 🌐 واجهة المستخدم
- دعم كامل للعربية RTL
- تصميم عصري وجذاب
- متجاوب مع جميع الأجهزة

## المتطلبات

- Node.js v18+
- npm أو yarn

## التشغيل المحلي

```bash
npm install
npm run dev
```

سيفتح المشروع على: http://localhost:5173

## الدمج مع Laravel

```html
<div id="editor-root"></div>
<script src="/dist/smart-editor.js"></script>
<script>
  window.initSmartEditor('#editor-root', {
    rtl: true,
    mode: 'math+chem+ai',
    pdf: true
  });
</script>
```

## التكامل مع MySQL

```php
// في Controller
Route::post('/api/equations/save', function(Request $request) {
    Equation::create([
        'user_id' => auth()->id(),
        'type' => $request->type,
        'latex_text' => $request->latex,
        'json_meta' => $request->meta
    ]);
});
```

## الدعم

للأسئلة أو المشاكل التقنية، تواصل معنا.

