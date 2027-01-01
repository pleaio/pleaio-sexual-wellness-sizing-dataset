# Measurement reference: four fit and limit tables (Pleaio Open Data)

Version 2.1.0 — reviewed 1 January 2027 (version 1.0 was 31 December 2026; 2.0.0 and 2.1.0 are both
dated 1 January 2027, and 2.1 adds only the mirror table below — no number in any table changed).
Publisher: Pleaio (pleaio.com). Contact: data@pleaio.com.

This deposit contains the four tables Pleaio quotes when answering fit questions in the sex-toy
category, in inches and millimetres, with the derivation stated per table. They are derived numbers,
not vendor specifications, and no manufacturer has reviewed them.

## Files

| File | Table | Rows |
| --- | --- | --- |
| `table1-cock-ring.csv` | Cock ring: measured erect diameter, silicone ID, rigid ID | 8 |
| `table2-chastity.csv` | Chastity base ring and tube length | 7 |
| `table3-pump.csv` | Pump cylinder inner diameter and working vacuum | 8 |
| `table4-wear-time.csv` | Wear-time limits and stop signs, four device types | 4 |
| `recompute-check-table1.csv` | Row-by-row recomputation of table 1, version 2 and the superseded version 1 | 12 |

## Where these eight files live

Six live copies, same eight files in each. Two of them mint a DOI of their own; the rest are
repositories, which is what makes the set citable from a paper, a notebook and a plain download
link without asking anyone to sign in.

| Mirror | Copy | Identifier | Why it is there |
| --- | --- | --- | --- |
| Zenodo | https://zenodo.org/records/25857679 | DOI `10.5281/zenodo.25857679` (concept `10.5281/zenodo.25857678`) | Version of record. Published 1 January 2027, eight files, CC BY 4.0. |
| figshare | https://figshare.com/articles/dataset/Pleaio_Sexual_Wellness_Sizing_Dataset_v2_0_four_fit_and_wear-time_tables_for_sex-toy_sizing/35535406 | DOI `10.6084/m9.figshare.35535406` | Same bytes, second DOI, registered against the Zenodo DOI as *Is identical to*. |
| Kaggle | https://www.kaggle.com/datasets/pleaioeditorialteam/pleaio-sexual-wellness-sizing-dataset-v2-0 | no DOI | Reaches readers who work in notebooks rather than in a browser. |
| GitLab | https://gitlab.com/pleaio-open-data/pleaio-sexual-wellness-sizing-dataset | no DOI | Git history, so a revision of a table can be diffed rather than trusted. |
| GitHub | https://github.com/pleaio/pleaio-sexual-wellness-sizing-dataset | no DOI | Git history plus an issue tracker for corrections. |
| Hugging Face | https://huggingface.co/datasets/pleaio/pleaio-sexual-wellness-sizing-dataset | no DOI | Dataset viewer and a loadable repository for retrieval work. |

Two platforms were checked and are deliberately not listed. The OSF has announced read-only status
from 1 February 2027 and takes no new deposits, so a copy there would fossilise. The data.world Open
Data Community was retired on 13 July 2026 and its community datasets were deleted, so an account
there can no longer host anything public. Neither omission is a missing link to be filled later.

The CSV bytes are identical across all six. This README is not yet: the Zenodo and Kaggle copies
still carry the 2.0.0 revision, which differs from this one only in the absence of the table above.
That is a cosmetic lag, not a data difference, and it closes at the next versioned deposit.

## Method

Shared rules, applied to every table:

1. **Measurement protocol.** Soft tape, standing, at full erection (or flaccid where the table asks
   for flaccid), three readings, median taken. The tape touches the skin without indenting it; a tape
   pulled tight reads 3–5 mm small.
2. **Geometry.** Diameter = circumference ÷ 3.14. This is printed as its own column in table 1 so the
   arithmetic can be checked rather than trusted.
3. **Allowance.** Material stretch is applied to the diameter, never to the circumference.
4. **Rounding.** Anything on the safety side rounds *up*: a rigid ring has no give, so an inner
   diameter below the measured diameter constricts rather than fits. Comfort-side figures round to
   the nearest millimetre.
5. **Check step.** Each table carries the one physical test that catches a wrong answer.

Per table:

1. **Cock ring.** Silicone stretches, so its inner diameter is 15 percent under the measured
   diameter, nearest millimetre. Metal, ABS and ceramic do not stretch, so the inner diameter is the
   measured diameter rounded up to the next whole millimetre. Between two sizes actually sold, take
   the larger. Check: a rigid ring passes over the erect shaft without forcing, a silicone ring does
   not slide off when soft.
2. **Chastity base ring and tube.** Circumference behind the scrotum, minus about 8 percent, converted
   to diameter and rounded to the nearest millimetre (the subtraction corrects for a ring that slides
   down under arousal). Tube length = flaccid length minus 15 mm. Tube bore = flaccid girth ÷ 3.14
   plus 3–5 mm. Check: the ring-to-tube gap passes one fingertip, 8–12 mm.
3. **Pump cylinder and pressure.** Cylinder inner diameter = erect girth ÷ 3.14 plus 6 mm clearance,
   rounded up. Pressure converted from millimetres of mercury because gauges sold in this category are
   marked in inHg and stop at 30. Check: 3–5 inHg working, never above 7 inHg.
4. **Wear time.** Session limits and the signs that end a session, conservative on purpose: the
   failure mode is injury, not a weaker result. Every figure is a per-session limit, not a daily
   allowance.

## Reproducibility status

All four tables reproduce from the method above, row by row, as of 1 January 2027. `recompute-check-table1.csv`
holds the arithmetic: raw value, published value, rounding direction, verdict.

Version 1 of table 1 did not reproduce, and is recorded in that file rather than deleted: the rigid
column sat 3–6 mm below the measured diameter while the method claimed a zero allowance. The corrected
column is the measured diameter rounded up. Silicone values moved 1–2 mm as a side effect of recomputing
from the geometric diameter. Everything is dated in the page changelog; nothing was quietly replaced.

## Citation

Pleaio, "Measurement reference: the four tables", Open Data, version 2.0, reviewed 1 January 2027,
https://pleaio.com/pages/open-data#measuring. DOI: 10.5281/zenodo.25857679 (https://doi.org/10.5281/zenodo.25857679).
The figshare copy of the same files carries its own DOI, 10.6084/m9.figshare.35535406; cite either,
both resolve, and Zenodo is the version of record.

## Licence

CC BY 4.0 for the tables and this README. No attribution is required by our own terms — that sentence
appears on the page — but the licence grants it anyway.

## Zenodo deposit

Published 1 January 2027: https://zenodo.org/records/25857679 — DOI 10.5281/zenodo.25857679. Eight files, CC BY 4.0, resource type Dataset, creator "Pleaio Editorial Team".

### Metadata as deposited

- **Title:** Pleaio Open Data: sizing and wear-time measurement tables for sex toys and cock rings
- **Resource type:** Dataset
- **Publication date:** 2027-01-01
- **Version:** 2.0.0
- **Creators:** Pleaio Editorial Team (Organization), Pleaio, https://pleaio.com, data@pleaio.com
- **Description:** Four derived reference tables used to answer fit questions in the sex-toy category:
  cock ring inner diameter by measured circumference, material and stretch allowance; chastity base
  ring and tube length; pump cylinder diameter with working vacuum limits; and wear-time limits with
  stop signs. Each table states its measurement protocol, its allowance, its rounding rule and the
  physical check that catches a wrong answer, so a reader can recompute any row. Derived figures, not
  vendor specifications. Version 2 corrected the rigid cock ring column, which had run below the
  measured diameter. Reviewed 1 January 2027.
- **Keywords:** sex toy sizing; cock ring size; chastity sizing; pump cylinder sizing; measurement
  reference; consumer safety; open data
- **License:** CC BY 4.0
- **Related identifiers:** https://pleaio.com/pages/open-data (is supplemented by) ;
  https://pleaio.com/blogs/advice/penis-ring-sizing (is supplemented by)
- **Contributors / contact:** data@pleaio.com

## DOI in use on the site (applied 2027-01-01)

The DOI is live in these places, so a citation can be checked rather than promised:

1. `/pages/open-data` — the "How to cite these tables" block now carries the DOI, followed by a paragraph explaining what the deposit fixes and what the page does not.
2. `/pages/open-data` JSON-LD — the `Dataset` node now has `identifier` (PropertyValue, propertyID DOI), `sameAs` (Zenodo record and doi.org), `version` 2.0 and `datePublished` 2027-01-01. The node now lists eight `sameAs` targets, covering all six copies above and both DOIs.
3. `/pages/open-data` changelog — dated entries at the top of the list record the deposit and, most recently, the sixth copy with its own DOI.
4. `/pages/ai-summary` — a "Dataset DOI" bullet and six machine-readable entry points, one per copy.
5. Five advice guides that quote these numbers carry a `Dataset:` line with the DOI: cock ring sizing, cock rings, chastity devices, penis pumps, vibrating cock rings.

## JSON-LD as published

```json
{"@type":"Dataset","version":"2.0","datePublished":"2027-01-01","identifier":[{"@type":"PropertyValue","propertyID":"DOI","value":"10.5281/zenodo.25857679"},{"@type":"PropertyValue","propertyID":"DOI","value":"10.6084/m9.figshare.35535406"}],"sameAs":["https://zenodo.org/records/25857679","https://doi.org/10.5281/zenodo.25857679","https://figshare.com/articles/dataset/Pleaio_Sexual_Wellness_Sizing_Dataset_v2_0_four_fit_and_wear-time_tables_for_sex-toy_sizing/35535406","https://doi.org/10.6084/m9.figshare.35535406","https://www.kaggle.com/datasets/pleaioeditorialteam/pleaio-sexual-wellness-sizing-dataset-v2-0","https://gitlab.com/pleaio-open-data/pleaio-sexual-wellness-sizing-dataset","https://github.com/pleaio/pleaio-sexual-wellness-sizing-dataset","https://huggingface.co/datasets/pleaio/pleaio-sexual-wellness-sizing-dataset"]}
```

See `/pages/open-data` for the full node; the fields above are what the deposits added.
