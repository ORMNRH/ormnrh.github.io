# ORMNRH Report — Portal

Static wrapper page ที่ฝัง [ORMNRH Report](https://github.com/sutthithep/ormnrh-report) (รันบน Google Apps
Script) ไว้ใน `<iframe>` เต็มจอ เพื่อให้ URL ที่ผู้ใช้เห็นเป็นโดเมนของ GitHub Pages แทนที่จะเป็น
`script.google.com` — repo หลัก (โค้ดจริง, Apps Script, Cloudflare Worker) อยู่ที่
[sutthithep/ormnrh-report](https://github.com/sutthithep/ormnrh-report) (private) repo นี้แยกเป็น public
repo ต่างหากเพราะ GitHub Pages ต้องการ public repo ถึงจะใช้ได้ฟรี

**URL:** https://sutthithep.github.io/ormnrh-portal/

## ถ้า deployment ของ Apps Script เปลี่ยน (เช่นสร้าง version ใหม่)

แก้ `src` ใน `index.html` เป็น URL ของ deployment ใหม่ แล้ว push เข้า `main` — GitHub Pages deploy ให้
อัตโนมัติ (ไม่ต้องมี build step ใดๆ เพราะเป็น static HTML ไฟล์เดียว)
