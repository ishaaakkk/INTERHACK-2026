# Customer Twin — Sistema de Inteligencia Comercial Probabilística

Customer Twin es un proyecto desarrollado para el hackathon **Inibsa Smart Demand Signals**. Implementa un motor de gemelos digitales probabilísticos para detectar desviaciones en el comportamiento de compra de clientes por familia de producto y convertirlas en alertas accionables para el equipo comercial.

El repositorio principal organiza el proyecto en un monorepo con un backend Python/ FastAPI, un frontend React + Vite y una capa ETL que convierte el dataset de Inibsa en series temporales procesadas.

## Descripción General

Customer Twin automatiza el análisis de datos comerciales en las siguientes etapas:

- ETL de datos crudos de `Datasets.xlsx` para obtener agregados semanales por cliente y categoría.
- Modelado probabilístico de cada `(cliente, familia de producto)` mediante dos gemelos:
  - `CommodityTwin`: modelo Poisson-Gamma para familias de consumo recurrente.
  - `TechnicalTwin`: modelo de tiempos entre compras (IPT) con ajuste log-normal / Weibull.
- Detección de señales comerciales con narrativa causal y scoring de urgencia.
- Recomendación adaptativa con un **Contextual Multi-Armed Bandit** (Thompson Sampling).
- Dashboard web interactivo con lista priorizada, detalle de señal, gráficos de bandas de confianza y exportación.

## Objetivos y competencias de Programación 2

Este proyecto demuestra la aplicación de conceptos esenciales de ingeniería de software avanzada:

- Programación modular y diseño por capas: ETL, modelos, detector, API, frontend.
- Programación orientada a objetos y abstracción en los gemelos probabilísticos.
- Gestión de datos con `pandas` y estructuras dinámicas de datos en memoria.
- Validación de contrato entre capas con `Pydantic` y esquemas compartidos.
- Arquitectura backend/frontend desacoplada y comunicación REST.
- Manejo de dependencias y entornos con `requirements.txt` y Node.js.
- Diseño de pipelines de datos reproducibles y procesos ETL automatizados.
- Integración de servicios externos opcionales como MongoDB y ElevenLabs para voz.

## Arquitectura y estructura de archivos

El proyecto está organizado para que cada capa tenga su propia responsabilidad. Este es el árbol de directorios relevante:

```
/ (raíz)
├── README.md
├── plan.md
├── customer_twin_specification.md
├── Datasets.xlsx                    # Dataset original de Inibsa (no versionado)
├── customer-twin/
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── README.md
│   ├── requirements.txt
│   ├── run.py
│   ├── api/
│   │   ├── __init__.py
│   │   ├── bandit.py
│   │   ├── db.py
│   │   ├── demo_signals.py
│   │   ├── main.py
│   │   ├── scoring.py
│   │   └── voice.py
│   ├── data/
│   │   ├── audio_cache/
│   │   ├── processed/
│   │   └── raw/
│   ├── etl/
│   │   ├── __init__.py
│   │   ├── mappings.py
│   │   ├── pipeline.py
│   │   ├── territorial.py
│   │   └── validators.py
│   ├── frontend/
│   │   ├── index.html
│   │   ├── package.json
│   │   ├── package-lock.json
│   │   ├── vite.config.js
│   │   └── src/
│   │       ├── App.jsx
│   │       ├── main.jsx
│   │       ├── api/client.js
│   │       ├── api/mockSignals.json
│   │       ├── components/
│   │       │   ├── AlertList.jsx
│   │       │   ├── BanditBars.jsx
│   │       │   ├── ConfidenceChart.jsx
│   │       │   ├── DetailPanel.jsx
│   │       │   ├── ROIBanner.jsx
│   │       │   ├── Sidebar.jsx
│   │       │   ├── TerritorialMap.jsx
│   │       │   └── TopBar.jsx
│   │       ├── styles/globals.css
│   │       └── utils/recommendationActions.js
│   ├── models/
│   │   ├── __init__.py
│   │   ├── narrative.py
│   │   ├── signal_detector.py
│   │   ├── twin_commodity.py
│   │   └── twin_technical.py
│   └── shared/
│       ├── __init__.py
│       └── schemas.py
└── scripts/
    └── deploy_vultr.sh
```

### Principales responsabilidades de cada carpeta

- `customer-twin/etl/`: pipeline de ingestión, limpieza y agregación semanal de datos.
- `customer-twin/models/`: lógica de gemelos digitales, detección de señales y generación de narrativa.
- `customer-twin/api/`: servicio REST con FastAPI, endpoints de señales, feedback, voz y persistencia opcional.
- `customer-twin/frontend/`: dashboard React + Vite para visualizar alertas, recomendaciones y gráficos.
- `customer-twin/shared/schemas.py`: contratos de datos compartidos entre todas las capas.
- `customer-twin/data/raw/`: ubicación esperada del dataset `Datasets.xlsx`.
- `customer-twin/data/processed/`: salidas Parquet generadas por el ETL.

## Tecnologías y herramientas

- Lenguaje principal: Python 3.10+
- Framework backend: FastAPI + Uvicorn
- Data science: pandas, NumPy, SciPy
- Validación: Pydantic
- Frontend: React 18, Vite, Chart.js
- API de voz opcional: ElevenLabs
- Persistencia opcional: MongoDB Atlas
- Contenerización: Docker y `docker-compose`
- Gestión de paquetes: `pip` y `npm`

## Requisitos e instalación

### Dependencias

- Python 3.10 o superior
- Node.js y npm
- Opcional: MongoDB Atlas para estado persistente
- Opcional: clave `ELEVENLABS_API_KEY` para voz

### Instalación local

1. Entrar en la carpeta del proyecto principal:

```bash
cd /home/ishak/Downloads/INTERHACK2026/customer-twin
```

2. Instalar dependencias Python:

```bash
python -m pip install -r requirements.txt
```

3. Instalar dependencias del frontend:

```bash
cd frontend
npm install
cd ..
```

4. Copiar el dataset de Inibsa:

```bash
cp /ruta/a/Datasets.xlsx data/raw/Datasets.xlsx
```

5. Ejecutar el ETL para generar los archivos procesados:

```bash
python -m etl.pipeline
```

6. Ejecutar el backend:

```bash
python -m uvicorn api.main:app --reload --port 8000
```

7. Ejecutar el frontend en otra terminal:

```bash
cd frontend
npm run dev
```

8. Abrir el dashboard:

```text
http://127.0.0.1:5173
```

### Alternativa de arranque completo

Si el entorno local ya está preparado, puede iniciarse con el script único:

```bash
cd customer-twin
python run.py
```

### Variables de entorno recomendadas

Crear un archivo `.env` en `customer-twin/` con las siguientes variables opcionales:

- `MONGO_DB_LINK` — URI de MongoDB Atlas
- `MONGO_DB_NAME` — `InibsaProject` por defecto
- `ELEVENLABS_API_KEY` — API key para generar voz
- `ELEVENLABS_VOICE_ID` — ID de voz de ElevenLabs

## Características principales

- Pipeline ETL reproducible que procesa el dataset de Inibsa y genera parquet optimizados.
- Gemelos digitales por cliente y familia con modelos estadísticos separados:
  - Poisson-Gamma para commodities.
  - Log-normal / Weibull para productos técnicos.
- Detección de señales comerciales con taxonomía de seis tipos:
  - `FUGA_PARCIAL_COMMODITY`
  - `DEMANDA_NO_CAPTURADA`
  - `DETERIORO_SOSTENIDO_TECNICO`
  - `PAUSA_SOSPECHOSA`
  - `CAMPAIGN_NO_RESPONSE`
  - `SEÑAL_CRUZADA_NEGATIVA`
- Scoring de urgencia y narrativa causal para priorizar acciones.
- Recomendador adaptativo con Contextual Multi-Armed Bandit (Thompson Sampling).
- Frontend React con lista de alertas, panel de detalle, gráficos de banda de confianza y filtros territoriales.
- Soporte de feedback del usuario y persistencia de estado opcional via MongoDB.
- Exportación a CSV y voz sintética opcional para briefing ejecutivo.

## Sección en inglés / English summary

Customer Twin is a production-ready proof-of-concept for commercial intelligence and demand signal monitoring. It was designed for the Inibsa Smart Demand Signals hackathon and implements a fully modular architecture that separates data ingestion, statistical modeling, signal detection, recommendation, and visualization.

Key capabilities include:

- a robust ETL pipeline that ingests and normalizes the Inibsa dataset into weekly client-product aggregates,
- probabilistic digital twins for every `(client, product family)` using Poisson-Gamma and interpurchase-time models,
- six signal categories that detect demand drop, campaign non-response, sustained technical deterioration, suspicious pauses, and cross-family negative trends,
- urgency scoring and causal narrative generation to make each alert actionable,
- a contextual multi-armed bandit recommender with Thompson Sampling for adaptive commercial action suggestions,
- a React + Vite dashboard with alert prioritization, confidence-band charts, territorial filters, and optional ElevenLabs voice briefings.

The backend is built with FastAPI and Python, while the frontend is implemented in React using Chart.js for data visualization. Shared Pydantic schemas enforce consistent contracts across ETL, modeling, API, and UI components.

This repository is structured to showcase clean engineering practices, reproducible data pipelines, and an end-to-end commercial analytics product.

## Autores y participantes

- **Equipo de desarrollo:** Irina Regueiro, Mohammed Dari, Oscar Nagl y Martí Castells
- **Evento:** Inibsa Smart Demand Signals / INTERHACK 2026
