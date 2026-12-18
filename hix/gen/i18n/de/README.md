# hix/gen

Der `hix`-RPC-Codegenerator, der automatisch MoonBit-Code für die Routenverteilung sowie Frontend-Stub-Calls in JS/TS aus dem Quellcode der Server-API erzeugt.

Scannt die MoonBit-`pub async fn`-Interfaces und `#icode._`-Datentypen im angegebenen Verzeichnis, weist stabile numerische Funktions-IDs automatisch zu und persistiert diese (Platzhalter für gelöschte Funktionen werden beibehalten), und erzeugt gleichzeitig `icode`-Encoder/Decoder, einen `RpcHandler`-Adapter für den Server sowie Frontend-Typdeklarationen.

Die Server-Laufzeitumgebung finden Sie unter [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), die Protokolldefinitionen unter [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Ausführung

Das Tool wird ausschließlich für das Native-Ziel gebaut und ausgeführt; das Scan-Verzeichnis und der Ausgabe-Pfad werden über Kommandozeilenparameter angegeben:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Erläuterungen zu häufig verwendeten Kommandozeilenparametern:

- `--api <dir>`: Stammverzeichnis der zu scannenden API-Gruppen, Standard: `api`
- `--gen <dir>`: Ausgabe-Pfad für den generierten MoonBit-Verteilungscode, Standard: `gen`
- `--js <dir>`: Ausgabe-Pfad für den generierten JS- und `.d.ts`-Client-Code, Standard: `web/ui`
- `--pkg-prefix <mod/path>`: Vollständiges Modulpräfix des API-Gruppenpakets (Pflichtfeld, z. B. `anydb/api/demo/app/api`)
- `--write-pkg`: Schreibt `<gen>/moon.pkg` zwingend neu (Standard: Die Datei wird nur erstellt, wenn sie nicht existiert)
- `-h` / `--help`: Zeigt die Kommandozeilen-Hilfe an

## Scan-Konventionen und erzeugte Artefakte

### Erkennung der Parameterrollen

Der Generator injiziert je nach Parametertyp von `pub async fn` automatisch den Laufzeitkontext oder dekodiert Online-Parameter:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: Injiziert den Anfragekontext sowie Handles zum Schreiben von Antwort-Headern/Cookies (wird bei Deklaration von `SetCookie` oder `SetHeader` automatisch `writes_head: true` markiert)
- `@core.StreamTx[T]`: Markiert die Funktion als Streaming-Endpunkt (`is_stream: true`) und kapselt den Streaming-Sender
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: Injiziert bei Bedarf asynchrone Extraktoren und erzeugt die entsprechenden Frontend-Bindungen für Authentifizierung oder Captchas
- Übrige reguläre Parameter: Werden als Online-Eingabe-Parameter verarbeitet und erzeugen den entsprechenden `icode`-Decoder

### Erläuterungen zu den generierten Dateien

- `<api>/<group>/*.icode.mbt`: Erzeugt Encoder/Decoder für Typen, die im API-Quellcode mit `#icode._` markiert sind
- `<gen>/func.mbt`: Persistiert die `FUNC_<GROUP>_<FUNC>`-Konstanten-Mappings sowie historische Platzhalter-Kommentare in Form von `// removed: ...`
- `<gen>/<group>.mbt` und `<gen>/<group>.icode.mbt`: Enthalten die `RpcHandler`-Implementierung, den Service-Builder und den Multi-Parameter-Decoder pro Gruppe
- `<gen>/mount.mbt` und `<gen>/moon.pkg`: Enthalten die `mount`-Funktion zum Einhängen aller `PUT /<group>`-Routen sowie eine Liste der Paketabhängigkeiten
- `<js>/<Group>.hix/api.js` und `api.d.ts`: Enthalten die pro Gruppe erzeugten Frontend-Interfaces für `icode`-Encoding/Decoding und Aufrufe
