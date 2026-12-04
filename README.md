<h1 align="center">Hola, soy Fernando 👋</h1>

<p align="center">
  <b>Data Science & IA</b> · Machine Learning · NLP · Sistemas de recomendación · Python<br>
  📍 Madrid
</p>

---

Vengo del desarrollo de software (**CFGS en Desarrollo de Aplicaciones Multiplataforma**), pasé por un curso de especialización en **Big Data** y ahora estoy terminando el **Máster en Data Science & IA** de Evolve.

Me gusta llevar los proyectos de principio a fin: desde los datos en bruto hasta un modelo que se pueda usar, con su API y su interfaz. Casi todos tienen algo de videojuegos, juegos de mesa o música, porque son los temas de los que más sé y de los que más me apetece sacar datos.

🔭 **Ahora mismo:** terminando mi TFM y abierto a oportunidades como Data Scientist.

---

## ⭐ Proyecto principal: Siguiente Partida (TFM)

**[TFM_SiguientePartida](https://github.com/FLopez26/TFM_SiguientePartida)**: recomendador de juegos de mesa con datos públicos de BoardGameGeek. Es mi Trabajo Fin de Máster y el proyecto en el que más he aprendido.

> Tienes unos cuantos juegos en la estantería. ¿Cuál deberías jugar o comprar ahora?

En la app guardas tu colección (con Google o como invitado) y pides recomendaciones para ti, para un grupo (comprar algo que no tenga nadie o elegir uno de los que ya tenéis) o para regalar. Cada recomendación explica su motivo (*"porque tienes X"*), y además hay un chat con un LLM que te hace preguntas y te propone opciones.

| Parte | Cómo está hecha |
|---|---|
| **Datos** | Arquitectura medallion (Bronze → Silver → Gold) sobre el volcado de Kaggle, descargado por API. Gold en **MySQL**: 18,3 M de valoraciones de 224.558 usuarios sobre 21.924 juegos |
| **Modelo** | 20 variantes de tres familias (popularidad, por contenido e item-kNN). Se eligen en validación y se miden una sola vez en test con NDCG@10, precision/recall@10, cobertura e IC 95 % por bootstrap |
| **MLOps** | Experimentos y registro de modelos en **MLflow** (la API carga siempre el alias `produccion`), logs con `logging` y tests con `pytest` |
| **Servicio** | API en **FastAPI** y frontal en HTML + JS servido con nginx. Todo se levanta con **Docker Compose** (MySQL, MLflow, API y frontal) |
| **LLM** | Chat con **Gemini** orquestado con **LangGraph**, que usa la colección del usuario y las recomendaciones del modelo |
| **Librería propia** | Partición, métricas y recomendadores publicados en PyPI como [`siguiente-partida`](https://pypi.org/project/siguiente-partida/) |

**Resultado:** el modelo final (item-kNN binario con 10 vecinos) logra un **NDCG@10 de 0,189** en test frente a 0,132 de la popularidad. Gana en todos los grupos de usuarios, también en los que tienen pocas valoraciones, y recomienda el 27 % del catálogo frente al 0,3 %. También comprobé lo que no hace: con el ranking de BGG de 2026, no anticipa qué juegos van a subir.

```bash
pip install siguiente-partida
```

---

## 🧠 Qué sé hacer y dónde lo he aplicado

| Área | Cómo lo he usado | Repositorio |
|---|---|---|
| **Sistemas de recomendación** | Item-kNN, popularidad y modelo por contenido; evaluación offline con NDCG@10, cobertura e intervalos por bootstrap | [TFM_SiguientePartida](https://github.com/FLopez26/TFM_SiguientePartida) |
| **Machine Learning** | Predicción de cancelaciones hoteleras (~119.000 reservas): regresión logística como base frente a LightGBM y XGBoost ajustados con Optuna, partición temporal para evitar fuga de datos, umbral fijado por coste de negocio e interpretabilidad con SHAP. **AUC 0,87** | [Predicci-nCancelacionesHoteleras](https://github.com/FLopez26/Predicci-nCancelacionesHoteleras) |
| **NLP y Transformers** | Marca empleadora de Tesla frente a Ford, GM, Stellantis y Honda con reseñas de Glassdoor: sentimiento con **DistilBERT**, temas con **BERTopic** (sentence-transformers, UMAP y HDBSCAN) y una matriz de prioridades para RR. HH. | [nlp-glassdoor-tesla](https://github.com/FLopez26/nlp-glassdoor-tesla) |
| **IA generativa y LLMs** | Chat del TFM con Gemini y LangGraph. Antes, IndieGuide: asistente experto en juegos indie de Steam con Gemini, RAG (ChromaDB) y agentes en LangGraph | [TFM_SiguientePartida](https://github.com/FLopez26/TFM_SiguientePartida) <!-- Añade aquí el enlace al repo de IndieGuide si lo publicas --> |
| **Ingeniería de datos y MLOps** | Capas Bronze/Silver/Gold, carga en MySQL, MLflow, FastAPI, Docker Compose, tests y una librería publicada en PyPI | [TFM_SiguientePartida](https://github.com/FLopez26/TFM_SiguientePartida) |
| **SQL** | Base de datos relacional sobre la industria del videojuego en MySQL 8: tabla de staging, limpieza con transacciones, funciones de ventana, vistas de negocio, una función y un trigger de auditoría | [VideogamesEDA](https://github.com/FLopez26/VideogamesEDA_FernandoLopezSanchez_DataScienceIA) |
| **EDA con Python** | ~120.000 películas de TMDB: ROI por género, tendencias por década y presupuesto frente a recaudación, con un pipeline modular y reproducible (`src/` + `main.py`) | [MoviesEDA](https://github.com/FLopez26/MoviesEDA_FernandoLopezSanchez_DataScienceIA) |
| **Business Intelligence** | Power BI sobre el Top 200 diario de Spotify (2017-2021): modelo en estrella, Power Query y medidas DAX para estimar ingresos por género, país y artista | [AnalisisDeCatalogoSpotify](https://github.com/FLopez26/AnalisisDeCatalogoSpotify) |
| **Estadística** | Intervalos de confianza por bootstrap y comparación pareada en el TFM; análisis descriptivo, correlaciones y regresión lineal simple sobre el dataset Wine Quality | [TFM_SiguientePartida](https://github.com/FLopez26/TFM_SiguientePartida) |

---

## 🎮 Proyectos personales

- **[LeaguepediaRace](https://flopez26.github.io/LeaguePediaRace/)**: wikirace sobre la wiki de esports de League of Legends. Hay que llegar de una página a otra usando solo enlaces. Tiene partidas 1v1 en tiempo real, login con Google y ranking Elo. JavaScript + Firebase (Auth y Firestore) sobre la API de MediaWiki, desplegado en GitHub Pages. ([código](https://github.com/FLopez26/LeaguePediaRace))
- **[QueueMates](https://github.com/FLopez26/queuemates)**: app para decidir en grupo qué canción suena. Se proponen canciones, se votan y las aprobadas se añaden a una playlist compartida de Spotify. Python (Flet) + Spotify Web API + Firestore en tiempo real.

---

## 🛠️ Herramientas

**Lenguajes y análisis**<br>
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?logo=mysql&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

**Machine Learning e IA**<br>
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-337AB7)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?logo=huggingface&logoColor=black)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?logo=langchain&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?logo=googlegemini&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?logo=mlflow&logoColor=white)

**Datos, despliegue y BI**<br>
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)

---

## 🎓 Formación

- **Máster en Data Science & IA**, Evolve (2026)
- **Curso de especialización en Big Data** (2026)
- **CFGS en Desarrollo de Aplicaciones Multiplataforma** (2023-2025)


[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/fernando-lópez-sánchez-706b7a311)
