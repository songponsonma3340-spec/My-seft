# My seft

เว็บแอพ + PWA สำหรับใช้งานและ deploy บน GitHub Pages  
- รองรับการติดตั้งเป็นแอพมือถือ (PWA)
- พัฒนา/ขยายต่อได้ง่าย

## วิธีเริ่มต้น

1. ติดตั้ง dependencies  
   ```bash
   npm install
   ```

2. รันแอพสำหรับพัฒนา  
   ```bash
   npm start
   ```

3. สร้าง production build  
   ```bash
   npm run build
   ```

4. Deploy ขึ้น GitHub Pages  
   ```bash
   npm run deploy
   ```

## ฟีเจอร์

- รองรับ PWA (ติดตั้งเป็นแอพมือถือ)
- Deploy อัตโนมัติด้วย GitHub Actions

## ขยายฟีเจอร์

- แก้ไข `src/App.js` เพื่อเพิ่มหน้า/ฟีเจอร์
- เปลี่ยนโลโก้, ชื่อ, สี ใน `public/manifest.json`