# Quick Open Scene

เมนูลัดใน Unity สำหรับเปิด scene ของแต่ละ sequence และห้อง ถ้า scene นั้นมี Timeline จะเปิด Timeline ของ scene นั้นและล็อกไว้ให้เลย ไม่ต้องไล่หาไฟล์เอง

เปิดใช้: เมนูด้านบนของ Unity **UkoreHub > Quick Open Scene** แล้วเลือก sequence หรือห้อง

| เมนู | Scene ที่เปิด |
| --- | --- |
| **Kafka Bedroom (KBA)** | `Assets/Timeline/KBA/KBA.unity` |
| **Kafka Bedroom (KBB)** | `Assets/Timeline/KBB/KBB.unity` |
| **Entrance Room (ETA)** | `Assets/Timeline/ETA/ETA_scene.unity` |
| **Entrance Room, footage (ETB)** | `Assets/Timeline/ETB/ETB.unity` |
| **Aquarium (AQA)** | `Assets/Timeline/AQA/AQA.unity` |
| **Aquarium, Jacob (AQB)** | `Assets/Timeline/AQB/AQB.unity` |
| **Aquarium, footage (AQC)** | `Assets/Timeline/AQC/AQC.unity` |
| **Danger Zone (DZA)** | `Assets/Timeline/DZA/DZA.unity` |
| **Danger Zone (DZB)** | `Assets/Timeline/DZB/DZB.unity` |
| **Experimental Room (EXB)** | `Assets/Timeline/EXB/EXB.unity` |
| **Aquarium** | `Assets/Map/Aquarium/Aquarium.unity` (เฉพาะห้อง ไม่มี Timeline) |
| **Experimental Room** | `Assets/Map/ExperimentalRoom/ExperimentalRoom.unity` (เฉพาะห้อง ไม่มี Timeline) |
| **Danger Zone** | `Assets/Map/DangerZone/DangerZone.unity` (เฉพาะห้อง ไม่มี Timeline) |

!!! note
    จัดแสงของช็อต ให้แก้ใน scene ที่มีชื่อ sequence ในวงเล็บ แก้ใน scene ของห้องแล้วแสงจะไม่ตามไปที่ช็อต

!!! note
    KBA กับ KBB ใช้ห้องและแสงชุดเดียวกัน แก้ไฟหรือย้ายของใน scene ไหนก็ได้ แล้วเลือก `PF_Env_KafkaBedroomV2` กด **Overrides > Apply All** และ save อีก scene ถึงจะเปลี่ยนตาม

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
