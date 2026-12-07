# BLUEFM — Storyboard JSON (Chapters 01–11)

One `storyboard.json` per chapter, built to plug straight into the Kaggle Qwen‑Image
(1024×576) notebook so the stills sync to the audiobook scripts.

| File | Chapter (script) | Scenes / `[IMG:###]` |
|---|---|---|
| `chapter_01.json` | अध्याय एक — घर वापसी | 15 |
| `chapter_02.json` | अध्याय दो — नौ नाग स्वर्ग भक्षण विद्या | 10 |
| `chapter_03.json` | अध्याय तीन — लतिका का पछतावा | 6 |
| `chapter_04.json` | अध्याय चार — प्रतिशोध की शुरुआत | 12 |
| `chapter_05.json` | अध्याय पाँच — परिवार के मुखिया का पक्षपात | 14 |
| `chapter_06.json` | अध्याय छह — पूर्वजों की पूजा समारोह | 5 |
| `chapter_07.json` | अध्याय सात — अमर शव | 13 |
| `chapter_08.json` | अध्याय आठ — लघु आत्मा ताबीज विद्या | 15 |
| `chapter_09.json` | अध्याय नौ — शिवेंद्र सिंघानिया का क्रोध | 13 |
| `chapter_10.json` | अध्याय दस — अप्रत्याशित परिवर्तन | 10 |
| `chapter_11.json` | अध्याय ग्यारह — गुप्त क्षेत्र | 11 |
| **Total** | | **124 scenes** |

## How to use

1. Notebook में chapter का JSON उठाओ (e.g. `chapter_07.json`).
2. `render` block से `base_seed` लो — हर scene का `seed` पहले से `base_seed + id` है, कुछ बदलना नहीं।
3. हर scene के लिए prompt इस क्रम में जोड़ो:
   `global_style` + `characters[id].base` + `characters[id].looks[look].outfit` + `scene` + `action` + `shot`.
4. `id` का order = `[IMG:###]` का order, इसलिए `t_start`/`t_end` (10s per scene) सीधे audio timeline पर बैठते हैं।

## Rules followed

- **LOOK MODE = JAPANESE_ANIME** (no saree/kurta/mandir; places translated — shotengai arcade,
  tatami + shoji interiors, mountain estates, stone caverns).
- `global_style` हर फ़ाइल में **verbatim** एक जैसा।
- हर recurring character एक ही बार `characters` में define, हर scene सिर्फ़ `{id, look}` भेजता है — कोई face re-describe नहीं।
- प्रति scene अधिकतम **2 characters**; nothing gory/sexual (implied / out of frame).
- `chapter_key` = script file name without `.txt`, `project_name` = `<chapter_key>_anime`.
- Exactly one scene per `[IMG:###]` marker, same count, same order, same id.
- Valid JSON, double quotes, कोई trailing comma नहीं, सारी values English में.
