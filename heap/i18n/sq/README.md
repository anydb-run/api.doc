# heap

Bibliotekë e përgjithshme e heap-it minimal binar dhe e heap-it minimal me indeksim, e implementuar plotësisht me MoonBit, pa varësi të jashtme, që mbështet njëkohësisht objektivat Native, Wasm-GC, Wasm dhe JS.

`MinHeap` ofron një radhë me përparësi të lehtë dhe ndërtim të heap-it me kohë lineare sipas metodës Floyd; `IndexedHeap` mbështet fshirjen dhe përditësimin e përparësisë me kohë logaritmike për çdo element, falë `Handle`-eve me verifikim brezash dhe epokash, duke e bërë të përshtatshme për programimin e timer-ëve asinkronë dhe largimin e lidhjeve të papërdorura.

## Shembuj përdorimi

Importojeni në `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Përdorni një heap minimal të zakonshëm dhe një heap minimal me indeksim, ku elementet mund të fshihen ose të modifikohen dinamikisht:

```moonbit
// Ndërtoni heap-in në vend me kohë lineare dhe nxirrni elementin më të vogël
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Përdorni IndexedHeap për të menaxhuar dorezat e detyrave, të cilat mund të anulohen ose të cilave mund t'u ndryshohet përparësia në çdo çast
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Projektim dhe veçori

- Zbritja dhe ngritja përdorin zhvendosjen e boshllëqeve, duke zvogëluar numrin e shkrimeve në vektor për çdo shkëmbim
- `IndexedHeap` ripërdor ruajtjen e brendshme përmes një grumbulli boshllëqesh të papërdorura dhe i pastron referencat menjëherë pas heqjes së elementeve, për t'i mundësuar GC-së t'i rikuperojë
- `Handle`-et mbartin brezin e boshllëkut dhe epokën e pastrimit, duke parandaluar që dorezat e fshira ose të pastra të përdoren gabimisht mbi elementet e reja të shkruara

## Dokumentim i ndërfaqes

### Heap minimal i përgjithshëm

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: krijon një heap boshe sipas `Compare`-it ose një komparatori të personalizuar
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: ndërton heap-in me kohë lineare
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: shtimi në heap, nxjerrja dhe zëvendësimi i elementit kulmor me një zbritje të vetme

### Heap minimal me indeksim

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: krijon një heap minimal me indeksim
- `push(val)`: fut një element dhe kthen një `Handle` të paqartë që mund të përdoret për ta lokalizuar
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: kërkon ose nxjerr elementin më të vogël
- `remove(handle)` / `update(handle, val)`: fshin ose përditëson nyjen sipas dorezës me kohë logaritmike dhe rirregullon rendin e heap-it; nëse doreza nuk është më e vlefshme, kthen `None`
- `length()` / `is_empty()` / `clear()`: kontrollon numrin e elementeve dhe i pastron ato, duke i bërë të pavlefshme dorezat e vjetra

Kodi burimor dhe testet gjenden në [heap](https://github.com/anydb-run/api/tree/main/heap).
