በ Apple M2 Max（ARM64 / ARMv8 NEON）እና AMD Ryzen AI Max+ 395（x86_64 / AVX2 + AVX-512）መሰረት፣ በመደበኛና በከፍተኛ ሪዞሉሽን ደረጃዎች RGB8 / RGBA8 ከ YUV420 ጋር ለማለውጥ እና ለባይሊኒያር ክሮማ ወደ ላይ ሳምፕሊንግ፣ የ`@color` እና C `libwebp` ማስተላለጊያ ፍጥነትን ይነጻጸራል፦

![የMoonBit color እና C libwebp ማስተላለጊያ ፍጥነት ንጽጽር](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- ቀጥተኛ ለውጥ（`rgb_to_yuv_512` እና `rgba_to_yuv_1080p`）፦ የብዙ ፒክስል ቡድን የቬክተር ማጫወት እና የሙሉ ቁጥር ፊክስድ-ፖይንት ማትሪክስ ማባዣ-መደመር ይጠቀማል፤ የNative ጀርባው በNEON እና በAVX2 ሥር የክሮማ ዳውንሰምፕሊንግን ያዋህዳል
- የተቃራኒ ባይሊኒያር ወደ ላይ ሳምፕሊንግ（`yuv_to_rgb_512` እና `yuv_to_rgba_1080p`）፦ ከ`libwebp` ውስጥ ያለውን `WebPPictureYUVAToARGB` የማጣቀሻ መንገድ ያነጻጸራል፤ የBT.601 የውጤት ቢት ተመሳሳይነትን ይጠብቃል
- የWasm-GC ዒላማ፣ የእያንዳንዱ ፒክስል ማባዣና ቁራጭነትን በዜሮ-ቅርንጫፍ LUT ማጣቀሻ እና በስካንላይን ማስፋት ይተካል፤ በተለያዩ መድረኮች ላይ ያለውን ረጋ እና የአፈጻጸም ፍጥነት ሁለቱንም ያረጋግጣል
