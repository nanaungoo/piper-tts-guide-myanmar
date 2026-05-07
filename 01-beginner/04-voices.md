# Module 4: Voices နှင့် Languages

> Piper TTS တွင် ပါဝင်သော voices နှင့် languages များကို ရှင်းလင်းထားပါသည်။

## Supported Languages

Piper သည် ဘာသာစကား ၃၀ ကျော်ကို support ပေးပါသည်:

| Language | Code | Voice Name |
|----------|------|-----------|
| Arabic | `ar_JO` | Arabic, Jordan |
| Catalan | `ca_ES` | Català, Spain |
| Chinese | `zh_CN` | 简体中文, China |
| Czech | `cs_CZ` | Čeština, Czech Republic |
| Danish | `da_DK` | Dansk, Denmark |
| Dutch | `nl_NL` | Nederlands, Netherlands |
| English (US) | `en_US` | English, United States |
| English (GB) | `en_GB` | English, Great Britain |
| Finnish | `fi_FI` | Suomi, Finland |
| French | `fr_FR` | Français, France |
| German | `de_DE` | Deutsch, Germany |
| Greek | `el_GR` | Ελληνικά, Greece |
| Hindi | `hi_IN` | हिंदी, India |
| Hungarian | `hu_HU` | Magyar, Hungary |
| Icelandic | `is_IS` | íslenska, Iceland |
| Indonesian | `id_ID` | Bahasa Indonesia |
| Italian | `it_IT` | Italiano, Italy |
| Kazakh | `kk_KZ` | қазақша, Kazakhstan |
| Latvian | `lv_LV` | Latviešu, Latvia |
| Luxembourgish | `lb_LU` | Lëtzebuergesch |
| Malayalam | `ml_IN` | മലയാളം, India |
| Nepali | `ne_NP` | नेपाली, Nepal |
| Norwegian | `no_NO` | Norsk, Norway |
| Persian | `fa_IR` | فارسی, Iran |
| Polish | `pl_PL` | Polski, Poland |
| Portuguese (BR) | `pt_BR` | Português, Brazil |
| Portuguese (PT) | `pt_PT` | Português, Portugal |
| Romanian | `ro_RO` | Română, Romania |
| Russian | `ru_RU` | Русский, Russia |
| Serbian | `sr_RS` | srpski, Serbia |
| Slovak | `sk_SK` | Slovenčina, Slovakia |
| Slovenian | `sl_SI` | Slovenščina, Slovenia |
| Spanish (ES) | `es_ES` | Español, Spain |
| Spanish (AR) | `es_AR` | Español, Argentina |
| Spanish (MX) | `es_MX` | Español, Mexico |
| Swahili | `sw_CD` | Kiswahili, DRC |
| Swedish | `sv_SE` | Svenska, Sweden |
| Telugu | `te_IN` | తెలుగు, India |
| Turkish | `tr_TR` | Türkçe, Turkey |
| Ukrainian | `uk_UA` | украї́нська мо́ва |
| Vietnamese | `vi_VN` | Tiếng Việt, Vietnam |
| Welsh | `cy_GB` | Cymraeg, Great Britain |

## Voice Naming Convention

Voice names ကို `<language>_<region>-<speaker>-<quality>` format ဖြင့် သတ်မှတ်ပါသည်:

```
en_US-lessac-medium
│    │     │     │
│    │     │     └── Quality (low/medium/high)
│    │     └── Speaker name
│    └── Region
└── Language code
```

### Examples

| Voice Name | Language | Speaker | Quality |
|------------|----------|---------|---------|
| `en_US-lessac-medium` | English (US) | lessac | medium |
| `en_GB-alba-medium` | English (GB) | alba | medium |
| `de_DE-thorsten-medium` | German | thorsten | medium |
| `fr_FR-siwis-medium` | French | siwis | medium |
| `es_ES-sharvard-medium` | Spanish | sharvard | medium |
| `ru_RU-irina-medium` | Russian | irina | medium |
| `zh_CN-huayan-medium` | Chinese | huayan | medium |

## Voice Samples

Voice samples ကို [rhasspy.github.io/piper-samples](https://rhasspy.github.io/piper-samples) တွင် နားထောင်နိုင်ပါသည်။

## Voice Quality

### Quality Levels

| Quality | Sample Rate | Model Size | Best For |
|---------|-------------|------------|----------|
| **Low** | 16,000 Hz | ~15-25 MB | Raspberry Pi, embedded |
| **Medium** | 22,050 Hz | ~25-50 MB | General use |
| **High** | 22,050 Hz | ~50-100 MB | Best quality |

### Quality Selection Guide

```bash
# Low quality - resource limited
echo "test" | python3 -m piper -m en_US-lessac-low -f low.wav

# Medium quality - recommended
echo "test" | python3 -m piper -m en_US-lessac-medium -f medium.wav

# High quality - best sound
echo "test" | python3 -m piper -m en_US-lessac-high -f high.wav
```

## Voice Files

### File Structure

```
en_US-lessac-medium.onnx       # Neural network model
en_US-lessac-medium.onnx.json  # Voice configuration
```

### Config File Content

```json
{
  "audio": {
    "sample_rate": 22050
  },
  "espeak": {
    "language": "en-us"
  },
  "num_symbols": 256,
  "num_speakers": 1,
  "phoneme_id_map": {
    "_": [0],
    "^": [1],
    "$": [2],
    " ": [3],
    "!": [4],
    "'": [5],
    ...
  },
  "inference": {
    "noise_scale": 0.667,
    "length_scale": 1.0,
    "noise_w_scale": 0.8
  }
}
```

## Multi-Speaker Voices

Voice တစ်ခုတွင် speaker အများအပြား ပါဝင်နိုင်ပါသည်:

```bash
# Speaker သတ်မှတ်ခြင်း
echo "Hello" | python3 -m piper -m multi-speaker-voice --speaker 0 -f spk0.wav
echo "Hello" | python3 -m piper -m multi-speaker-voice --speaker 1 -f spk1.wav
```

## Voice License

Voice models များတွင် ကိုယ်ပိုင် license ရှိနိုင်ပါသည်။ `MODEL_CARD` file တွင် license information ကို စစ်ဆေးပါ:

- Piper သည် personal use နှင့် TTS research အတွက် ရည်ရွယ်ပါသည်
- Voice models များတွင် restrictive license ရှိနိုင်ပါသည်
- အသုံးမပြုမီ license ကို စစ်ဆေးပါ

## Hugging Face Hub

Voice models များကို [rhasspy/piper-voices](https://huggingface.co/rhasspy/piper-voices) တွင် download လုပ်နိုင်ပါသည်:

```bash
# pip ဖြင့် download
python3 -m piper.download_voices en_US-lessac-medium

# Direct download
wget https://huggingface.co/rhasspy/piper-voices/resolve/v1.0.0/en/en_US/lessac/medium/en_US-lessac-medium.onnx
wget https://huggingface.co/rhasspy/piper-voices/resolve/v1.0.0/en/en_US/lessac/medium/en_US-lessac-medium.onnx.json
```

## Training Checkpoints

Fine-tuning အတွက် existing checkpoints များကို [rhasspy/piper-checkpoints](https://huggingface.co/datasets/rhasspy/piper-checkpoints) တွင် ရှာဖွေနိုင်ပါသည်။

---

**နောက်တစ်ဆင့်**: [Module 5: Python API](../02-intermediate/05-python-api.md)
