Ag bunú ar Apple M2 Max (ARM64 / ARMv8 NEON) agus AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), déantar comparáid idir `@color` agus C `libwebp` ó thaobh tháirgiúlachta aistrithe idir RGB8 / RGBA8 agus YUV420, chomh maith le h-ardshampláil dhá-líneach dathach, ag taifeachtaí caighdeánacha agus ardtaifeachta:

![Comparáid táirgiúlachta idir MoonBit color agus C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Aistriúchán tosaigh (`rgb_to_yuv_512` agus `rgba_to_yuv_1080p`): úsáidtear luchtú veicteora grúpaí ilphicteilíní agus iolrú-suaitheadh maitríseanna slánuimhreacha pointe statach; ag an gcúlra Native, comhcheanglaítear íosshampláil dathach faoi NEON agus AVX2
- Ardshampláil dhá-líneach inbhéartach (`yuv_to_rgb_512` agus `yuv_to_rgba_1080p`): déantar comparáid leis an mbealach tagartha `WebPPictureYUVAToARGB` in `libwebp`, agus coinnítear comhsheasmhacht bhiteanna aschuir BT.601
- San sprioc Wasm-GC, cuirtear LUTanna gan ghéag agus leathadh línte-scaipthe in áit gearrthóireachtaí iolraithe picteilín ar phíosa, rud a choinníonn cinntitheacht ilardánach agus luas feidhmithe araon
