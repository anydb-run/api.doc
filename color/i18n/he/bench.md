בהתבסס על Apple M2 Max (ARM64 / ARMv8 NEON) ועל AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), השוואת תפוקת `@color` מול `libwebp` ב-C בהמרות הדדיות בין RGB8 / RGBA8 ל-YUV420 ובדגימת צבעונית דו־ליניארית למעלה, ברזולוציות רגילה (SD) וגבוהה (HD):

![השוואת תפוקת MoonBit color מול libwebp ב-C](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- המרות קדימה (`rgb_to_yuv_512` ו-`rgba_to_yuv_1080p`): טעינת וקטורים בקבוצות פיקסלים וכפל-חיבור מטריציוני במספרים שלמים בערך קבוע, עם איחוד דגימת צבעונית למטה בקצה Native תחת NEON ו-AVX2
- דגימה דו־ליניארית לאחור (`yuv_to_rgb_512` ו-`yuv_to_rgba_1080p`): השוואה למסלול ההתייחסות `WebPPictureYUVAToARGB` ב-`libwebp`, תוך שמירה על עקביות ביות הפלט ב-BT.601
- היעד Wasm-GC מחליף את חיתוך הכפל לפי פיקסל בתבניות LUT ללא ענפים ובפריסת שורות סריקה, תוך שילוב ודאות רב־פלטפורמית ומהירות ביצוע
