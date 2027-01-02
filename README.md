# Minecraft Horizon — ไฟล์และวิธีติดตั้ง

ไฟล์ใน repository นี้ทำมาสำหรับ **Horizon / Minecraft 26.4.1** แต่ละไฟล์เป็นคนละประเภทและต้องติดตั้งคนละตำแหน่ง อย่าแตกไฟล์ `.hshader` หรือ resource pack เว้นแต่ระบุไว้ด้านล่าง

## รายการไฟล์

| ไฟล์ | ประเภทและหน้าที่ |
| --- | --- |
| `Armor-Visibility-1.0.0-Horizon-26.4.1.zip` | แพ็กแจกจ่ายม็อด Armor Visibility ภายในมี `armor_visibility.hmod` สำหรับติดตั้ง, คู่มือไทย `Armor-Visibility-Guide-TH.html`, ซอร์สโค้ดและไฟล์ภาษา |
| `Horizon-Clear-Background-26.4.1.zip` | Resource pack ทำให้พื้นหลังเมนูโปร่งใสขึ้น ใช้ไฟล์ ZIP โดยไม่แตกไฟล์ |
| `Dot-Smooth-Dusk-Cirrus-2.1.0-horizon-26.4.1.hshader` | Shader pack สำหรับ Horizon ใช้ไฟล์ `.hshader` โดยไม่แตกไฟล์ |
| `LICENSE` | ข้อมูลสัญญาอนุญาตที่แนบมากับ repository |

## ติดตั้ง Armor Visibility

1. ปิดเกม แล้วเปิด Horizon Launcher
2. เลือกโปรไฟล์ **26.4.1** ที่ต้องการใช้ กดเมนู `⋮` หรือรูปไอคอนfolder แล้วเลือก **Open folder** หากเพิ่งสร้างโปรไฟล์ ให้เปิดและปิดเกมหนึ่งครั้งก่อน
3. เปิด `Armor-Visibility-1.0.0-Horizon-26.4.1.zip` แล้วนำเฉพาะไฟล์ `armor_visibility.hmod` ไปวางในโฟลเดอร์ `horizon-mods` ของโปรไฟล์ หากยังไม่มี ให้สร้างโฟลเดอร์นี้
4. ในโฟลเดอร์โปรไฟล์เดียวกับ `options.txt` ให้สร้างหรือแก้ไข `horizon-mods.txt` แล้วเพิ่มบรรทัด:

   ```text
   mod.armor_visibility:true
   ```

   เก็บบรรทัดเปิดใช้ม็อดอื่นที่มีอยู่ไว้ด้วย
5. เปิดเกม แล้วไปที่ **Options → Mods → Armor Visibility → Config**

ม็อดนี้ทำงานฝั่งเครื่องผู้เล่น หากต้องการให้เพื่อนเห็นการแสดงผลแบบเดียวกัน เพื่อนต้องติดตั้งม็อดด้วย คู่มือภาษาไทยแบบเต็มอยู่ใน ZIP ชื่อ `Armor-Visibility-Guide-TH.html`

## ติดตั้ง Horizon Clear Background

ในเกมไปที่ **Options → Resource Packs → Open Pack Folder** แล้ววาง `Horizon-Clear-Background-26.4.1.zip` ลงในโฟลเดอร์ที่เปิดขึ้น **ไม่ต้องแตก ZIP** กลับเข้าเกม เปิดใช้งานแพ็กและเลื่อนให้อยู่เหนือแพ็ก GUI ที่อาจทับกัน จากนั้นตั้ง **Menu Background Blur** เป็น **Off / 0**

แพ็กนี้เป็น resource pack ไม่ใช่ shader หรือม็อด และไม่ได้แทนที่ไฟล์เกม แพ็กอื่นหรือ resource pack จากเซิร์ฟเวอร์ที่แก้ `core/gui` อาจขัดแย้งกันได้

## ติดตั้ง Dot Smooth Dusk Cirrus

วาง `Dot-Smooth-Dusk-Cirrus-2.1.0-horizon-26.4.1.hshader` ไว้ในโฟลเดอร์ `shaderpacks` ของโปรไฟล์ Horizon แล้วเปิดเกมและเลือก **Dot Smooth Dusk Cirrus 2.1.0** ในหน้าเลือก shader

ไม่ต้องแตกไฟล์หรือคัดลอกไฟล์ `.wgsl` ภายในด้วยตนเอง ชื่อ ID ของ shader นี้แยกจาก Cirrus 2.0.0 จึงติดตั้งคู่กันได้ ค่าที่ปรับแต่งไว้ก่อนหน้าอาจต้องตั้งใหม่

## ถอนการติดตั้ง

- **Armor Visibility:** ปิดเกม ตั้งบรรทัดใน `horizon-mods.txt` เป็น `mod.armor_visibility:false` หรือย้าย `armor_visibility.hmod` ออกจาก `horizon-mods`
- **Clear Background:** ปิดแพ็กในหน้า Resource Packs หรือเอา ZIP ออกจากโฟลเดอร์ resource packs
- **Dot Smooth Dusk Cirrus:** เปลี่ยนไปใช้ shader อื่น แล้วเอาไฟล์ `.hshader` ออกจาก `shaderpacks`

หากติดตั้งไม่ได้ ให้ตรวจว่ากำลังแก้ไขโฟลเดอร์ของโปรไฟล์ Horizon ที่เปิดใช้งานอยู่ และใช้ไฟล์รุ่น **26.4.1** ให้ตรงกับเกม
