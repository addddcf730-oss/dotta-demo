# Dotta Demo

วัตถุ 3D วาดเป็น pixel art หมุนดูได้ในเบราว์เซอร์ ทำด้วย WebGPU และ Three.js

*Real 3D objects drawn as pixel art, in the browser, with WebGPU and Three.js.*

| คาตานะ | ปืน Hornet | F-35 |
|---|---|---|
| ![คาตานะ](public/covers/katana-l.webp) | ![ปืน Hornet](public/covers/pistol-l.webp) | ![F-35](public/covers/f35-l.webp) |

## เล่นสด / Play it

**https://addddcf730-oss.github.io/dotta-demo/**

ใช้ Chrome หรือ Edge ที่เปิด WebGPU ได้ / *Needs a browser with WebGPU.*

## รันเอง / Run it yourself

ต้องมี [Node](https://nodejs.org) 20.19 ขึ้นไป และ Chrome หรือ Edge ที่เปิด WebGPU ได้

```
npm install
npm run dev
```

แล้วเปิด http://localhost:5210

ลากเพื่อหมุน เลื่อนล้อเมาส์เพื่อซูม สลับชิ้นที่เมนูมุมซ้ายบน

## ปุ่มลัด / Keys

| ชิ้น | ปุ่ม |
|---|---|
| คาตานะ | `1`-`4` มุมมอง, `R` กลับท่าเดิม |
| ปืน | `Space` ยิง, `R` รีโหลด, `D` แยกชิ้นส่วน, `T` เปลี่ยนสี, `V` เสียง, `0` กลับท่าเดิม |
| F-35 | `Space` ยิงอาวุธล่าสุด, `V` ปืนกล, `F` แฟลร์, `E` หลบ, `X` เรียกเป้า, `J` เครื่องบินคู่หู, `L` เปลี่ยนชุดอาวุธ, `N` เสียง |

## เครดิต / Credits

โค้ดและโมเดลทั้ง 3 ชิ้นเป็นผลงานของ [aimrdy](https://github.com/aimrdy) จาก [dotta-experiments](https://github.com/aimrdy/dotta-experiments) ใช้ภายใต้สัญญาอนุญาต [MIT](LICENSE) โปรเจกต์นี้สร้างจากชุดเริ่มต้นของ skill นั้น

*The code and all three objects are by aimrdy, from dotta-experiments, used under the MIT licence.*

เสียงโลหะ ไม้ และผ้า โดย [Kenney](https://kenney.nl) (CC0)
