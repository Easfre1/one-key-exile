# One Key Exile

[ภาษาไทยอยู่ด้านล่าง](#ภาษาไทย)

Press one key in Path of Exile 2 and see what things are worth, right on your screen.

Up to version 0.4.2 its name was "PoE2 Price Overlay".

## What it shows

- Ritual: the price of each reward, and a total
- Rune rewards: in the rune list, and over Expedition stones
- Rumours: a tier for each island rumour (you can change the tiers)
- Essences on imprisoned monsters
- Currency Exchange: the item list
- Special stash tabs, like Currency or Essence: each stack, a total, and what changed today (your items and the prices apart)
- Your inventory, with its own total

You can switch off each of these in **Settings**, **Functions**.

The app is still new. A **"?"** means it is not sure, or it knows no price.

## How to start

1. Open **Releases** on this page and download the zip. You do not need the other files.
2. Unzip it into its own folder. Do not start it from inside the zip.
3. Open **One Key Exile.exe**. The first start takes a while, because it gets the item pictures.
4. In the game, open one of the things from the list and press the key.

| Key | What it does |
|---|---|
| **F5** | shows the prices |
| **F6** | hides them |
| **Ctrl+Alt+V** | turns the app on or off |

You can change all three keys in the app.

The prices stay 5 seconds. In **Settings** you can choose another time, or **While I hold the key**: then they stay until you let go.

**Controller:** in **Settings**, **Controller** you can choose a button to see the prices. It is tried in the real game with an Xbox-type controller. PlayStation and Nintendo controllers are not tried there yet.

**New prices** come every 30 minutes. In **Settings**, **App** you can choose 5 or 15 minutes for the time the game is open.

**Screenshots and streams** show the prices too. You can switch that off in **Settings**, **Functions**.

You need:

- Windows 10 (version 2004 or newer) or Windows 11. It does not work on other systems.
- The game in **Windowed** or **Windowed Fullscreen** (borderless). It does not work in Fullscreen.
- Internet, for the prices.
- For rumours in an English game: English in the Windows language settings.

## You have 0.4.2?

It cannot update itself, so change it once by hand:

1. Close the old app completely.
2. Unzip the new version into a new folder and start it.
3. Delete the old folder.

Your settings stay.

## Updates

From 0.4.3 on, the app looks for a new version on this page each time it starts, and updates itself. It needs about 700 MB of free space for that. Do not turn off the PC while it updates.

From 0.4.5 on, there is also a button at the top of the app: **Check for update**. If there is a new version, click **Update**. If that does not work, **Open download page** brings you here.

Your app did not update itself? Then download the newest zip from **Releases** once by hand, unzip it into a new folder, and delete the old one. Your settings stay.

## The blue Windows warning

Windows may show a blue box: "Windows protected your PC". It comes because the app is not signed, so Windows does not know who made it. To go on, click **More info**, then **Run anyway**. Only do that if you trust this page. If you are not sure, do not run it.

Next to the zip there is a small text file with its SHA-256. With it you can check that your download is the same file.

## Something does not work?

1. In the app, open **Settings**, **App**, and turn on **Problem report**.
2. Press the key for the prices in the game, where it goes wrong.
3. Click **Save report**. The app makes one zip file and shows you where it is.
4. Send that file to the person who gave you the app.

The report has pictures of your game window, and **your chat can be on them**. Look at them before you send it, and do not post it in public. The app itself sends nothing.

## What it does with your game

- It takes one look at the screen each time you press the key or the controller button for the prices.
- It listens to a controller only after you chose a button for it.
- It sends no keys and no clicks to the game, and nothing to the controller.
- It does not read or change the game's memory or files.
- Your screen pictures stay on your PC. The app only gets prices from poe.ninja, item names and pictures from the Path of Exile website and poe.ninja, and new versions from this page.

We cannot promise what Grinding Gear Games thinks of any tool. You use it at your own risk.

## Credits

- This is a fan-made tool. It is **not affiliated with or endorsed by Grinding Gear Games**.
- Prices come from [poe.ninja](https://poe.ninja). This tool is not made by poe.ninja.
- Rune recipes come from [poe2db.tw](https://poe2db.tw/us/Runeshape_Combinations), licence [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/). We kept only the runes, the reward and the count, and added item ids. So our file `rune_recipes.json` has the same licence: you may share and change it if you name poe2db.tw, do not make money with it, and keep the same licence.
- Other software inside the app: see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

---

## ภาษาไทย

กดปุ่มเดียวใน Path of Exile 2 แล้วเห็นราคาของบนหน้าจอได้เลย

ถึงเวอร์ชัน 0.4.2 แอปนี้ชื่อ "PoE2 Price Overlay"

### ดูอะไรได้บ้าง

- Ritual: ราคาของรางวัลแต่ละชิ้น พร้อมยอดรวม
- รางวัลจากรูน: ทั้งในหน้าชุดรูปอักขระ และบนหิน Expedition
- ข่าวลือ: เทียร์ของข่าวลือแต่ละเกาะ (ปรับเทียร์เองได้)
- เอสเซนส์บนมอนสเตอร์ที่ถูกขังอยู่
- หน้าแลกเงิน: รายการไอเทม
- แท็บพิเศษใน stash เช่น Currency หรือ Essence: ราคาแต่ละกอง ยอดรวม และวันนี้เปลี่ยนไปเท่าไหร่ (แยกให้ว่ามาจากของหรือจากราคา)
- ของในกระเป๋า มียอดรวมแยกของตัวเอง

อันไหนไม่ใช้ ปิดได้ใน **ตั้งค่า** หัวข้อ **ฟังก์ชัน**

แอปนี้ยังใหม่อยู่ ถ้าขึ้น **"?"** แปลว่าแอปไม่แน่ใจ หรือยังไม่มีราคา

### วิธีเริ่มใช้

1. เข้าไปที่ **Releases** ในหน้านี้ แล้วโหลดไฟล์ zip ไฟล์อื่นไม่ต้องโหลด
2. แตกไฟล์ลงโฟลเดอร์แยกไว้ต่างหาก อย่าเปิดแอปจากใน zip ตรง ๆ
3. เปิด **One Key Exile.exe** ครั้งแรกจะนานหน่อย เพราะต้องโหลดรูปไอเทมก่อน
4. ในเกม เปิดหน้าต่างอันไหนก็ได้จากรายการด้านบน แล้วกดปุ่มดูราคา

| ปุ่ม | ใช้ทำอะไร |
|---|---|
| **F5** | ดูราคา |
| **F6** | ซ่อนราคา |
| **Ctrl+Alt+V** | เปิดหรือปิดแอป |

ทั้งสามปุ่มเปลี่ยนได้ในแอป

ราคาจะค้างบนจอ 5 วินาที เปลี่ยนเวลาได้ใน **ตั้งค่า** หรือเลือก **ตอนกดปุ่มค้างไว้** ราคาก็จะอยู่จนกว่าจะปล่อยปุ่ม

**ใช้จอยก็ได้:** เลือกปุ่มดูราคาได้ใน **ตั้งค่า** หัวข้อ **จอย** ลองในเกมจริงแล้วกับจอยแบบ Xbox ส่วนจอย PlayStation กับ Nintendo ยังไม่ได้ลองในเกม

**ราคาใหม่** มาทุก 30 นาที ถ้าอยากให้ไวขึ้นตอนเปิดเกมอยู่ เลือก 5 หรือ 15 นาทีได้ใน **ตั้งค่า** หัวข้อ **แอป**

**แคปจอหรือสตรีม** ก็เห็นราคาด้วย ถ้าไม่อยากให้เห็น ปิดได้ใน **ตั้งค่า** หัวข้อ **ฟังก์ชัน**

สิ่งที่ต้องมี:

- Windows 10 (เวอร์ชัน 2004 ขึ้นไป) หรือ Windows 11 เท่านั้น ระบบอื่นใช้ไม่ได้
- ตั้งเกมเป็น **Windowed** หรือ **Windowed Fullscreen** ถ้าเป็น Fullscreen จะใช้ไม่ได้
- อินเทอร์เน็ต ไว้โหลดราคา
- ถ้าเล่นเกมเป็นภาษาอังกฤษแล้วอยากดูข่าวลือ ต้องเพิ่มภาษาอังกฤษในตั้งค่าภาษาของ Windows ด้วย

### ใครใช้ 0.4.2 อยู่

เวอร์ชันนั้นอัปเดตตัวเองไม่ได้ ต้องเปลี่ยนเองครั้งเดียว:

1. ปิดแอปเก่าให้สนิท
2. แตกไฟล์เวอร์ชันใหม่ลงโฟลเดอร์ใหม่ แล้วเปิดได้เลย
3. ลบโฟลเดอร์เก่าทิ้ง

ค่าที่ตั้งไว้ยังอยู่เหมือนเดิม

### การอัปเดต

ตั้งแต่ 0.4.3 ทุกครั้งที่เปิดแอป แอปจะเช็กเวอร์ชันใหม่จากหน้านี้แล้วอัปเดตให้เอง ต้องมีที่ว่างในเครื่องประมาณ 700 MB ตอนกำลังอัปเดตอย่าเพิ่งปิดคอม

ตั้งแต่ 0.4.5 มีปุ่ม **เช็กอัปเดต** อยู่ด้านบนของแอปด้วย ถ้ามีเวอร์ชันใหม่ กด **อัปเดต** ได้เลย ถ้าอัปเดตไม่ได้ กด **เปิดหน้าดาวน์โหลด** แล้วจะมาที่หน้านี้

ถ้าแอปไม่อัปเดตเอง ให้โหลด zip ล่าสุดจาก **Releases** เองครั้งเดียว แตกไฟล์ลงโฟลเดอร์ใหม่ แล้วลบอันเก่าทิ้ง ค่าที่ตั้งไว้ยังอยู่

### หน้าต่างเตือนสีฟ้าของ Windows

Windows อาจขึ้นกล่องสีฟ้าว่า "Windows protected your PC" เพราะแอปนี้ไม่ได้เซ็นรับรองไว้ Windows เลยไม่รู้ว่าใครทำ ถ้าจะเปิดต่อ ให้กด **More info** แล้วกด **Run anyway** แต่ทำแบบนี้เฉพาะถ้าเชื่อใจหน้านี้เท่านั้น ถ้าไม่แน่ใจก็อย่าเปิด

ข้าง ๆ ไฟล์ zip มีไฟล์ข้อความเล็ก ๆ บอกค่า SHA-256 เอาไว้เช็กได้ว่าไฟล์ที่โหลดมาเป็นไฟล์เดียวกัน

### ถ้ามีอะไรใช้ไม่ได้

1. ในแอป เข้า **ตั้งค่า** หัวข้อ **แอป** แล้วเปิด **รายงานปัญหา**
2. กดปุ่มดูราคาในเกม ตรงหน้าที่มีปัญหา
3. กด **บันทึกรายงาน** แอปจะทำไฟล์ zip ให้หนึ่งไฟล์ แล้วเปิดให้ดูว่าอยู่ตรงไหน
4. ส่งไฟล์นั้นให้คนที่ให้แอปนี้มา

ในรายงานมีภาพหน้าต่างเกม **อาจเห็นแชตของคุณด้วย** เปิดดูก่อนส่ง และอย่าเอาไปโพสต์ที่สาธารณะ ตัวแอปไม่ได้ส่งอะไรออกไปเอง

### แอปทำอะไรกับเกมบ้าง

- กดปุ่มดูราคาหนึ่งครั้ง แอปดูหน้าจอหนึ่งครั้ง ไม่ว่าจะกดจากคีย์บอร์ดหรือจอย
- แอปจะฟังปุ่มจากจอยก็ต่อเมื่อเราเลือกปุ่มไว้แล้วเท่านั้น
- ไม่ส่งปุ่มหรือคลิกอะไรเข้าไปในเกม และไม่ส่งอะไรไปที่จอย
- ไม่อ่านและไม่แก้หน่วยความจำหรือไฟล์ของเกม
- ภาพหน้าจออยู่แค่ในเครื่องของคุณ แอปแค่โหลดราคาจาก poe.ninja ชื่อกับรูปไอเทมจากเว็บของ Path of Exile กับ poe.ninja และเวอร์ชันใหม่จากหน้านี้

เราสัญญาแทน Grinding Gear Games ไม่ได้ว่าเขาจะมองเครื่องมือแบบนี้ยังไง ใช้แล้วต้องรับความเสี่ยงเอง

### ที่มาและเครดิต

- แอปนี้แฟนเกมทำเอง **ไม่ได้เกี่ยวข้องกับ Grinding Gear Games และทางเขาไม่ได้รับรอง**
- ราคามาจาก [poe.ninja](https://poe.ninja) แต่ poe.ninja ไม่ได้เป็นคนทำแอปนี้
- สูตรรูนมาจาก [poe2db.tw](https://poe2db.tw/us/Runeshape_Combinations) ใช้สัญญาอนุญาต [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/) เราเก็บไว้แค่รูน รางวัล กับจำนวน แล้วเพิ่มรหัสไอเทมเข้าไป ไฟล์ `rune_recipes.json` ของเราเลยใช้สัญญาเดียวกัน คือแชร์หรือแก้ได้ แต่ต้องบอกว่ามาจาก poe2db.tw ห้ามเอาไปหาเงิน และต้องใช้สัญญาเดิม
- ซอฟต์แวร์อื่นที่อยู่ในแอป ดูได้ที่ [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)
