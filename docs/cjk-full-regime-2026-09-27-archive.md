# CJK full regime 2026-09-27: fasit og arkiv

Opprettet 2026-11-21T13:22:23+00:00. Dette er en etterprøvbar, delvis evaluering av Ollama-kjøringen. `data/cjk-full-regime-2026-09-27.jsonl` bevarer hvert køresultat sammen med fasitkoblingen og byteeksakte originalverdier for request payload og respons.

## Proveniens og fasit

- Kilde: AmazonScience MASSIVE, utgave 1.1, offisiell distribusjon fra [Amazon S3](https://amazon-massive-nlu-dataset.s3.amazonaws.com/amazon-massive-dataset-1.1.tar.gz). Lisens: CC BY 4.0; kreditering: Jack G. M. FitzGerald mfl., «MASSIVE: A 1M-example multilingual natural language understanding dataset with 51 typologically-diverse languages», ACL 2023. [Amazon Science om datasettet og lisensen](https://www.amazon.science/blog/amazon-releases-51-language-dataset-for-language-understanding).
- Hugging Face-kort/loader ble kontrollert ved commit `ff6bd8e4b27c3543e4f8fe2108f32bb95a6f8740`: [AmazonScience/massive](https://huggingface.co/datasets/AmazonScience/massive/tree/ff6bd8e4b27c3543e4f8fe2108f32bb95a6f8740). Den offisielle 1.1-tarballen ble lastet fra S3 og kontrollert lokalt før bruk.
- Tarball SHA-256: `4cba5faa11c71437928e17cb1b9b3d8b8e727e7ea363a3a9a8045e19c0491577` (40251390 byte). Uttrukket `1.1/data/zh-CN.jsonl`: SHA-256 `992bf0bef3d678f08c27e514739bc851163e8f40f530bfb4d5970a2c24408ace` (11818747 byte; 16521 rader).
- Fasit per regimejobb er MASSIVE-raden der ID-en i idempotensnøkkelen matcher datasettraden. For alle 1367 regimerader bekreftet jeg `locale=zh-CN`, `partition=test`, at datasetts `utt` forekommer eksakt i køens user-payload, og at hver source-ID er unik. Dermed er dette direkte lokalisert MASSIVE-testdata, ikke en antatt CLINC-kobling eller oversatt fasit.
- Køjobb 1368 var en smoke-kjøring uten MASSIVE-indeks. Request-payloaden er byteidentisk med primærjobb 1369, og predikert label er den samme. Måletidsmetadata gjør responsblobene ulike. Smoke-raden er bevart, knyttet til samme fasitrad, men utelatt fra skåringen.

## Resultat

- Primærsett: **1367 / 2974** eksempler i zh-CN-testsettet (45.97%); **45 av 60** fasitklasser er representert. Utvalgsregelen som ga denne delmengden er ikke dokumentert. Tallene må derfor ikke omtales som full testsett-score eller som et tilfeldig, representativt utvalg.
- Modelltagg: `qwen2.5-coder:7b`. Den opprinnelige modellen som ble returnert i hver Ollama-respons er bevart; ingen uforanderlig modellfil-digest er knyttet til denne historiske kjøringen.
- Eksakt label-accuracy: **1105/1367 = 80.8339%** (262 feil).
- Macro-F1 over de 60 offisielle MASSIVE-intentene: **0.5022** (intenter uten gull-eksempler teller som F1=0). Macro-F1 begrenset til 45 observerte gullklasser: **0.6696**. Weighted-F1 over samme 60-klassetaksonomi: **0.8323**.
- De lagrede `_quality.requires_review`-feltene er køens egen heuristikk og er ikke brukt som fasit eller evalueringssignal.

## Klasseoversikt

| Intent | Fasiteksempler | Riktig | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|
| `alarm_query` | 34 | 33 | 0.733 | 0.971 | 0.835 |
| `alarm_remove` | 21 | 21 | 0.875 | 1.000 | 0.933 |
| `alarm_set` | 37 | 33 | 0.868 | 0.892 | 0.880 |
| `audio_volume_down` | 11 | 11 | 0.647 | 1.000 | 0.786 |
| `audio_volume_mute` | 32 | 24 | 0.960 | 0.750 | 0.842 |
| `audio_volume_other` | 6 | 5 | 0.714 | 0.833 | 0.769 |
| `audio_volume_up` | 13 | 9 | 0.818 | 0.692 | 0.750 |
| `calendar_query` | 50 | 31 | 0.816 | 0.620 | 0.705 |
| `calendar_remove` | 25 | 20 | 0.909 | 0.800 | 0.851 |
| `calendar_set` | 105 | 72 | 0.960 | 0.686 | 0.800 |
| `cooking_query` | 0 | 0 | 0.000 | 0.000 | 0.000 |
| `cooking_recipe` | 1 | 0 | 0.000 | 0.000 | 0.000 |
| `datetime_convert` | 15 | 12 | 0.857 | 0.800 | 0.828 |
| `datetime_query` | 85 | 84 | 0.792 | 0.988 | 0.880 |
| `email_addcontact` | 0 | 0 | 0.000 | 0.000 | 0.000 |
| `email_query` | 1 | 0 | 0.000 | 0.000 | 0.000 |
| `email_querycontact` | 0 | 0 | 0.000 | 0.000 | 0.000 |
| `email_sendemail` | 0 | 0 | 0.000 | 0.000 | 0.000 |
| `general_greet` | 1 | 1 | 0.036 | 1.000 | 0.069 |
| `general_joke` | 19 | 18 | 0.667 | 0.947 | 0.783 |
| `general_quirky` | 104 | 59 | 0.634 | 0.567 | 0.599 |
| `iot_cleaning` | 26 | 24 | 1.000 | 0.923 | 0.960 |
| `iot_coffee` | 34 | 31 | 1.000 | 0.912 | 0.954 |
| `iot_hue_lightchange` | 36 | 31 | 0.939 | 0.861 | 0.899 |
| `iot_hue_lightdim` | 21 | 20 | 0.870 | 0.952 | 0.909 |
| `iot_hue_lightoff` | 43 | 37 | 1.000 | 0.860 | 0.925 |
| `iot_hue_lighton` | 3 | 2 | 0.400 | 0.667 | 0.500 |
| `iot_hue_lightup` | 27 | 17 | 1.000 | 0.630 | 0.773 |
| `iot_wemo_off` | 18 | 15 | 0.789 | 0.833 | 0.811 |
| `iot_wemo_on` | 9 | 8 | 1.000 | 0.889 | 0.941 |
| `lists_createoradd` | 0 | 0 | 0.000 | 0.000 | 0.000 |
| `lists_query` | 0 | 0 | 0.000 | 0.000 | 0.000 |
| `lists_remove` | 0 | 0 | 0.000 | 0.000 | 0.000 |
| `music_dislikeness` | 4 | 4 | 0.800 | 1.000 | 0.889 |
| `music_likeness` | 36 | 18 | 1.000 | 0.500 | 0.667 |
| `music_query` | 34 | 28 | 0.609 | 0.824 | 0.700 |
| `music_settings` | 6 | 4 | 0.400 | 0.667 | 0.500 |
| `news_query` | 118 | 103 | 0.963 | 0.873 | 0.916 |
| `play_audiobook` | 1 | 0 | 0.000 | 0.000 | 0.000 |
| `play_game` | 1 | 1 | 1.000 | 1.000 | 1.000 |
| `play_music` | 167 | 143 | 0.966 | 0.856 | 0.908 |
| `play_podcasts` | 0 | 0 | 0.000 | 0.000 | 0.000 |
| `play_radio` | 0 | 0 | 0.000 | 0.000 | 0.000 |
| `qa_currency` | 0 | 0 | 0.000 | 0.000 | 0.000 |
| `qa_definition` | 0 | 0 | 0.000 | 0.000 | 0.000 |
| `qa_factoid` | 1 | 1 | 0.077 | 1.000 | 0.143 |
| `qa_maths` | 0 | 0 | 0.000 | 0.000 | 0.000 |
| `qa_stock` | 1 | 1 | 0.250 | 1.000 | 0.400 |
| `recommendation_events` | 2 | 1 | 0.250 | 0.500 | 0.333 |
| `recommendation_locations` | 1 | 1 | 0.333 | 1.000 | 0.500 |
| `recommendation_movies` | 1 | 1 | 0.167 | 1.000 | 0.286 |
| `social_post` | 0 | 0 | 0.000 | 0.000 | 0.000 |
| `social_query` | 2 | 2 | 0.182 | 1.000 | 0.308 |
| `takeaway_order` | 22 | 19 | 0.760 | 0.864 | 0.809 |
| `takeaway_query` | 35 | 25 | 0.926 | 0.714 | 0.806 |
| `transport_query` | 1 | 1 | 0.500 | 1.000 | 0.667 |
| `transport_taxi` | 0 | 0 | 0.000 | 0.000 | 0.000 |
| `transport_ticket` | 1 | 1 | 0.250 | 1.000 | 0.400 |
| `transport_traffic` | 0 | 0 | 0.000 | 0.000 | 0.000 |
| `weather_query` | 156 | 133 | 1.000 | 0.853 | 0.920 |

## Største forvekslinger

| Fasit | Prediksjon | Antall |
|---|---|---:|
| `play_music` | `music_query` | 11 |
| `general_quirky` | `general_greet` | 10 |
| `calendar_set` | `alarm_query` | 8 |
| `calendar_query` | `datetime_query` | 6 |
| `calendar_set` | `general_quirky` | 6 |
| `takeaway_query` | `takeaway_order` | 6 |
| `general_quirky` | `datetime_query` | 5 |
| `general_quirky` | `qa_factoid` | 5 |
| `weather_query` | `general_joke` | 5 |
| `weather_query` | `general_quirky` | 5 |
| `calendar_set` | `alarm_set` | 4 |
| `iot_hue_lightoff` | `iot_wemo_off` | 4 |
| `music_likeness` | `music_query` | 4 |
| `play_music` | `music_settings` | 4 |
| `audio_volume_mute` | `general_quirky` | 3 |
| `calendar_set` | `datetime_query` | 3 |
| `calendar_set` | `general_greet` | 3 |
| `datetime_convert` | `datetime_query` | 3 |
| `general_quirky` | `social_query` | 3 |
| `iot_hue_lightup` | `iot_hue_lighton` | 3 |

## Arkivformat og integritetsbevis

JSONL har 1368 rader: 1367 skårede primærrader og 1 smoke-duplikat. Hver rad bevarer kø-ID/tid, source row ID, utledet radindeks fra idempotensnøkkelen, locale/split/fasit, prediksjon, SHA-256 av idempotensnøkkel, byteeksakt request-payload og Ollama-respons som tekst, samt SHA-256 av hver originalverdi. Arkivet kopierer ikke hele MASSIVE-korpuset.

- Arkiv SHA-256: `7b8db63e61d2dc880058584eb097fd692d86b5f1274a4f846e33c915cc0269ac` (4105817 byte).
- Køkilde lest skrivebeskyttet: `/Users/anders/.config/lauvasdata/ollama-koordinator.sqlite3`; kriterium `jobs.id BETWEEN 1368 AND 2735`, `consumer=cjk-full-regime-20260927`; 1 368 rader.
- Alle scoretall er beregnet fra `source.gold_intent` mot `prediction.intent`; smoke-duplikatet er ekskludert.
- Datasetts originaltekst finnes i arkivet under CC BY 4.0 med attribusjonen over. Dette arkivet dokumenterer ikke behandlingsgrunnlag eller ekstern publisering av interne køpayloads; hold det i repoets interne tilgangsflate.
