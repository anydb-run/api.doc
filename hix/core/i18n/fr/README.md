# hix/core

Cœur d'exécution RPC côté serveur de `hix`, chargé de décoder les requêtes par lots, d'ordonner les sous-appels en parallèle et d'écrire les trames de réponse en flux selon l'ordre d'achèvement.

Coordonne l'écriture de `Set-Cookie` et des en-têtes de réponse via une barrière d'écriture, réutilise les résultats d'extractions asynchrones (identité, code de vérification, etc.) au sein du même lot grâce au cache de contexte par lot, et annule automatiquement les tâches non terminées en cas de déconnexion ou d'expiration du client.

La définition du protocole de communication en production se trouve dans [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), et la base du service HTTP dans [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Exemple d'utilisation

Importer dans `moon.pkg` :

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Mettre en œuvre `RpcHandler` et le monter en tant que service HTTP :

```moonbit
priv struct MyApi {
  ext_user : @core.ExtKey[String]
}

impl @core.RpcHandler for MyApi with fn func_meta(_self, func_id) {
  match func_id {
    1U => { is_stream: false, writes_head: false, name: "echo", }
    2U => { is_stream: false, writes_head: true, name: "signin", }
    3U => { is_stream: true, writes_head: false, name: "ticks", }
    _ => @core.FuncMeta::default()
  }
}

impl @core.RpcHandler for MyApi with fn call(self, ctx, func_id, _call_id, arg, tx) {
  match func_id {
    1U => {
      // Plusieurs appels au sein du même lot partagent les résultats du même extracteur
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Une fois writes_head déclaré, il est possible d'écrire en toute sécurité les en-têtes de réponse et les cookies
      @core.SetCookie(ctx).set_max("sid", "tok")
      @core.SetHeader(ctx).set("X-Role", "member")
      tx.send_ok("ok")
    }
    3U => {
      let stx : @core.StreamTx[UInt32] = @core.StreamTx(tx)
      for i in 0U..<5U {
        if !stx.send(i) {
          break
        }
      }
      tx.send_status(StreamEnd)
    }
    _ => tx.send_status(MissFunc)
  }
}

// Monter sur le routeur et configurer les paramètres de traitement par lots
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Documentation des interfaces

### Ordonnancement et configuration du service

- `RpcHandler` : trait de distribution des points de terminaison côté serveur, comprenant `func_meta(func_id)` et l'appel asynchrone `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta` : métadonnées statiques d'ordonnancement des fonctions, avec les champs `is_stream`, `writes_head` et `name` ; la valeur par défaut peut être créée via `FuncMeta::default()`
- `RpcConfig` : configuration des limites par lot et des délais d'attente, comprenant `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` et `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()` : calcule la limite supérieure en octets du corps de la requête, en incluant les surcoûts des métadonnées
- `RpcService(handler, cfg?)` : enveloppe `RpcHandler` en un `@srv.Service`, recevant les requêtes par lots en `PUT` et renvoyant les trames en flux
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS` : délai d'attente par défaut en millisecondes pour la barrière d'écriture des en-têtes de réponse

### Contexte de lot et extracteurs

- `Ctx(req, extra_li?, resp_headers?)` : contexte d'exécution partagé pour une requête HTTP par lots donnée
- `Ctx::extract(key, loader)` : exécute `loader` une seule fois au sein du même lot selon la clé typée `ExtKey[T]`, puis met le résultat ou l'erreur en cache
- `ExtKey()` : alloue une clé de type d'extracteur de lot unique au niveau global
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)` : lisent respectivement les en-têtes de la requête sous-jacente, le nom d'hôte, l'IP du client résolue, les attributs de la requête et les variables d'environnement
- `Ctx::extra(kind)` / `Ctx::captcha_answer()` : lisent respectivement la charge utile étendue du lot ou la réponse au captcha selon le type d'octet
- `Ctx::resp_headers()` : obtient l'ensemble des en-têtes de réponse qui seront envoyés après la libération de la barrière d'écriture
- `ClientIp` / `extract_client_ip(ctx)` : extrait l'IP du client, qu'elle provienne de `@mw.RealIp` ou de la résolution de l'adresse distante ; `to_string()` la convertit en chaîne
- `SetHeader(ctx)` : fournit `set(name, value)` et `append(name, value)` pour écrire des en-têtes de réponse
- `SetCookie(ctx)` : fournit `set(attr)`, `set_max(name, value, domain?)` et `del(name, domain?)` pour écrire des en-têtes `Set-Cookie`

### Trames de réponse et envoi en flux

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()` : envoient respectivement une trame de succès et une trame de succès avec une valeur de retour codée en `icode`
- `FrameTx::send_err(err)` : envoie une trame d'erreur métier avec une valeur d'erreur codée en `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)` : envoient une trame avec l'état de protocole spécifié et libèrent automatiquement la barrière d'écriture
- `FrameTx::release_head()` / `FrameTx::is_closed()` : libèrent manuellement la barrière d'écriture ou détectent si le client s'est déjà déconnecté
- `StreamTx(tx)` : enveloppe `FrameTx` en un émetteur côté serveur en flux, fournissant `send(item)`, `send_raw(payload)` et `is_closed()`
- `StatusError` : exception d'état levée par les extracteurs ou la logique auxiliaire, comprenant `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` et `message()`
