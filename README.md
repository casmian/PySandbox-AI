# PySandbox AI 🐍🤖

**PySandbox AI** es una plataforma web de aprendizaje adaptativo en tiempo real diseñada para guiar a estudiantes en el dominio de Python desde cero. Utilizando una metodología pedagógica de andamiaje dinámico (*scaffolding*), el sistema no solo evalúa el código, sino que acompaña al alumno paso a paso, midiendo su nivel de frustración y dosificando pistas contextuales sin revelar la solución.

---

## 🛠️ Arquitectura Tecnológica (Full-Stack & AI)

El ecosistema está construido sobre una arquitectura híbrida avanzada que combina desarrollo web moderno, orquestación de agentes y servicios en la nube:

* **Frontend Interactivo:** Diseñado en **Next.js** con TypeScript y un editor de código embebido en la web para una experiencia fluida e inmediata.
* **Base de Datos Serverless:** Persistencia de datos, estados de usuario y métricas de progreso gestionadas en **Neon (PostgreSQL)**.
* **Cerebro Multi-Agente:** Flujos conversacionales y estados lógicos complejos controlados mediante **LangGraph** y **Python**, utilizando **Gemini** como LLM central.
* **Recuperación Confiable (RAG):** Integración de **LangChain** con un *Vector Store* para indexar el currículo oficial y evitar alucinaciones en el feedback pedagógico.
* **Automatización e Integración:** **n8n** actúa como el bus de eventos, gestionando la ejecución segura del código y la sincronización de analíticas masivas hacia la infraestructura de producción.
* **Infraestructura Cloud:** Despliegue global, balanceo y almacenamiento seguro alojados en **Oracle Cloud Infrastructure (OCI)**.


*Proyecto desarrollado como trabajo para el programa Oracle Next Education (ONE) en colaboración con Alura Latam.*
