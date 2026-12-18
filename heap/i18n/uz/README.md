# heap

MoonBitda to'liq amaliy etilgan umumiy ikkilik minimal kucha va indekslangan minimal kucha kutubxonasi; tashqi bog'liqlik yo'q; Native, Wasm-GC, Wasm va JS maqsadlarini bir vaqtda qo'llab-quvvatlaydi.

`MinHeap` yengil ustuvorlik navbati va chiziqli vaqtda Floyd usulida kucha qurishni taqdim etadi; `IndexedHeap` esa avlod va davr tekshiruviga ega bo'lgan `Handle` orqali istalgan elementni logarifmik vaqtda o'chirish va ustuvorligini yangilash imkonini beradi – asinxron taymer jadvali va ulanishlarni bo's qoldirib chiqarish uchun mos.

## Ishlatish misollari

`moon.pkg` ga import qiling:

```moonbit
import {
  "anydb/api/heap",
}
```

Oddiy minimal kucha va dinamik ravishda o'chiriladigan-o'zgartiriladigan indekslangan minimal kucha ishlatish:

```moonbit
// Chiziqli vaqtda joyida kucha qurish va eng kichik elementni olib tashlash
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// IndexedHeap orqali istalgan payt bekor qilinadigan yoki ustuvorligi o'zgartiriladigan vazifa handle'larini boshqarish
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Dizayn va xususiyatlar

- Pastga va yuqoriga saralash bo'sh joy siljitish usulidan foydalanadi – bu har bir almashinuvda massivga qayta yozishlar sonini kamaytiradi
- `IndexedHeap` ichki xotirani bo'sh slotlar stogi orqali qayta ishlatadi; element o'chirilganda havolalar darhol tozalanadi, bu GC qayta tiklash uchun imkoniyat beradi
- `Handle` slot avlodi va tozalash epoxini o'zida saqlaydi, o'chirilgan yoki tozalgan handle yangi yozilgan kirishlar ustida xato amal qilishining oldini oladi

## Interfeys tavsifi

### Umumiy minimal heap

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: `Compare` yoki maxsus comparator asosida bo'sh heap yaratadi
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: chiziq vaqtda heap quradi
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: heapga qo'shish, heaptan olish va yuqori elementni bir marta pastga surish orqali almashtirish amallari

### Indeksli minimal heap

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: indeksli minimal heap yaratadi
- `push(val)`: elementni kiritadi va joylashtirish uchun ishlatiladigan shaffof emas (opaque) `Handle` qaytaradi
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: eng kichik kirishni so'rov qilish yoki chiqarish
- `remove(handle)` / `update(handle, val)`: handle orqali logarifmik vaqtda tugunni o'chirish yoki yangilash va heap tartibini qayta joylashtirish; handle amal qilmasa `None` qaytaradi
- `length()` / `is_empty()` / `clear()`: sonini so'rov qilish va tozalash/qayta boshlash (eski handlelarni bekor qiladi)

Manba kod va testlar [heap](https://github.com/anydb-run/api/tree/main/heap) da.
