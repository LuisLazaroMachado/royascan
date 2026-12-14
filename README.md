**English** · [Español](README.es.md)

<!-- Header: what it is and for whom, in one sentence. -->
<div align="center">

<img src="img/cafetoncio.png" width="360" alt="Cafetoncio, the RoyaScan mascot">

# RoyaScan ☕

**An Android app that lets coffee farmers detect leaf rust from one photo of a leaf, with AI that runs on the phone and works without internet.**

[📦 Download the app (Android)](../../releases)

Built by **Luis Lázaro Machado** · Universidad Peruana de Ciencias Aplicadas (UPC)

</div>

<!-- Summary: the 30-second read. -->
- **Problem:** coffee leaf rust (*Hemileia vastatrix*) causes heavy losses. Family farmers, in places such as Villa Rica (Peru), often notice it too late, and there is rarely a signal in the field.
- **Solution:** take a photo of a leaf and get the diagnosis, the affected area and a severity level, on the phone itself.
- **My role:** I built it alone: datasets, model, mobile app, backend, web dashboard and design.

## Highlights

<!-- Highlights: the strongest things, each one visible in the screenshots, diagrams or app. -->
- 📴 **On-device AI:** 0.7–1.4 s per photo on the phone, offline. Diagnoses upload by themselves when the signal returns.
- 📏 **More than yes or no:** percentage of the leaf affected (with a range), severity level 0–4, whether the leaf can recover, heat map and boxes over the rust.
- 🎯 **Tested on external data** (another country, another camera): 94.1% F1 for rust, 95.3% specificity.
- 🗣️ **Made for low digital literacy:** traffic-light colors, icons, results read aloud and a mascot that guides and chats.
- 🗺️ **A full product:** mobile app, cloud backend and a web dashboard with a map of rust outbreaks.

## Screenshots

<!-- The app interface is shown in Spanish, the language of its users. -->
| Home | Result | Recommendations |
|:---:|:---:|:---:|
| <img src="img/06_inicio.png" width="230" alt="Home screen"> | <img src="img/10_resultado.png" width="230" alt="Rust result with severity level"> | <img src="img/13_recomendaciones.png" width="230" alt="Recommendations"> |
| **Other diseases** | **History** | **How to take the photo** |
| <img src="img/10b_ojo_de_gallo.png" width="230" alt="Leaf without rust, with another disease"> | <img src="img/14_historial.png" width="230" alt="History of analyzed leaves"> | <img src="img/07_guia.png" width="230" alt="Photo guide"> |
| **Tutorial** | **Field guide** | |
| <img src="img/05_tutorial.png" width="230" alt="Tutorial with the mascot"> | <img src="img/15_guia_campo.png" width="230" alt="How to take the photo in the field"> | |

## How the parts fit together

<!-- Diagram: where each main technology comes into play. -->
```mermaid
flowchart LR
    subgraph Training["Training"]
        PT["Python + PyTorch"] --> EX["ONNX → LiteRT"]
    end
    subgraph Phone["Farmer's Android phone (works offline)"]
        APP["Flutter app"] --> AI["LiteRT model<br/>MobileNetV4 + U-Net"]
        APP --> DB[("SQLite + photos")]
    end
    subgraph Cloud["Supabase"]
        PG[("PostgreSQL + PostGIS")]
        ST["Storage (photos)"]
        FN["Edge Function (Deno)"]
    end
    WEB["Next.js dashboard<br/>Leaflet + OpenStreetMap"]

    EX --> AI
    DB -- "sync when online" --> PG
    DB -- "sync when online" --> ST
    APP -- "chat (needs internet)" --> FN --> GEM["Gemini"]
    WEB --> PG
```

## Technologies

| Technology | Where it is used | What for |
|---|---|---|
| Python, PyTorch (CUDA) | Training | Train and compare the models |
| MobileNetV4 + U-Net | The model | Segment leaf, rust and other damage, pixel by pixel |
| ONNX → LiteRT (TensorFlow Lite) | Conversion and phone | Run the model offline |
| Flutter / Dart | Mobile app | Screens, camera, GPS, text-to-speech and dictation |
| SQLite | Phone | History and sync queue |
| Supabase (PostgreSQL, PostGIS, RLS, Storage, Auth) | Cloud | Diagnoses, photos, locations and access control |
| Edge Functions (Deno) + Gemini | Cloud | Chat with the mascot, with the API key kept on the server |
| Next.js, React, Tailwind | Web dashboard | Admin login, filters and leaf records |
| Leaflet + OpenStreetMap, Recharts | Web dashboard | Outbreak map and charts |

## More detail

<details>
<summary><b>How the diagnosis works, and why</b></summary>

One 640×640 photo goes through a single network with three outputs:

1. **MobileNetV4 encoder** (pretrained) reads the leaf.
2. **U-Net decoder** labels each pixel as leaf, rust or other. From these masks come the percentage, the level, the heat map and the boxes.
3. **Two heads** give the probability of rust and of other diseases (leaf miner, phoma, American leaf spot).

**Why this design**

- **Segmentation instead of only classification:** the farmer needs to know how much of the leaf is affected, and that needs pixels.
- **A light encoder:** the model must run on inexpensive phones without internet.- **On the phone instead of on a server:** there is rarely a signal in the field.

Diagram with Spanish labels: [img/modelo.png](img/modelo.png)

</details>

<details>
<summary><b>Results</b></summary>

| Metric | Target | Result |
|---|---|---|
| F1 for rust detection (photos from another country and camera) | ≥ 70% | **94.1%** |
| Specificity (healthy leaves correctly identified) | ≥ 75% | **95.3%** |
| Error when measuring the % of leaf affected | — | **0.36 points** |
| Exact severity level | — | **92%** of leaves |
| Time per photo on the phone, offline | < 2 s | **0.7–1.4 s** |

Real leaves from Saposoa (San Martín, Peru), not seen in training. Three are detected as rust. The second is reported as inconclusive (rust 60%) instead of forcing an answer.

<img src="img/ejemplos_saposoa.png" width="100%" alt="Four real leaves with their diagnosis">

</details>

<details>
<summary><b>Offline-first architecture and backend</b></summary>

A layered modular monolith: presentation, application services, domain rules, data and infrastructure.

- The diagnosis, its photo and its location are stored on the phone first, then uploaded when there is a signal.
- Row Level Security controls access in the database, and only the administrator signs in. Farmers do not need to, because the app has to work offline.
- The Gemini key stays in an Edge Function, never inside the app, and the chat switches model automatically.

Diagrams with Spanish labels: [layers](img/capas.png) · [deployment](img/despliegue.png)

</details>

<details>
<summary><b>Skills shown in this project</b></summary>

- **AI / computer vision:** semantic segmentation, transfer learning, mixed supervision, probability calibration, model evaluation on external data
- **Edge AI:** on-device inference, model conversion (ONNX, LiteRT), parity verification
- **Data:** dataset preparation, train/test split without repeated photos
- **Mobile:** Flutter, Dart, SQLite, offline-first sync, camera, GPS, voice
- **Backend:** Supabase, PostgreSQL, PostGIS, serverless functions, REST API
- **Security:** Row Level Security, authentication, server-side secrets
- **Frontend:** Next.js, React, Tailwind, maps, charts, Excel export
- **Integration:** LLM integration (Gemini), OpenStreetMap
- **Product:** user experience for people with low digital literacy, technical documentation of decisions

</details>

<details>
<summary><b>What I did</b></summary>

- Designed the whole product, from the farmer's problem to the working app.
- Prepared four public datasets, with no photos repeated between training and test.
- Trained and compared three models, and chose one with measurable criteria.
- Converted the model to run offline on inexpensive phones, with 100% parity verified.
- Built the app, the server and the web dashboard with a map of rust outbreaks.
- Documented every technical decision: options chosen, options rejected, and why.

</details>

<details>
<summary><b>Testing</b></summary>

- Evaluation on external data.
- A study of how robust the result is to the quality of the photo.
- Unit, integration and interface tests.

</details>

<details>
<summary><b>Limits</b></summary>

- The recommendations are preliminary and do not replace an agronomist.
- One leaf per photo, in daylight and in focus.
- Some leaves come out inconclusive.
- Diagnosis works offline; the chat needs internet.
- The app is for Android.

</details>

## Try it and see the code

<!-- How to run: the code is private, so this says what a visitor can do. -->
📦 Download the Android app from [Releases](../../releases).

🔒 The source code is private. If you are a recruiter or a teacher and want to review it, write to me and I will give you access.
