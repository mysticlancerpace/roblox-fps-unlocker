<div align="center">

<img src="assets/banner.svg" alt="ปลดล็อก FPS Roblox: Roblox ล็อกไว้ที่ 60 FPS ทั้งที่จอ 240 Hz แสดงได้ถึง 240 เฟรมต่อวินาที" width="100%">

<h1>FPS Unlocker for Roblox — โปรแกรมฟรีปลดล็อก FPS Roblox และแก้แลคบน Windows</h1>

<p><b>FPS Unlocker for Roblox</b> คือ<b>โปรแกรมปลดล็อก FPS Roblox</b> ที่ฟรีและโอเพนซอร์ส สำหรับ Windows 10 และ 11 ตั้ง<b>เพดาน FPS ของ Roblox</b> (frame cap) ให้เท่ากับ refresh rate ของจอคุณในคลิกเดียว คงค่าไว้ให้หลัง Roblox อัปเดต และแก้แลคในเซิร์ฟเวอร์ที่คนเยอะ<br>
จะ 120, 144, 165 หรือ <b>Roblox 240 FPS</b> ก็เขียนลงไฟล์ตั้งค่าเดียวกับที่เมนูในเกมใช้ ไม่มีการ inject ใด ๆ</p>

<p>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest"><img alt="เวอร์ชันล่าสุด" src="https://img.shields.io/github/v/release/mysticlancerpace/roblox-fps-unlocker?style=flat-square&labelColor=12151c&color=4cb4ff"></a>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/stargazers"><img alt="จำนวนดาวบน GitHub" src="https://img.shields.io/github/stars/mysticlancerpace/roblox-fps-unlocker?style=flat-square&labelColor=12151c&color=4cb4ff"></a>
<a href="LICENSE"><img alt="สัญญาอนุญาต MIT" src="https://img.shields.io/badge/license-MIT-4cb4ff?style=flat-square&labelColor=12151c"></a>
<img alt="Windows 10 และ 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-4cb4ff?style=flat-square&labelColor=12151c">
<a href="https://github.com/DISCORD_INVITE"><img alt="คอมมูนิตี้ Discord" src="https://img.shields.io/badge/Discord-join-4cb4ff?style=flat-square&labelColor=12151c"></a>
</p>

<p>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip"><img alt="ดาวน์โหลด FPS Unlocker for Roblox สำหรับ Windows (ตัวติดตั้ง)" src="https://img.shields.io/badge/Download_for_Windows-installer-4cb4ff?style=for-the-badge&labelColor=04182b&logo=windows&logoColor=white"></a>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip"><img alt="ดาวน์โหลดไฟล์ zip แบบ portable" src="https://img.shields.io/badge/Portable-zip-12151c?style=for-the-badge&labelColor=12151c&color=222733"></a>
</p>

<a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <b>ไทย</b>

<p>
<a href="#why-is-roblox-capped-at-60-fps">ทำไมต้อง 60?</a> ·
<a href="#quick-start-3-steps">เริ่มต้นใช้งาน</a> ·
<a href="#what-it-does">ฟีเจอร์</a> ·
<a href="#in-game-setting-vs-fps-unlocker">ตั้งค่าในเกม vs FPS Unlocker</a> ·
<a href="#faq">คำถามที่พบบ่อย</a> ·
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest">Releases</a>
</p>

</div>

---

<a id="at-a-glance"></a>
## ภาพรวม

| | |
|---|---|
| **คืออะไร** | โปรแกรมปลดล็อก FPS และแก้แลค Roblox บน PC |
| **ราคา / สัญญาอนุญาต** | ฟรี โอเพนซอร์สแบบ MIT ไม่มีโฆษณา ไม่ต้องมีบัญชี |
| **แพลตฟอร์ม** | Windows 10 (1909 ขึ้นไป) และ Windows 11 แบบ x64 ใช้กับ Roblox Player (จาก roblox.com หรือ Bloxstrap) ส่วนเวอร์ชัน Microsoft Store ใช้ได้เฉพาะการตั้งเพดาน FPS |
| **ข้อมูล** | ไม่เก็บ telemetry และต่อเน็ตแค่ตอนเช็กอัปเดตเท่านั้น |
| **ฟีเจอร์หลัก** | เพดาน FPS ตรงกับจอของคุณ (120 / 144 / 165 / 240 / Max), คงค่าไว้หลัง Roblox อัปเดต, แก้แลคด้วย fast flags ที่อยู่ใน allowlist, พักโปรแกรมเบื้องหลัง, ทดสอบ FPS ก่อน/หลัง, สำรองข้อมูลและกู้คืนในคลิกเดียว |
| **สิ่งที่แก้ / สิ่งที่ไม่แตะเด็ดขาด** | เพดาน FPS: ค่า `FramerateCap` ใน `%LOCALAPPDATA%\Roblox\GlobalBasicSettings_13.xml` ซึ่งเป็นไฟล์ที่ตัวเลือก Maximum Frame Rate ในเกมบันทึกค่าไว้ ตัวแก้แลค: flags ที่อยู่ใน allowlist ในไฟล์ `ClientAppSettings.json` ของโฟลเดอร์เวอร์ชันปัจจุบัน ไม่เปิดโปรเซสของ Roblox ไม่ inject DLL และไม่แก้หน่วยความจำ |
| **Anti-cheat** | ไม่แตะ Hyperion ไม่มีเครื่องมือจากบุคคลที่สามตัวไหนรับปากอะไรแทน Roblox ได้ และโปรแกรมนี้ไม่เคยอ้างว่า "กันแบน" |
| **ใช้แทน** | `rbxfpsunlocker` (ถูก archive เมื่อมิถุนายน 2024) และใช้ควบคู่กับตัวเลือก Maximum Frame Rate ในเกมและ Bloxstrap ได้ |
| **เวอร์ชัน** | 1.0.0 |

<a id="why-is-roblox-capped-at-60-fps"></a>
## ทำไม Roblox ถึงล็อก FPS ไว้ที่ 60?

Roblox ตั้ง**เพดาน FPS ไว้ที่ 60** มาให้ตั้งแต่แรก มือถือ โน้ตบุ๊ก และจอสำนักงานส่วนใหญ่รีเฟรชภาพ 60 ครั้งต่อวินาที ค่า 60 จึงเป็นค่าเริ่มต้นที่สมเหตุสมผลมานานหลายปี แต่จอเกมมิ่ง 144, 165 หรือ 240 Hz แสดงเฟรมได้มากกว่านั้นมาก พอมีเพดานนี้อยู่ จอก็ต้องแสดงภาพเดิมซ้ำหลายรอบติดกัน เกมเลยรู้สึกหน่วงกว่าที่ควรจะเป็น

พูดง่าย ๆ ก็คือ **คอมของคุณอาจวาดได้เกิน 200 เฟรมต่อวินาที แต่ Roblox สั่งให้หยุดที่ 60 แล้วจอของคุณก็ได้แต่รอ**

ช่วงหลังมานี้มีสองอย่างที่เปลี่ยนไป และไกด์ "ปลดล็อก FPS Roblox" ส่วนใหญ่ในเน็ตก็ล้าสมัยไปแล้ว:

1. **ปี 2024:** Roblox เพิ่มตัวเลือก **Maximum Frame Rate** ในการตั้งค่าในเกมบน PC โดยมีค่าตายตัวให้เลือกไม่กี่ระดับ สูงสุดที่ 240
2. **29 กันยายน 2025:** Roblox เริ่มอ่าน fast flags จาก `ClientAppSettings.json` เฉพาะตัวที่อยู่ใน **allowlist** เท่านั้น ส่วน flag เฟรมเรตตัวเก่าไม่อยู่ในรายการนี้ วิธีปรับแต่งที่พึ่ง flag ตัวนั้นจึงถูกเมินไปหมดแล้ว

FPS Unlocker for Roblox ทำงานไปตามการเปลี่ยนแปลงทั้งสองข้อนี้ ไม่ได้หาทางเลี่ยง โปรแกรมตั้งเพดาน FPS ไว้ที่เดียวกับที่เมนูในเกมบันทึก ปรับให้ตรงกับจอของคุณ ตรวจซ้ำทุกครั้งหลัง Roblox อัปเดต และใช้เฉพาะ flags ที่ Roblox ยังอนุญาตสำหรับตัวแก้แลค

<a id="quick-start-3-steps"></a>
## เริ่มต้นใช้งาน (3 ขั้นตอน)

| 1. ดาวน์โหลด | 2. ปิด Roblox | 3. กด **Unlock** |
|---|---|---|
| โหลด[ตัวติดตั้งหรือไฟล์ zip แบบ portable](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest) ได้เลย ไม่ต้องมีบัญชี | Roblox บันทึกการตั้งค่าตอนปิดโปรแกรม จึงต้องปิดก่อน ค่าเพดานใหม่ถึงจะอยู่ | โปรแกรมอ่าน refresh rate ของจอคุณ (ในตัวอย่างคือ 240 Hz) แล้วตั้งเพดานให้เท่ากัน เข้าเกมแล้วกด <kbd>Shift</kbd>+<kbd>F5</kbd> เพื่อดู FPS |

<div align="center">
<img src="assets/gifs/unlock-roblox-fps.gif" alt="ตัวอย่างการปลดล็อก FPS Roblox: เลือก 120, 144 แล้วก็ 240 FPS จากนั้นกด Unlock 240 FPS" width="860">
</div>

<a id="what-it-does"></a>
## โปรแกรมนี้ทำอะไรได้บ้าง

<table>
<tr>
<td width="33%" valign="top">✓ <b>ปลดล็อก FPS ในคลิกเดียว</b><br><sub>ตั้งเพดาน FPS ของ Roblox เป็น 120, 144, 165, 240 หรือ Max โดยค่าเริ่มต้นคือ refresh rate ของจอคุณ</sub></td>
<td width="33%" valign="top">✓ <b>ค่าอยู่ครบหลัง Roblox อัปเดต</b><br><sub>อัปเดตแต่ละครั้งจะติดตั้งลงโฟลเดอร์ <code>version-…</code> ใหม่ โปรแกรมจะตรวจพบ ใส่ตัวแก้แลคของคุณลงโฟลเดอร์ใหม่ให้ และตรวจเพดาน FPS อีกรอบ</sub></td>
<td width="33%" valign="top">✓ <b>ลื่นขึ้นในเซิร์ฟเวอร์ที่คนเยอะ</b><br><sub>ลดรายละเอียดของวัตถุระยะไกลและย่นระยะแสดงหญ้า โดยใช้เฉพาะ flags ที่อยู่ใน allowlist ของ Roblox</sub></td>
</tr>
<tr>
<td valign="top">✓ <b>คุณภาพ texture</b><br><sub>Low, Auto หรือ High โดย Low ช่วยประหยัด VRAM บนการ์ดจอ 4 GB และโน้ตบุ๊ก</sub></td>
<td valign="top">✓ <b>ข้ามการอัปเดตเงา</b><br><sub>พักการอัปเดตแสงและเงา มักเป็นตัวที่เห็นผลชัดที่สุดบนการ์ดจอออนบอร์ด</sub></td>
<td valign="top">✓ <b>พักโปรแกรมเบื้องหลัง</b><br><sub>การซิงก์ OneDrive, launcher เกม และตัวอัปเดตต่าง ๆ จะหยุดรอระหว่างที่เปิด Roblox แล้วกลับมาทำงานต่อเมื่อปิด</sub></td>
</tr>
<tr>
<td valign="top">✓ <b>ทดสอบ FPS ก่อนและหลัง</b><br><sub>30 หรือ 60 วินาที บันทึก frame time ด้วย PresentMon จากภายนอก Roblox: FPS เฉลี่ย, 1% low, frame time</sub></td>
<td valign="top">✓ <b>หา Roblox ที่ติดตั้งไว้เจอทุกตัว</b><br><sub>ทั้ง Roblox Player, Bloxstrap และเวอร์ชัน Microsoft Store การเปลี่ยนแปลงจึงลงถูกที่</sub></td>
<td valign="top">✓ <b>สำรองข้อมูลและกู้คืนในคลิกเดียว</b><br><sub>บันทึกไว้ก่อนเปลี่ยนทุกครั้ง การตั้งค่าดั้งเดิมของคุณจะถูกเก็บไว้ตลอด และคืนกลับได้ตอนถอนการติดตั้ง</sub></td>
</tr>
<tr>
<td valign="top">✓ <b>Graphics API และ anti-aliasing</b><br><sub>ลอง DirectX 11 หรือ Vulkan ถ้าเจออาการกระตุก และปิด MSAA แบบบังคับเพื่อความเร็ว</sub></td>
<td valign="top">✓ <b>ไม่ inject อะไรทั้งนั้น</b><br><sub>ไม่มี DLL ไม่แก้หน่วยความจำ ไม่แตะ Hyperion เปลี่ยนเฉพาะไฟล์ตั้งค่าของ Roblox เอง</sub></td>
<td valign="top">✓ <b>ฟรี โอเพนซอร์ส เป็นส่วนตัว</b><br><sub>สัญญาอนุญาต MIT ไม่มีโฆษณา ไม่ต้องมีบัญชี ไม่เก็บ telemetry และต่อเน็ตแค่ตอนเช็กอัปเดตเท่านั้น</sub></td>
</tr>
</table>

<a id="screenshots"></a>
## ภาพหน้าจอ

<div align="center">
<img src="assets/screenshots/roblox-lag-fix.png" alt="หน้าแก้แลค Roblox: คุณภาพ texture, รายละเอียดระยะไกล, หญ้า, ข้ามเงา, graphics API และพักโปรแกรมเบื้องหลัง" width="860">
<table>
<tr>
<td width="50%"><img src="assets/screenshots/roblox-fps-test-before-after.png" alt="ทดสอบ FPS Roblox: กราฟ frame time ก่อนและหลังปลดล็อก FPS เฉลี่ยจาก 60 เป็น 212, 1% low จาก 49 เป็น 141" width="420"></td>
<td width="50%"><img src="assets/screenshots/roblox-update-keeps-fps-unlock.png" alt="หน้ารายการ Roblox ที่ติดตั้ง: โฟลเดอร์เวอร์ชันของ Roblox Player, ตรวจพบ Bloxstrap และใส่การตั้งค่ากลับให้หลัง Roblox อัปเดต" width="420"></td>
</tr>
<tr>
<td align="center"><sub>ทดสอบ FPS: 30 วินาทีเดิม ก่อนและหลัง</sub></td>
<td align="center"><sub>Roblox อัปเดตแล้ว แต่ 240 ของคุณยังอยู่</sub></td>
</tr>
</table>
</div>

<details>
<summary><b>อีกสองหน้าจอ: แบ็กอัปและการตั้งค่า</b></summary>
<br>
<img src="assets/screenshots/roblox-settings-backup-restore.png" alt="หน้าสำรองและกู้คืนการตั้งค่า Roblox ที่เก็บการตั้งค่าดั้งเดิมไว้ตลอด" width="420">
<img src="assets/screenshots/roblox-fps-unlocker-settings.png" alt="การตั้งค่าของ FPS Unlocker for Roblox: ตรวจพบจอ 240 Hz, เพดาน FPS ตาม refresh rate, เปิดพร้อม Windows" width="420">
<br>
<img src="assets/gifs/roblox-update-reapply.gif" alt="ตรวจพบ Roblox อัปเดต เจอโฟลเดอร์เวอร์ชันใหม่ และใส่ค่า 240 FPS กลับให้อัตโนมัติ" width="420">
<img src="assets/gifs/roblox-fps-test.gif" alt="การทดสอบ FPS Roblox บันทึก frame time 30 วินาที แล้วแสดงผลก่อนและหลัง" width="420">
</details>

<a id="in-game-setting-vs-fps-unlocker"></a>
## ตั้งค่าในเกม vs FPS Unlocker

พูดกันตรง ๆ: **ตัวเลือก Maximum Frame Rate ที่มีในเกมนั้นดีอยู่แล้ว** ถ้า refresh rate ของจอคุณตรงกับค่าที่เกมมีให้เลือก และคุณไม่ต้องการตัวแก้แลค ก็อาจไม่จำเป็นต้องใช้โปรแกรมนี้เลย ส่วนที่ต่างกัน ณ ตอนที่เขียน มีดังนี้:

| | ตั้งค่าในเกม Roblox | FPS Unlocker for Roblox |
|---|---|---|
| ราคา | ฟรี | ฟรี โอเพนซอร์ส (MIT) |
| ตัวเลือกเพดาน FPS | ค่าตายตัวเป็นระดับ สูงสุด 240 | ค่าใดก็ได้ตามจอของคุณ (เช่น 165 หรือ 175) สูงสุด 240 และมี Max |
| รู้ refresh rate ของจอ | ไม่รู้ ต้องเลือกระดับเอง | รู้ อ่านค่าจาก Windows |
| หลัง Roblox อัปเดต | เพดานยังอยู่ | ตรวจเพดานซ้ำ และคัดลอกตัวแก้แลคไปยังโฟลเดอร์เวอร์ชันใหม่ |
| ตัวแก้แลค | แถบเลื่อน Graphics Quality อันเดียว | คุณภาพ texture, รายละเอียดระยะไกล, หญ้า, เงา, graphics API, anti-aliasing |
| พักโปรแกรมเบื้องหลัง | ไม่มี | มี ระหว่างที่เปิด Roblox |
| ทดสอบ FPS ก่อนและหลัง | ตัวนับ FPS (<kbd>Shift</kbd>+<kbd>F5</kbd>) | บันทึก frame time, ค่าเฉลี่ย, 1% low |
| สำรองและกู้คืน | ไม่จำเป็น | ก่อนเปลี่ยนทุกครั้ง กู้คืนในคลิกเดียว |
| แพลตฟอร์ม | Windows และ Mac ในกรณีที่ Roblox มีตัวเลือกนี้ให้ | Windows 10 และ 11 เท่านั้น |

**เครื่องมือรุ่นเก่า พูดอย่างเป็นกลาง:** `rbxfpsunlocker` โปรแกรมโอเพนซอร์สที่คนรู้จักกันดี ถูกผู้พัฒนา archive ไปเมื่อมิถุนายน 2024 หลังจาก Roblox เพิ่มตัวเลือกในเกม ส่วน launcher แบบปรับแต่ง (bootstrapper) อย่าง Bloxstrap และ Fishstrap มีตัวแก้ไข fast flag ของตัวเอง แต่ตั้งแต่มี allowlist ก็ใส่ได้เฉพาะ flags ที่อยู่ใน allowlist เหมือนกัน FPS Unlocker ใช้ร่วมกับเครื่องมือเหล่านี้ได้ เมื่อเจอ Bloxstrap โปรแกรมจะปล่อยเรื่อง fast flags ให้ Bloxstrap จัดการ และตั้งแค่เพดาน FPS อย่างเดียว ทั้งหมดนี้เป็นข้อมูล ณ ตอนที่เขียน และอาจเปลี่ยนแปลงได้

<a id="myths-busted"></a>
## ไขความเชื่อผิด ๆ

| ที่คุณอาจเคยอ่านเจอ | ความจริงคือ |
|---|---|
| "ต้องใช้ injector ถึงจะเกิน 60 FPS ได้" | ไม่จริง Roblox มีการตั้งค่า Maximum Frame Rate ของตัวเอง และเพดาน FPS ก็เก็บอยู่ในไฟล์ตั้งค่าธรรมดา |
| "วาง `DFIntTaskSchedulerTargetFps` ลงใน ClientAppSettings.json" | ตั้งแต่ 29 กันยายน 2025 Roblox ไม่สนใจ flags ที่ไม่อยู่ใน allowlist และ flag ตัวนี้ก็ไม่อยู่ในนั้น |
| "FPS ยิ่งสูง ping ยิ่งต่ำ" | FPS คือความเร็วที่คอมของคุณวาดภาพ ส่วน ping คือการเชื่อมต่อระหว่างคุณกับเซิร์ฟเวอร์ การปลดล็อก FPS ทำให้เกมลื่นขึ้น ไม่ได้ทำให้เน็ตเร็วขึ้น |
| "ปลดล็อก FPS แล้วคอมจะร้อนจนพัง" | การ์ดจอทำงานหนักขึ้นที่ 240 เมื่อเทียบกับ 60 เหมือนกับเกมอื่นทุกเกม ถ้าเล่นบนโน้ตบุ๊กที่ใช้แบตเตอรี่อยู่ เลือก 60 หรือ 120 ก็เหมาะแล้ว |
| "โปรแกรมปลดล็อก FPS ตัวไหนก็รับประกันว่าไม่โดนแบน" | ไม่มีเครื่องมือไหนรับปากแบบนั้นได้ โปรแกรมนี้แก้แค่ไฟล์ตั้งค่า ซึ่งเป็นสิ่งเดียวกับที่เมนูในเกมทำ |

<a id="download"></a>
## ดาวน์โหลด

| แพ็กเกจ | ไฟล์ | หมายเหตุ |
|---|---|---|
| ตัวติดตั้ง | [`roblox-fps-unlocker.zip`](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip) | แนะนำ มีตัวเฝ้าใน system tray ที่ใส่ค่ากลับให้หลัง Roblox อัปเดต |
| Portable | [`roblox-fps-unlocker.zip`](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip) | ไม่ต้องติดตั้ง การตั้งค่าเก็บอยู่ในโฟลเดอร์ของโปรแกรม |
| Checksum | [`SHA256SUMS.txt`](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip) | ตรวจสอบก่อนเปิดใช้ |
| winget / Scoop | `winget install FPSUnlockerRoblox` · `scoop install roblox-fps-unlocker` | ส่งเข้าระบบหลังออก 1.0.0 อาจใช้ได้ช้ากว่าตัว release |

**ความต้องการของระบบ:** Windows 10 (1909 ขึ้นไป) หรือ Windows 11 แบบ x64 ใช้พื้นที่ดิสก์ประมาณ 9 MB ต้องมี Roblox Player ที่ติดตั้งจาก roblox.com (หรือผ่าน Bloxstrap) ส่วน Roblox เวอร์ชัน Microsoft Store ใช้ได้เฉพาะการตั้งเพดาน FPS ใช้ตัวแก้แลคไม่ได้

Windows SmartScreen อาจขึ้นคำเตือนกับโปรแกรมใหม่ที่ยอดดาวน์โหลดยังน้อย ให้ตรวจ SHA-256 checksum และดาวน์โหลดจากหน้า Releases ของ repository นี้เท่านั้น

<a id="faq"></a>
## คำถามที่พบบ่อย

<details>
<summary><b>ทำยังไงให้ Roblox ได้เกิน 60 FPS?</b></summary>

ปิด Roblox เปิด FPS Unlocker ใช้ค่าที่โปรแกรมแนะนำ (refresh rate ของจอคุณ) แล้วกด **Unlock** ถ้าไม่ใช้โปรแกรม: ใน Roblox ให้เปิดเมนู (<kbd>Esc</kbd>) → Settings → **Maximum Frame Rate** แล้วเลือกค่าสูงสุดที่จอคุณรองรับ ทั้งสองวิธีควรเช็กด้วยว่า Windows ตั้งจอไว้ที่ refresh rate สูงสุดจริง ๆ (Settings → Display → Advanced display)
</details>

<details>
<summary><b>ใช้โปรแกรมปลดล็อก FPS Roblox แล้วโดนแบนไหม?</b></summary>

ไม่มีเครื่องมือจากบุคคลที่สามตัวไหนรับปากเรื่องนี้แทน Roblox ได้ แต่โปรแกรมนี้แก้เฉพาะไฟล์ตั้งค่าของ Roblox เอง คือเพดาน FPS ที่เมนูในเกมก็บันทึกเหมือนกัน และ fast flags ที่ Roblox ใส่ไว้ใน allowlist ซึ่งเปิดเผยต่อสาธารณะ ไม่มีการ inject ไม่มีการอ่านหรือเขียนหน่วยความจำ และไม่แตะระบบ anti-cheat (Hyperion) ทาง Roblox เคยระบุว่า flags ที่อยู่นอก allowlist จะถูกเมินไปเฉย ๆ โปรเจกต์นี้ไม่เคยอ้างว่า "กันแบน" หรือ "ตรวจจับไม่ได้"
</details>

<details>
<summary><b>โปรแกรมแตะ anti-cheat อย่าง Hyperion / Byfron ไหม?</b></summary>

ไม่แตะ โปรแกรมไม่เปิดโปรเซสของ Roblox เลย โดยจะเขียนไฟล์เฉพาะตอนที่ Roblox ปิดอยู่ และเมื่อคุณรันการทดสอบ FPS ก็จะอ่านข้อมูล frame timing จาก Windows ด้วย PresentMon (event tracing แบบเดียวกับที่ overlay และโปรแกรมอัดจอใช้)
</details>

<details>
<summary><b>Roblox ล็อก FPS ที่ 240: ทำให้เกิน 240 FPS ได้ไหม?</b></summary>

ไม่แน่นอน ค่า 240 คือค่าสูงสุดที่ Roblox รองรับอย่างเป็นทางการ ณ ตอนที่เขียน ปุ่ม **Max** จะเอาเพดานออกจากไฟล์ตั้งค่า แต่ Roblox เวอร์ชันหลัง ๆ อาจยังหยุดที่ 240 อยู่ดี และทีมงาน Roblox ก็เคยบอกว่าเฟรมเรตที่สูงกว่านั้นยังไม่รองรับอย่างเป็นทางการ สำหรับจอ 360 Hz และ 480 Hz ค่า 240 คือตัวเลือกที่ไว้ใจได้
</details>

<details>
<summary><b>ปลดล็อกแล้ว แต่ Roblox ยังค้างอยู่ที่ 60 FPS เพราะอะไร?</b></summary>

มักเป็นเพราะข้อใดข้อหนึ่งต่อไปนี้: Windows ตั้งจอไว้ที่ 60 Hz; เปิด VSync หรือตัวจำกัดเฟรมไว้ใน control panel ของ NVIDIA, AMD หรือ Intel; โน้ตบุ๊กอยู่ในโหมดประหยัดแบตเตอรี่; เปิด Roblox ค้างไว้ตอนกดใช้ค่า (Roblox จะเขียนทับไฟล์ตอนปิด); หรือคุณไปเปลี่ยน Maximum Frame Rate ในเกมทีหลัง สองข้อสุดท้ายโปรแกรมจะเตือนให้
</details>

<details>
<summary><b>fast flags ยังใช้ได้ใน Roblox ปี 2026 ไหม?</b></summary>

ใช้ได้เฉพาะตัวที่อยู่ใน allowlist ของ Roblox (เริ่มใช้เมื่อ 29 กันยายน 2025) ณ ตอนที่เขียน คุณภาพ texture, ระยะ level-of-detail, ระยะแสดงหญ้า, graphics API และ MSAA อยู่ในรายการ ส่วน flag FPS ตัวเก่าไม่อยู่ ทาง Roblox บอกว่ารายการนี้เปลี่ยนได้ โปรแกรมจึงตรวจ flags ของตัวเองใหม่ทุกครั้งที่ออกเวอร์ชัน
</details>

<details>
<summary><b>โปรแกรมนี้แก้แลคใน Roblox ได้ไหม?</b></summary>

ได้ ถ้าแลคนั้นมาจากคอมของคุณ เช่น FPS ต่ำในเซิร์ฟเวอร์ที่คนเยอะ, VRAM ไม่พอ หรือกระตุกเพราะโปรแกรมเบื้องหลัง แต่แก้แลคจากเน็ตไม่ได้ (ping สูง ตัวละครวาร์ปไปมา) และแก้เซิร์ฟเวอร์เกมที่ช้าไม่ได้
</details>

<details>
<summary><b>ClientAppSettings.json และ GlobalBasicSettings_13.xml อยู่ที่ไหน?</b></summary>

เพดาน FPS อยู่ใน `%LOCALAPPDATA%\Roblox\GlobalBasicSettings_13.xml` (ค่า `FramerateCap`) ส่วน fast flags อยู่ที่ `%LOCALAPPDATA%\Roblox\Versions\version-…\ClientSettings\ClientAppSettings.json` ซึ่งอยู่ในโฟลเดอร์เวอร์ชันปัจจุบัน จึงเป็นเหตุผลที่มันหายไปหลังอัปเดต ถ้าไม่มีอะไรคัดลอกไปใส่ให้ใหม่
</details>

<details>
<summary><b>ทำไม FPS ของ Roblox ถึงถูกรีเซ็ตหลังอัปเดต?</b></summary>

Roblox ติดตั้งอัปเดตแต่ละครั้งลงโฟลเดอร์ `version-…` ใหม่ และลบโฟลเดอร์เก่า (ที่มี `ClientAppSettings.json` ของคุณ) ทิ้ง ให้เปิด **Keep after updates** ไว้ ตัวเฝ้าใน system tray จะเห็นโฟลเดอร์ใหม่และใส่ตัวแก้แลคกลับให้ ซึ่งมักจะเสร็จก่อนคุณเข้าเกมด้วยซ้ำ
</details>

<details>
<summary><b>มีโปรแกรมปลดล็อก FPS Roblox สำหรับ Mac มือถือ หรือ Xbox ไหม?</b></summary>

ไม่มี โปรแกรมนี้ใช้ได้เฉพาะบน Windows เท่านั้น ถ้าใช้ Mac ให้ลองหาตัวเลือก Maximum Frame Rate ในเกมของ Roblox ส่วนบนมือถือและคอนโซล เฟรมเรตถูกกำหนดโดย Roblox และตัวเครื่อง
</details>

<details>
<summary><b>เป็นไวรัสหรือเปล่า? Windows Defender หรือ SmartScreen ขึ้นเตือน</b></summary>

ไม่ใช่ ถ้าโหลดมาจากหน้า Releases ของ repository นี้ ซอร์สโค้ดเปิดเผยทั้งหมด และทุกเวอร์ชันมี SHA-256 checksum ให้ตรวจ ส่วน SmartScreen จะเตือนกับโปรแกรมใหม่ที่ยอดดาวน์โหลดยังน้อย ให้ดาวน์โหลดจากหน้า Releases ของ repository นี้เท่านั้น เพราะไฟล์ที่ปล่อยตามเว็บอื่นอาจถูกแพ็กใหม่พร้อมมัลแวร์
</details>

<details>
<summary><b>จะย้อนกลับทุกอย่างได้อย่างไร?</b></summary>

เปิดหน้า **Backups** เลือก **Original settings** แล้วกด **Restore this backup** หรือกด **Reset Roblox to its defaults** ก็ได้ ถ้าเปิด **Restore on uninstall** ไว้ การถอนการติดตั้งก็จะคืนการตั้งค่าดั้งเดิมให้ด้วย
</details>

<a id="roadmap"></a>
## แผนพัฒนา

- [x] เพดาน FPS ตรงกับจอ และคงค่าไว้หลัง Roblox อัปเดต
- [x] ตัวแก้แลคที่ใช้เฉพาะ flags ใน allowlist และพักโปรแกรมเบื้องหลัง
- [x] ทดสอบ FPS ก่อนและหลังด้วย PresentMon
- [ ] โปรไฟล์แยกตามจอ สำหรับโน้ตบุ๊กที่ต่อจอนอก
- [ ] โปรไฟล์แบตเตอรี่: 60 FPS ตอนใช้แบต และเฟรมเรตเต็มตอนเสียบปลั๊ก
- [ ] ตรวจจับ Fishstrap และ Voidstrap
- [ ] ภาษาเพิ่มเติม (โปรตุเกส เยอรมัน ฟิลิปปินส์)

<a id="built-with"></a>
## พัฒนาด้วย

<img alt="Tauri" src="https://img.shields.io/badge/Tauri-2-222733?style=flat-square&labelColor=12151c"> <img alt="Rust" src="https://img.shields.io/badge/Rust-stable-222733?style=flat-square&labelColor=12151c"> <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-222733?style=flat-square&labelColor=12151c"> <img alt="PresentMon" src="https://img.shields.io/badge/PresentMon-frame_times-222733?style=flat-square&labelColor=12151c">

<a id="contributing"></a>
## ร่วมพัฒนา

ยินดีรับรายงานบั๊ก งานแปลภาษา และตัวแก้แลคใหม่ ๆ อ่าน [CONTRIBUTING.md](CONTRIBUTING.md) ก่อน: ทุกการเปลี่ยนแปลงต้องแตะเฉพาะไฟล์ตั้งค่าหรือตัวเลือกของ Windows และต้องย้อนกลับได้ ปัญหาด้านความปลอดภัย: [SECURITY.md](SECURITY.md)

<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/graphs/contributors"><img src="https://contrib.rocks/image?repo=mysticlancerpace/roblox-fps-unlocker" alt="ผู้ร่วมพัฒนา FPS Unlocker for Roblox" width="400"></a>

<a href="https://star-history.com/#mysticlancerpace/roblox-fps-unlocker&Date"><img src="https://api.star-history.com/svg?repos=mysticlancerpace/roblox-fps-unlocker&type=Date&theme=dark" alt="ประวัติจำนวนดาวของ FPS Unlocker for Roblox" width="600"></a>

<a id="license-and-disclaimer"></a>
## สัญญาอนุญาตและข้อจำกัดความรับผิดชอบ

เผยแพร่ภายใต้สัญญาอนุญาต [MIT](LICENSE) ทั้งนี้ FPS Unlocker for Roblox เป็นโปรเจกต์อิสระของคอมมูนิตี้ **ไม่มีส่วนเกี่ยวข้องกับ Roblox Corporation และไม่ได้รับการรับรองหรือสนับสนุนจาก Roblox Corporation** ชื่อ Roblox เป็นเครื่องหมายการค้าของ Roblox Corporation และใช้ในที่นี้เพื่อบอกว่าโปรแกรมทำงานกับเกมใดเท่านั้น ไม่มีการใช้โลโก้ งานอาร์ต หรือฟุตเทจเกมของ Roblox โปรดใช้โปรแกรมให้สอดคล้องกับข้อกำหนดการใช้งานของ Roblox (Roblox Terms of Use)

---

<div align="center">

ถ้า FPS Unlocker for Roblox ช่วยให้เกมของคุณลื่นขึ้น ฝาก **⭐ กดดาวให้ repo นี้** ด้วย ผู้เล่นคนอื่นจะได้หาเจอ

<sub>คีย์เวิร์ด: ปลดล็อก FPS Roblox, โปรแกรมปลดล็อก FPS Roblox, Roblox ล็อก 60 FPS, Roblox เกิน 60 FPS, Roblox 240 FPS, Roblox 144 FPS, แก้แลค Roblox, Roblox แลค, Roblox กระตุก, เพิ่ม FPS Roblox, Roblox fast flags allowlist, โปรแกรมฟรี, roblox fps unlocker, roblox fps cap, unlock fps roblox, roblox 240 fps, roblox lag fix, ClientAppSettings.json</sub>

</div>
