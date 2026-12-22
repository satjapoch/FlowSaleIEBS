# Flow Sale · React + Vite

หน้ารายการการเงินเชื่อม Supabase ตาราง `public.transactions` พร้อมเข้าสู่ระบบและสมัครบัญชีด้วยอีเมล

## เริ่มใช้งาน

1. ใช้ Node.js 20.19+ หรือ 22.12+
2. ตรวจไฟล์ `.env.local` หากไม่มี ให้คัดลอก `.env.example` เป็น `.env.local` และกรอก Project URL กับ Publishable Key
3. ใน Supabase SQL Editor รัน `transactions.sql` หากยังไม่มีตารางนี้ ตรวจสอบ schema และ RLS เดิมก่อนรัน
4. เปิด Email provider ใน Authentication หากเปิดการยืนยันอีเมล ให้ตั้ง Site URL และ Redirect URLs เป็น URL ของแอป เช่น http://localhost:5173/
5. รัน

```bash
npm ci
npm run dev
```

เปิด URL ที่ Vite แสดง แล้วเข้าสู่ระบบหรือสมัครบัญชี

## การตั้งค่า

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=sb_publishable_YOUR_KEY
```

อ่านค่าผ่าน `import.meta.env` ไม่มี URL หรือ key จริงใน source code ใช้ Publishable Key เท่านั้น ไม่ใช้ Secret Key หรือ service_role ตัวแปร VITE_ จะอยู่ใน bundle ที่เบราว์เซอร์อ่านได้ จึงต้องใช้ RLS ปกป้องข้อมูล

## การทำงาน

- โหลดรายการเมื่อเข้าสู่ระบบ แบ่งหน้าละ 50 รายการ
- เพิ่มรายการรายรับหรือรายจ่ายลง transactions
- ลบรายการเมื่อยืนยัน โดยตรวจทั้ง id และ user_id
- ใช้ Supabase Auth และ RLS แยกข้อมูลตามบัญชี
- แท็บ Training Sales Flow เปิด HTML V1.13 เดิมใน iframe ข้อมูล Workflow, รูปทีมและ KPI ของแท็บนี้ยังอยู่ใน localStorage ของเบราว์เซอร์ ยังไม่ซิงก์ตาราง flowsale_* และอาจไม่เห็นข้อมูลที่เคยเปิดจากไฟล์ HTML เดิม ให้ Backup JSON จากต้นฉบับแล้ว Import ในแท็บนี้
- ข้อมูล localStorage ของแท็บ HTML ใช้ร่วมกันในเบราว์เซอร์เดียวกัน ควรหลีกเลี่ยงเครื่องที่ใช้ร่วมหลายบัญชีหากมีข้อมูลละเอียดอ่อน

## ตรวจสอบและ deploy

```bash
npm test
npm run build
npm run preview
```

นำโฟลเดอร์ `dist` ไปโฮสต์แบบ static และตั้ง VITE_SUPABASE_URL กับ VITE_SUPABASE_PUBLISHABLE_KEY ในระบบ build ก่อน build ใหม่เมื่อเปลี่ยนค่า ตั้งค่า Auth redirect ให้ตรงโดเมนจริงด้วย

การทดสอบอัตโนมัติใช้ mock สำหรับ API จึงยังต้องทดสอบ Login และ CRUD กับ Supabase จริงด้วยบัญชีผู้ใช้ การรัน SQL ไม่ได้ย้ายข้อมูลจาก HTML เดิม หากตาราง transactions มีอยู่แล้วแต่ schema หรือ policy ต่างออกไป ให้ตรวจสอบก่อนใช้
