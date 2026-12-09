# Personal Portfolio — GitHub Pages

เว็บไซต์แนะนำตัวแบบ Static Website ใช้ HTML, CSS และ JavaScript ไม่ต้องติดตั้ง framework หรือ build ก่อนใช้งาน

## วิธีนำขึ้น GitHub Pages
1. สร้าง Repository ใหม่บน GitHub (แนะนำชื่อ `yourusername.github.io`)
2. อัปโหลดไฟล์ `index.html`, `style.css` และ `script.js` ไปไว้ที่ root ของ repository
3. เข้า Settings → Pages
4. เลือก Deploy from a branch → Branch: `main` → Folder: `/ (root)` แล้วกด Save
5. รอสักครู่ เว็บไซต์จะเปิดได้ที่ `https://yourusername.github.io`

## จุดที่ควรแก้ก่อนเผยแพร่
- ค้นหา `YOUR NAME` และ `Your Name` แล้วแทนด้วยชื่อจริง
- แก้ `your.email@example.com` เป็นอีเมลที่ต้องการเผยแพร่
- แก้ `yourusername` เป็นชื่อบัญชี GitHub
- ตรวจสอบข้อมูลการศึกษา ทักษะ และรายละเอียดโปรเจกต์ให้ตรงกับข้อมูลล่าสุด
- สามารถแก้สีหลักได้จากตัวแปร `--red` ใน `style.css`

เว็บไซต์นี้ออกแบบให้รองรับมือถือและคอมพิวเตอร์ และใช้ anchor navigation เพื่อเลื่อนไปยังแต่ละหัวข้อ


## รูปโปรไฟล์
ใส่รูปไว้ในโฟลเดอร์ `images` โดยใช้ชื่อไฟล์ `profile.jpg` (เว็บไซต์ชุดนี้มีรูปที่แนบมาให้แล้ว) หากเปลี่ยนรูปใหม่ ให้ใช้ชื่อเดิมหรือแก้ตำแหน่งไฟล์ใน `index.html`
