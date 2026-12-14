[English](README.md) · **Español**

<!-- Encabezado: qué es y para quién, en una frase. -->
<div align="center">

<img src="img/cafetoncio.png" width="360" alt="Cafetoncio, la mascota de RoyaScan">

# RoyaScan ☕

**App Android para que los caficultores detecten la roya con una foto de una hoja, con una IA que corre en el celular y funciona sin internet.**

[📦 Descargar la app (Android)](../../releases)

Desarrollado por **Luis Lázaro Machado** · Universidad Peruana de Ciencias Aplicadas (UPC)

</div>

<!-- Resumen: la lectura de 30 segundos. -->
- **Problema:** la roya del café (*Hemileia vastatrix*) causa grandes pérdidas. Los agricultores familiares, en zonas como Villa Rica (Perú), suelen notarla tarde, y en el campo casi nunca hay señal.
- **Solución:** tomar una foto de una hoja y obtener el diagnóstico, el área afectada y un nivel de severidad, en el mismo celular.
- **Mi rol:** lo hice solo: datos, modelo, app móvil, servidor, panel web y diseño.

## Lo más destacado

<!-- Destacados: lo más fuerte, cada cosa visible en las capturas, los diagramas o la app. -->
- 📴 **IA en el dispositivo:** 0,7–1,4 s por foto en el celular, sin internet. Los diagnósticos se suben solos cuando vuelve la señal.
- 📏 **Más que un sí o no:** porcentaje de hoja afectada (con un rango), nivel de severidad de 0 a 4, si la hoja se puede recuperar, mapa de calor y cuadros sobre la roya.
- 🎯 **Probado con datos externos** (otro país, otra cámara): F1 de 94,1 % en roya y 95,3 % de especificidad.
- 🗣️ **Pensado para personas con poca alfabetización digital:** semáforo, íconos, resultados leídos en voz alta y una mascota que guía y conversa.
- 🗺️ **Un producto completo:** app móvil, servidor en la nube y panel web con mapa de focos de roya.

## Capturas

| Inicio | Resultado | Recomendaciones |
|:---:|:---:|:---:|
| <img src="img/06_inicio.png" width="230" alt="Pantalla de inicio"> | <img src="img/10_resultado.png" width="230" alt="Resultado con roya y nivel de severidad"> | <img src="img/13_recomendaciones.png" width="230" alt="Recomendaciones"> |
| **Otras enfermedades** | **Historial** | **Cómo tomar la foto** |
| <img src="img/10b_ojo_de_gallo.png" width="230" alt="Hoja sin roya, con otra enfermedad"> | <img src="img/14_historial.png" width="230" alt="Historial de hojas revisadas"> | <img src="img/07_guia.png" width="230" alt="Guía para la foto"> |
| **Tutorial** | **Guía de campo** | |
| <img src="img/05_tutorial.png" width="230" alt="Tutorial con la mascota"> | <img src="img/15_guia_campo.png" width="230" alt="Cómo tomar la foto en el campo"> | |

## Cómo encajan las partes

<!-- Diagrama: dónde entra cada tecnología principal. -->
```mermaid
flowchart LR
    subgraph Training["Entrenamiento"]
        PT["Python + PyTorch"] --> EX["ONNX → LiteRT"]
    end
    subgraph Phone["Celular Android del agricultor (funciona sin internet)"]
        APP["App Flutter"] --> AI["Modelo LiteRT<br/>MobileNetV4 + U-Net"]
        APP --> DB[("SQLite + fotos")]
    end
    subgraph Cloud["Supabase"]
        PG[("PostgreSQL + PostGIS")]
        ST["Storage (fotos)"]
        FN["Edge Function (Deno)"]
    end
    WEB["Panel Next.js<br/>Leaflet + OpenStreetMap"]

    EX --> AI
    DB -- "sincroniza con señal" --> PG
    DB -- "sincroniza con señal" --> ST
    APP -- "chat (necesita internet)" --> FN --> GEM["Gemini"]
    WEB --> PG
```

## Tecnologías

| Tecnología | Dónde se usa | Para qué |
|---|---|---|
| Python, PyTorch (CUDA) | Entrenamiento | Entrenar y comparar los modelos |
| MobileNetV4 + U-Net | El modelo | Segmentar hoja, roya y otros daños, píxel por píxel |
| ONNX → LiteRT (TensorFlow Lite) | Conversión y celular | Correr el modelo sin internet |
| Flutter / Dart | App móvil | Pantallas, cámara, GPS, texto a voz y dictado |
| SQLite | Celular | Historial y cola de sincronización |
| Supabase (PostgreSQL, PostGIS, RLS, Storage, Auth) | Nube | Diagnósticos, fotos, ubicaciones y control de acceso |
| Edge Functions (Deno) + Gemini | Nube | Chat con la mascota, con la clave guardada en el servidor |
| Next.js, React, Tailwind | Panel web | Ingreso del administrador, filtros y fichas |
| Leaflet + OpenStreetMap, Recharts | Panel web | Mapa de focos y gráficos |

## Más detalle

<details>
<summary><b>Cómo funciona el diagnóstico, y por qué</b></summary>

Una foto de 640×640 pasa por una sola red con tres salidas:

1. El **codificador MobileNetV4** (preentrenado) lee la hoja.
2. El **decodificador U-Net** marca cada píxel como hoja, roya u otra cosa. De esas máscaras salen el porcentaje, el nivel, el mapa de calor y los cuadros.
3. **Dos cabezas** dan la probabilidad de roya y de otras enfermedades (minador, phoma, ojo de gallo).

**Por qué este diseño**

- **Segmentación y no solo clasificación:** el agricultor necesita saber cuánta hoja está afectada, y eso se mide en píxeles.
- **Un codificador liviano:** el modelo debe correr en celulares baratos sin internet.- **En el celular y no en un servidor:** en el campo casi nunca hay señal.

<img src="img/modelo.png" width="100%" alt="Diagrama del modelo">

</details>

<details>
<summary><b>Resultados</b></summary>

| Métrica | Meta | Resultado |
|---|---|---|
| F1 de detección de roya (fotos de otro país y otra cámara) | ≥ 70 % | **94,1 %** |
| Especificidad (hojas sanas bien identificadas) | ≥ 75 % | **95,3 %** |
| Error al medir el % de hoja afectada | — | **0,36 puntos** |
| Nivel de severidad exacto | — | **92 %** de las hojas |
| Tiempo por foto en el celular, sin internet | < 2 s | **0,7–1,4 s** |

Hojas reales de Saposoa (San Martín, Perú), no vistas en el entrenamiento. En tres se detecta roya. La segunda se informa como no concluyente (roya 60 %) en vez de forzar una respuesta.

<img src="img/ejemplos_saposoa.png" width="100%" alt="Cuatro hojas reales con su diagnóstico">

</details>

<details>
<summary><b>Arquitectura offline-first y servidor</b></summary>

Un monolito modular en capas: presentación, servicios de aplicación, reglas del dominio, datos e infraestructura.

- El diagnóstico, la foto y la ubicación se guardan primero en el celular y se suben cuando hay señal.
- La seguridad por fila (RLS) controla el acceso a la base de datos, y solo el administrador inicia sesión. El agricultor no necesita hacerlo, porque la app tiene que funcionar sin internet.
- La clave de Gemini se queda en una Edge Function, nunca dentro de la app, y el chat cambia de modelo automáticamente.

<img src="img/capas.png" width="100%" alt="Arquitectura en capas">

<img src="img/despliegue.png" width="100%" alt="Diagrama de despliegue">

</details>

<details>
<summary><b>Habilidades demostradas en este proyecto</b></summary>

- **IA / visión por computadora:** segmentación semántica, aprendizaje por transferencia, supervisión mixta, calibración de probabilidades, evaluación con datos externos
- **IA en el dispositivo (edge AI):** inferencia local, conversión de modelos (ONNX, LiteRT), verificación de paridad
- **Datos:** preparación de datasets, separación de entrenamiento y prueba sin fotos repetidas
- **Móvil:** Flutter, Dart, SQLite, sincronización offline-first, cámara, GPS, voz
- **Backend:** Supabase, PostgreSQL, PostGIS, funciones serverless, API REST
- **Seguridad:** seguridad por fila (RLS), autenticación, secretos en el servidor
- **Frontend:** Next.js, React, Tailwind, mapas, gráficos, exportación a Excel
- **Integración:** integración de LLM (Gemini), OpenStreetMap
- **Producto:** experiencia de usuario para personas con poca alfabetización digital, documentación técnica de decisiones

</details>

<details>
<summary><b>Lo que hice</b></summary>

- Diseñé el producto completo, desde el problema del agricultor hasta la app funcionando.
- Preparé cuatro datasets públicos, sin fotos repetidas entre entrenamiento y prueba.
- Entrené y comparé tres modelos, y elegí uno con criterios medibles.
- Convertí el modelo para correr sin internet en celulares baratos, con paridad verificada al 100 %.
- Desarrollé la app, el servidor y el panel web con mapa de focos de roya.
- Documenté cada decisión técnica: opciones elegidas y descartadas, y por qué.

</details>

<details>
<summary><b>Pruebas</b></summary>

- Evaluación con datos externos.
- Estudio de robustez del resultado según la calidad de la foto.
- Pruebas unitarias, de integración y de interfaz.

</details>

<details>
<summary><b>Límites</b></summary>

- Las recomendaciones son preliminares y no reemplazan a un agrónomo.
- Una hoja por foto, con luz de día y bien enfocada.
- Algunas hojas salen como no concluyentes.
- El diagnóstico funciona sin internet; el chat sí lo necesita.
- La app es para Android.

</details>

## Pruébala y revisa el código

<!-- Cómo ejecutarlo: el código es privado, así que aquí va lo que puede hacer un visitante. -->
📦 Descarga la app para Android en [Releases](../../releases).

🔒 El código fuente es privado. Si eres reclutador o docente y quieres revisarlo, escríbeme y te doy acceso.
