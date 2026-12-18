בהשוואה בין Apple M2 Max (ARM64 / ARMv8 NEON) לבין AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), נבחן את תפוקת `@blake3` מול `blake3` הרשמי של Rust וכן [b3_tree](https://github.com/u220/b3_tree) בתנאי קלט רציף, עץ־משנה מקוטע (`hash_blocks`) ומיזוג צומות־אב (`merge_root`):

![השוואת תפוקת MoonBit blake3 מול Rust blake3 ו־b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- הודעות קצרות (`hash_64b` עד `hash_1k`): דחיסה ישירה במסלול רישומים סקלריים בגוש יחיד, תוך הימנעות מעיכובי לוח־זמנים ומטעינת SIMD
- גושים מרובים והודעות גדולות (`hash_16k` עד `hash_4m`): היעד ה־Native מחלק בזמן־הרצה, לפי מאפייני המעבד, ליבות דחיסה מקביליות לגושים מרובים באמצעות ARMv8 NEON או x86 AVX2 / AVX-512
- `hash_blocks_4m` ו־`merge_root`: הערכת תפוקה בחלוקת עצי־Merkle לגושים בגודל קבוע ובאיחוי אינקרמנטי של תקצירי השורש; הפלט נשאר תואם־בייט לתקן `b3_tree`
- היעד Wasm-GC מפעיל את מסלול הרישומים הסקלריים, תוך שמירה על ניידות בין־פלטפורמות ועקביות הפלט
