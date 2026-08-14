# Especificación Técnica
# ICFES Saber 11 English Simulator – Part 7
### Contextual Cloze Test – Offline Edition

---

# Objetivo

Desarrollar una aplicación web interactiva que reproduzca fielmente la **Parte 7 del examen de Inglés del ICFES Saber 11 (Contextual Cloze Test)**.

La aplicación debe funcionar completamente en el navegador, sin backend, sin conexión a Internet y sin consumir APIs externas.

Todo el contenido deberá almacenarse localmente dentro del proyecto.

---

# Requisitos generales

La aplicación deberá desarrollarse utilizando únicamente:

- HTML5
- CSS3
- JavaScript Vanilla

No deberán utilizarse frameworks.

Toda la aplicación deberá funcionar desde un único archivo HTML o mediante archivos locales del proyecto.

---

# Arquitectura

La aplicación deberá funcionar completamente offline.

No podrá depender de:

- APIs
- Backend
- Bases de datos
- Servicios web
- Fetch
- Axios
- XMLHttpRequest
- Inteligencia Artificial para generar contenido

Todo el contenido deberá existir previamente dentro del proyecto.

---

# Banco de exámenes

La aplicación deberá incluir un banco local con **70 exámenes completamente diferentes**.

Cada examen deberá contener:

- ID
- Tema
- Título
- Imagen ilustrativa local
- Texto tipo Cloze Test
- Preguntas

Toda la información podrá almacenarse:

- dentro de un arreglo JavaScript

o

- dentro de un archivo JSON local.

---

# Organización por categorías

Los exámenes podrán organizarse en categorías como:

- Environment
- Technology
- Science
- Education
- Culture
- History
- Health
- Nature
- Travel
- Society

Hasta completar un banco de **70 pruebas**.

---

# Estructura de cada examen

Cada examen deberá contener:

- 1 lectura tipo Cloze Test
- 1 imagen ilustrativa
- 11 preguntas

Las preguntas deberán numerarse exactamente así:

```
0
1
2
3
4
5
6
7
8
9
10
```

---

# Pregunta 0 (Ejemplo)

La pregunta número **0** será un ejemplo completamente resuelto.

Su objetivo será enseñar al estudiante cómo responder correctamente el ejercicio.

Debe mostrar:

- respuesta correcta seleccionada
- explicación
- retroalimentación

La respuesta aparecerá bloqueada.

El estudiante no podrá modificarla.

La pregunta **0 NO contará para la puntuación**.

---

# Preguntas calificables

Únicamente se calificarán las preguntas:

```
1
2
3
4
5
6
7
8
9
10
```

La pregunta 0 nunca deberá afectar la nota.

---

# Tipo de preguntas

Las preguntas deberán seguir la estructura oficial de la **Parte 7 del ICFES Saber 11**.

Cada espacio en blanco deberá completarse mediante una pregunta de selección múltiple.

Cada pregunta tendrá exactamente cuatro opciones:

```
A.
B.
C.
D.
```

Solo una opción será correcta.

---

# Competencias evaluadas

Cada examen deberá evaluar la comprensión contextual mediante fenómenos lingüísticos como:

- Vocabulary in Context
- Grammar
- Collocations
- Reference
- Cohesion
- Coherence
- Logical Relations
- Lexical Meaning

La distribución de estas competencias deberá variar entre los diferentes exámenes para evitar patrones repetitivos.

---

# Comportamiento del examen

Cuando el estudiante seleccione una respuesta:

- la respuesta quedará bloqueada
- no podrá modificarse posteriormente

Al finalizar el examen:

- se resaltarán las respuestas correctas
- se mostrarán las respuestas elegidas
- se indicarán los aciertos y errores

---

# Sistema de puntuación

El sistema deberá calcular automáticamente:

- respuestas correctas
- respuestas incorrectas
- porcentaje obtenido
- desempeño general

La pregunta 0 nunca contará para la calificación.

---

# Retroalimentación

Al finalizar el examen deberá mostrarse:

- número de aciertos
- número de errores
- porcentaje
- nivel de desempeño
- revisión completa pregunta por pregunta

Cada pregunta deberá indicar:

- respuesta correcta
- respuesta del estudiante
- explicación
- competencia evaluada
- fenómeno lingüístico evaluado

---

# Barra de progreso

Durante el examen deberá visualizarse:

- preguntas respondidas
- porcentaje de avance
- barra de progreso animada

---

# Cronómetro

La aplicación deberá incluir un cronómetro que:

- inicie automáticamente
- registre el tiempo empleado
- muestre el tiempo final en el reporte

---

# Reporte final

Al finalizar el examen deberá aparecer un panel con:

- puntaje obtenido
- porcentaje
- tiempo empleado
- nivel de desempeño
- revisión completa de respuestas

---

# Exportación

El estudiante podrá exportar los resultados en formato PDF.

El reporte deberá incluir:

- título del examen
- tema
- fecha
- puntaje
- porcentaje
- tiempo
- revisión completa de respuestas

---

# Interfaz

La aplicación deberá presentar una apariencia moderna inspirada en plataformas educativas.

Debe incluir:

- modo claro
- modo oscuro
- tarjetas modernas
- sombras suaves
- animaciones fluidas
- botones interactivos
- tipografía clara
- iconografía consistente

---

# Diseño Responsive

La aplicación deberá adaptarse automáticamente a:

- computadores
- tablets
- teléfonos móviles

Sin perder funcionalidad.

---

# Rendimiento

La aplicación deberá:

- cargar rápidamente
- funcionar completamente offline
- reutilizar componentes
- evitar duplicación de código
- mantener una arquitectura modular y bien documentada

---

# Restricciones

La aplicación **NO** deberá:

- solicitar API Keys
- utilizar Pollinations
- utilizar OpenAI
- utilizar Gemini
- utilizar Claude
- consumir APIs REST
- generar preguntas automáticamente
- generar imágenes automáticamente
- depender de servidores externos
- requerir conexión a Internet

Todo el contenido deberá encontrarse incluido dentro del proyecto.

---

# Objetivo pedagógico

La aplicación deberá ofrecer una experiencia equivalente a la **Parte 7 del examen oficial de Inglés del ICFES Saber 11**, permitiendo practicar la comprensión contextual mediante un banco amplio de ejercicios completamente funcionales y disponibles sin conexión.

---

# Resultado esperado

Una aplicación web moderna, rápida y completamente autónoma, con un banco local de **70 exámenes**, donde cada examen incluya:

- 1 lectura tipo Cloze Test
- 1 imagen ilustrativa
- 11 preguntas numeradas del **0 al 10**
- pregunta 0 como ejemplo completamente resuelto
- preguntas 1–10 calificables
- cuatro opciones de respuesta (A, B, C y D)
- retroalimentación automática
- cronómetro
- barra de progreso
- exportación de resultados en PDF
- funcionamiento 100 % offline
