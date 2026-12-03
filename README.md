# Liquid Glass Calculator

**Languages:** English | ภาษาไทย (ด้านล่าง)

---

## English

A zero-dependency, single-file **Liquid Glass** calculator web application built with vanilla HTML, CSS, and JavaScript. Designed around ultra-clear refractive glass surfaces, real-time harmonic spring physics, and pressurized capsule buttons that bulge like water droplets under touch.

This project is released under **MIT-0 (Public Domain Dedication)** — feel free to use, modify, rebrand, embed, or ship it as your own in personal or commercial projects with no attribution required.

### Features

* **Ultra-Clear Liquid Glass UI:** Layered translucent glass chassis over a live ambient aurora stage with specular rim highlights and `backdrop-filter` refraction.
* **Capsule Press-to-Bulge Physics:** Pill-shaped keys simulate liquid surface tension. Pressing or dragging across a button causes the capsule to swell outward with pointer-tracked specular lensing and subtle neighbor ripple waves.
* **Interactive Top Droplet:** An SVG gooey surface-tension droplet at the top of the frame stretches organically when pulled and cycles through three lighting scenes (`Aurora`, `Daylight`, and `Obsidian`).
* **Modern iOS Calculator Ergonomics:**
  * Authentic 4x5 keypad layout featuring top-left `Backspace`, smart `C` / `AC` entry clear, and bottom-left sign toggle (`+/-`).
  * Live expression line above the primary result readout with proper operator precedence (multiplication and division evaluated before addition and subtraction).
  * Repeated `=` presses re-apply the last operation automatically.
  * Horizontal **Swipe-to-Delete** gesture directly on the number display.
  * Full keyboard navigation and sanitized clipboard paste support.
* **Local Security & Zero Dependencies:** Runs 100% offline in a single `index.html` file with zero external requests, a deterministic Shunting-Yard math parser (no `eval()` or `Function()`), `textContent`-only DOM updates, and character-level clipboard filtering.

### Project Structure

```text
.
├── index.html   # Self-contained app (HTML + CSS + SVG Gooey Filter + JS Physics & Math Engine)
└── README.md    # Documentation (English & Thai)
```

### Quick Start

No build tools, bundlers, or package installations are needed.

1. **Open Directly:** Double-click `index.html` in any modern browser (Safari, Chrome, Edge, or Firefox on desktop or mobile).
2. **Run via Local Server (Optional):**
   ```bash
   npx serve .
   # or with Python
   python3 -m http.server 8080
   ```
3. **Embed Anywhere (`<iframe>`):** Drop `index.html` into any web desktop environment, portfolio, or `<iframe>` container — the layout adapts seamlessly to mobile and desktop viewports.

### Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `0` - `9` | Enter digits |
| `.` | Decimal point |
| `+`, `-`, `*`, `/` | Add, subtract, multiply, divide |
| `%` | Percentage calculation |
| `Enter` or `=` | Evaluate expression |
| `Backspace` | Delete last digit |
| `Escape` or `C` | Clear current entry (`C`) or all clear (`AC`) |
| `Ctrl+V` / `Cmd+V` | Paste numeric value (non-numeric characters are stripped automatically) |

### Customization

Open `index.html` in any code editor to tailor the glass optics and spring feel:

#### 1. Glass Transparency & Scene Palette
Adjust the CSS custom properties inside `:root`:

```css
:root {
  --bg-deep: #070b18;                     /* Base backdrop color */
  --orb-1: #3b82f6;                       /* Ambient aurora orb 1 */
  --shell-bg: rgba(255, 255, 255, 0.025); /* Main frame glass tint */
  --num-fill: rgba(255, 255, 255, 0.028); /* Number capsule opacity */
  --op-fill: rgba(255, 148, 20, 0.34);    /* Operator capsule tint */
}
```

#### 2. Droplet Bulge & Spring Physics
Locate `createCapsulePhysics` inside the `<script>` block to tune tactile bounce:

```javascript
const pState = createCapsulePhysics(btn, {
  bulgeScaleX: 1.14, // Horizontal swell when pressed
  bulgeScaleY: 1.17, // Vertical dome swell when pressed
  stiffness: 440,    // Spring tension (higher = snappier)
  damping: 19        // Oscillation damping (lower = bouncier)
});
```

#### 3. Production CSP Hardening (Optional)
For single-file portability, `index.html` uses `script-src 'unsafe-inline'` so browsers can execute the embedded `<script>` block without a server. If you deploy this in a multi-file production environment:
1. Move the JavaScript inside `<script>` to an external file (e.g., `app.js`) and load it with `<script src="./app.js" defer></script>`.
2. Tighten the `<meta http-equiv="Content-Security-Policy">` tag in `<head>` to remove `'unsafe-inline'` from `script-src`:
   ```html
   <meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'self' 'unsafe-inline'; script-src 'self'; img-src data:;">
   ```

### License (MIT-0 / No Attribution)

```text
MIT No Attribution (MIT-0)

Permission is hereby granted, free of charge, to any person obtaining a copy of this
software and associated documentation files (the "Software"), to deal in the Software
without restriction, including without limitation the rights to use, copy, modify,
merge, publish, distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A
PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

---

## ภาษาไทย (Thai)

เว็บแอปพลิเคชันเครื่องคิดเลขดีไซน์ **Liquid Glass** ที่จำลองวัสดุกระจกใสหักเหแสง ปุ่มทรงแคปซูลที่พองนูนขึ้นตามแรงกดแบบหยดน้ำ และระบบฟิสิกส์สปริงแบบเรียลไทม์ พัฒนาด้วย HTML, CSS และ Vanilla JavaScript ล้วนในไฟล์เดียว (`index.html`) โดยไม่พึ่งพาไลบรารีหรือเฟรมเวิร์กภายนอก

โปรเจกต์นี้เปิดให้ทุกคนสามารถนำไปใช้งาน ดัดแปลง เปลี่ยนชื่อ หรือนำไปต่อยอดเป็นผลงานของตัวเองได้อย่างอิสระทั้งในงานส่วนตัวและงานเชิงพาณิชย์ โดยไม่ต้องใส่เครดิตต้นฉบับ

### คุณสมบัติเด่น

* **Ultra-Clear Liquid Glass UI:** พื้นผิวกระจกใสพิเศษซ้อนทับฉากหลังแบบไดนามิก พร้อมขอบแสงสะท้อน (Specular Rim) และการหักเหแสงผ่าน `backdrop-filter`
* **Capsule Press-to-Bulge Physics:** ปุ่มกดทรงแคปซูลที่จำลองแรงตึงผิวของหยดน้ำ เมื่อกดหรือลากนิ้วลงบนปุ่ม ตัวปุ่มจะพองนูนขึ้นพร้อมจุดสะท้อนแสงที่เคลื่อนตามตำแหน่งนิ้ว และส่งแรงกระเพื่อมเบาๆ ไปยังปุ่มข้างเคียง
* **Interactive Top Droplet (ติ่งหยดน้ำด้านบน):** แคปซูลหยดน้ำด้านบนตัวเครื่องที่ใช้ฟิลเตอร์ `SVG Gooey` จำลองความหนืดของหยดน้ำเมื่อกดหรือดึงลงมา พร้อมทำหน้าที่เป็นปุ่มสลับโทนแสงพื้นหลัง 3 รูปแบบ (`Aurora`, `Daylight`, `Obsidian`)
* **เลย์เอาต์และระบบคำนวณแบบ iOS สมัยใหม่:**
  * แป้นพิมพ์มาตรฐานมีปุ่มลบทีละหลัก (`Backspace`) คู่กับปุ่มล้างค่าอัจฉริยะ (`C` / `AC`) ด้านบน และปุ่มสลับเครื่องหมายบวกลบ (`+/-`) มุมล่างซ้าย
  * แสดงบรรทัดสมการด้านบนผลลัพธ์ รองรับลำดับเครื่องหมายทางคณิตศาสตร์ (คูณและหารก่อนบวกและลบ)
  * กดปุ่ม `=` ซ้ำเพื่อคำนวณคำสั่งล่าสุดซ้ำได้ทันที
  * ปัดนิ้วซ้ายหรือขวาบนหน้าจอตัวเลขเพื่อลบหลักสุดท้าย (Swipe-to-Delete)
  * รองรับการพิมพ์ผ่านคีย์บอร์ดและการวางตัวเลข (`Paste`) จากคลิปบอร์ด
* **Local Security & Zero-Dependency:** ทำงานแบบออฟไลน์ 100% ไม่มีการเรียก API หรือส่งข้อมูลออกภายนอก คำนวณสมการด้วยอัลกอริทึม Shunting-Yard โดยไม่ใช้ `eval()` หรือ `Function()` อัปเดตผลลัพธ์ผ่าน `textContent` เท่านั้น และกรองข้อมูลจากคลิปบอร์ดในระดับตัวอักษร

### วิธีนำไปใช้งาน

ไม่ต้องติดตั้งแพ็กเกจหรือรันคำสั่ง Build ใดๆ ทั้งสิ้น:

1. **เปิดใช้งานโดยตรง:** ดับเบิลคลิกไฟล์ `index.html` เพื่อเปิดบนเว็บเบราว์เซอร์สมัยใหม่ได้ทันที (รองรับ Safari, Chrome, Edge, Firefox ทั้งบนคอมพิวเตอร์และมือถือ)
2. **รันผ่าน Local Server (ทางเลือก):**
   ```bash
   npx serve .
   # หรือใช้ Python
   python3 -m http.server 8080
   ```
3. **ฝังในระบบอื่นหรือ Web OS (`<iframe>`):** สามารถนำไฟล์ `index.html` ไปโฮสต์หรือฝังใน `<iframe>` ของโปรเจกต์เว็บไซต์หรือระบบจำลองหน้าจอของคุณได้ทันที โดยตัวแอปจะปรับขนาดเข้ากับหน้าจออัตโนมัติ

### การควบคุมผ่านคีย์บอร์ด

| ปุ่มบนคีย์บอร์ด | การทำงาน |
| :--- | :--- |
| `0` - `9` | พิมพ์ตัวเลข |
| `.` | จุดทศนิยม |
| `+`, `-`, `*`, `/` | บวก, ลบ, คูณ, หาร |
| `%` | คำนวณเปอร์เซ็นต์ |
| `Enter` หรือ `=` | คำนวณผลลัพธ์ |
| `Backspace` | ลบตัวเลขหลักสุดท้าย |
| `Escape` หรือ `C` | ล้างค่าปัจจุบัน (`C`) หรือล้างทั้งหมด (`AC`) |
| `Ctrl+V` / `Cmd+V` | วางตัวเลขจากคลิปบอร์ด (ตัดอักขระที่ไม่ใช่ตัวเลขออกอัตโนมัติ) |

### วิธีปรับแต่งให้เป็นสไตล์ของคุณเอง

1. **ปรับความใสและโทนสีกระจก:** แก้ไขค่าตัวแปร CSS ภายใต้ `:root` ในส่วน `<style>` เช่น `--shell-bg`, `--num-fill`, และ `--op-fill`
2. **ปรับความนูนและความเด้งของปุ่มหยดน้ำ:** ปรับค่า `bulgeScaleX`, `bulgeScaleY`, `stiffness`, และ `damping` ในฟังก์ชัน `createCapsulePhysics`
3. **ยกระดับความปลอดภัย CSP สำหรับขึ้น Production จริง:** หากนำไปแยกไฟล์บนเซิร์ฟเวอร์ แนะนำให้ย้ายโค้ดใน `<script>` ออกเป็นไฟล์ `app.js` แยกต่างหาก แล้วเปลี่ยนค่า CSP ใน `<head>` จาก `script-src 'unsafe-inline'` เป็น `script-src 'self'`

### สิทธิ์การใช้งาน (MIT-0 / Public Domain)

โปรเจกต์นี้เผยแพร่ภายใต้สัญญาอนุญาตแบบ **MIT No Attribution (MIT-0)**:
* **นำไปใช้เป็นของตัวเองได้เลย:** คัดลอก แก้ไข เปลี่ยนดีไซน์ เปลี่ยนชื่อโปรเจกต์ นำไปรวมกับระบบอื่น หรือจำหน่ายในนามของคุณเองได้อย่างอิสระ
* **ไม่บังคับใส่เครดิต:** ไม่จำเป็นต้องระบุชื่อผู้สร้างเดิมหรือแนบลิงก์อ้างอิงกลับมายังต้นฉบับ
* **การรับประกัน:** ซอฟต์แวร์นี้จัดทำขึ้น "ตามสภาพ" (AS IS) โดยไม่มีการรับประกันใดๆ ทั้งสิ้น
