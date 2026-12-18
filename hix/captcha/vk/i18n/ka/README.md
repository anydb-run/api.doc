# hix/captcha/vk

Redis / Valkey-ზე დაფუძნებული მდგომარეობის გარეშე კლიკ-კაპჩას სემელების შესანახი ბექენდი.

ახორციელებს [captcha](https://github.com/anydb-run/api/tree/main/captcha)-ის `Store` მახასიათებელს: უკვე გაცემული გამოწვევის ჰექსადეციმალურ სემელს TTL-იან გასაღებად წერს Valkey-ში ან Redis-ში, ხოლო შემოწმებისას ატომურად აშორებს რეპლეის წინააღმდეგ დაცვისთვის; შესაფერისია მრავალინსტანციური სერვისებისა და Cloudflare Workers-ის მდგომარეობის გარეშე დეპლოისთვის.

კაპჩას მდინარეული პროგრამული უზრუნველყოფისა და სიგნალური პროტოკოლის დაფარვის შესახებ ნახეთ [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha)-ში, Valkey-ის კლიენტის შესახებ კი — [vk](https://github.com/anydb-run/api/tree/main/vk)-ში.

## გამოყენების მაგალითი

`moon.pkg`-ში შემოტანეთ:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

გადააცემეთ ნებისმიერი `@vk_client.Executor`-ის ახორციელებელი კლიენტის ინსტანსი, საცავის შესაქმნელად და კაპჩას სერვისთან შესაერთებლად:

```moonbit
// საცავის ააგება Valkey-ის ან Peer-ის კლიენტის გამოყენებით (ნაგულისხმო გასაღების წინაპრიფიქსია "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## ინტერფეისის აღწერა

- `VkCaptchaStore(exec, prefix?)`: ქმნის `@vk_client.Executor`-ზე დაფუძნებულ კაპჩას საცავს; ნაგულისხმო გასაღების წინაპრიფიქსია `"cap:"`
- `Store::put(seed, ttl_s~)`: ასრულებს `SET <prefix><hex_seed> 1 EX <ttl_s>`-ს და წერს შემოწმებისას მოსალოდნელ სემელს
- `Store::del(seed)`: ასრულებს `DEL <prefix><hex_seed>`-ს, მოიხმარებს სემელს და აბრუნებს, არსებობდა თუ არა; ქვედადონიის გადაცემის ან პროტოკოლის ყველა გამონაკლისი ერთიანად გარდაიქმნება `StoreError`-ად
