# ถอดคำจากคลิป — ตั้งค่าก่อนใช้งาน

## 1) ใส่ Firebase config ของพี่เอง
เปิด `index.html` หาบรรทัด `const firebaseConfig = {...}` แล้วแทนที่ด้วยค่าจริงจาก
Firebase Console > Project settings > General > Your apps > SDK setup and configuration

## 2) เปิดใช้งาน Anonymous Authentication
Firebase Console > Authentication > Sign-in method > เปิด "Anonymous"

(เว็บนี้ล็อกอินผู้ใช้แบบไม่ระบุตัวตนให้อัตโนมัติ เพื่อให้ Security Rules แยกแยะเจ้าของไฟล์ได้
โดยที่พี่ไม่ต้องทำหน้าล็อกอินเอง)

## 3) ตั้งค่า Firestore Rules
Firebase Console > Firestore Database > Rules > วางทับด้วย:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /clips/{clipId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null
        && request.resource.data.ownerUid == request.auth.uid;
      allow delete: if request.auth != null
        && (resource.data.ownerUid == request.auth.uid
            || request.time > resource.data.uploadedAt + duration.value(15, 'm'));
      allow update: if false;
    }
  }
}
```

## 4) ตั้งค่า Storage Rules
Firebase Console > Storage > Rules > วางทับด้วย:

```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /clips/{uid}/{fileName} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.auth.uid == uid
        && request.resource.size < 200 * 1024 * 1024;
      allow delete: if request.auth != null
        && (request.auth.uid == uid
            || request.time > resource.timeCreated + duration.value(15, 'm'));
    }
  }
}
```

จุดสำคัญ: `allow delete` อนุญาตให้ "ใครก็ได้ที่ล็อกอินอยู่" ลบไฟล์ของคนอื่นได้
ถ้าไฟล์นั้นเกิน 15 นาทีไปแล้ว — นี่คือกลไกที่ทำให้พื้นที่ฟรีของ Firebase (5GB รวม)
ถูกเคลียร์คืนให้คนอื่นใช้ต่อ โดยไม่ต้องมี server แยก

## 5) อัปโหลดขึ้น GitHub Pages
1. สร้าง repo ใหม่ (หรือใช้ repo เดิมที่เคยทำแอพแชท)
2. วางไฟล์ `index.html` ไว้ที่ root ของ repo
3. Settings > Pages > เลือก branch ที่จะ deploy > Save
4. รอสักครู่แล้วเข้าลิงก์ที่ GitHub ให้มา

## หมายเหตุเรื่องการแยกคำศัพท์
เว็บนี้แยกคำศัพท์จากข้อความที่พี่วางเอง โดยตัดตามช่องว่าง/เครื่องหมายวรรคตอน
ไม่ได้ใช้ AI หรือเรียก API ภายนอกใด ๆ ทั้งสิ้น — ทำงานฟรี 100% ในเบราว์เซอร์
ถ้าข้อความต้นฉบับไม่มีการเว้นวรรคระหว่างคำ ผลลัพธ์อาจได้เป็นกลุ่มคำ/วลีแทนคำเดี่ยว ๆ
