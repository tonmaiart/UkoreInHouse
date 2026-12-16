# Unity Ukore Toonshader

เป็น Custom Shader ที่จะใช้ Anime Character โดยเฉพาะ ซึ่งเกิดจากการนำ [Unity Toon Shader](https://docs.unity3d.com/Packages/com.unity.toonshader@0.6/manual/index.html) มา Modified เพิ่มเติมฟีเจอร์ใหม่ได้แก่ SDF , Gradient Mix โดย[ดู Result การใช้ Gradient Mix, SDF ได้ที่นี่](../merdera-project/lookdev.md)

# 1. SDF
### 1.1) SDF Shader Settings (อยู่ใน Ukore Toon Shader Material)
![Asset Importer](../assets/images/sdf_shader_settings.png)

เป็นระบบที่ทำให้เราเพิ่ม SDF Map เข้าไปได้ ใช้กับใบหน้าตัวละคร เพื่อให้เงาบนหน้าเป็นรูปทรงที่วาดไว้ ไม่เพี้ยนตาม Mesh

### 1.2) SDF Face Shadow Driver

Component ที่ใช้คุมเงาบนหน้า **ทิศของแสงบนหน้ากำหนดเองด้วยมือ** ไม่มีการวัดจากไฟในฉากแล้ว (ตั้งแต่ 16 ธ.ค. 2026) ใน scene ของ ETA และ KBA อยู่ที่ object `FaceShadow` (ชื่อเดิม `FacialLight`)

- **Left Shadow / Right Shadow** : เงาเข้ามาจากขอบหน้าฝั่งซ้าย / ขวาของตัวละครแค่ไหน (0 = ไม่มีเงา, 1 = ทั้งหน้า)
- **Joint Transform** : Joint หัวของตัวละคร ใช้บอกว่าฝั่งไหนซ้ายฝั่งไหนขวา ตั้งไว้ให้แล้ว ไม่ต้องแก้

วิธี key ดูที่ [Key เงา SDF บนหน้า (ต่อ Sequence)](sdf-keys.md)

# 2. Custom Gradient 

### 2.1) Gradient Mix Settings (อยู่ใน Ukore Toon Shader Material)
![Asset Importer](../assets/images/gradient_mix_settings.png)

เป็นส่วนที่ใช้สร้าง gradient ตาม coordinate ของ world position โดย gradient จะยิงออกมาเป็น Radial หรือ Linear ก็ได้ ซึ่งจะอ้างอิงจากตำแหน่ง World Coordinate ของ Object ที่ทำการ Assign Bang Locator ไว้ใน Scene

### 2.2) Bang Locator

![Asset Importer](../assets/images/bang_locator_component.png)

BangHair Locator Component (ตัวที่จะสร้างใน Transform ใดก็ได้ ที่ต้องการกำหนดข้อมูลทั้งหมดของ Gradient เช่นตำแหน่ง , Gradient Color , Intenisty )

โดยปกติเราจะสร้าง Locator Gradient ใส่เข้าไปใน Prefabs ของ Set-up Character เลยเพื่อทำ Shadow bang หรือเอฟเฟคแก้มแดง หรือใดๆก็ตาม

หมายเหตุ : จำกัดเอฟเฟคของ Bang Locator 8 ตัว ต่อ 1 Material
