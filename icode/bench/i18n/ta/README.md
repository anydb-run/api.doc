# icode/bench

MoonBit சீரிக்கேஷன் அடிப்படைச் சோதனைத் தொகுதி, ஒரே தொகுப்புத் தரவுத்தொகுப்புகளின் கீழ் `icode`, `moonbitlang/protobuf` மற்றும் தரநிலை நூலகம் `@json`-இன் செயல்திறனையும் அளவையும் ஒப்பிடுகிறது。

## சோதனைத் தரவுத்தொகுப்புகள்

- `log`：10,000 கட்டமைக்கப்பட்ட அணுகல் பதிவுகள்
- `mesh`：25,000 3D முக்கோண உச்சி மெஷ்கள்
- `minecraft_savedata`：500 ஆழமான சிற்றமைப்பு விளையாட்டாளர் சேமிப்பு கோப்புகள்
- `mk48`：1,000 நிகழ்நேர உருவம்-நிலப்பரப்பு புதுப்பிப்புப் படக்கட்டங்கள்

## மதிப்பீடுகளை இயக்கு

Native மற்றும் Wasm-GC கீழ் வெளியீட்டு அடிப்படைச் சோதனைகளைத் தனித்தனியாக இயக்கு：

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

அனைத்து ஆக்கம்-தொலைவு சுழற்சி சரிபார்ப்புகளையும் `@bench` புகைச் சோதனைகளையும் இயக்கு：

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## செயல்திறன் பகுப்பாய்வு மற்றும் சார்பு உருவாக்கம்

Native நேரப் பகுப்பாய்வின் முக்கிய மாதிரிகளைச் சேகரி (macOS `xctrace`)：

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC உரை நடுநிலைக் கோடானை (WAT) ஏற்றுமதி செய்து, இன்லைனிங் மற்றும் எல்லைச் சோதனைகளைப் பகுப்பாய்வு செய்：

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

உள்ளூர் முன்னோட்டத்தைப் பாரு அல்லது மூன்று நூலக ஒப்பீட்டு SVG சார்புகளைப் பதிவேற்று, மேலும் மதிப்பீட்டு ஆவணத்தைப் புதுப்பி：

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
