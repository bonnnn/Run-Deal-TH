# RunDeal TH — เว็บมอนิเตอร์ส่วนลดรองเท้าวิ่งในไทย

Full-stack Web App สำหรับติดตามส่วนลดรองเท้าวิ่งจากร้านค้าในไทย (Supersports, Rev Runnr, Ari Running, Runnercart, Nike TH, Adidas TH, ASICS TH, HOKA TH, Shopee Mall, Lazada LazMall) พร้อมกราฟประวัติราคาย้อนหลัง 60 วัน, Watchlist ตั้งราคาเป้าหมาย, Cron สแกนอัตโนมัติ และระบบแจ้งเตือนผ่าน Telegram / Discord / LINE Messaging API / Webhook

---

## วิธี Deploy ขึ้น PaaS (Railway / Fly.io)

โปรเจกต์นี้เตรียม `Dockerfile`, `railway.json` และ `fly.toml` ไว้ให้พร้อมแล้ว

### ทางเลือก A: Deploy บน Railway (ง่ายที่สุด — เชื่อม GitHub)

1. Push โฟลเดอร์โปรเจกต์นี้ขึ้น GitHub repository ของคุณ
2. เข้า [railway.com](https://railway.com) → กด **New Project** → **Deploy from GitHub repo** → เลือก repo นี้
3. Railway จะอ่าน `railway.json` และสร้าง container จาก `Dockerfile` ให้อัตโนมัติ
4. **เพิ่ม Persistent Volume** เพื่อให้ฐานข้อมูล SQLite (`rundeal.db`) ไม่หายเมื่อรีสตาร์ต:
   - ไปที่ Service → แท็บ **Volumes** → **Add Volume**
   - ตั้ง **Mount Path** เป็น `/app/data`
5. ไปที่ **Settings → Networking → Generate Domain** เพื่อรับลิงก์เว็บใช้งานจริง (`https://....up.railway.app`)

### ทางเลือก B: Deploy บน Fly.io (โซนสิงคโปร์ `sin` ใกล้ไทย)

1. ติดตั้ง `flyctl` และล็อกอิน (`fly auth login`)
2. แก้ชื่อ `app` ใน `fly.toml` ให้ไม่ซ้ำ (เช่น `run-deal-th-yourname`)
3. สร้างแอปและ Persistent Volume ในโซนสิงคโปร์:
   ```bash
   fly apps create run-deal-th-yourname
   fly volumes create rundeal_data --region sin --size 1
   ```
4. Deploy:
   ```bash
   fly deploy
   ```
5. เปิดเว็บ:
   ```bash
   fly open
   ```

---

## การตั้งค่าแจ้งเตือนหลัง Deploy

เปิดหน้า **แจ้งเตือน & สแกนเนอร์** บนเว็บแล้วกรอกคีย์ของช่องทางที่ต้องการ (เก็บลง SQLite บน Volume ถาวร):
- **Telegram**: Bot Token จาก `@BotFather` + Chat ID
- **Discord**: Webhook URL ของห้อง Discord
- **LINE Messaging API**: Channel Access Token + User ID / Group ID
- **ความถี่การสแกน**: เลือกได้ตั้งแต่ทุก 1, 3, 6, 12 ชั่วโมง หรือวันละครั้ง
