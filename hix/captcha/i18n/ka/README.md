# hix/captcha

`hix` RPC სერვერისთვის განკუთვნილი მონიშვნითი კაპჩას შუამავალი და ხაზოვანი პროტოკოლის შეფუთვა.

HTTP მარშრუტიზაციის შუამავლის მიმაგრების შემდეგ ავტომატურად ამუშავებს `POST /captcha` გამოწვევის გაგზავნას, ხოლო RPC-ის დამუშავების ფუნქციის მიერ `extract_captcha`-ის გამოძახებისას მასობრივი მოთხოვნის გაფართოებულ მუხტიდან აცდენს მომხმარებლის დაწკაპუნების კოორდინატებს, იძახებს ქვედა დონის შემოწმებას და, წარუმატებლობის ან არარსებობის შემთხვევაში, ავტომატურად აგზავნის ახალ გამოწვევასა და `Captcha`-ის მდგომარეობის ჩარჩოს.

ქვედა დონის ნაწილაკოვანი კაპჩას ძრავა — [captcha](https://github.com/anydb-run/api/tree/main/captcha), Valkey/Redis-ზე დაფუძნებული მდგომარეობის გარეშე სათესლე შენახვა — [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## გამოყენების მაგალითი

`moon.pkg`-ში შემოტანა:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

მიამაგრეთ კაპჩას შუამავალი და დაცულ RPC-ენდპოინტებში ჩატარეთ შემოწმება:

```moonbit
// ქვედა დონის კაპჩას ინსტანციის ინიციალიზაცია და შუამავლის მიმაგრება (ნაგულისხმევად უსმენს POST /captcha-ს)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// ადამიან-მანქანის შემოწმებას აუცილებელ RPC-ინტერფეისში გამოიძახეთ ამომღები
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## ინტერფეისის აღწერა

### შუამავალი და ამომღები

- `DEFAULT_CAPTCHA_PATH`: გამოწვევის შექმნის ნაგულისხმევი მარშრუტის გზა `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: დაწკაპუნების პასუხის გაფართოებულ მუხტში დასაშვები ბაიტების მაქსიმალური რაოდენობა
- `CaptchaLayer(cap, path?)`: ახორციელებს `@srv.Layer`-ს, აკვეთს `POST <path>`-ს, აბრუნებს `icode`-კოდირებულ გამოწვევას და აყენებს `Cache-Control: no-store`-ს; ამასთან, ქვედადამდებ RPC-ს უმატებს შემოწმების ბექენდს
- `Captcha()`: კაპჩის გავლის მარკერის ტიპი
- `extract_captcha(ctx)`: `ctx.captcha_answer()`-დან აცდენს დაწკაპუნების პასუხს და ადგენს მის მართებულობას (ერთი და იმავე პარტიისთვის შემოწმება მხოლოდ ერთხელ ხდება); არარსებობის ან შემოწმების წარუმატებლობისას ქმნის ახალ გამოწვევას და აგდებს `Status(Captcha, ...)`-ს კოდირებული მუხტით

### ხაზოვანი პროტოკოლი და კოდირების დამხმარე საშუალებები

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: მუდმივი სიგრძის, 16 ბაიტიანი კაპჩას სათესლე შეფუთვის ტიპი
- `WireKind` / `WireRound` / `WireChallenge`: ფრონტენდის `Captcha.hix`-თან შესაბამისი გამოწვევის ხაზოვანი პროტოკოლის სტრუქტურები, რომლებიც მხარს უჭავენ `icode_encode()`-სა და `icode_decode(bytes, limit?)`-ს
- `ClickAnswer`: ფრონტენდის მიერ გამოგზავნილი პასუხის სტრუქტურა, რომელიც მოიცავს `seed`-სა და `clicks` კოორდინატების მასივს
- `encode_challenge(ch)`: `@captcha.Challenge`-ს `WireChallenge`-ად გარდაქმნის და ბაიტებად კოდირებს
- `decode_click_answer(bytes)`: კლიენტის პასუხის აცდენა და `(seed, Array[@captcha.Click])`-ის დაბრუნება
