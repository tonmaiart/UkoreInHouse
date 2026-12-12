# Quick Open Scene

เมนูลัดใน Unity สำหรับเปิด scene ของแต่ละห้อง ถ้า scene นั้นมี Timeline จะเปิด Timeline ของ scene นั้นและล็อกไว้ให้เลย ไม่ต้องไล่หาไฟล์เอง

เปิดใช้: เมนูด้านบนของ Unity **UkoreHub > Quick Open Scene** แล้วเลือกห้อง

| เมนู | Scene ที่เปิด |
| --- | --- |
| **Kafka Bedroom (KBA)** | `Assets/Timeline/KBA/KBA.unity` |
| **Entrance Room (ETA)** | `Assets/Timeline/ETA/ETA_scene.unity` |
| **Aquarium** | `Assets/Map/Aquarium/Aquarium.unity` (ยังไม่มี Timeline) |
| **Experimental Room** | `Assets/Map/ExperimentalRoom/ExperimentalRoom.unity` (ยังไม่มี Timeline) |
| **Danger Zone** | `Assets/Map/DangerZone/DangerZone.unity` (ยังไม่มี Timeline) |

## สิ่งที่ทำให้อัตโนมัติ

- ถ้า scene ที่เปิดอยู่ยังไม่ได้ save จะถามก่อนว่าจะ save ไหม (กด **Cancel** คือไม่เปลี่ยน scene)
- เปิดหน้าต่าง Timeline แล้วแสดง Timeline ของ scene นั้น
- กดล็อก (รูปแม่กุญแจ) ให้ คลิกเลือกของชิ้นอื่นแล้ว Timeline จะไม่หายหรือเปลี่ยน

!!! tip
    ถ้าเปิด scene นั้นอยู่แล้วแต่ Timeline หาย ให้กดเมนูเดิมซ้ำ จะดึง Timeline กลับมาล็อกให้โดยไม่โหลด scene ใหม่

## เจอปัญหา?

| อาการ | วิธีแก้ |
| --- | --- |
| เมนูเป็นสีเทา กดไม่ได้ | ออกจาก Play Mode ก่อน |
| อยากให้ Timeline เปลี่ยนตามของที่เลือก | กดรูปแม่กุญแจมุมขวาบนของหน้าต่าง Timeline เพื่อปลดล็อก |
| ขึ้นว่า **Scene not found** | ไฟล์ scene ถูกย้ายหรือเปลี่ยนชื่อ แจ้งคนดูแล tool |
