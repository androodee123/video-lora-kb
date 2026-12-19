# Semantic LoRA catalog summary

Built 2026-12-19 by `scripts/build_semantic.py` from `data/loras.jsonl`, the AIOps library snapshot and the ingest plans. Only LoRAs with an explicit loli/shota/underage-type term in their own name, triggers or tags (or a forbidden identity) are excluded. 13 entries are kept but flagged `minor_coded` (canonically minor/school-age characters, age sliders/de-aging, ingest-review safety skips, or a child term in the description): the matcher offers them only for SFW prompts and never stacks them with NSFW/anatomy LoRAs. 820 entries are marked `nsfw`.

| family | entries | on Graydient | own (onemoreepoch) | no trigger | with semantic tags |
|---|---:|---:|---:|---:|---:|
| H3 | 515 | 482 | 0 | 240 | 503 |
| Wan | 1064 | 1021 | 0 | 464 | 955 |
| LTX2 | 58 | 43 | 0 | 25 | 50 |
| **total** | 1637 | 1546 | 0 | 729 | 1508 |

Entries per semantic category: subject/character 380, concept/intent 1096, clothing/outfit 58, expression 69, object/prop 161, pose/action/camera 427, style/medium 632, anatomy 618, video motion 404.

Excluded while building: KB excluded (explicit minor term / forbidden identity / not a LoRA) 2.

Fields: slug, family, base_model, name, triggers (empty = no trigger; registered on Graydient by slug), weight (+source), source_url, creator (onemoreepoch = Andrew's own), ingest_date, availability{graydient,hf,raid}, role, semantic{category:[tags]}.
