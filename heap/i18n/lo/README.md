# heap

ຫໍສະໝຸດ Min-heap ແບບທົ່ວໄປ ແລະ Indexed Min-heap ທີ່ພັດທະນາດ້ວຍ MoonBit ລ້ວນໆ, ບໍ່ມີການພຶ່ງພາພາຍນອກ, ຮອງຮັບເປົ້າໝາຍ Native, Wasm-GC, Wasm ແລະ JS ໄປພ້ອມກັນ.

`MinHeap` ສະໜອງກອງເລັ່ງລັດນ້ຳໜັກເບົາ ແລະ ການສ້າງ heap ແບບ Floyd ໃນເວລາເຊີງເສັ້ນ, ສ່ວນ `IndexedHeap` ໃຊ້ `Handle` ທີ່ມີການກວດສອບລຸ້ນ ແລະ ຍຸກສະໄໝ ເພື່ອຮອງຮັບການລຶບ ແລະ ປັບຄວາມສຳຄັນຂອງອົງປະກອບໃດໆໄດ້ໃນເວລາເລັກສານ, ເໝາະສົມສຳລັບການຈັດຕາຕະລາງຕາໜາຍເວລາແບບ asynchronous ແລະ ການຍົກເລີກການເຊື່ອມຕໍ່ທີ່ບໍ່ໄດ້ໃຊ້ງານ.

## ຕົວຢ່າງການໃຊ້ງານ

ນຳເຂົ້າໃນ `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

ການໃຊ້ Min-heap ທົ່ວໄປ ແລະ Indexed Min-heap ທີ່ສາມາດລຶບ ແລະ ປ່ຽນແປງໄດ້ແບບໄດນາມິກ:

```moonbit
// ສ້າງ heap ໃນບ່ອນດ້ວຍເວລາເຊີງເສັ້ນ ແລະ ດຶງອົງປະກອບທີ່ນ້ອຍທີ່ສຸດອອກ
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// ໃຊ້ IndexedHeap ຈັດການ Handle ຂອງໂຕວາງເວລາທີ່ສາມາດຍົກເລີກ ຫຼື ປັບຄວາມສຳຄັນໄດ້ທຸກເວລາ
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## ການອອກແບບ ແລະ ຄຸນສົມບັດ

- ການຟລັດລົງ ແລະ ຟລັດຂຶ້ນໃຊ້ການຍ້າຍຊ່ອງຫວ່າງ ເພື່ອຫຼຸດຈຳນວນຄັ້ງທີ່ຂຽນລົງ array ໃນແຕ່ລະການສະຫຼັບ
- `IndexedHeap` ໃຊ້ສະແຕັກຊ່ອງຫວ່າງເພື່ອນຳໃຊ້ໜ່ວຍເກັບຂໍ້ມູນພາຍໃນຊ້ຳ, ເມື່ອລຶບອົງປະກອບອອກຈະລຶບການອ້າງອີງທັນທີເພື່ອໃຫ້ GC ກູ້ຄືນໄດ້
- `Handle` ລວມລຸ້ນຂອງຊ່ອງ ແລະ ຍຸກສະໄໝການລຶບເປັນສູນ ເພື່ອປ້ອງກັນບໍ່ໃຫ້ Handle ທີ່ຖືກລຶບ ຫຼື ລຶບເປັນສູນໄປແລ້ວ ເຮັດການດຳເນີນການຜິດກັບຂໍ້ມູນທີ່ຂຽນໃໝ່

## ຄຳອະທິບາຍ Interface

### Min-heap ທົ່ວໄປ

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: ສ້າງ heap ແລ້ວໂດຍອີງໃສ່ `Compare` ຫຼື ຟັງຊັນປຽບທຽບທີ່ກຳນົດເອງ
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: ສ້າງ heap ໃນເວລາເຊີງເສັ້ນ
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: ການເພີ່ມ, ດຶງອອກ ແລະ ການປ່ຽນທົດແທນຈຸດສູງສຸດດ້ວຍການຟລັດລົງເທື່ອດຽວ

### Min-heap ທີ່ມີລະຫັດ

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: ສ້າງ Indexed Min-heap
- `push(val)`: ເພີ່ມອົງປະກອບ ແລະ ສົ່ງຄືນ `Handle` ແບບ opaque ທີ່ໃຊ້ກຳນົດຕຳແໜ່ງໄດ້
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: ຄົ້ນຫາ ຫຼື ດຶງອອກເອົາອົງປະກອບທີ່ນ້ອຍທີ່ສຸດ
- `remove(handle)` / `update(handle, val)`: ລຶບ ຫຼື ປັບປຸງໂນດຕາມ Handle ໃນເວລາເລັກສານ ແລະ ຈັດລຽງ heap ໃໝ່, ຖ້າ Handle ບໍ່ສາມາດໃຊ້ໄດ້ຈະສົ່ງຄືນ `None`
- `length()` / `is_empty()` / `clear()`: ກວດຈຳນວນອົງປະກອບ ແລະ ລຶບເພື່ອຣີເຊັດ (ເຮັດໃຫ້ Handle ເກົ່າບໍ່ສາມາດໃຊ້ໄດ້)

ເບິ່ງຊອບແວແຫຼ່ງທີ່ມາ ແລະ ການທົດສອບໄດ້ທີ່ [heap](https://github.com/anydb-run/api/tree/main/heap).
