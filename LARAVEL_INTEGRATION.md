# دليل التكامل مع Laravel

## 1. تثبيت المشروع

```bash
npm install
npm run build
```

## 2. نسخ الملفات إلى مشروع Laravel

انسخ ملف `dist/assets/*` إلى `public/assets/` في مشروع Laravel

## 3. إنشاء جدول قاعدة البيانات

```php
// database/migrations/create_equations_table.php
Schema::create('equations', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained();
    $table->enum('type', ['math', 'chem']);
    $table->text('latex_text');
    $table->json('json_meta')->nullable();
    $table->timestamps();
});
```

## 4. إنشاء Model

```php
// app/Models/Equation.php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Equation extends Model
{
    protected $fillable = ['user_id', 'type', 'latex_text', 'json_meta'];
    
    protected $casts = [
        'json_meta' => 'array'
    ];
}
```

## 5. إنشاء Controller

```php
// app/Http/Controllers/EquationController.php
namespace App\Http\Controllers;

use App\Models\Equation;
use Illuminate\Http\Request;

class EquationController extends Controller
{
    public function save(Request $request)
    {
        $equation = Equation::create([
            'user_id' => auth()->id(),
            'type' => $request->type,
            'latex_text' => $request->latex,
            'json_meta' => $request->meta
        ]);
        
        return response()->json(['id' => $equation->id]);
    }
    
    public function load($id)
    {
        $equation = Equation::findOrFail($id);
        return response()->json($equation);
    }
    
    public function exportPDF(Request $request)
    {
        $pdf = PDF::loadView('equations.pdf', [
            'latex' => $request->latex
        ]);
        
        return $pdf->download('equation.pdf');
    }
}
```

## 6. إضافة Routes

```php
// routes/api.php
Route::middleware('auth:sanctum')->group(function () {
    Route::post('/equations/save', [EquationController::class, 'save']);
    Route::get('/equations/{id}', [EquationController::class, 'load']);
    Route::post('/export/pdf', [EquationController::class, 'exportPDF']);
});
```

## 7. استخدام في Blade

```blade
<!-- resources/views/equations/editor.blade.php -->
@extends('layouts.app')

@section('content')
<div id="editor-root"></div>
<script src="{{ asset('assets/smart-editor.js') }}"></script>
<script>
  window.initSmartEditor('#editor-root', {
    rtl: true,
    mode: 'math+chem+ai',
    pdf: true,
    apiUrl: '{{ url("/api") }}'
  });
</script>
@endsection
```

## 8. تثبيت حزمة PDF

```bash
composer require barryvdh/laravel-dompdf
```

## 9. إنشاء قالب PDF

```blade
<!-- resources/views/equations/pdf.blade.php -->
<!DOCTYPE html>
<html dir="rtl">
<head>
    <meta charset="utf-8">
    <style>
        body {
            font-family: 'DejaVu Sans', sans-serif;
        }
    </style>
</head>
<body>
    <h1>المعادلة</h1>
    <div>{!! $latex !!}</div>
</body>
</html>
```

