# BlueFM Audiobook Scripts — "नौ नाग" (Nine Dragons) — Chapter 1–11

Source repo: https://github.com/10fm000-collab/nine-dragen
Raw Hindi text used: user द्वारा दिया गया असली chapter 1 + repo की `1_hi.txt` … `10_hi.txt`
Format: Master Prompt (BlueFM Audiobook Script Director) — Hindi (Devanagari) + inline machine tags.

## फाइल्स (11)

| फाइल | अध्याय | स्रोत |
|------|--------|-------|
| chapter_01.txt | अध्याय एक — घर वापसी | user का नया text (लक्ष्य घर लौटता है) |
| chapter_02.txt | अध्याय दो — नौ नाग स्वर्ग भक्षण विद्या | 1_hi.txt |
| chapter_03.txt | अध्याय तीन — लतिका का पछतावा | 2_hi.txt |
| chapter_04.txt | अध्याय चार — प्रतिशोध की शुरुआत | 3_hi.txt |
| chapter_05.txt | अध्याय पाँच — परिवार के मुखिया का पक्षपात | 4_hi.txt |
| chapter_06.txt | अध्याय छह — पूर्वजों की पूजा समारोह | 5_hi.txt |
| chapter_07.txt | अध्याय सात — अमर शव | 6_hi.txt |
| chapter_08.txt | अध्याय आठ — लघु आत्मा ताबीज विद्या | 7_hi.txt |
| chapter_09.txt | अध्याय नौ — शिवेंद्र सिंघानिया का क्रोध | 8_hi.txt |
| chapter_10.txt | अध्याय दस — अप्रत्याशित परिवर्तन | 9_hi.txt |
| chapter_11.txt | अध्याय ग्यारह — गुप्त क्षेत्र | 10_hi.txt |

## Casting (हर chapter में same)

- लक्ष्य सिंघानिया (hero) → `[MALE]` (normal, कोई pitch नहीं)
- लतिका (main female lead) → `[MONIKA]`
- हर्ष सिंघानिया / वीर सिंघानिया → `[RANVIJAY]`
- लविश सिंघानिया → `[VIKRAM]`
- बुढ़िया हर्षा (धाय माँ) → `[ANJURA]`
- तीसरे प्रमुख लोकेश / मुखिया त्रिलोक / कांत → `[MAAHIR:0.97]`
- शिवेंद्र सिंघानिया → `[FEMALE:0.97]`
- पवित्र स्वर्ण नाग → `[MAAHIR:1.03]`
- शिष्य / रक्षक / भीड़ → `[MAAHIR:1.03]`, `[FEMALE:1.05]`, `[MAAHIR:1.05]`

## Format checks (सभी 11 फाइलों पर validated)

- हर chapter `[music:piyano narative]` + `[music:01_calm_piano_v1]` से शुरू, `[music:01_calm_piano_v1]` + `[env:stop]` पर बंद
- हर `[env:...]` का matching `[env:stop]`, कोई overlap नहीं, gain `-22` से `-24`
- केवल listed music / env / sfx names; हर SFX/SFXO पर `dur` + `gain`
- `[IMG:###]` 3-digit sequential, scene shift पर ही बदला
- Inline `[sfxo:...]` सिर्फ spoken lines में (gain −12 से −16), ~3 प्रति chapter
- `[move:...]` 1–2 बार/chapter, `[room:...]` के बाद `[room:off]`, `[pause:]` dramatic beats पर
- Pitch सिर्फ `[MALE:x] [FEMALE:x] [MAAHIR:x]` पर, values सिर्फ 0.97 / 1.03 / 1.05
