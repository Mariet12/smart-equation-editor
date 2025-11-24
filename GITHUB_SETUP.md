# تعليمات رفع المشروع على GitHub

## خطوات رفع المشروع:

### 1. إنشاء Repository جديد على GitHub:
- اذهبي إلى https://github.com/new
- اختر اسم للمشروع (مثلاً: `smart-equation-editor`)
- اختر Public أو Private
- لا تختاري "Initialize this repository with a README"
- اضغطي على "Create repository"

### 2. فتح Terminal في مجلد المشروع:

```bash
cd C:\Users\marie\Desktop\most
```

### 3. تهيئة Git (إذا لم يكن موجوداً):

```bash
git init
```

### 4. إضافة جميع الملفات:

```bash
git add .
```

### 5. عمل Commit:

```bash
git commit -m "Initial commit: Smart Equation Editor"
```

### 6. إضافة Remote Repository:

```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
```

(استبدلي YOUR_USERNAME و YOUR_REPO_NAME باسم المستخدم واسم الـ repository)

### 7. رفع المشروع:

```bash
git branch -M main
git push -u origin main
```

---

## أو باستخدام GitHub CLI (إذا كان مثبت):

```bash
gh repo create smart-equation-editor --public --source=. --remote=origin --push
```

---

## ملاحظات:
- تأكدي من أنك سجلت دخول على GitHub
- قد تحتاجين لإدخال اسم المستخدم وكلمة المرور
- إذا استخدمت Two-Factor Authentication، ستحتاجين Personal Access Token بدلاً من كلمة المرور

