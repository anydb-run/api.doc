# demo/db

Egy `native`, `wasm` és `wasm-gc` célokon átívelő adatbázis- és gyorsítótár-érzékelési adaptációs könyvtár, amely megszünteti a parancssori helyi szolgáltatások és a szél-függvény belépési pontjai közötti ismétlődő csatlakozási kódot.

A PostgreSQL és a Valkey peer-csomópontok közötti kapcsolatteremtési és érzékelési megvalósításokat regisztrálja a [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe) alá, így a központi üzleti csomagok adatbázis-kliensfüggéstől mentesek maradnak.

## Használat és interfész

Miután a gazda belépési csomag `moon.pkg` fájljában importáltad, a szolgáltatás indítási szakaszában egyetlen regisztráció elegendő:

```moonbit
// Adatbázis- és gyorsítótár-érzékelési horog regisztrálása a szolgáltatás inicializálásakor
@demo_db.register()

// A csatlakozási karakterlánc közvetlen átadásával is végrehajtható az érzékelés (a vesszővel elválasztott több peer-csomópont-cím támogatott)
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Az interfész visszatérési értékeire vonatkozó megállapodás a következő:

- Ha a bemenet üres, vagy minden eleme üres, a `"skipped"` értéket adja vissza

- Sorrendben feldolgozza az összes peer-csomópontot, és meghívja az `@pg.PeerClient::connect` metódust (amely a `SELECT version()` lekérdezést hajtja végre) vagy az `@vk.PeerClient::connect` metódust (amely az `@vk.ping` műveletet hajtja végre); ha az első csomópont nem érhető el, automatikusan a következő csomópontokra vált

- Sikeres érzékelés esetén `"ok: <a szerver által visszaadott szöveg>"` értéket ad vissza, sikertelen érzékelés esetén pedig `"err: <hibaüzenet>"`

A további csatlakozási paraméterek (pl. TLS, időtúllépés és hitelesítés) a [pg](https://atomgit.com/anydb/api/tree/main/pg) és a [vk](https://atomgit.com/anydb/api/tree/main/vk) URI-feldolgozóin keresztül érhetők el.
