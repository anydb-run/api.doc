Apple M2 Max (ARM64 / macOS) અને AMD Ryzen AI Max+ 395 (x86_64 / Linux) પર, Native અને Wasm-GC release લક્ષ્યો હેઠળ `@buf.ByteBuf`, `@buf.ReadBuf` અને MoonBit સત્તાવાર સ્ટાન્ડર્ડ લાઇબ્રેરી `@buffer.Buffer` (`moonbitlang/core/buffer`) ના વાંચન-લેખન તથા એન્કેપ્સ્યુલેશન થ્રુપુટની તુલના:

![MoonBit buf અને સ્ટાન્ડર્ડ લાઇબ્રેરી buffer થ્રુપુટ તુલના](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` અને `push_u64_le_4k`: સતત લિટલ-એન્ડિયન પૂર્ણાંક લખવા, એકલ-એરે વિસ્તરણ વ્યૂહ અને ઇનલાઇન બાઇટ પેકિંગના લેખન-ખર્ચની ચકાસણી
- `push_bytes_64k` અને `frame_mux_4k`: મોટા સ્લાઇસના ઉમેરાવાને ઓવરરાઇટ કરો, તેમજ હેડર જોડાણ, પ્લેસહોલ્ડર અને ટેર-સ્ટેપ `patch_uint32_le` ના પુનઃઉપયોગ માર્ગ
- `push_utf8_4k`: ASCII ફાસ્ટ પાથ દ્વારા એન્કોડેડ બાઇટ્સનું સમૂહ કોપી, પ્રત્યેક-અક્ષર સ્કેન અને પુનઃ વિસ્તરણ ટાળવા
- `find_byte_4k` અને `find_crlf_4k`: `ReadBuf` SWAR વોર્ડ-આંતરિક બાઇટ માસ્કથી વિભાજકોની સમાંતર શોધ કરે છે, જેથી પ્રત્યેક-બાઇટ શાખા-તપાસ ઘટે છે
