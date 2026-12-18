# FocusShield — แอปจับเวลาโฟกัสการทำงาน (Pomodoro Timer) พร้อมระบบบล็อกสิ่งรบกวน & สถิติรายสัปดาห์

แอปพลิเคชัน Flutter แบบ Full-System สำหรับ **Android (พร้อม Build เป็น APK)** และ **iOS** ออกแบบตามหลักการสร้างแอปคุณภาพสูง (Speed & Responsiveness, Touch-First UI, Security & Privacy, Offline-First Sync กับ **Supabase**, Deep Links/Exports และศูนย์ช่วยเหลือในแอป)

---

## ฟีเจอร์หลัก (Core Features)

1. **Pomodoro Core Loop & Touch-First UI**
   - แบ่งรอบเวลาทำงาน (`Work 25m`), พักสั้น (`Short Break 5m`) และพักยาว (`Long Break 15m` ทุก 4 รอบ) พร้อมปุ่มลัด `25/5 มาตรฐาน`, `50/10 โฟกัสลึก`, `15/3 สปรินต์สั้น` และปรับแต่งเวลาได้อย่างอิสระ
   - นาฬิกาจับเวลาแบบ Wall-Clock Timestamp แม่นยำแม้พับหน้าจอหรือล็อกเครื่อง พร้อมสลับภาษา **ไทย / English** และธีม **Dark Obsidian / Light Daylight** ได้ในคลิกเดียว

2. **ระบบบล็อกสิ่งรบกวนระดับ Native (Focus Shield)**
   - **Android Native (`MainActivity.kt`)**: เชื่อมต่อ `NotificationManager` เปิดโหมดห้ามรบกวน (**Do Not Disturb**) ปิดเสียงและการเด้งแจ้งเตือนอัตโนมัติขณะโฟกัส และรองรับ **Strict Mode (Screen Pinning / `startLockTask`)** ล็อกหน้าจอป้องกันการเผลอสลับไปเปิดโซเชียล/Reels/Shorts
   - **iOS & Lifecycle Guard**: รองรับการทำงานร่วมกับ iOS Focus Mode / Guided Access พร้อมระบบตรวจจับการสลับแอปขณะโฟกัสและนับสถิติการบล็อกสิ่งรบกวนอัตโนมัติ
   - จัดการบัญชีแอป/เว็บไซต์ที่ต้องการบล็อก (TikTok, Instagram Reels, YouTube Shorts, Facebook, X, Games และเพิ่มโดเมน/แอปเองได้)

3. **สรุปสถิติชั่วโมงการทำงานรายสัปดาห์ (Weekly Focus Analytics)**
   - กราฟแท่ง Interactive (`fl_chart`) เปรียบเทียบชั่วโมงโฟกัสทำงานและเวลาพักรายวัน (จันทร์ – อาทิตย์) และย้อนดูสัปดาห์ก่อนหน้าได้
   - กราฟโดนัทสัดส่วนเวลาแยกตามหมวดหมู่งาน (`Coding`, `Work`, `Study`, `Personal`), คะแนนสมาธิ (`Focus Score %`), และสถิติวันโฟกัสต่อเนื่อง (`Streak 🔥`)
   - ส่งออกข้อมูลเป็นไฟล์ **CSV** (สำหรับ Excel / Google Sheets) และ **JSON** ได้ทันที

4. **Security, Offline-First & Supabase Cloud Sync**
   - **Encryption at Rest**: เข้ารหัสบันทึกส่วนตัวของงานด้วย **AES-256-CBC** โดยเก็บกุญแจเข้ารหัสและ Supabase Auth JWT Tokens ไว้ใน **Android Keystore / iOS Keychain** (`flutter_secure_storage`)
   - **Offline Tolerance & Conflict-Free Sync**: บันทึกข้อมูลลงฐานข้อมูล `SQLite` ในเครื่องทันที (เปิดแอปไว < 1 วินาที ใช้งานได้แม้ไม่มีอินเทอร์เน็ตโดยไม่บังคับล็อกอิน) และซิงค์ขึ้น **Supabase PostgreSQL** อัตโนมัติผ่านคิว `sync_outbox` แบบ **Last-Write-Wins (`updated_at`)** เมื่อสัญญาณอินเทอร์เน็ตกลับมา

5. **Deep Links & Accessible Support**
   - รองรับ Custom URI Deep Links:
     - `focusshield://start?minutes=25&strict=true&task=DeepWork`
     - `focusshield://break`
     - `focusshield://stats`
   - ศูนย์ช่วยเหลือ ค้นหาคำถามที่พบบ่อย (FAQ 2 ภาษา) และฟอร์มส่ง Feedback เชื่อมต่อตาราง `support_feedback` บน Supabase

---

## การตั้งค่าฐานข้อมูล Supabase (Database Setup)

1. เปิดโปรเจกต์ใน Supabase Dashboard ไปที่เมนู **SQL Editor**
2. รันสคริปต์จากไฟล์ [`supabase/migrations/001_focus_shield_schema.sql`](supabase/migrations/001_focus_shield_schema.sql) เพื่อสร้างตาราง (`profiles`, `focus_tasks`, `focus_sessions`, `blocked_apps`, `support_feedback`) พร้อม **Row Level Security (RLS)** และฟังก์ชัน `get_weekly_focus_summary`
3. เชื่อมต่อแอปเข้ากับ Supabase ได้ 2 วิธี:
   - **ตั้งค่าผ่านหน้าแอปโดยตรง**: ไปที่แท็บ **ช่วยเหลือ (Support) > เชื่อมต่อ Supabase** แล้วกรอก `Project URL` และ `Anon Key` (จัดเก็บแบบเข้ารหัสใน Keystore/Keychain)
   - **หรือส่งผ่าน `--dart-define` ตอน Build APK**:
     ```bash
     flutter build apk --release \
       --dart-define=SUPABASE_URL=https://YOUR_PROJECT.supabase.co \
       --dart-define=SUPABASE_ANON_KEY=YOUR_ANON_KEY
     ```

---

## คำสั่งทดสอบและ Build APK

```bash
# ตรวจสอบคุณภาพโค้ด
flutter analyze

# รันชุดทดสอบ Unit & Widget Tests
flutter test

# สร้างไฟล์ติดตั้ง Android Release APK
flutter build apk --release
```

ไฟล์ APK ที่พร้อมติดตั้งบนมือถือ Android จะอยู่ที่:
`build/app/outputs/flutter-apk/app-release.apk`
