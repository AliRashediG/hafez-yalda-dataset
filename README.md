# Hafez Yalda Dataset — دیتاست فال حافظ یلدا

A Persian dataset of 495 numbered ghazals by Hafez, their traditional fortune interpretations, and original humorous reinterpretations created for [Ali Rashedi's Yalda project](https://alirashedi.ir/yalda/).

این مجموعه شامل ۴۹۵ غزل حافظ، تعبیر اصلی فال آن‌ها و ۴۹۵ تعبیر طنز و روست فارسی است. تعبیرهای طنز بر اساس مضمون تعبیر اصلی نوشته شده‌اند و با هدایت و بازخورد علی راشدی شکل گرفته‌اند. مجوز استفاده از طنزها غیرتجاری است و استفادهٔ شرکت Anthropic و اشخاصی که به نمایندگی از آن عمل می‌کنند مجاز نیست. جزئیات در مجوز اختصاصی آمده است.

## Dataset

Both files use UTF-8 JSON Lines (one JSON object per line). Join on the integer field `poem_number` (1–495).

| File | Records | Fields | License |
| --- | ---: | --- | --- |
| [data/hafez-base.jsonl](data/hafez-base.jsonl) | 495 | poem_number, couplets, original_interpretation | GPL-3.0; inherited MIT notice; underlying public-domain poetry |
| [data/hafez-humor.jsonl](data/hafez-humor.jsonl) | 495 | poem_number, humorous_interpretation | [Ali Rashedi NC–No Anthropic 1.0](LICENSE) |

Each element of `couplets` is an ordered pair of Persian hemistich strings. The traditional interpretations are inherited from the source listed below and include six project revisions. The humorous interpretations are creative retellings, with informal language, teasing and occasional mild profanity. They are intended for entertainment.

## Sources and attribution

- [Hafez](https://ganjoor.net/hafez/ghazal): classical Persian poetry, public domain in the underlying original work.
- [FalGir by Ramin Mahmoodi / 0xramin](https://github.com/0xramin/FalGir): primary source of the compiled poems and original fortune interpretations. MIT license, copyright 2026 FalGir. [Full notice](licenses/MIT-FalGir.txt). 489 interpretation strings match exactly. Six were revised in the Yalda project (28, 106, 131, 198, 382, 443), and couplet grouping was corrected where needed.
- [HafezFaalDatabase by Mahmoud Eskandari](https://github.com/mahmoud-eskandari/HafezFaalDatabase): credited upstream source of FalGir and reference for poetic transcription. GPL-3.0. [Full license](licenses/GPL-3.0-HafezFaalDatabase.txt).
- [Ganjoor](https://ganjoor.net/faq/): supplementary reference for checking individual poems. The [Ganjoor data repository](https://github.com/ganjoor/ganjoor-data) identifies its compilation license as CC BY-NC-SA 4.0 and recognizes public-domain underlying works. Its database is not bundled here.

The original website also uses [Vazirmatn](https://github.com/rastikerdar/vazirmatn) and [Noto Arabic](https://github.com/notofonts/arabic) fonts (SIL Open Font License 1.1). These fonts and website software are outside this corpus.

## Loading the dataset

```python
import json
from pathlib import Path

def read_jsonl(path):
    return [json.loads(line) for line in Path(path).read_text(encoding="utf-8").splitlines()]

base = read_jsonl("data/hafez-base.jsonl")
humor = {row["poem_number"]: row["humorous_interpretation"]
         for row in read_jsonl("data/hafez-humor.jsonl")}
records = [{**row, "humorous_interpretation": humor[row["poem_number"]]}
           for row in base]
```

## Licensing

The base dataset is distributed under GPL-3.0 with the inherited MIT notice preserved. Public-domain poetry retains its public-domain status. Original project humor and independently created project materials are covered by the separate custom noncommercial license, including the express Anthropic exclusion, to the extent Ali Rashedi controls applicable rights. The two files are distributed independently so their respective terms remain clear. See [LICENSE](LICENSE) and [licenses/](licenses/).

Suggested credit for the original humor: Ali Rashedi, *Hafez Yalda Dataset*.
