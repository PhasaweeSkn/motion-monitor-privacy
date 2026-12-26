---
title: Privacy Policy
---

# Motion Monitor: Privacy Policy

[ภาษาไทย](#thai)

Updated 2026-12-26 · applies to app `dev.motionmonitor`

## Summary

Motion Monitor stores what it records on your phone only. There is no account, no advertising, no crash
reporting and no analytics service. The developer receives nothing unless you send it yourself.

## What the app records

Only while a recording you started is running:

| Data | Source | Why |
|---|---|---|
| Cabin audio | Microphone | Road, tire and wind noise spectra |
| Location and speed | GNSS (GPS etc.) | Tie noise and vibration to speed and place; map of the drive |
| Motion | Accelerometer, gyroscope | Vibration, ride comfort, driving smoothness |
| Phone make, model, Android version | System | Sensor results differ between phones |

You can also type in car details, tire sizes and mount names.

## When audio is not recorded

The app stops recording sound, and keeps vibration and location recording, in these cases:

- During a phone call, an app call, or from the first ring of an incoming call. The app releases the microphone at
  once so your call is not affected, and starts recording sound again about 2 seconds after the call ends.
- While the phone itself is playing music, or while the microphone picks up music or people talking in the car.
  This check runs on the phone, in memory; it does not recognise words and nothing it hears is kept. You can turn
  this part off in Settings → Privacy. Calls always stop the audio.

For these periods the recording file holds silence (zeros) instead of sound, and a note in the recording's event
list says only that audio was paused and why (call, phone playing audio, or music or voice).

## No Record Zones

If you set up a No Record Zone (a place and radius you choose, for example your home), then while you are inside
it the app writes nothing to the phone's storage: no sound, vibration or location. The phone's location is still
read while you are inside, only to notice when you leave the zone, and it is not saved. When you set a zone, nothing
is saved before the first location fix. The zone's coordinates are stored only on your phone and are never sent
anywhere or included in recordings or exports; the recording notes only the times you entered and left.

## Where it is stored

In the app's private storage on your phone. It is excluded from Android cloud backup and device-to-device
transfer, so it is not copied to Google's servers.

## Network

The app's only network traffic is downloading map tiles from OpenFreeMap (openfreemap.org) when the map background
is turned on in Settings: when you open a drive or the Roads page, and while you pick a No Record Zone. Those requests
tell OpenFreeMap your IP address, the time and the map area being viewed (roughly the area of the drive you opened, or the
neighbourhood of the zone you are placing), and the app version, Android version and processor type. They carry no name,
account or device ID and are encrypted on the way. OpenFreeMap handles them under its own policy
(openfreemap.org/privacy), which says its error logs may hold the IP address and the address of the map piece for 7 days. The zones themselves are stored only on the phone.
Your recordings, the route, audio and sensor data are never sent anywhere. With "Show basemap" off nothing is requested.

## Sharing

The map requests above go to OpenFreeMap while Show basemap is on. Nothing else is shared unless you send it yourself;
then it goes only where you send it.

## Export and import

You can export drives to a file, to open them in Motion Monitor on another device. You start it, pick the drives, and
choose where the file is saved or which app gets it; Motion Monitor itself sends nothing. The file holds the full route, the
vibration data, car details, names and notes, the phone's make and model and, unless you leave it out, the sound inside
the car. It is not encrypted: anyone who has it can read it. If a drive passed through a No Record Zone, the gap in its
route shows roughly where the zone is. A copy made for sharing is removed from the app's temporary storage later; files you
saved stay until you delete them. An import reads only the file you open and confirm, and stores its drives on that
device like your own.

## Feedback you send

Settings → Send feedback opens your own email app with a message to the developer, and nothing leaves the phone
until you press Send there. You choose whether to attach a drive and which parts of it. Cabin audio, location and
route, and the names and notes you typed are left out unless you tick them; when you include location, the 300 m
around the start and end of the drive stay out. Phone make and model, Android and app version, car setup and event
times are always included with a drive. The developer uses what you send only to fix and improve the app, does not
pass it on, and deletes it when you ask.

## Screen-use log

The app notes on your phone which of its screens you open, whether a tap met a button, steps such as "car added" or
"recording started", the time between them and the app version. It never notes names, typed text, places, which drive
you opened, or the date or time of day. In Settings → Privacy → Screen-use log you can read all of it, delete it and turn it off.
It is never sent by itself: it goes only if you tick it in Send feedback and press Send in your email app. The developer
uses it to find screens that are hard to use.

## Keeping and deleting

Recordings stay until you remove them. To remove one recording, tap Delete on it in the Sessions list; it
is removed from the phone at once and cannot be recovered. Files you exported are not affected. To remove everything, uninstall the app or clear its storage
(Android Settings → Apps → Motion Monitor → Storage → Clear storage).

## Permissions

- Microphone and precise location: used only during a recording you start, while a notification shows it is
  running. The app never accesses location in the background.
- Notifications: the recording notification with its Stop action.
- High sampling rate sensors, foreground service, wake lock: keep the measurement running correctly with the
  screen off.

## Children

The app is not directed at children under 13 and does not knowingly collect their data.

## Your rights

The developer holds only what you send as feedback. You can ask to see it, correct it or delete it at
phasawee.dev.support@gmail.com; everything else you control on your phone.

## Changes

Updates to this policy are posted at this address with a new date.

---

<a id="thai"></a>

# Motion Monitor: นโยบายความเป็นส่วนตัว

ปรับปรุง 2026-12-26

## สรุป

Motion Monitor เก็บข้อมูลที่บันทึกไว้ในโทรศัพท์ของคุณเท่านั้น ไม่มีบัญชีผู้ใช้ ไม่มีบริการ analytics ไม่มีโฆษณา
ไม่มีระบบรายงาน crash ผู้พัฒนาไม่ได้รับข้อมูลใด เว้นแต่คุณส่งให้เอง

## ข้อมูลที่แอปบันทึก

เฉพาะระหว่างการบันทึกที่คุณกดเริ่มเอง:

| ข้อมูล | แหล่ง | ใช้ทำอะไร |
|---|---|---|
| เสียงในห้องโดยสาร | ไมโครโฟน | spectrum เสียงถนน ยาง ลม |
| ตำแหน่งและความเร็ว | GNSS (GPS ฯลฯ) | ผูกเสียง/การสั่นกับความเร็วและสถานที่, แผนที่เส้นทาง |
| การเคลื่อนไหว | accelerometer, gyroscope | การสั่นสะเทือน ความสบาย ความนุ่มนวลในการขับ |
| ยี่ห้อ รุ่น เวอร์ชัน Android | ระบบ | ผล sensor ต่างกันตามรุ่นโทรศัพท์ |

นอกจากนี้คุณกรอกข้อมูลรถ ขนาดยาง และชื่อตำแหน่งติดตั้งเองได้

## เมื่อแอปไม่บันทึกเสียง

แอปหยุดบันทึกเสียง แต่ยังบันทึกการสั่นและตำแหน่งต่อ ในกรณีเหล่านี้

- ระหว่างโทรศัพท์ การโทรผ่านแอป หรือตั้งแต่สายเรียกเข้าเริ่มดัง แอปปล่อยไมโครโฟนทันทีเพื่อไม่ให้กระทบสายของคุณ
  และเริ่มบันทึกเสียงใหม่ประมาณ 2 วินาทีหลังวางสาย
- ระหว่างที่โทรศัพท์เล่นเพลงเอง หรือไมโครโฟนได้ยินเพลงหรือคนพูดในรถ การตรวจนี้ทำในเครื่องและในหน่วยความจำ
  ไม่ได้จดจำเป็นคำพูด และสิ่งที่ได้ยินไม่ถูกเก็บ ปิดส่วนนี้ได้ใน Settings → Privacy ส่วนการโทรหยุดเสียงเสมอ

ช่วงเหล่านี้ไฟล์บันทึกจะเป็นความเงียบ (ค่าศูนย์) แทนเสียง และรายการเหตุการณ์ของการบันทึกจะจดเพียงว่าเสียงถูกหยุดด้วยเหตุใด
(สายโทร โทรศัพท์เล่นเสียง หรือเพลง/เสียงพูด)

## No Record Zone

ถ้าคุณตั้ง No Record Zone (สถานที่และรัศมีที่คุณเลือก เช่น บ้าน) ขณะอยู่ในเขตแอปจะไม่เขียนอะไรลงที่เก็บข้อมูลของเครื่องเลย
ทั้งเสียง การสั่น และตำแหน่ง ตำแหน่งของเครื่องยังถูกอ่านขณะอยู่ในเขตเพื่อรู้ว่าคุณออกจากเขตเมื่อใดเท่านั้น และไม่ถูกบันทึก
เมื่อตั้งเขตไว้ จะไม่มีการบันทึกใดก่อนได้ตำแหน่งครั้งแรก พิกัดของเขตเก็บในเครื่องเท่านั้น ไม่ถูกส่งไปไหน
และไม่ปรากฏในไฟล์บันทึกหรือไฟล์ที่ export การบันทึกจดเพียงเวลาที่เข้าและออกจากเขต

## เก็บไว้ที่ไหน

ในพื้นที่ส่วนตัวของแอปบนโทรศัพท์ ไม่รวมอยู่ใน cloud backup และการย้ายข้อมูลข้ามเครื่องของ Android
จึงไม่ถูกคัดลอกขึ้น server ของ Google

## การเชื่อมต่อเครือข่าย

traffic เดียวของแอปคือการโหลด tile แผนที่จาก OpenFreeMap (openfreemap.org) เมื่อเปิดพื้นหลังแผนที่ใน Settings
คือตอนเปิดดูการขับหรือหน้า Roads และตอนเลือก No Record Zone คำขอเหล่านี้บอก OpenFreeMap ถึง IP address เวลา บริเวณแผนที่ที่กำลังดู (คร่าว ๆ คือบริเวณของการขับที่เปิด หรือละแวกของเขตที่กำลังวาง ตัวเขตเก็บในเครื่องเท่านั้น)
รวมถึงเวอร์ชันแอป เวอร์ชัน Android และชนิดหน่วยประมวลผล ไม่มีชื่อ บัญชี หรือรหัสประจำเครื่อง และเข้ารหัสระหว่างทาง
OpenFreeMap จัดการข้อมูลนี้ตามนโยบายของตัวเอง (openfreemap.org/privacy) ซึ่งระบุว่า log ข้อผิดพลาดอาจมี IP address และที่อยู่ของชิ้นแผนที่ เก็บ 7 วัน
ข้อมูลที่บันทึก เส้นทาง เสียง และข้อมูล sensor ไม่ถูกส่งออกไปไหน ถ้าปิด "Show basemap" แอปไม่ส่งคำขอใด ๆ

## การแบ่งปัน

คำขอแผนที่ข้างบนส่งไปที่ OpenFreeMap เมื่อเปิด Show basemap นอกจากนั้นไม่มีการแบ่งปันข้อมูล เว้นแต่คุณส่งเอง ข้อมูลจะไปเฉพาะปลายทางที่คุณส่ง

## Export และ Import

คุณ export การขับเป็นไฟล์เพื่อเปิดใน Motion Monitor บนเครื่องอื่นได้ คุณเป็นผู้เริ่ม เลือกการขับ และเลือกที่บันทึกไฟล์หรือแอปที่จะรับ
ตัวแอป Motion Monitor ไม่ส่งอะไรเอง ไฟล์มีเส้นทางเต็ม ข้อมูลการสั่น ข้อมูลรถ ชื่อและบันทึกที่คุณพิมพ์ ยี่ห้อและรุ่นโทรศัพท์
และเสียงในรถ (เลือกไม่รวมเสียงได้) ไฟล์ไม่ได้เข้ารหัส ใครได้ไฟล์ไปก็อ่านได้ ถ้าการขับผ่าน No Record Zone
ช่วงที่ขาดบนเส้นทางบอกได้คร่าว ๆ ว่าเขตอยู่ตรงไหน สำเนาที่ทำไว้เพื่อแชร์จะถูกลบจากพื้นที่ชั่วคราวของแอปภายหลัง ส่วนไฟล์ที่คุณบันทึกเองอยู่จนกว่าคุณจะลบ
การ import อ่านเฉพาะไฟล์ที่คุณเปิดและยืนยัน แล้วเก็บการขับไว้ในเครื่องนั้นเหมือนข้อมูลของคุณเอง

## Feedback ที่คุณส่ง

Settings → Send feedback เปิดแอปอีเมลของคุณพร้อมข้อความถึงผู้พัฒนา ไม่มีอะไรออกจากเครื่องจนกว่าคุณจะกด Send
ในแอปอีเมล คุณเลือกเองว่าจะแนบการขับหรือไม่ และแนบส่วนใด เสียงในรถ ตำแหน่งและเส้นทาง และชื่อ/บันทึกที่คุณพิมพ์
จะไม่ถูกแนบถ้าไม่ติ๊กเลือก เมื่อเลือกแนบตำแหน่ง ช่วง 300 m รอบจุดเริ่มและจุดจบยังถูกตัดออก ข้อมูลที่ติดไปกับการขับเสมอคือ
ยี่ห้อ/รุ่นโทรศัพท์ เวอร์ชัน Android และแอป การตั้งค่ารถ และเวลาของเหตุการณ์ ผู้พัฒนาใช้ข้อมูลที่คุณส่งเพื่อแก้ไขและ
พัฒนาแอปเท่านั้น ไม่ส่งต่อ และจะลบเมื่อคุณขอ

## Screen-use log (ประวัติการใช้หน้าจอ)

แอปจดไว้ในเครื่องว่าเปิดหน้าไหนของแอป แตะโดนปุ่มหรือไม่
ขั้นตอนอย่าง "เพิ่มรถแล้ว" หรือ "เริ่มบันทึกแล้ว" ระยะเวลาระหว่างแต่ละอย่าง และเวอร์ชันแอป แอปไม่จดชื่อ ข้อความที่พิมพ์ สถานที่
การขับครั้งไหนที่คุณเปิดดู หรือวันที่และเวลา คุณอ่านได้ทั้งหมด ลบได้ และปิดได้ใน Settings → Privacy → Screen-use log แอปไม่ส่งข้อมูลนี้เอง ข้อมูลจะไปก็ต่อเมื่อคุณติ๊กเลือก
ใน Send feedback แล้วกด Send ในแอปอีเมล ผู้พัฒนาใช้เพื่อหาหน้าจอที่ใช้ยาก

## การเก็บรักษาและการลบ

ข้อมูลอยู่จนกว่าคุณจะลบ ลบทีละรายการได้ด้วยปุ่ม Delete ในหน้า Sessions (ลบออกจากเครื่องทันที กู้คืนไม่ได้ ไฟล์ที่ export ไว้ไม่ถูกลบไปด้วย)
ลบทั้งหมดได้โดยถอนการติดตั้งแอป หรือล้างพื้นที่เก็บข้อมูล
(การตั้งค่า Android → แอป → Motion Monitor → พื้นที่เก็บข้อมูล → ล้างพื้นที่เก็บข้อมูล)

## สิทธิ์การเข้าถึง

- ไมโครโฟนและตำแหน่งแบบละเอียด: ใช้เฉพาะระหว่างการบันทึกที่คุณกดเริ่ม และมีการแจ้งเตือนแสดงตลอด
  แอปไม่ใช้ตำแหน่งเบื้องหลัง
- การแจ้งเตือน: แสดงสถานะการบันทึกและปุ่มหยุด
- sensor อัตราสูง, foreground service, wake lock: ให้การวัดทำงานถูกต้องเมื่อปิดจอ

## เด็ก

แอปไม่ได้มุ่งให้เด็กอายุต่ำกว่า 13 ปีใช้

## สิทธิ์ของคุณ (PDPA)

ผู้พัฒนาถือเฉพาะข้อมูลที่คุณส่งเป็น feedback คุณขอดู แก้ไข หรือลบได้ที่ phasawee.dev.support@gmail.com
ข้อมูลอื่นทั้งหมดอยู่ในการควบคุมของคุณบนโทรศัพท์

## การเปลี่ยนแปลง

หากนโยบายเปลี่ยน จะประกาศที่หน้านี้พร้อมวันที่ใหม่
