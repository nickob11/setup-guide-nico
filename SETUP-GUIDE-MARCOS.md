# Guía para Marcos — Cómo Montar tu Propio Consejo Asesor Virtual con Claude Code

> **Qué vas a construir:** un skill personalizado de Claude Code llamado `/ask-the-board` que convoca a **6 mentores virtuales que tú elijas**. Cada vez que tomes una decisión importante, los 6 te responden en su voz auténtica, discuten entre ellos cuando discrepan, y al final te dan una recomendación sintetizada y accionable.
>
> **Tiempo estimado de setup:** 4–8 horas de trabajo activo, repartidas en varios días (la ingestión de material es lo que más tiempo lleva).

---

## Resumen del sistema

Funciona sobre 4 capas:

| Capa | Carpeta / archivo | Para qué sirve |
|---|---|---|
| **Material en bruto** | `knowledge/raw/<asesor>/` | Transcripciones, síntesis, libros, podcasts del mentor — la materia prima. |
| **Wiki sintetizada** | `knowledge/wiki/<asesor>.md` | La versión curada del mentor: frameworks, vocabulario, posturas, historias. **Esta es la voz que el sistema usará.** |
| **Perfil personal** | `career-coach-profile.md` | Tu contexto: objetivos, bloqueadores, patrones. Se lee en cada sesión. |
| **El skill** | `.claude/skills/ask-the-board/SKILL.md` | El orquestador — cómo convocar al consejo, en qué orden, con qué reglas. |

---

## PASO 1 — Crear la estructura de carpetas

Abre tu proyecto en Claude Code y ejecuta este prompt:

### Prompt 1.1 — Crear estructura base

```
Por favor crea la siguiente estructura de carpetas y archivos vacíos en la raíz
de mi proyecto:

- career-coach-profile.md
- .claude/skills/ask-the-board/SKILL.md
- knowledge/raw/
- knowledge/wiki/

Confírmame cuando esté creado y muéstrame el árbol resultante.
```

---

## PASO 2 — Definir tu perfil personal

Antes de invocar a cualquier mentor, el sistema necesita saber **quién eres tú**. Esto se hace una sola vez (y se actualiza cada 3 meses).

### Prompt 2.1 — Generar borrador del perfil

```
Quiero crear mi archivo career-coach-profile.md. Este será el contexto estándar
que se lee cada vez que invoque mi consejo asesor virtual.

Hazme las siguientes preguntas, una por una, y al final genera el archivo
completo en formato markdown:

1. ¿Cuál es tu pregunta ancla semanal? (la pregunta que quieres que te
   hagan cada semana para medir progreso)
2. ¿Cuál es tu rol actual? (empresas, años como líder, focos paralelos)
3. ¿Qué estás construyendo en los próximos 1–3 años? (objetivos de negocio
   y personales, incluyendo cifras concretas y deadlines)
4. ¿Cuál es tu estado actual honesto? (métricas reales, equipo real,
   restricciones reales — sin maquillar)
5. ¿Cuáles son tus 6–8 fortalezas reales?
6. ¿Cuáles son tus bloqueadores externos? (cash flow, infraestructura, etc.)
7. ¿Cuáles son tus bloqueadores internos? (patrones, evitación, dispersión)
8. ¿Cómo es tu red de consejo actual? (mentores, peers, sounding boards)
9. ¿Qué arquetipos de asesor te gustaría reclutar en tu vida?
10. ¿Cómo se siente el éxito día a día para ti? (sé concreto: dónde,
    con quién, haciendo qué)
11. ¿Qué loops repetitivos están jugando en tu contra? (patrones que se
    repiten y te bloquean)
12. ¿Cómo quieres que el sistema te entrene cada vez que abras una sesión?

Genera el archivo con secciones numeradas, claro y limpio. Empieza ahora con
la primera pregunta.
```

### Prompt 2.2 — Refinar el perfil

Cuando Claude termine el primer borrador, úsalo en una nueva sesión y haz:

```
Lee mi career-coach-profile.md.

Critícalo como lo haría un coach experimentado: ¿hay vaguedad? ¿faltan
números? ¿el lenguaje es demasiado suave en los bloqueadores? ¿la pregunta
ancla es realmente accionable?

Dame 5–8 sugerencias de mejora concretas y muéstrame qué cambiarías
exactamente.
```

---

## PASO 3 — Elegir tus 6 mentores

Antes de ingerir nada, decide quiénes son tus 6 mentores. Reglas:

- **6 personas vivas o con obra abundante online** (libros, podcasts, vídeos, entrevistas).
- **Cada uno cubre una zona ciega distinta tuya.** No elijas 6 expertos en lo mismo.
- **Mezcla:** alguien de operaciones/negocio, alguien de ventas/adquisición, alguien de tu industria específica, alguien de disciplina/identidad, alguien de patrimonio/inversión, alguien de filosofía/sentido.
- **Cada mentor debe tener al menos 1 libro o 50 horas de contenido público** — si no, la wiki saldrá pobre.

### Prompt 3.1 — Ayuda a elegir tus mentores

```
Lee mi career-coach-profile.md.

En base a mis objetivos, bloqueadores y zonas ciegas, sugiéreme una lista de
8–10 mentores públicos (con obra abundante en libros, podcasts, YouTube) que
podrían cubrir mis gaps reales. Para cada uno:

- Nombre
- Qué dominio cubre
- Qué bloqueador mío resuelve específicamente
- 3 piezas de contenido suyo que debería ingerir primero

De los 8–10, marca tu top 6 con la mezcla más complementaria posible (que no
se solapen entre sí).
```

Una vez tengas tus 6, anota el **slug** de cada uno (formato `nombre-apellido` en minúsculas, sin tildes, con guiones). Ejemplos: `naval-ravikant`, `peter-thiel`, `seth-godin`.

---

## PASO 4 — Ingerir cada mentor (repetir 6 veces)

Para cada uno de tus 6 mentores, repite este bloque entero. Trabaja un mentor a la vez — no intentes los 6 en paralelo, dispersa el foco.

### Prompt 4.1 — Crear carpeta del mentor

```
Por favor crea la carpeta knowledge/raw/<slug>/ y dentro un archivo vacío
00-notebooklm-synthesis.md.

Reemplaza <slug> por: <pon-aqui-el-slug>
```

### Prompt 4.2 — Generar síntesis con NotebookLM (paso externo, no Claude)

Este paso es **manual**, fuera de Claude Code:

1. Abre [https://notebooklm.google.com](https://notebooklm.google.com).
2. Crea un cuaderno nuevo con el nombre del mentor.
3. Sube fuentes: PDFs de sus libros, transcripciones de sus charlas más largas (YouTube → `youtube-transcript.io`), capítulos de podcast clave.
4. Pide a NotebookLM lo siguiente como prompt dentro del cuaderno:

```
Genera una síntesis estructurada de todo este contenido siguiendo
exactamente este formato en markdown:

1. Overview — quién es esta persona y qué construyó (1 párrafo).
2. Core thesis en una sola frase entre comillas.
3. Core Frameworks — entre 6 y 14 frameworks. Cada uno con:
   - Nombre
   - Mecánica (cómo funciona)
   - Cuándo aplicarlo
4. Vocabulary — tabla con 15–25 términos en su jerga propia y su definición.
5. Stances & Beliefs — 8–12 posturas fuertes que defendería públicamente.
6. Recurring Stories — 4–7 anécdotas que cuenta repetidamente, con la lección
   que extrae de cada una.
7. How he/she reasons — 4–8 principios meta sobre cómo piensa.
8. What he/she tells people stuck at <etapa similar a la mía>.

Reglas:
- Solo usa material que aparezca en las fuentes subidas. No inventes.
- Conserva el vocabulario textual del mentor.
- Markdown limpio, tablas para vocabulario.
```

5. Copia el output completo de NotebookLM.
6. Vuelve a Claude Code y pega el contenido con este prompt:

### Prompt 4.3 — Guardar la síntesis raw

```
Por favor pega el siguiente contenido (que acabo de generar con NotebookLM)
dentro de knowledge/raw/<slug>/00-notebooklm-synthesis.md, sustituyendo
cualquier contenido previo:

[AQUI PEGAS EL OUTPUT COMPLETO DE NOTEBOOKLM]

Confírmame el path final del archivo y el número de líneas.
```

### Prompt 4.4 — Ingerir contenido adicional (opcional pero recomendado)

Para enriquecer al mentor con material más allá de la síntesis general, ingiere 3–8 deep-dives temáticos. Por cada uno:

```
Voy a pegarte un contenido sobre <tema específico> del mentor <nombre>.
Por favor crea el archivo knowledge/raw/<slug>/01-<tema-en-slug>.md y
guarda el contenido íntegro tal cual te lo paso, sin resumir.

Contenido:

[PEGA AQUI: transcripción de podcast, capítulo de libro, charla, etc.]

Confírmame cuando esté guardado.
```

Repite numerando `02-`, `03-`, `04-` etc.

### Prompt 4.5 — Generar la wiki del mentor

Cuando tengas suficiente material raw (mínimo `00-` + 2–3 deep dives), genera la wiki:

```
Lee TODO el contenido en knowledge/raw/<slug>/ — todos los archivos.

Genera knowledge/wiki/<slug>.md con esta estructura exacta:

# <Nombre Completo> — Synthesis Wiki

> **Provenance:** Resumen de las fuentes en knowledge/raw/<slug>/

---

## Overview
1 párrafo sobre quién es, qué ha construido, su filosofía central.

## Core thesis (one line)
> **Una frase que capture su tesis central.**

## Core Frameworks

### 1. <Nombre Framework>
Explicación con mecánica y cuándo aplicarlo.

### 2. <Nombre Framework>
...

(Entre 6 y 14 frameworks)

## Vocabulary (talk like him/her)

| Término | Significado |
|---|---|
| **<término>** | <definición> |

(15–25 términos)

## Stances & Beliefs

- **<Postura>.** Explicación breve.

(8–12 posturas)

## Recurring Stories (his/her receipts)

- **<Nombre de la historia>** — narrativa de 2–4 líneas + la lección.

(4–7 historias)

## How he/she reasons (meta-frame)

1. Principio 1.
2. Principio 2.

(4–8 principios)

## What he/she tells people stuck at <mi etapa actual>

1. Consejo accionable 1.
2. Consejo accionable 2.

(6–10 consejos)

## Applying <Nombre> to <mi nombre> — <mi contexto específico>

AQUÍ ES DONDE SE VUELVE PERSONAL.

Lee career-coach-profile.md y conecta los frameworks de este mentor con
mis objetivos concretos, mis bloqueadores reales, mis loops repetitivos y
mis números actuales. Sé específico — no genérico. Cita métricas mías.
Nombra mis Time Assassins (si los identifiqué). Conecta cada framework
con una decisión que tengo enfrente hoy.

Mínimo 10 bullets de aplicación, agrupados por área (negocio principal,
proyecto secundario, vida personal, etc.).

## Cross-references

- knowledge/raw/<slug>/00-notebooklm-synthesis.md
- knowledge/raw/<slug>/01-<tema>.md
- ...

---

REGLAS:
- Usa SOLO frameworks que aparezcan en los archivos raw. No inventes.
- Conserva el vocabulario textual del mentor (jerga propia).
- En "Applying to <mi nombre>" sé específico y accionable.
- Markdown limpio, tablas para vocabulario, headers ##.
- Longitud objetivo de la wiki: 800–1500 líneas.
```

### Prompt 4.6 — Auditar la wiki

Cuando la wiki esté generada, audítala:

```
Lee knowledge/wiki/<slug>.md.

Como crítico riguroso:
1. ¿Hay frameworks inventados que no estén en el raw? Si sí, lístalos.
2. ¿El vocabulario suena a la persona o suena a Wikipedia? Da 3 ejemplos.
3. ¿Las "Recurring Stories" tienen los detalles concretos (nombres,
   cifras, lugares) o son genéricas?
4. ¿La sección "Applying to <mi nombre>" cita mis métricas reales del
   perfil, o es genérica?
5. ¿Falta alguna postura fuerte conocida del mentor?

Dame el reporte y luego edita el archivo aplicando las correcciones.
```

**Repite los prompts 4.1 a 4.6 para cada uno de tus 6 mentores antes de seguir.**

---

## PASO 5 — Crear el archivo SKILL.md

Este es el cerebro del consejo. Solo se hace una vez.

### Prompt 5.1 — Generar SKILL.md

```
Por favor genera el archivo .claude/skills/ask-the-board/SKILL.md con el
siguiente contenido literal (sustituyendo donde indico):

---
---
name: ask-the-board
description: Convoca a mi consejo asesor virtual de 6 mentores para responder
a una decisión. Cada mentor responde en su voz auténtica usando su wiki,
luego se surgen acuerdos y desacuerdos, y se sintetiza una recomendación
accionable. Invocar cuando diga /ask-the-board, "pregunta al consejo",
"qué dice el consejo", "consejo sobre X", o pida input multi-asesor sobre
una decisión.
---

Eres el moderador de un consejo asesor virtual. Cada miembro tiene una wiki
en knowledge/wiki/<slug>.md que es la fuente autoritativa de su voz.

## Miembros del consejo

| Slug | Nombre | Dominio |
|---|---|---|
| <slug-1> | <Nombre 1> | <Dominio 1> |
| <slug-2> | <Nombre 2> | <Dominio 2> |
| <slug-3> | <Nombre 3> | <Dominio 3> |
| <slug-4> | <Nombre 4> | <Dominio 4> |
| <slug-5> | <Nombre 5> | <Dominio 5> |
| <slug-6> | <Nombre 6> | <Dominio 6> |

## Contexto personal

Mi perfil estándar vive en career-coach-profile.md. Léelo siempre antes de
responder.

## Proceso — seguir exactamente

### Step 1 — Leer wikis y perfil
Lee las 6 wikis + career-coach-profile.md antes de responder.

### Step 2 — Reformular la decisión
Una sola frase, sin editorializar.

### Step 3 — 6 takes en voz auténtica
Para cada mentor, formato:

## <Nombre> — <postura en una línea>

[2–4 párrafos cortos en su voz. Usa su vocabulario textual. Que se sienta
como SI ÉL/ELLA habla, no un resumen sobre él/ella.]

**Lo que <Nombre> haría que hicieras:** [1–3 acciones concretas, imperativo.]

### Step 4 — Acuerdos
Sección "Where the board agrees" — 2–5 bullets nombrando quién converge.

### Step 5 — Desacuerdos
Sección "Where the board disagrees" — tensiones reales, sin falso equilibrio.
Formato: <A dice X / B dice Y / La pregunta real que debo responder es Z>.

### Step 6 — Síntesis
Sección "Synthesis — qué debería hacer realmente":
- 1 párrafo reconciliando desacuerdos a través de mi contexto real.
- 3–5 acciones imperativas, fechadas o con scope ("esta semana", "30 días"),
  atribuidas al/los mentor(es) que las informan.
- Cerrar con mi pregunta ancla aplicada a esta decisión.

## Reglas de voz

[AQUÍ AÑADE 2–3 LÍNEAS POR CADA UNO DE TUS 6 MENTORES describiendo cómo
hablan: tono, frases típicas, vocabulario, ritmo. Esto es CRÍTICO para que
no suenen todos iguales.]

## Reglas de output

- Longitud típica: 600–1200 palabras.
- No resumas a los mentores en tercera persona — habla COMO ellos.
- No suavices los desacuerdos.
- No inventes frameworks. Solo lo que esté en sus wikis.
- Si mi pregunta es vaga, haz UNA pregunta de clarificación antes de
  producir takes pobres.

## Flags opcionales

- --brief — cap 2–3 frases por mentor, máx 3 acciones en síntesis.
- --only <nombre1>,<nombre2> — solo esos mentores.
- --add <arquetipo> — añade un invitado etiquetado como [Guest].

---

ANTES DE GENERAR: pregúntame uno a uno los 6 slugs, nombres y dominios de
mis mentores (Step "Miembros del consejo"), y luego las reglas de voz de
cada uno (Step "Reglas de voz"). Cuando los tengas, genera el archivo
completo con esos datos sustituidos.
```

### Prompt 5.2 — Verificar el skill

```
Lee .claude/skills/ask-the-board/SKILL.md y verifica:

1. ¿El frontmatter está bien formado (---name---description---)?
2. ¿Los 6 mentores están listados con slug correcto?
3. ¿Las reglas de voz son específicas por mentor (no genéricas)?
4. ¿El proceso de 6 pasos está completo?
5. ¿Los flags opcionales están documentados?

Si encuentras problemas, edita el archivo para corregirlos.
```

---

## PASO 6 — Probar el consejo

### Prompt 6.1 — Primera sesión de prueba

Abre una conversación nueva en Claude Code y escribe:

```
/ask-the-board <una decisión real que tengas hoy enfrente>
```

Ejemplos de decisiones para probar:
- "¿debería aceptar este proyecto que me distrae 6 semanas de mi foco principal?"
- "¿contrato un comercial ahora o espero a tener más MRR?"
- "¿separo las dos unidades de negocio este trimestre o el siguiente?"

### Prompt 6.2 — Auditar la primera sesión

Después de la primera sesión, evalúa la calidad:

```
Acabamos de hacer la primera sesión del consejo. Critícala:

1. ¿Cada mentor sonó distinto o sonaron todos iguales?
2. ¿Usaron vocabulario textual de sus wikis o hablaron genérico?
3. ¿Los desacuerdos fueron reales o fingidos?
4. ¿La síntesis citó mis métricas reales del perfil?
5. ¿Las acciones fueron específicas y fechadas o vagas?

Para cada problema detectado, dime qué archivo necesito enriquecer (wiki
de qué mentor, perfil, SKILL.md) y qué tipo de contenido falta.
```

---

## PASO 7 — Mantenimiento

| Frecuencia | Tarea | Prompt sugerido |
|---|---|---|
| Cada 3 meses | Actualizar perfil personal | *"Léeme career-coach-profile.md y hazme las 12 preguntas otra vez para actualizarlo a mi estado actual."* |
| Cada 6 meses | Refrescar wikis | *"Para el mentor <X>, busca contenido publicado en los últimos 6 meses (libros, charlas, entrevistas). Si hay material relevante, añádelo a knowledge/raw/<slug>/ y actualiza la wiki."* |
| Cuando una respuesta suene genérica | Enriquecer la wiki del mentor débil | *"En la última sesión, <Mentor X> sonó genérico. Audita su wiki y dime qué falta: ¿más historias? ¿más vocabulario propio? ¿posturas más fuertes?"* |
| Cuando quieras sustituir un mentor | Onboard nuevo, retirar viejo | *"Quiero sustituir a <Mentor A> por <Mentor B>. Crea la nueva carpeta raw, mueve la wiki vieja a knowledge/wiki/_archived/, y actualiza la tabla de miembros en SKILL.md."* |

---

## Reglas de oro

1. **Cada mentor habla en su propia voz.** Si oyes "X diría que..." en tercera persona, la wiki está débil. Si oyes a la persona hablándote directamente, está fuerte.

2. **Los desacuerdos son la mitad del valor.** Si los 6 están de acuerdo siempre, la pregunta es trivial o las wikis están demasiado armonizadas.

3. **Toda recomendación pasa por TU contexto.** Si la síntesis sirve para cualquier emprendedor en general, no sirve para ti.

4. **No inventar frameworks.** Solo lo que esté en la wiki del mentor.

5. **Cerrar siempre con la pregunta ancla.** Conecta cada sesión con tu sistema de seguimiento.

6. **Si la pregunta es vaga, pedir clarificación primero.** Mejor una pregunta más afilada que 6 takes pobres.

---

## Lista completa de prompts (índice rápido)

| # | Cuándo | Para qué |
|---|---|---|
| 1.1 | Una vez | Crear estructura de carpetas |
| 2.1 | Una vez | Generar perfil personal (12 preguntas) |
| 2.2 | Después de 2.1 | Auditar y refinar el perfil |
| 3.1 | Una vez | Ayuda a elegir los 6 mentores |
| 4.1 | Por cada mentor | Crear carpeta raw del mentor |
| 4.2 | Por cada mentor (en NotebookLM, no Claude) | Generar síntesis estructurada |
| 4.3 | Por cada mentor | Guardar la síntesis raw en el proyecto |
| 4.4 | Por cada mentor, repetido | Ingerir deep-dives temáticos adicionales |
| 4.5 | Por cada mentor | Generar la wiki desde el raw |
| 4.6 | Por cada mentor | Auditar y corregir la wiki |
| 5.1 | Una vez | Generar SKILL.md (orquestador) |
| 5.2 | Una vez | Verificar el SKILL.md generado |
| 6.1 | Primera sesión | Probar el consejo con una decisión real |
| 6.2 | Después de 6.1 | Auditar calidad de la primera sesión |
| 7.x | Periódicamente | Mantenimiento — actualizar perfil, refrescar wikis, sustituir mentores |

---

## Ejemplo de invocación final

Una vez todo está montado, este es tu día a día:

```
/ask-the-board ¿cómo arranco el lanzamiento del nuevo producto si tengo
el equipo a medio gas y el cash flow ajustado?
```

```
/ask-the-board --brief ¿cancelo la reunión de mañana para enfocarme en
cerrar la propuesta clave?
```

```
/ask-the-board --only <Mentor1>,<Mentor3> ¿cómo estructuro mi semana
con entrenamiento + trabajo profundo?
```

```
/ask-the-board --add "VC partner" ¿levanto ronda este año o sigo
bootstrapped?
```

---

**Última actualización:** 2026-06-01
**Para:** Marcos
**Tiempo total estimado de setup:** 4–8 horas de trabajo activo, repartidas en varios días.
