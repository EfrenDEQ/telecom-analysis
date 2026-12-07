# telecom-analysis
Análisis consumo de usuarios en empresa de telecomunicaciones con presencia en México y Colombia

**Hice la simulación como un analista de datos en ConnectaTel, una empresa de telecomunicaciones con operaciones en México y Colombia.**

Este ejercicio se enfocó en entender cómo los clientes usan realmente los servicios móviles (llamadas y mensajes).

🛠️  El objetivo de la empresa es identificar patrones de uso, detectar comportamientos atípicos y comprender qué segmentos de clientes muestran necesidades diferenciadas, con el fin de optimizar la oferta comercial y mejorar la experiencia del usuario.

Para ello, se trabajó con tres fuentes de datos:

**plans.csv:** los planes actuales (precio, minutos incluidos, GB incluidos, costo por extra).
**users_latam.csv:** información de clientes: edad, ciudad, fecha de registro, plan contratado.
**usage.csv:**  el detalle de uso real: llamadas (duración) y mensajes (longitud).

El objetivo fue explorar, limpiar y analizar estas bases de datos para construir una visión clara, confiable y accionable sobre el comportamiento de uso de los clientes y cómo varía entre diferentes grupos de usuarios.

💡 Preguntas que se buscaba resolver:
¿Qué segmentos de clientes muestran mayor o menor uso de llamadas y mensajes?
¿Qué usuarios presentan valores atípicos que puedan indicar comportamientos inusuales, fraude o errores de registro?
¿Cómo varía el uso según la edad y el tipo de plan contratado?
¿Qué patrones pueden ayudar a diseñar mejores planes, optimizar la oferta y mejorar la satisfacción del cliente?

🎯 Objetivos de aprendizaje conseguidos en el proyecto

1. Integrar y limpiar bases de datos provenientes de tres fuentes distintas.
2. Aplicar técnicas de validación, estandarización de tipos de datos y detección de valores inconsistentes.
3. Construir un perfil estadístico del uso (llamadas y mensajes) por cliente y por segmentos demográficos.
4. Detectar outliers y comportamientos atípicos mediante métodos estadísticos y visuales.
5. Crear segmentaciones de clientes basadas en edad, país y comportamiento de uso.
6. Visualizar diferencias entre segmentos y extraer insights comerciales relevantes.

🔄 Flujo general del proyecto
1. Cargar y explorar cada dataset: Visión clara de la estructura y tipos de columna de cada dataset.
2. Identificación de problemas de calidad: Se hizo una lista priorizada de problemas que pueden sesgar decisiones.
3. Limpieza básica: Reemplazar sentinels, convertir fechas, imputar o marcar NA según reglas.. Esto con el fin de tener datos consistentes y listos para análisis estadístico.
4. Summary statistics: Revisar las medidas clave en variables categóricas y numéricas. que muestran el comportamiento típico y extremo
5. Visualización & outliers: Visualización de sesgos, patrones de usuarios o datos atípicos a través de histogramas y boxplots
6. Segmentación: Crear segmentaciones basadas en reglas claras; visualizar proporciones con countplots. Segmentos accionables que permiten diseñar ofertas, campañas y migraciones de plan.
7. Insight ejecutivo: Redactar conclusiones y recomendaciones comerciales basadas en los pasos anteriores.

# 📘 Cómo reproducir el análisis

1. Abre `notebooks/Analisis_ConnectaTel.ipynb`
2. Ejecuta las celdas en orden
3. El notebook carga automáticamente el dataset desde `/data/` o desde un enlace público (según corresponda)
