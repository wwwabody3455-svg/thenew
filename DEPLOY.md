# 🚀 دليل نشر تطبيق أعمدة البيت
# Home Pillars — Firebase Deployment Guide

---

## ✅ المتطلبات
- متصفح Google Chrome
- حساب Google (Gmail)
- Node.js مثبت على الجهاز → https://nodejs.org (اختر LTS)

---

## الخطوة 1️⃣ — إنشاء مشروع Firebase

1. افتح **https://console.firebase.google.com**
2. اضغط **"Add project"** أو **"إضافة مشروع"**
3. أدخل اسم المشروع (مثلاً: `home-pillars`)
4. أوقف Google Analytics (غير ضروري)
5. اضغط **"Create project"** وانتظر حتى ينتهي

---

## الخطوة 2️⃣ — تفعيل Firestore Database

1. من القائمة الجانبية → **"Build"** → **"Firestore Database"**
2. اضغط **"Create database"**
3. اختر **"Start in test mode"** ← مهم!
4. اختر منطقة `eur3 (europe-west)` أو `us-central`
5. اضغط **"Enable"**

---

## الخطوة 3️⃣ — الحصول على بيانات التطبيق (Config)

1. من الصفحة الرئيسية للمشروع → اضغط على أيقونة **`</>`** (Web)
2. أدخل اسم التطبيق (مثلاً: `home-pillars-web`)
3. **لا تضع علامة** على "Firebase Hosting" الآن
4. اضغط **"Register app"**
5. **انسخ الكود كاملاً** الذي يظهر — يبدو هكذا:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "home-pillars.firebaseapp.com",
  projectId: "home-pillars",
  storageBucket: "home-pillars.appspot.com",
  messagingSenderId: "1234567890",
  appId: "1:1234567890:web:abcdef123456"
};
```

6. اضغط **"Continue to console"**

---

## الخطوة 4️⃣ — ربط التطبيق بـ Firebase

1. افتح ملف `index.html` في المتصفح (double-click)
2. ستظهر شاشة إعداد Firebase
3. الصق الكود الذي نسخته في الحقل
4. اضغط **"ربط وتشغيل التطبيق"**
5. إذا نجح الاتصال ← ستنتقل لصفحة تسجيل الدخول

**بيانات الدخول الافتراضية:**
- اسم المستخدم: `admin`
- كلمة المرور: `admin123`

---

## الخطوة 5️⃣ — النشر على Firebase Hosting (للوصول من أي مكان)

افتح Terminal أو Command Prompt وشغّل الأوامر التالية:

```bash
# 1. تثبيت Firebase CLI
npm install -g firebase-tools

# 2. تسجيل الدخول بحساب Google
firebase login

# 3. الانتقال لمجلد التطبيق
cd /path/to/hp-final

# 4. ربط المجلد بمشروع Firebase
firebase use --add
# اختر مشروعك من القائمة وأعطه اسم مختصر مثل: default

# 5. نشر التطبيق
firebase deploy --only hosting
```

6. بعد انتهاء النشر ستحصل على رابط مثل:
   **`https://home-pillars.web.app`**

7. افتح هذا الرابط من أي جهاز أو موبايل في العالم! 🌍

---

## 🔄 تحديث التطبيق مستقبلاً

عند تعديل `index.html`، شغّل فقط:
```bash
firebase deploy --only hosting
```

---

## 🔐 تأمين قاعدة البيانات (موصى به)

بعد الانتهاء من الإعداد، اذهب إلى Firestore → Rules وضع:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

> ⚠️ هذه القواعد للتطوير فقط. للإنتاج الكامل، تواصل مع مطور لتأمينها.

---

## 📱 إضافة التطبيق لشاشة الجوال (PWA)

1. افتح الرابط في Chrome على الجوال
2. اضغط على قائمة Chrome (النقاط الثلاث)
3. اختر **"Add to Home screen"**
4. سيظهر التطبيق كأيقونة على الشاشة الرئيسية

---

## ❓ حل المشاكل الشائعة

| المشكلة | الحل |
|---------|------|
| "Permission denied" | تأكد أن Firestore في "test mode" |
| التطبيق لا يتزامن | أعد إدخال بيانات Firebase في الإعدادات |
| الخريطة لا تعمل | أضف مفتاح Google Maps في الإعدادات |
| "Firebase not defined" | تأكد من اتصالك بالإنترنت |

---

## 📞 الدعم

إذا واجهت أي مشكلة، يمكنك:
- إعادة تشغيل `firebase deploy`
- مسح ذاكرة المتصفح وإعادة المحاولة
- التحقق من Firebase Console أن المشروع يعمل

---

**أعمدة البيت — Home Pillars** 🏠  
نظام إدارة الزبائن مع تزامن فوري عبر جميع الأجهزة
