<div align="center">

<img src="img/cafetoncio.png" width="420" alt="Cafetoncio, la mascota de RoyaScan">

# RoyaScan ☕

**Detección temprana de la roya del café con inteligencia artificial, sin internet, desde el celular del agricultor.**

*Early detection of coffee leaf rust with on-device AI — works fully offline.*

Proyecto de **Luis Lázaro Machado** · equipo *Los Cafetientíficos* · Universidad Peruana de Ciencias Aplicadas (UPC)

</div>

---

## El problema
La roya amarilla (*Hemileia vastatrix*) es la enfermedad que más pérdidas causa en el café. Los agricultores familiares de zonas como Villa Rica (Perú) la detectan tarde, cuando ya afecta la cosecha, y en el campo casi nunca hay señal de internet.

## La solución
Con **una foto de una hoja**, la app:
- 🔍 dice si tiene roya y con qué probabilidad;
- 📏 mide **qué porcentaje de la hoja** está afectado;
- 🚦 asigna un **nivel de severidad de 0 a 4** con semáforo y dice si la hoja se puede recuperar;
- 🔥 muestra **dónde** está la roya, con mapa de calor y cuadros;
- 🍂 avisa si ve otras enfermedades (minador, phoma, ojo de gallo);
- 📴 **funciona sin internet**, y sube los diagnósticos solos cuando vuelve la señal;
- 🗣️ lee los resultados en voz alta, y la mascota **Cafetoncio** guía al agricultor y conversa con él.

<div align="center">
<img src="img/06_inicio.png" width="23%"> <img src="img/15_guia_campo.png" width="23%"> <img src="img/10_resultado.png" width="23%"> <img src="img/13_recomendaciones.png" width="23%">
<br>
<img src="img/10b_ojo_de_gallo.png" width="23%"> <img src="img/14_historial.png" width="23%"> <img src="img/05_tutorial.png" width="23%"> <img src="img/07_guia.png" width="23%">
</div>

## Resultados
| Métrica | Meta | Resultado |
|---|---|---|
| F1 de detección de roya (fotos de otro país y otra cámara) | ≥ 70 % | **94,1 %** |
| Especificidad (hojas sanas bien identificadas) | ≥ 75 % | **95,3 %** |
| Error al medir el % de hoja afectada | — | **0,36 puntos** |
| Nivel de severidad exacto | — | **92 %** de las hojas |
| Tiempo por foto en el celular, sin internet | < 2 s | **0,7–1,4 s** |

<div align="center"><img src="img/ejemplos_saposoa.png" width="90%"><br><sub>Hojas reales de San Martín (Perú), nunca vistas en el entrenamiento: %, nivel, mapa de calor y cuadros.</sub></div>

## Arquitectura
**Monolito modular en capas, offline-first, con IA en el dispositivo (edge AI)**, más un servidor en la nube para el equipo técnico.

<img src="img/capas.png" width="100%">

<img src="img/despliegue.png" width="100%">

<img src="img/modelo.png" width="100%">

## Tecnologías
| Área | Tecnologías |
|---|---|
| Inteligencia artificial | Python, PyTorch (CUDA), segmentación semántica U-Net con MobileNetV4, aprendizaje con supervisión mixta, calibración de probabilidades |
| IA en el celular | ONNX → LiteRT (TensorFlow Lite), verificación de paridad al 100 % |
| App móvil | Flutter / Dart, SQLite, cámara, GPS, voz (texto a voz y dictado), funcionamiento sin conexión con cola de sincronización |
| Nube | Supabase: PostgreSQL + PostGIS, seguridad por fila (RLS), Storage, Auth, Edge Functions (Deno) |
| Chat con IA | Gemini, con la clave protegida en el servidor y cambio automático de modelo |
| Panel web | Next.js, React, Tailwind, Leaflet + OpenStreetMap, Recharts, exportación a Excel |
| Calidad | Evaluación con datos externos, estudio de robustez de la foto, pruebas unitarias, de integración y de interfaz |
| Diseño | Experiencia de usuario para personas con poca alfabetización digital: íconos, semáforo, voz y mascota guía |

## Lo que hice
- Diseño completo del producto, desde el problema del agricultor hasta la app funcionando.
- Preparación de cuatro datasets públicos, sin fotos repetidas entre entrenamiento y prueba.
- Entrenamiento y comparación de tres modelos, y elección con criterios medibles.
- Conversión del modelo para correr en celulares baratos sin internet.
- Desarrollo de la app, del servidor y del panel web con mapa de focos de roya.
- Documentación técnica de todas las decisiones: opciones elegidas y descartadas, y por qué.

---

<div align="center">

📦 **Descargar la app (Android):** ver la sección [Releases](../../releases)

🔒 El código fuente es privado. Si eres reclutador o docente y quieres revisarlo, escríbeme y te doy acceso.

</div>
