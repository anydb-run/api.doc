บนพื้นฐานของ Apple M2 Max (ARM64 / ARMv8 NEON) และ AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512) เปรียบเทียบ throughput ของ `@color` กับ C `libwebp` ในการแปลงระหว่าง RGB8 / RGBA8 กับ YUV420 สองทาง และการสุ่มตัวอย่างโครมาแบบสองเส้นตรงที่ละเอียดขึ้น (bilinear chroma upsampling) ภายใต้ความละเอียด SD และ HD：

![เปรียบเทียบ throughput ระหว่าง MoonBit color กับ C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- การแปลงไปข้างหน้า (`rgb_to_yuv_512` และ `rgba_to_yuv_1080p`): ใช้การโหลดเวกเตอร์แบบกลุ่มหลายพิกเซลและการคูณบวกเมทริกซ์จำนวนเต็มจุดตรึง (fixed-point) โดย backend แบบ Native จะรวมการสุ่มตัวอย่างโครมาแบบละเอียดลง (chroma downsampling) ภายใต้ NEON และ AVX2
- การสุ่มตัวอย่างโครมาแบบสองเส้นตรงที่ละเอียดขึ้นย้อนกลับ (bilinear chroma upsampling ย้อนกลับ) (`yuv_to_rgb_512` และ `yuv_to_rgba_1080p`): เปรียบเทียบกับ path อ้างอิง `WebPPictureYUVAToARGB` ใน `libwebp` โดยคงความสม่ำเสมอของบิตเอาต์พุตตามมาตรฐาน BT.601
- Target Wasm-GC ใช้การค้นค่าจากตาราง LUT แบบไม่มี branch (zero-branch) ร่วมกับการขยายตามแนวเส้นสแกน (scanline unrolling) เพื่อแทนที่การคูณและตัดค่าทีละพิกเซล ซึ่งครอบคลุมทั้งความแน่นอนข้ามแพลตฟอร์มและความเร็วในการดำเนิน
