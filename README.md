# Pong Siu · Selected projects

I study computer science with a focus on artificial intelligence in Hong Kong. I like building tools that let people check an answer for themselves. In one project, that means rotating an axis to see how much information a projection keeps. In another, it means replaying a forecast against a much simpler rule.

| Project | What you can inspect | Tools |
| --- | --- | --- |
| [Matrix Lab](#matrix-lab) | A worked example of principal component analysis in Cantonese | JavaScript, SVG, Python, Playwright |
| [Digital Garage](#digital-garage) | A car model that opens into an illustrated parts catalogue | React, TypeScript, Three.js, FastAPI, SQLite |
| [TheraLingua](#theralingua) | A Cantonese pronunciation practice app that handles missing AI services | Flask, Azure Speech, Gemini |
| [HSBC direction study](#hsbc-direction-study) | A comparison of four neural classifiers and two simple baselines | Python, PyTorch, pandas, NumPy |
| [Quant Terminal](#quant-terminal) | A historical simulator for strategies that share a cash balance | Python, DuckDB, JavaScript |

## Matrix Lab

I built a Cantonese linear algebra workbook that runs offline in a single HTML file. A learner can move a slider, watch a projection change and step through the algebra alongside the diagram.

![Matrix Lab at 45 degrees, showing four projected points and 80 percent of the variance retained](images/matrix-pca.png)

**Try the calculation.** The four points are (−2, −2), (−1, 1), (1, −1) and (2, 2). Project them onto the 45° axis and the two middle points land on top of each other. The projected variance is 4 out of 5. Rotate the axis to −45° and only 1 out of 5 remains. The same data can look very different depending on the direction you choose.

The main implementation challenge was keeping each formula in sync with its picture as the learner moved between steps. The lesson uses SVG coordinates for geometry and updates the numerical readout when the angle changes. A Playwright script exercises the controls, checks answer feedback and looks for text collisions at different screen widths.

## Digital Garage

I built a Cantonese workshop for exploring a classic car and keeping a record of inspections. The demo catalogue covers 18 systems and 106 component positions. A user can move from the assembled car to a single component, open its history and record what they found.

![Digital Garage showing a demo car and the searchable system catalogue](images/garage.png)

**How does a click on a rendered image find a part?** The home view uses a Blender render. An interactive Three.js scene sits behind it. The two views need the same camera settings so a click lands on the part the user can see. The viewer groups meshes by selectable part, uses raycasting to identify the selection and switches to the live model when the camera moves.

![The water pump separated into eight labelled components with a matching parts list](images/water-pump.png)

The local FastAPI service stores inspection history in SQLite. The diagnostic rules preserve uncertainty when an observation is missing. Tests cover stale measurements, the effect of a repair on earlier evidence and the distinction between a suggested fault and a verified repair.

## TheraLingua

This Cantonese practice app lets a learner record a word, review pronunciation feedback and track progress over time. A therapist can review a linked learner’s history and comment on practice sessions.

One engineering problem was making the app usable on a fresh installation. The Flask app can start with no cloud credentials. When speech scoring is unavailable, it explains which features are disabled so learners can still browse the exercises. The service layer handles audio and pronunciation assessment separately from the routes that display practice history.

[Speech processing and assessment code](https://github.com/PongSiu/Cantonese_speech_ai/blob/main/services.py) · [Flask routes](https://github.com/PongSiu/Cantonese_speech_ai/blob/main/app.py)

## HSBC direction study

I tested whether 20 trading days of HSBC prices and volume could predict a higher adjusted close the following day. I changed two things independently: the length of the convolution filter and the addition of Hang Seng Index data. Each version used the same held-out dates.

| Method | Correct predictions out of 202 | Accuracy |
| --- | ---: | ---: |
| Repeat the training majority | 86 | 42.57% |
| Repeat the previous direction | **106** | **52.48%** |
| HSBC only, short filter | 93 | 46.04% |
| Add a wider filter | 99 | 49.01% |
| Add market context | 97 | 48.02% |
| Combine both changes | 101 | 50.00% |

The combined model gained eight correct predictions over the basic network. Repeating the previous direction still won by five. I would keep that simple rule as the benchmark for the next experiment.

**How I checked the result.** The split used target dates, with 2015–2023 for training, 2024 for validation and 2025 for testing. I fitted scaling statistics on distinct training days. The verification script changes later prices and checks that earlier training inputs stay identical. Gaps excluded 44 of 246 possible test dates, including all of January and February, so the table describes the 202 eligible dates.

## Quant Terminal

I built a desktop research tool to replay historical trades and compare strategy settings. Two simulated strategies can each have enough cash to take a trade in isolation and still compete for the same funds when run together.

The simulator merges events in UTC order and checks available margin and position limits at each entry. It calculates drawdown from the combined account history. In a two-strategy example with three stop distances per strategy, a grid search produces nine combinations. Selecting a row lets the user replay the trades behind that score.

Tests check that each strategy’s contribution adds up to the account result, that a saved choice reproduces the same run, and that an interrupted search can resume from its checkpoint.
