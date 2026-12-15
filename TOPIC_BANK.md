# Topic Bank

We add one entry after every lab using the template from the Laboratory Module. Scores are team averages from 1 to 5. **Interest** is how much we want to spend a thesis term on the idea. **Feasibility** covers data access, compute, skills, and time (5 = easy).

## Shortlist

| Idea | Paradigm | Interest | Feasibility | Status |
| --- | --- | --- | --- | --- |
| 1. Bigkas: phoneme-based text-to-speech front end for Filipino | NLP, speech | 3 | 4 | Candidate |
| 2. Bantay-Sunog: fire risk map and hotspot watch for Calamba City | Geospatial data engineering | 4 | 3 | Candidate |
| 3. Hintay: campus queue wait-time estimator and demand forecaster | Classical machine learning, queueing | 3 | 4 | Candidate |
| 4. Pocket Almanac: offline poisonous plant checker for hikers | Deep learning, edge AI | 4 | 4 | Candidate |

---

## Lab 03: Deep learning and computer vision

---

### 1. Bigkas: a phoneme-based text-to-speech front end for Filipino

- **Idea:** A web tool that turns plain Filipino or Taglish text into phonemes, fixes the stress and glottal stop of common look-alike words, and plays the result with an open-source speech engine.
- **Problem it addresses:** Everyday Filipino is written without stress and glottal-stop marks, so words with the same spelling can sound different. For example, *puno* is *punò* ("tree") or *punô* ("full"), and *baka* is *bakâ* ("maybe") or *báka* ("cow"). A speech engine has to guess. In a small test in the TDR paper (129 clips, one Tagalog-capable TTS model), listeners heard the wrong version in 35.66% of clips when the text had no marks, and in 12.40% when marks were restored. Users also cannot see what the engine will say, cannot correct it, and lose their corrections the next time. Bigkas puts a visible, editable phoneme step between the text and the voice.
- **Closest existing work:** The TDR dataset ([De Leon et al., 2026](https://doi.org/10.48550/arxiv.2610.17597)) gives 40 labeled Tagalog look-alike words and the pronunciation error numbers above. Marqueses et al. ([2026](https://doi.org/10.48550/arxiv.2609.09974)) work on Filipino grapheme-to-phoneme conversion and show that stress depends on sentence context. Both are research results, not a tool people can edit and reuse.
- **Data needed:** The TDR dataset from Hugging Face, a 200-word pronunciation list we write and check ourselves, and 10 to 15 volunteer listeners.
- **Compute needed:** Laptop (eSpeak NG, scikit-learn). Colab only for the optional MMS Tagalog voice.
- **Biggest risk:** The voice engine may ignore or badly play the phonemes we give it. We test about 20 sentences before building anything else, and we judge only whether the look-alike word is said correctly, not how natural the voice sounds.
- **Team interest:** 3/5 · **Feasibility:** 4/5

**Who it is for**

- **Primary:** Teachers and content preparers who make audio from plain Filipino text (lessons, reading material). They need to check and fix pronunciation before sharing the audio.
- **Secondary:** Students and screen-reader users who listen to Filipino text, and Filipino learners who want to see the phonemes and hear them.
- We have not confirmed the need yet. We plan to talk to 3 to 5 people from these groups first, and their answers decide which group is primary.

**How it works**

```
plain text
  -> normalizer
  -> tokenizer + language check
  -> homograph resolver (40 look-alike words)
  -> G2P (rules + lookups)  <- exceptions lexicon, user dictionary
  -> phoneme string
  -> TTS adapter (eSpeak NG, optional MMS-TTS)
  -> WAV audio
```

1. **Normalizer.** Turns numbers, peso amounts, and abbreviations into words.
2. **Tokenizer and language check.** Splits the text into words and flags English words so they are not forced through Filipino rules.
3. **Homograph resolver.** For each of the 40 TDR words, a small classifier (TF-IDF with logistic regression, one per word) picks the variant from the sentence. In TDR, this kind of model got 0.800 macro F1, against 0.558 for always picking the most common variant.
4. **G2P (grapheme to phoneme).** Filipino spelling is close to its pronunciation, so rules cover most words (ng, mga, glottal stop, digraphs). A default stress rule and an exceptions lexicon handle the rest, and the user's own dictionary overrides everything.
5. **TTS adapter.** Sends the phonemes to eSpeak NG, which accepts phonemes inside `[[ ]]`. The adapter hides which engine is used, so we can compare against MMS-TTS, which takes characters and not phonemes.

Each module (`normalize`, `resolve_homographs`, `to_phonemes`, `synthesize`) has its own tests. The API has three parts: `POST /phonemize` returns each word with its phonemes, where they came from (rule, lexicon, or user), and the chosen variant with a confidence value. `POST /synthesize` returns a WAV file. `GET` and `PUT /lexicon` read and change the user dictionary.

**Stack:** Python 3.12, FastAPI, scikit-learn, eSpeak NG, optional MMS-TTS Tagalog through Hugging Face Transformers, SQLite for the user dictionary, and one plain HTML and JavaScript page for the UI.

**Suggested split:** (a) G2P rules and lexicon, (b) homograph classifier and evaluation, (c) API and TTS adapter, (d) UI, tests, and the listening study.

**Key features**

- Paste text (up to about 1,000 characters) or upload a `.txt` file.
- Phoneme view for every word. Look-alike words are highlighted and show the chosen variant with a confidence value.
- Click a word to switch the variant or edit the phonemes, then replay it.
- Audio preview and WAV export.
- Personal pronunciation dictionary (save, import, export).
- REST API for batch use.

**Data sources**

| Input | Use | Notes |
| --- | --- | --- |
| [TDR dataset](https://huggingface.co/datasets/tdr-research-team/tdr-dataset) | Training and testing the look-alike classifier | 48,459 labeled instances of 40 words from 10,065 news articles. The license follows BalitaNLP, so we check it first. |
| Our 200-word list | Testing the G2P rules | We write the phonemes ourselves and check them against a Filipino dictionary (the TDR authors used the UP Diksiyonaryong Filipino) and a native speaker. |
| eSpeak NG | Default voice | Open source, runs on CPU, accepts phonemes in `[[ ]]`. We check its license for how we call it. |
| MMS-TTS Tagalog | Comparison voice | CC BY-NC 4.0, which is fine for coursework. Takes characters, not phonemes. |
| Wiktionary-derived Tagalog entries (optional) | More pronunciation exceptions | Has IPA, CC BY-SA. We check how many words have usable stress before relying on it. |
| Listeners | Listening test | 10 to 15 volunteers. |

**How we will test it**

- **Unit tests:** normalizer, tokenizer, and G2P rules against the 200-word list. We report phoneme error rate.
- **Classifier:** macro F1 on the held-out TDR test split. We aim to match the logistic regression result from TDR and report whatever we get.
- **API tests:** request and response shapes and error cases, run in CI.
- **Regression tests:** every look-alike word and variant in a sentence, run on every commit, so a fix never disappears.
- **Speed:** text to WAV in under 2 seconds for 200 characters on a laptop CPU.
- **Listening test:** homograph pronunciation error rate (HPER) in three conditions: raw text, Bigkas output, and hand-marked gold. TDR reports 35.66%, 12.40%, and 11.54% for the same three kinds of input. We play only the target word or a short phrase and give a forced choice between the variants. TDR's own listeners agreed only moderately (kappa 0.52), partly because they used the sentence meaning instead of the audio.
- **Usability:** three tasks and the SUS questionnaire with 5 to 8 users.

**Other risks**

- The need may not be real for the group we picked. We switch the primary group, not the project.
- The TDR license or access may be a problem. Fallback: build a small labeled set for 10 words ourselves.
- The listening test may be noisy. Forced choice, short clips, more listeners, and we report agreement.

**Pros and cons**

- **Pros:** The strongest research backing of the four and a public labeled dataset, so almost no data collection. Objective metrics (F1, phoneme error rate, HPER). Runs on a laptop CPU with no outside data feeds.
- **Cons:** It depends on one outside voice engine, and on a native speaker and volunteer listeners for checking. It sits close to published work, so our contribution is the usable tool and the engineering, not a new model. It is less of a live system than ideas 2 and 3.

---

### 2. Bantay-Sunog: fire risk map and hotspot watch for Calamba City

- **Idea:** A map tool for Calamba City, Laguna, that gives each 250 m grid cell an explainable fire risk score from buildings, roads, and fire station distance, then adds satellite fire hotspots and weather to show where the risk is highest today.
- **Problem it addresses:** Fire inspectors and barangay disaster officers cannot easily tell which blocks to check first. Closely packed buildings, narrow roads, distance from a fire station, and hot dry weather all raise the risk, but the information sits in separate places. We combine free map, satellite, and weather data into one explainable risk map. It is screening support, not a prediction of any real fire. "Detection" here means showing satellite-detected fire hotspots near the city and flagging high-risk areas. It does not detect fire from camera video.
- **Closest existing work:** Cruz et al. ([2022](https://doi.org/10.5109/5909126)) weight four criteria for Quezon City (population density, distance to main roads, distance to fire stations, and density of hazardous material facilities) using AHP weights from fire professionals, but they map station service areas, not risk per block. Noori et al. ([2023](https://doi.org/10.3390/fire6030107)) build a GIS fire vulnerability map with expert-weighted criteria and check it against fire incident data in Ardabil, Iran. We borrow both ideas for Calamba City.
- **Data needed:** OpenStreetMap for buildings, roads, and fire stations, with Google Open Buildings as a fill-in. NASA FIRMS hotspots and Open-Meteo weather for the "today" layer. A fire incident list for Calamba City from the BFP through an eFOI request, to check the map.
- **Compute needed:** Laptop. No GPU and no hardware.
- **Biggest risk:** There is no ground truth. Fire risk is not labeled anywhere, so we cannot prove the map is right. We use a transparent weighted score, compare it with expert rankings and any incident list we get, and call the result screening support.
- **Team interest:** 4/5 · **Feasibility:** 3/5
- **Area:** Laguna is a province, so we start small with Calamba City only. Once that works, we extend the same pipeline to two or three more cities in Laguna. Only the city boundary and the local data requests change.

**Who it is for**

- **Primary:** The BFP fire station and the city DRRMO in Calamba, and barangay DRRM committees. They need a ranked list of areas to inspect or visit first, with reasons.
- **Secondary:** Barangay officials and residents, who need a simple map for awareness campaigns.
- We try to talk with one fire station or barangay hall. If we cannot reach anyone, we use the criteria in published studies as our expert source, such as the four criteria in Cruz et al. (2022).

**How the score works**

There is no model training in this idea. Each cell gets a score from a weighted sum, and a few steps get us there:

1. Get building, road, and fire station data for the city from OpenStreetMap. Fill gaps in building data with Open Buildings footprints.
2. Clean it: fix coordinate systems, remove duplicates between the two sources, and drop broken shapes.
3. Split the city into 250 m cells and calculate the features for each cell.
4. Scale each feature to a 0 to 1 range, multiply by its weight, and add them up. For example, a crowded cell with small roads and a far fire station scores high. Weights start from the published studies and officials can change them.
5. For the "today" layer, multiply the score by a factor from recent weather and fresh hotspots nearby.
6. Serve the result through an API and show it on a map.

Features per cell:

- Building count and footprint coverage per hectare, and how tightly the buildings cluster.
- Road access: road length per area and the share of small roads such as service roads and paths. This is a stand-in for road width, which OSM rarely records.
- Distance or drive time to the nearest fire station.
- Fuel stations and other hazard sites.
- Hydrants, if OSM has them. They are likely sparse, so we test before using them.
- Count of FIRMS hotspots near the cell over past years.

```
Weekly batch:  OSM + Open Buildings -> clean -> 250 m grid -> features -> static risk score -> GeoPackage
Hourly job:    FIRMS (last 48 h) + Open-Meteo -> "today" multiplier -> SQLite cache
API (FastAPI): /cells (GeoJSON: score + reasons)   /cells/{id}   /hotspots   /export.csv   /weights
Web (Leaflet): heat layer, ranked list, explain panel, weight sliders, data quality panel
```

One limit to state clearly: FIRMS hotspots come from satellites at about 375 m resolution with a few passes a day, so they mostly show grass, brush, and open burning, not most house fires. The static map is the part that speaks to building fires.

**Stack:** Python (GeoPandas, Shapely, OSMnx or direct Overpass queries), GeoPackage or PostGIS, a SQLite cache for live feeds, FastAPI, and a Leaflet map on a plain JavaScript page.

**Suggested split:** (a) data pipeline, (b) scoring and validation, (c) API and live feeds, (d) map UI and tests.

**Key features**

- Map with a risk heat layer on 250 m grid cells.
- Ranked list of the top cells, with a "why this cell" panel showing how much each factor added.
- Weight sliders with literature-based defaults, so officials can see how the ranking changes.
- "Today" layer: NASA FIRMS hotspots from the last 48 hours plus a weather factor from temperature, humidity, and wind. It shows "last updated" and keeps working from cached data if a feed is down.
- CSV export of the inspection list.
- Data quality panel that marks cells where building data is thin.

**Data sources**

| Source | Use | How to get it | License and limits |
| --- | --- | --- | --- |
| OpenStreetMap | Buildings, roads, fire stations, hydrants, fuel stations | Overpass API for the Calamba City boundary, or a Geofabrik Philippines extract | ODbL, credit OpenStreetMap. We check building coverage for the city first. We do not hammer the public tile servers. |
| [Google Open Buildings](https://sites.research.google/open-buildings/) v3 | Building footprints where OSM is thin | Download tiles from the Open Buildings site or use Earth Engine | Covers the Philippines. CC BY 4.0 or ODbL. Footprint, area, and confidence only, with no building type. |
| [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov/api/area/csv) | Fire hotspots now and over past years | Free MAP_KEY by email. Area API: `/api/area/csv/{MAP_KEY}/{SOURCE}/{west,south,east,north}/{days}`. Per-country yearly archive CSVs need no key. | Limit of 5,000 requests per 10 minutes. Each hotspot has a type, so we can drop industrial and volcano points. |
| [Open-Meteo](https://open-meteo.com/en/terms) | Forecast and historical weather | Plain HTTP GET, no key | Free under 10,000 calls a day for non-commercial use, CC BY 4.0, link back required. |
| BFP incident data | Checking the map | eFOI request on [foi.gov.ph](https://foi.gov.ph/agencies/bfp) for Calamba City, 2019 to 2025: date, barangay or location, cause, structure type | BFP has published per-barangay data for other cities (for example Dasmariñas and Marikina) and has also denied some requests. We file early and plan for either result. If we only get barangay totals, we check at barangay level. |
| Experts | Checking the map | Ask 1 to 2 inspectors or barangay officers to rank 10 to 15 cells | Short interview, notes only. |

**How we will test it**

- **Unit tests:** grid and feature code on a tiny hand-checked area (density, road share, distance to station).
- **Data checks:** coordinate system, missing values, building coverage per cell, and duplicates between OSM and Open Buildings.
- **Rerun check:** the same inputs give the same scores.
- **Expert ranking:** Spearman correlation between our ranking and the experts' ranking of 10 to 15 cells.
- **Incident check:** the share of known incident locations that fall in our top 20% of cells, compared with a random 20% and with a buildings-only baseline. Done at barangay level if that is all the data we get.
- **Weight sensitivity:** how much the top 10 changes when each weight moves by 20%.
- **API and live feeds:** response shapes, cache fallback when FIRMS or Open-Meteo is down, and rate-limit handling.
- **Usability:** time to find the top 5 inspection targets and the SUS score with 3 to 5 users. The map and API should respond in about 2 seconds for Calamba City.

**Other risks**

- OSM building coverage may be patchy. We run a coverage check first, fill gaps with Open Buildings, and show a data quality panel. If coverage is still poor in some barangays, we limit the map to the barangays with good data.
- BFP data may be denied or too coarse. We fall back to barangay totals, published statistics, and the expert ranking.
- FIRMS misses most house fires. We say so in the app and the report.
- The output could look like it names risky homes. We use grid cells only, name no private property, and show a clear disclaimer.

**Pros and cons**

- **Pros:** A live map people understand in seconds. Real public value and a good fit with the local context (BFP, DRRMO, barangays). All core data is free and public, with fallbacks if one source fails. Good data engineering and geospatial work: pipeline, grid, API, caching.
- **Cons:** The hardest to validate, since there is no true label and our claim is weaker than in idea 1. It depends on outside data and feeds (OSM coverage, the FIRMS key, the BFP reply). It is easy to overclaim "detection" or "prediction", so the wording needs care. Many parts to wire together.

---

### 3. Hintay: a campus queue wait-time estimator and demand forecaster

- **Idea:** A campus queue tool where staff log when each person joins, starts, and finishes, students see an estimated wait before they go to the registrar or cashier, and staff see an hourly demand forecast.
- **Problem it addresses:** Students line up at the registrar, cashier, or clinic without knowing how long they will wait, and offices cannot see their own demand pattern to plan staff. Hintay records when each person joins, starts service, and finishes, shows students an estimated wait before they go, and shows staff an hourly demand forecast.
- **Closest existing work:** Ibrahim and Whitt ([2009](https://doi.org/10.1287/msom.1080.0223)) compare two ways of estimating a waiting customer's delay: the standard estimate from queue length, and estimates from the delays recent customers actually had. We use both as our baselines. Their setting is call centers, not school offices.
- **Data needed:** Queue logs we collect ourselves at 1 to 2 campus offices (join, start, and finish times, with no names or student numbers), written permission from the office heads, the registrar's academic calendar, and a simulator calibrated on the real counts.
- **Compute needed:** Laptop only.
- **Biggest risk:** Too little real data and too few busy days, so a learned model may not beat the simple estimate. We report that honestly if it happens. We also need an office head to agree in writing before we collect anything. If none does, we switch to another idea instead of building on simulated data alone.
- **Team interest:** 3/5 · **Feasibility:** 4/5

**Who it is for**

- **Students:** A wait estimate they can check from their phone.
- **Office staff (registrar, cashier, clinic):** A one-tap logger and a live view of the queue.
- **Office heads and admin:** Peak-hour charts and a data export for planning.

**How it works**

```
Staff tablet (web) --taps--> FastAPI --> SQLite: events(ticket_id, office_id, t_join, t_start, t_end, counters_open)
                               |
                               +-- estimator service: E0, E1, E2 --> /wait?office=
                               +-- hourly counts job -> forecast  --> /forecast
Student page (polls /wait)      Staff dashboard (Chart.js)
SimPy simulator <-- calibrated on real logs --> synthetic histories and load tests
```

1. **Logger.** Staff tap Join, Start service, and Done for each person and set the number of open counters. The server stamps the time. Duplicate taps are ignored, and tickets with no finish are closed automatically after a set time.
2. **Wait estimators.**
   - **E0, queue-length baseline:** people ahead times the recent mean service time, divided by the open counters.
   - **E1, delay-history estimate:** the wait of the last person who started service.
   - **E2, gradient boosting:** uses queue length, open counters, hour, weekday, an academic calendar flag (enrollment week, payment deadline), recent mean service time, and the last start-of-service delay.
3. **Forecast.** Seasonal naive (same hour, same weekday) against a plain average, scored on hourly arrival counts.
4. **Pages.** The student page refreshes about every 15 seconds and shows a range ("about 12 minutes, usually 8 to 18"). The staff dashboard shows queue length, average service time, an hourly chart, and tomorrow's forecast. Both can export CSV.
5. **Simulator.** A SimPy model calibrated on the measured arrival and service rates. We use it for load tests and what-if staffing, and we label it as simulated everywhere. We do not train the main model on it.

**Stack:** Python, FastAPI, SQLite (PostgreSQL if needed), plain HTML and JavaScript with Chart.js, scikit-learn or LightGBM, SimPy, pytest, and Locust for load tests.

**Suggested split:** (a) logger and data model, (b) estimators and forecast, (c) API, dashboard, and student page, (d) simulator, load tests, and data collection.

**Key features**

- Staff logger with three taps per person and the number of open counters. Works in a tablet browser.
- Live wait estimate page for students, with a range and not a single number.
- Staff dashboard with queue length, average service time, an hourly chart, and tomorrow's forecast.
- Data handling for duplicate taps and unfinished tickets.
- CSV export.

**Data sources**

| Input | Use | Notes |
| --- | --- | --- |
| Our own queue logs | Evaluation and training | 1 to 2 offices over several service days. We aim for about 300 completed visits in total. If an office is quiet, we sample more days or more service windows. |
| Written permission | Required | A letter to the office head before we collect anything. |
| Privacy | Required | No names or student numbers. Ticket number and timestamps only. We follow the Data Privacy Act (RA 10173). |
| Academic calendar | Calendar feature | From the registrar's published schedule. |
| SimPy simulator | Load tests and what-if staffing | Calibrated on the measured rates. Labeled simulated everywhere. |

**How we will test it**

- **Estimator tests:** small queue examples where we know the right wait by hand.
- **Simulator check:** the simulated mean wait should be close to the textbook value for a simple queue (M/M/c).
- **API tests:** request and response shapes, duplicate taps, a ticket with no finish, and clocks that disagree.
- **Load test:** about 200 students polling every 15 seconds, with the 95th percentile response under 500 ms.
- **Accuracy:** mean absolute error in minutes and the share of estimates within 5 minutes, for E0, E1, and E2. We train on earlier days and test on later days.
- **Forecast:** hourly arrival error for seasonal naive against the plain average.
- **Usability and privacy:** 5 students and 2 staff, the SUS score, whether staff keep tapping, and a privacy checklist (no names or IDs stored, data kept only as long as needed).

**Other risks**

- Staff may forget to tap. We use a one-tap design, an auto-close rule, and a short staff briefing.
- Peak season (for example enrollment) may fall outside the days we collect. We use the simulator only for what-if tests, label it clearly, and do not claim peak-period accuracy from real data.

**Pros and cons**

- **Pros:** Simple to set up and the most software engineering depth of the four: real-time design, data model, simulator, load and failure tests. Local, easy to pilot at our own campus, and useful to a real office. Smallest compute and no outside data feeds. A negative result (the simple estimate wins) is still a valid finding.
- **Cons:** Real data is thin and self-collected, so conclusions are limited. Lowest novelty. It depends on an office saying yes and on staff cooperation. Machine learning adds little over the baseline, so the project has to lean on engineering quality.

---

### 4. Pocket Almanac: an offline poisonous plant checker for hikers

- **Idea:** An offline phone app where hikers photograph a plant and get a clear "toxic" or "not sure" warning from a small on-device model trained on a short list of Philippine toxic plants and their look-alikes.
- **Problem it addresses:** Hikers photograph plants they do not know and have no easy way to tell whether one is toxic, often with no signal on the trail. General plant ID apps are not reliable enough for this. In one study of a popular app on photos of toxic plants, it got the genus right 82% of the time and the species right 64%, and it was unreliable for 48 genera, including *Datura* and *Melia* (Mahonski et al., 2022). Both are on the Philippine toxic plant lists we plan to use (talampunay and paraiso). A Queensland poison centre study of real exposure cases found the best of six apps was right in 74% of cases (McNeill et al., 2024). Seek by iNaturalist already identifies plants on the phone without internet, so offline use alone is not new. What we add is a poison-first answer, a Philippine species list, and plain "not sure" wording. It never tells anyone a plant is safe.
- **Closest existing work:** [Seek by iNaturalist](https://forum.inaturalist.org/t/real-time-computer-vision-predictions-in-seek-by-inaturalist-2-0/1855) is the closest tool: it runs its vision model on the phone and works without internet. Otter et al. ([2021](https://doi.org/10.1007/s13181-020-00803-6)) is the closest study. They tested three popular apps on 17 common toxic plants, and the best app identified 10 of the 17 species correctly every time.
- **Data needed:** About 150 to 300 iNaturalist photos for each of 25 to 40 species, a toxicity table we write from Philippine sources and have a botanist check, and 100 or more test photos we take on real trails.
- **Compute needed:** Colab GPU, the same setup as Lab 03. Our ResNet-18 from the lab is the baseline, and MobileNetV3 is for the phone.
- **Biggest risk:** False comfort: a toxic plant named as harmless, or a plant that is not on our list named with confidence. We rank toxic-plant recall above overall accuracy, add an "other plants" class, test on photos of unlisted plants, and the app never says "safe".
- **Team interest:** 4/5 · **Feasibility:** 4/5
- **Link to Lab 03:** Transfer learning with a few hundred photos per class is what the lab tested (0.855 against 0.564 macro F1). The lab's error analysis also applies: our model seemed to use the sky background, and a plant model could use soil or leaf litter the same way. That is why we test on our own trail photos.

**Who it is for**

- **Primary:** Day hikers and trekkers on nearby trails. They need a fast warning about a plant before they touch or taste it, with no signal.
- **Secondary:** Trail guides, student outdoor groups, and families with children. They get the same warning plus a short page about the plant.
- We have not confirmed the need yet. We plan to talk to 3 to 5 hikers, for example from a campus outdoors group, about what they photograph and what they would trust.

**How it works**

*Why we identify the species and then look up toxicity.* Toxicity is not visible in a photo. A direct "poisonous or not" model would learn visual accidents like leaf color. The species decides toxicity, so the model identifies the species and the app reads toxicity from a table we have checked. To make the model take poison seriously, we weight the toxic classes more in training, use a lower alert threshold for them, and make how often a toxic plant is flagged our main metric.

```
Training (Colab):  iNaturalist metadata -> filter -> download -> clean and split -> train -> calibrate -> export .tflite + labels.json
Packaging:         model + labels + toxicity table (JSON with sources) -> one versioned bundle
On the phone:      camera -> resize -> model -> top 3 + probabilities -> decision rule -> banner + species page -> local collection
```

1. **Dataset pipeline.** Filter the iNaturalist metadata to research-grade photos of our species, download them, remove duplicates, and split by observer so photos from one observation never land in both train and test. Keep a license and attribution record for every photo.
2. **Training.** Transfer learning from an ImageNet-pretrained backbone. ResNet-18 is the baseline from Lab 03. For the phone we compare MobileNetV3 and EfficientNet-Lite0 on accuracy, file size, and speed. Training in TensorFlow/Keras is the simplest path to a `.tflite` file, followed by post-training quantization to shrink it. The runtime is [LiteRT](https://developers.google.com/edge/litert/overview), the new name for TensorFlow Lite, and `.tflite` files still work with it. We have not tested this exact conversion path yet.
3. **Calibration.** We check that the model's confidence matches how often it is right, and we pick thresholds on the validation set, not the test set.
4. **Decision rule on the phone.**
   - **Toxic:** a toxic species is in the top 3 with probability above a low threshold.
   - **Not sure:** the top guess is below the confidence threshold, or it is the "other plants" class.
   - **Not on our toxic list:** anything else. This never means "safe".
5. **App.** We pick one of two options after a quick test on a mid-range phone.
   - **Offline-first web app (PWA).** A service worker stores the app, the model, and the toxicity table on the phone. The model runs in the browser with TensorFlow.js or LiteRT.js. One codebase, no app store.
   - **Native Android (Kotlin or Flutter) with LiteRT.** Better camera access and speed, more setup.

   Collection data stays on the device (IndexedDB or SQLite). There is no server, and photos never leave the phone. GPS can be saved with each photo because it works without internet.

**Suggested split:** (a) data pipeline and dataset, the most data-engineering-heavy part, (b) model training, calibration, and evaluation, (c) the app and offline storage, (d) the toxicity table, safety wording, and testing.

**Key features**

- Take a photo or pick one from the gallery.
- Top 3 guesses with confidence values.
- A result banner with three states: **Toxic** (red), **Not sure** (grey), and **Not on our toxic list** (neutral, with the line "This does not mean it is safe").
- Offline species page: English and Tagalog names, toxic parts, a one-line symptom summary, look-alikes, and a "what to do" line copied from an official source.
- A simple local collection of saved results (a Pokédex-style list).

Possible later additions, in this order: nicer collection features (badges, location, notes), life stage from the photo (flowering, fruiting, seedling), which also matters for safety because some fruits and seeds are the toxic part, and a leaf health indicator. The health indicator goes last. PlantVillage photos are mostly single crop leaves on plain backgrounds (we need to confirm this), so a model trained on them may transfer poorly to trail photos. Estimating exact age from a photo is not realistic, so we do not attempt it.

**Data sources**

| Input | Use | Notes |
| --- | --- | --- |
| [iNaturalist Open Data](https://github.com/inaturalist/inaturalist-open-data) | Training photos | Public S3 bucket `inaturalist-open-data`, no account needed. Monthly metadata CSVs for observations, photos, taxa, and observers. Each photo has its own license (CC0, CC-BY, CC-BY-NC, and others), so we keep an attribution file. iNaturalist's terms forbid commercial AI training, so this is for class use only. We filter to research-grade observations of our species, Philippines first, and add photos of the same species from elsewhere if Philippine counts are too thin. |
| GBIF export of iNaturalist | Backup route | Research-grade observations as one dataset under CC BY-NC. Useful if the S3 metadata is awkward. |
| Species list | Defines the classes | 25 to 40 species. Toxic ones come from Philippine sources such as the DENR-ERDB publication "Useful Plant Species with Toxic Substance" (paraiso, adelfa, baraibai, ligtang, atis, kuasia, tuba, tubang bakod) and the NPMCC lists (tubang bakod, talampunay), as reported in [this Inquirer article](https://newsinfo.inquirer.net/1793458/natl-poison-prevention-week-know-your-toxic-plants-their-uses). We read these through news coverage, so we still need the original publication. Others reported as toxic, like tangan-tangan (castor) and lipang kalabaw (a stinging tree), must be verified. We add 10 to 15 harmless trail plants and look-alikes, plus an "other plants" class, and we check photo counts before settling the list. |
| Toxicity table | What the app says about each species | Written by us from DENR-ERDB, the National Poison Management and Control Center (PGH), and a second source. Each row has the scientific name, local names, toxic parts, a one-line symptom summary, and the source. A botanist or a biology or pharmacy faculty member reviews it. We do not invent first aid: we copy the official "what to do" and verify the poison center contact before showing it. |
| Our own photos | Real-world test set | 100 or more photos on real trails with team phones, in different light and angles. We photograph only. We never touch or taste unknown plants, and we follow each park's rules. |
| PlantVillage | Later addition only | Leaf health labels. Expect limited transfer to wild plants. |

**How we will test it**

- **Data checks:** no photo of the same observation in two splits, split by observer, license and attribution filled in for every photo, and class counts reported.
- **Model:** top-1 and top-3 accuracy, a per-class confusion matrix, and **toxic-class recall** as the main metric (how often a toxic plant is flagged). Also the false alert rate.
- **Calibration:** whether confidence matches how often the model is right.
- **Open-set test:** at least 100 photos of plants that are not on our list. We report how many get a confident wrong name and how many correctly get "Not sure".
- **Real-world test:** our own trail photos with phone cameras, compared with the iNaturalist test numbers. We do error analysis like Lab 03 and check whether the model uses the background (soil, leaf litter, sky) instead of the plant.
- **Decision rule tests:** unit tests on the banner logic, including a tie between a toxic plant and its harmless look-alike, which must alert.
- **On device:** airplane-mode test, time per photo (goal about 1 second), and app and model size.
- **Safety wording audit:** a checklist with no "safe", "edible", or "OK to eat" text anywhere, a visible disclaimer, and a source for every toxicity claim.
- **Usability:** 5 hikers, whether they can explain the three banner states, and the SUS score.

**Other risks**

- The toxicity table could be wrong. We use official Philippine sources, a second source, botanist review, and a visible source for every claim.
- There may be too few Philippine photos per species. We check counts first, add photos of the same species from elsewhere, and cut species that stay thin.
- Training photos (often cultivated or close-up) may differ from trail photos. We test on our own trail photos and report the gap.
- Phone packaging and speed may be a problem. We choose between the web app and native after a quick test, and use a smaller model if needed.
- Dataset license limits. Class use only, an attribution file, and no commercial claims.

**Pros and cons**

- **Pros:** The best fit with Lab 03: transfer learning on small image sets, plus error analysis for background shortcuts. Clear user value and the easiest demo to explain: point, shoot, see a warning. All the training photos are public and labeled, and a test set is easy to build ourselves. Strong software engineering content: offline-first design, model packaging, and a decision rule we can test.
- **Cons:** The highest safety stakes of the four. A wrong answer can mislead someone, so wording and testing take real effort. Unlisted plants are a hard problem, because the model tends to name any plant as one of its classes. Existing apps such as Seek already identify plants offline, so we must be clear about what is new. It needs an expert to check the toxicity table, and packaging for the phone adds work on top of the model.

---

## References

De Leon, I. Y., Fermin, L. R., Africa, Z. A., & Flores, R. I. (2026). *TDR: Tagalog Diacritic Restoration Dataset*. arXiv. https://doi.org/10.48550/arxiv.2610.17597

Marqueses, L. B., Silva, P. G. G., Cabatay, C., Tan, E. A., & Laguna, A. F. (2026). *Towards stress-aware sentence-level Filipino G2P with weakly-supervised ByT5 fine-tuning*. arXiv. https://doi.org/10.48550/arxiv.2609.09974

Cruz, C., Ong, T. R., & Peralta, M. H. (2022). Service area determination of fire stations in an urban setting through a GIS-based multi-criteria analysis: The case of Quezon City, Philippines. In *Proceedings of the International Exchange and Innovation Conference on Engineering & Sciences (IEICES)* (Vol. 8, pp. 412-418). https://doi.org/10.5109/5909126

Noori, S., Mohammadi, A., Ferreira, T. M., Gilandeh, A. G., & Ardabili, S. J. M. (2023). Modelling and mapping urban vulnerability index against potential structural fire-related risks: An integrated GIS-MCDM approach. *Fire, 6*(3), 107. https://doi.org/10.3390/fire6030107

Ibrahim, R., & Whitt, W. (2009). Real-time delay estimation based on delay history. *Manufacturing & Service Operations Management, 11*(3), 397-415. https://doi.org/10.1287/msom.1080.0223

Otter, J., Mayer, S., & Tomaszewski, C. A. (2021). Swipe right: A comparison of accuracy of plant identification apps for toxic plants. *Journal of Medical Toxicology, 17*(1), 42-47. https://doi.org/10.1007/s13181-020-00803-6

Mahonski, S., Furlano, E., & Chiang, W. (2022). Validation of a plant identification application using digital images of toxic plants. *Journal of Medical Toxicology, 18*(2), 159-162. https://doi.org/10.1007/s13181-022-00877-4

McNeill, I., Knoeckel, R., Goggin, A., Wylie, C., & Isoardi, K. (2024). Accuracy of plant identification applications to identify plants in suspected poisoning cases referred to the Queensland Poisons Information Centre. *Toxicology Communications, 8*(1). https://doaj.org/article/4f635fcddb1a4f95a8073f3b2d2f4771

iNaturalist. (n.d.). *Real-time computer vision predictions in Seek by iNaturalist 2.0* [Forum announcement]. https://forum.inaturalist.org/t/real-time-computer-vision-predictions-in-seek-by-inaturalist-2-0/1855