# 67706759-Final | นวพล ก๋งเอี่ยม

## ข้อมูลนักศึกษา
- **รหัส:** 67706759
- **ชื่อ:** นวพล ก๋งเอี่ยม
- **Gmail:** nkongaiam@gmail.com
- **วิชา:** ICT49467

---

## โครงสร้างโปรเจค

```
67706759-Final/
├── src/
│   ├── App.vue          ← Vue.js 3 หลัก (แสดงตารางเบิกอุปกรณ์)
│   ├── main.js          ← Entry point
│   └── style.css        ← Global styles
├── n8n-JSON/
│   ├── workflow1-sheets-to-gmail.json  ← Workflow ข้อ 1
│   └── workflow2-webhook-api.json      ← Workflow ข้อ 2
├── index.html
├── package.json
└── vite.config.js
```

---

## ข้อ 1 - n8n Workflow: Google Sheets → Gmail

**Workflow:** `Google Sheets Trigger → Code in JavaScript → Send a message`

ไฟล์ JSON: `n8n-JSON/workflow1-sheets-to-gmail.json`

### วิธี Import Workflow ใน n8n
1. เปิด n8n → คลิก **New Workflow**
2. คลิก **⋮ Menu** → **Import from File**
3. เลือกไฟล์ `workflow1-sheets-to-gmail.json`
4. ตั้งค่า Credentials:
   - **Google Sheets**: เชื่อมต่อ Google account
   - **Gmail**: เชื่อมต่อ Gmail account
5. แก้ไข `YOUR_GOOGLE_SHEET_ID_HERE` ให้เป็น Sheet ID จริง
6. บันทึกและ **Activate** Workflow

---

## ข้อ 2 - n8n Workflow: Webhook API + Vue.js 3

**Workflow:** `Webhook → Get row(s) in sheet → Edit Fields → Respond to Webhook`

ไฟล์ JSON: `n8n-JSON/workflow2-webhook-api.json`

### วิธีตั้งค่า
1. Import `workflow2-webhook-api.json` ใน n8n
2. ตั้งค่า Google Sheets credentials
3. แก้ไข Sheet ID
4. Copy **Webhook URL** จาก n8n (เช่น `http://localhost:5678/webhook/equipment-data`)
5. แก้ไขใน `src/App.vue`:
   ```js
   const N8N_WEBHOOK_URL = 'http://localhost:5678/webhook/equipment-data'
   ```

### รัน Vue.js
```bash
npm install
npm run dev
```
เปิด http://localhost:3000

---

## ฟิลด์ใน Google Sheets (จาก Google Form)
| ฟิลด์ใน Sheet | ชื่อตัวแปรใน n8n |
|---|---|
| ชื่อ – นามสกุล ผู้ขอเบิก | name |
| แผนก | department |
| รายชื่ออุปกรณ์ | equipment |
| จำนวนที่เบิก | quantity |
| วันที่เบิก | date |
