# Semantic LoRA catalog summary

Built 2026-12-21 by `scripts/build_semantic.py` from `data/loras.jsonl`, the AIOps library snapshot and the ingest plans. Only LoRAs with an explicit loli/shota/underage-type term in their own name, triggers or tags (or a forbidden identity) are excluded. 13 entries are kept but flagged `minor_coded` (canonically minor/school-age characters, age sliders/de-aging, ingest-review safety skips, or a child term in the description): the matcher offers them only for SFW prompts and never stacks them with NSFW/anatomy LoRAs. 827 entries are marked `nsfw`.

| family | entries | on Graydient | own (onemoreepoch) | no trigger | with semantic tags |
|---|---:|---:|---:|---:|---:|
| H3 | 519 | 486 | 0 | 240 | 507 |
| Wan | 1067 | 1024 | 0 | 464 | 958 |
| LTX2 | 59 | 44 | 0 | 26 | 51 |
| **total** | 1645 | 1554 | 0 | 730 | 1516 |

Entries per semantic category: subject/character 382, concept/intent 1102, clothing/outfit 58, expression 69, object/prop 165, pose/action/camera 431, style/medium 633, anatomy 620, video motion 406.

Excluded while building: KB excluded (explicit minor term / forbidden identity / not a LoRA) 2.

Fields: slug, family, base_model, name, triggers (empty = no trigger; registered on Graydient by slug), weight (+source), source_url, creator (onemoreepoch = Andrew's own), ingest_date, availability{graydient,hf,raid}, role, semantic{category:[tags]}.
