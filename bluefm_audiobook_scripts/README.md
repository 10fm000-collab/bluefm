# BlueFM Audiobook Scripts — "नौ नाग" (Nine Dragons) — Chapter 1–10

Source repo: https://github.com/10fm000-collab/nine-dragen
Raw Hindi text used: `1_hi.txt` … `10_hi.txt` (पहले 10 उपलब्ध अध्याय, आगे के chapters नहीं लिए गए)
Format: Master Prompt (BlueFM Audiobook Script Director) के अनुसार — Hindi (Devanagari) + inline machine tags.

## फाइल्स

| फाइल | अध्याय (script heading) | Raw source |
|------|--------------------------|------------|
| chapter_01.txt | अध्याय एक — नौ नाग स्वर्ग भक्षण विद्या | 1_hi.txt |
| chapter_02.txt | अध्याय दो — लतिका का पछतावा | 2_hi.txt |
| chapter_03.txt | अध्याय तीन — प्रतिशोध की शुरुआत | 3_hi.txt |
| chapter_04.txt | अध्याय चार — परिवार के मुखिया का पक्षपात | 4_hi.txt |
| chapter_05.txt | अध्याय पाँच — पूर्वजों की पूजा समारोह | 5_hi.txt |
| chapter_06.txt | अध्याय छह — अमर शव | 6_hi.txt |
| chapter_07.txt | अध्याय सात — लघु आत्मा ताबीज विद्या | 7_hi.txt |
| chapter_08.txt | अध्याय आठ — शिवेंद्र सिंघानिया का क्रोध | 8_hi.txt |
| chapter_09.txt | अध्याय नौ — अप्रत्याशित परिवर्तन | 9_hi.txt |
| chapter_10.txt | अध्याय दस — गुप्त क्षेत्र | 10_hi.txt |

> Note: raw repo की फाइलें "अध्याय दो" से शुरू होती हैं (1_hi → अध्याय दो)। Script में इन्हें क्रम से अध्याय 1–10 के रूप में नंबर दिया गया है, ताकि TTS सीरीज़ clean रहे। आप चाहें तो heading लाइन बदल सकते हैं — बाकी script उससे प्रभावित नहीं होता।

## Casting (हर chapter में same)

- लक्ष्य सिंघानिया (hero) → `[MALE]` (normal, no pitch)
- लतिका (main female lead) → `[MONIKA]`
- हर्ष सिंघानिया / वीर सिंघानिया → `[RANVIJAY]` (एक chapter में एक ही character, दोनों अलग chapters में)
- लविश सिंघानिया → `[VIKRAM]`
- बुढ़िया हर्षा (धाय माँ) → `[ANJURA]`
- तीसरे प्रमुख लोकेश सिंघानिया / मुखिया त्रिलोक / प्रमुख कांत → `[MAAHIR:0.97]`
- शिवेंद्र सिंघानिया (हर्ष-लविश के पिता) → `[FEMALE:0.97]` (सीन में confusion रोकने के लिए स्थिर pitch)
- पवित्र स्वर्ण नाग → `[MAAHIR:1.03]`
- शिष्य / रक्षक / भीड़ → `[MAAHIR:1.03]`, `[FEMALE:1.05]`, `[MAAHIR:1.05]`

## Format checks (सभी 10 फाइलों पर validated)

- हर chapter `[music:piyano narative]` + `[music:01_calm_piano_v1]` से शुरू, `[music:01_calm_piano_v1]` + `[env:stop]` पर बंद
- हर `[env:...]` का matching `[env:stop]`, कोई overlap नहीं, gain `-22` से `-24`
- सिर्फ listed music / env / sfx names, हर SFX/SFXO पर `dur` + `gain`
- `[IMG:###]` 3-digit sequential, scene shift पर ही बदला
- Inline `[sfxo:...]` सिर्फ spoken lines में (gain -12 से -16), हर chapter में 3
- `[move:...]` हर chapter में 1–2 बार, `[pause:...]` ज़रूरत पर, `[room:cave:0.7]` के बाद `[room:off]`
- Pitch सिर्फ `[MALE:x] [FEMALE:x] [MAAHIR:x]` पर, values सिर्फ 0.97 / 1.03 / 1.05; named tags पर कोई pitch नहीं
