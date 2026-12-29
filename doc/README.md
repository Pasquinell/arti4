# Documentación del proyecto · Arti IV (Estado, sociedad y políticas públicas)

Qué se construyó, con qué criterios y qué falta. Sirve para retomar el trabajo en otra sesión sin reconstruir el contexto.

---

## 1. Qué es

`index.html` es un sitio de una sola página con un **scrollytelling** de estudio para la unidad curricular **Articulación de saberes IV: Estado, sociedad y políticas públicas** (Facultad de Psicología, Udelar, programa 2026). Lectores: estudiantes de la materia.

Objetivos, en orden:

1. Aprobar el **parcial individual**: 20 preguntas de múltiple opción y V/F; se aprueba con 12.
2. Aplicar los conceptos a políticas concretas en el **parcial grupal**.
3. Que la materia sea fácil de recordar.

**No es material oficial.** El aviso figura en la portada y en el pie.

URL: `https://pasquinell.github.io/arti4/` (repo `Pasquinell/arti4`, Pages desde `main` / `(root)`).

## 2. Archivos

| Ruta | Qué es |
|---|---|
| `index.html` | **Fuente única de verdad.** HTML, CSS y JS inline, unos 920 KB. |
| `img/jura.jpg` | Portada: Pedro Blanes Viale, *Jura de la Constitución de 1830* (1925), dominio público, Wikimedia Commons. |
| `.nojekyll` | Evita que GitHub Pages procese el sitio con Jekyll. |
| `.gitignore` | Excluye `fuentes/`, `fuentes_que_faltaban/`, `evaluaciones/`, `prompt.md`, `doc/tools/out/` y `doc/privado/`. |
| `README.md` | Presentación del repo y créditos. |
| `PENDIENTE.md` | Qué falta (publicación, textos por conseguir) y qué hacer con cada texto. Punto de partida para otra sesión. |
| `doc/privado/` | **No se publica** (gitignored): análisis de exámenes (`exam_map.md`), notas por módulo, especificación de redacción y revisión final. |
| `doc/tools/check.py` | Chequeos estáticos: balance de etiquetas, `data-s` vs. pasos, ids duplicados, enlaces `#` rotos, imágenes ausentes. |
| `doc/tools/figs_preview.py` | Genera páginas con todos los diagramas en estado final (claro u oscuro). |
| `doc/tools/cdp.mjs` | Chrome headless por DevTools: scroll real, capturas, errores de JS y desborde horizontal. Admite `CDP_PORT` y `CHROME_PROFILE` para correr varias pruebas a la vez. |
| `notebooklm/` | **No se publica** (excluida en `.git/info/exclude`): cuatro podcasts para NotebookLM (guía, material extraído de `index.html` y prompt por episodio). Ver `notebooklm/LEEME.md`; si cambia el sitio, regenerar con `python3 -I notebooklm/extraer_material.py index.html notebooklm`. |

**Material que no se publica:**

- `fuentes/` tiene resúmenes de estudiantes de años anteriores.
- `evaluaciones/` tiene parciales y exámenes viejos.

Los dos se usaron para decidir prioridades y redactar las preguntas, pero no se citan en el sitio.

Durante la construcción el HTML se armó concatenando partes (cabecera, intro, un archivo por módulo, cierre, script). Esas partes ya no existen: **desde ahora se edita `index.html` directamente.**

## 3. Estructura del contenido

| Sección | Ids |
|---|---|
| **Introducción** | `inicio` (portada), `como-usar`, `mapa` (scrolly del curso como edificio), `parcial` (formato, escala oficial, las seis trampas típicas en scrolly, cinco reglas de estrategia) |
| **Módulo I** · Estado, ciudadanía y derechos | `mod1`; 1 `giorgi`, 2 `fleury` (Marshall y Bottomore como complementaria), 3 `abramovich`; repaso `r1` |
| **Módulo II** · Introducción a las políticas públicas | `mod2`; 4 `delellis`, 5 `repetto` (Franco como complementaria), 6 `subirats` (cannabis/IRCCA y Brugué, Gomà y Subirats como complementarias), 7 `rodriguez`; `r2` |
| **Módulo III** · Enfoques transversales | `mod3`; 8 `garcia-prince`, 9 `coll-planas`, 10 `plan-diversidad`, 11 `schenck` (De Lellis y Di Nella; Ramos, Forrisi y Gelpi como complementarias), 12 `lopez-gomez`; `r3` |
| **Módulo IV** · Políticas de salud | `mod4`; 13 `sistema-salud` (Buglioli et al. 2019 y OPS 2021: el SNIS), 14 `castrillo`, 15 `marco-sm` (plan de prestaciones 2011, Ley 19.529, Plan Nacional 2020-2027); `r4` |
| **Módulo V** · Participación social | `mod5`; 16 `anzalone`, 17 `gimenez` (Bang como complementaria); `r5` |
| **Módulo VI** · Psicología y políticas públicas | `mod6`; 18 `rydel` (De Lellis, Saforcada y Mozobancyk como complementaria), 19 `stolkiner`, 20 `alfaro` (Montero como complementaria), 21 `chavez`; `r6` |
| **Cierre** | `cierre`, `chuleta` (un autor por renglón y tabla de confusiones), `simulacro` (20 preguntas con contador y escala oficial), `glosario`, `bibliografia`, pie |

### Anatomía de cada bloque

Cada bloque es un autor o un texto, en este orden:

1. Encabezado con chips: año, tipo de texto, prioridad para el parcial (★★★/★★/★) y, si corresponde, `provisorio`.
2. **Esencia** (`.esencia`): uno o dos párrafos con la lectura condensada (tesis, conceptos clave, listas y números que se preguntan). Cuenta el contenido, no anuncia de qué trata.
3. Contexto y El problema.
4. **Frase-ancla** (`.ancla`): una mnemotecnia o sigla, para no confundir autores.
5. Uno o dos scrollies con diagrama SVG.
6. **Ficha del texto**, con seis casilleros.
7. Caso (`.call.caso`, con la clase `ficticio` si es ilustrativo).
8. Recuadros: Trampa (`.call.trampa`), En el parcial (`.call.parcial`), Anticipación, Recontextualización, Nota, Complementaria (`.call.compl`) y Provisorio (`.call.prov`).
9. Citas con ⚑ o ≈.
10. Errores frecuentes.
11. **Práctica para el parcial** (`.quiz`): V/F y múltiple opción interactivas (se marca la opción y se abre la justificación), más preguntas de desarrollo con respuesta modelo en `<details class="preg">`.
12. Fuentes del bloque.

Cada repaso trae flashcards (`details.flash`), una tabla «¿de quién es?» y un mini-quiz mixto.

**Cifras:** 21 bloques, 38 diagramas, 297 preguntas V/F o de múltiple opción (190 V/F: 103 F y 87 V; 107 de múltiple opción: a 24, b 37, c 25, d 21) y 48 preguntas de desarrollo.

## 4. Decisiones

**Orden.** Se siguen los módulos del programa y, dentro de cada uno, el orden de la bibliografía. Se eligió, entre tres opciones, (módulos→autores, A-Z, por parcial).

**Prioridades.** Salen del análisis de parciales y exámenes de 2021, 2022 y otros sin fecha (formato, trampas, frecuencia por autor). Los textos nuevos en el programa 2026 llevan ★ «sin datos».

Trampas detectadas en esas pruebas:

- autor cambiado;
- negación insertada;
- absolutos;
- número o nombre mal puesto en una tipología;
- categorías mezcladas;
- casos para aplicar.

**Autores que salieron del programa** (Spink, Morales Calatayud, Sempol) no tienen bloque propio. Las preguntas de niveles de atención y de prevención, que antes se hacían con Morales Calatayud, pasaron a Rydel et al.

**Claves de examen que parecen erradas.** Se explican en el sitio sin usarlas en los quizzes:

- la «asistencia» como clave del enfoque de derechos;
- «subjetividades hegemónicas similares en distintos contextos»;
- el ciclo «secuencial en todas las políticas»;
- un ítem que daba la Ley 19.529 como no reglamentada. Sí se reglamentó, por el Decreto 331/019.

**Internación involuntaria (Ley 19.529, art. 30).** Existe, es restringida y no requiere consentimiento familiar. «Sin internaciones compulsivas» es falso. Así lo resolvió el conjunto de preguntas corregidas en clase.

**Movilidad regulada en el SNIS.** El período mínimo de permanencia en un prestador cambió con los años: el sitio no da un número.

**Plazo de cierre de los monovalentes.** El art. 38 decía 2025 en el texto original. La Ley 20.446 (16/12/2025) lo pasó a 2029. Las dos fechas figuran en `marco-sm`.

**JUNASA.** Se mantiene el nombre aunque la unidad ejecutora cambió de nombre en 2020 y en 2025, porque así la llaman la bibliografía y los exámenes. Hay una nota en el bloque.

**Tono.** Rioplatense, cercano y serio, con frases-ancla y siglas por autor (decisión tomada al encargar el sitio). Los casos inventados están rotulados «ilustrativo».

## 5. Datos no confirmados o en conflicto

**Textos cotejados con el original (segunda iteración, noviembre de 2026).** Las citas pasaron a ⚑ con página y la referencia se corrigió con los datos del PDF:

- **Fleury (2002):**
  - Se cotejó con *Umbrales* 11, CIDES-UMSA, La Paz, septiembre de 2002, pp. 189-218. El artículo está fechado en junio de 1999 (curso INDES-BID) y el programa dice 2003; el sitio aclara las tres fechas.
  - Listas confirmadas: 5 conceptualizaciones, 6 dimensiones, 5 determinantes, 5 dimensiones de la ciudadanía y **8** tensiones (no «siete más una»).
  - La meta-política es de Santos (1993), y de Boaventura Santos viene también la distinción entre desigualdad y exclusión.
- **Repetto, Filgueira y Papadopulos (2006):**
  - INDES-BID, Washington, mimeo. El año sale del programa y de los metadatos del PDF.
  - La paginación sigue el número impreso arriba de cada hoja: la hoja 2 del PDF es la p. 1.
  - El texto define el «déficit democrático» (p. 30), lo que respalda la pregunta 19 del simulacro.
- **Subirats et al. (2008):**
  - Ariel, caps. 1 y 2, pp. 17-47.
  - Confirmados los 8 elementos (a-h, pp. 38-41), las 3 corrientes (p. 17) y los 3 modelos de Mény y Thoenig (pp. 18-19). La tabla seguía otro orden y ahora sigue el del libro.
- **Coll-Planas y Solà-Morales (2019):**
  - Versión castellana: Ajuntament de Terrassa, UVic-UCC y CEPS, trad. L. Martínez López, ISBN 978-84-15421-12-2.
  - Es «coeficiente de opresión», no «de discriminación».
  - La guía dice «finales de la década de 1990» y en la misma frase cita a Crenshaw (1989). Esa inconsistencia es del propio texto y se explica en una nota.
  - **«Teoría y estrategia» no figura en la guía:** viene de las claves de examen. La clave oficial de EX22 n.º 6 no está confirmada.
- **Buglioli, Severi, Ribero y Schenck (2019):**
  - Cap. 11, pp. 547-601, Cebes, en portugués: las citas llevan «(traducción nuestra)». El tercer autor es **Víctor Ribero**, no «Ribeiro».
  - Se sacó la `.call.prov`.
  - Las metas pesan el 10 % de lo que los prestadores reciben del FONASA según el capítulo (citando a la JUNASA) y ≈ 8 % según la OPS 2021. El SVG muestra el número de la OPS.
- **Fernández Castrillo (2017):**
  - Cap. 6, pp. 95-113. Es un texto descriptivo.
  - Los límites del plan 2011 salen de sus artículos de 2014 y 2018.
  - La crítica de la CPU («rol pasivo») y «primera oportunidad para psicólogos» **no están en el capítulo**: quedan como claves de examen y el bloque lo aclara.
  - El año de la CATP (2005) es el que da la autora.
  - El título del libro no se pudo confirmar, porque el PDF no tiene colofón; se mantiene el de los resúmenes del curso.
  - El capítulo complementario «Salud mental y políticas públicas» sigue sin consultarse.
- **Giménez (2014/2015):**
  - Se revisó con el capítulo escaneado (pp. 249-263) y dejó de ser provisorio.
  - El jarrón es la frase de un usuario entrevistado (p. 258, apartado «¿Integración real o decorativa?»).
  - Los tres interrogantes finales (TAP) son: carácter emancipatorio, relación de los colectivos con el Estado y construcción de colectivos.
  - La «escalera» didáctica se reemplazó por las gradaciones que retoma el autor: formar, tener y tomar parte; fin y medio; Arnstein; Brager y Specht.
  - El año sigue sin resolver, porque el escaneo no trae portada: el catálogo dice 2014 y el programa, 2015. El chip queda en 2015.
- **Giorgi (2006):** según el programa, se publicó en el Seminario *Drogas y exclusión social*, Encare / RIOD Nodo Sur, Montevideo: Ed. Atlántica.
- **Abramovich:** el bloque decía que los derechos «no dictan el contenido». El texto dice que inciden en contenidos, orientación, elaboración e implementación (p. 44). Se corrigió.

**Siguen sin consultarse:**

- **Bang (2011):** el sitio de la revista está caído. Se resumió desde la versión de 2009 y desde revisiones. El volumen figura como 2(3) o 3(2) según la fuente.
- **De Lellis y Di Nella (2007), De Lellis, Saforcada y Mozobancyk (2010), Montero (2012):** no se consiguieron. Las complementarias lo aclaran y no inventan contenido.
- **Bottomore, ciudadanía formal y sustantiva:** figura como «lectura habitual», sin verificar en el texto. No está en Fleury.
- **Cannabis:** según las diapositivas del curso, la complementaria es «OUD/SND, *Segunda evaluación de la ley 19.172*», no el informe del IRCCA. Ese documento no se consiguió.

**Plan 2011, topes de sesiones:**
- el decreto, según lo sintetiza Castrillo: Modo 1 = 16 sesiones y Modo 2 = 48;
- el cuadro de derechos y beneficios del MSP que ella misma reproduce: 12 y 24.

El sitio usa 16/48/144 para adultos y 12/24 para niños. Falta cotejarlo con el decreto en IMPO.

**Plan Nacional de Salud Mental 2020-2027.** Se elaboró en seis áreas temáticas, pero el texto aprobado ordena sus líneas de trabajo de otra forma: rectoría y gobernanza, intersectorialidad, promoción y prevención, atención, gestión humana y capacitación, y sistemas de información. Las dos listas figuran en `marco-sm`, aclaradas, y salen del PDF oficial (cap. 2 y cap. 8-9).

**Bloques `provisorio` porque son nuevos en el programa** (no hay preguntas de examen; el contenido sale del texto original público):

- `plan-diversidad`
- `lopez-gomez`
- `rydel` (el artículo no define los niveles de prevención: se usaron las definiciones clásicas y se avisa)

**Fechas y páginas que difieren del programa:**

- García Prince: el PDF dice San Salvador, 2008; el programa dice Costa Rica.
- Rodríguez et al.: se publicó en 2012 en *Vulnerabilidad y exclusión*, Uruguay Social vol. 5, MIDES-DINAPS y FCS-Udelar, pp. 239-248. Las citas son de la ponencia de octubre de 2011.
- Alfaro y Martin: número de 2015 publicado en enero de 2016; se usa 2016.
- Rydel et al.: el programa dice pp. 129-154 y el PDF, 132-158.
- Chávez y Piquinela: el programa dice pp. 87-98 y el PDF, 88-99. Se cita según el PDF.

**IRCCA 2025:** se usó el informe «Mercado regulado del cannabis al 31/12/25». El informe da dos cifras distintas de clubes (457 y 557), así que el número se omitió.

**Anzalone:** el cap. 6 dice que antes de 2005 nadie participaba en la conducción de los efectores. El cap. 7 menciona mutualistas que ya tenían representantes de trabajadores y usuarios. Se usó la frase del cap. 6, que es la que se pregunta.

## 6. Pendiente

- Siguen provisorios `plan-diversidad`, `lopez-gomez` y `rydel`: revisarlos cuando se consigan los textos del curso.
- De Lellis: las diapositivas destacan que la evaluación participativa examina la distribución del poder y que transferir buenas prácticas exige considerar redes, liderazgos y resistencias. Cotejarlo con el artículo antes de sumarlo.
- No hay retratos de los autores: son contemporáneos y no hay imágenes con licencia libre.

## 7. Diseño

**Paleta «expediente público».** Papel de oficio `#f4f0e7`, tinta pizarra `#1c2321` y un acento por módulo:

| Variable | Color | Módulo |
|---|---|---|
| `--c1` | petróleo | Módulo I |
| `--c2` | terracota | Módulo II |
| `--c3` | ciruela | Módulo III |
| `--c4` | verde | Módulo IV |
| `--c5` | ocre | Módulo V |
| `--c6` | índigo | Módulo VI |

Además: rojo `--red` para trampas y alertas, y dorado `--gold` para prioridad. Cada sección lleva la clase `m1`…`m6`, que fija `--mc` (color del módulo) y `--ms` (versión suave).

**Tipografías** (Google Fonts, con caída a Georgia / system-ui):

- **Fraunces** para títulos;
- **Source Serif 4** para el cuerpo;
- **IBM Plex Sans** para etiquetas y diagramas.

**Barra superior.** Marca, botones de módulo (I-VI) que se encienden con el color del módulo actual, módulo y sección en curso, tema, índice y barra de progreso.

**Modo oscuro.** Sigue a `prefers-color-scheme` y además tiene un botón; la elección se guarda en `localStorage` (`arti4-theme`) dentro de `try/catch`.

**Móvil (≤ 900 px).** El diagrama queda fijo arriba (máx. 50 vh) y los pasos pasan por debajo. Los botones de módulo se ocultan en ≤ 820 px.

**Alturas en `--vh`, no en `vh`.** Pasos, diagrama fijo, portada y portadillas usan `calc(var(--vh,1vh)*N)`. `--vh` se fija en el `<script>` del `<head>` con `innerHeight/100` y sólo se recalcula si cambia el ancho (rotación). Motivo: con los pasos medidos en `vh`, que la barra del navegador del iPad aparezca u oculte cambiaba el alto de todos los pasos y la página «saltaba» varias secciones mientras se scrolleaba. Medido en Chrome emulado a 820×1180 con −60 px de alto: la última sección se corría 8253 px antes y 0 px después (también a 1180×820). No usar `vh` nuevo en elementos dentro del flujo.

## 8. Cómo funciona el código

- **Scrollytelling** (`.scrolly`, o `.scrolly flip` con el diagrama a la izquierda): pasos `.step > .sc` y figura `.fig > .frame > svg`.
  - Cada elemento con `data-s="N"` recibe `.on` cuando el paso activo es ≥ N.
  - `data-off="N"` + `.fade` atenúa desde N.
  - Un trazo `.draw` con `pathLength="1"` se dibuja con su propio `data-s` o con el de su grupo.
  - El paso activo es el último cuyo borde superior pasó el 58 % de la altura (78 % en móvil).
  - **Invariante:** el `data-s` máximo no puede superar la cantidad de pasos. Lo verifica `check.py`.
- **Vocabulario SVG:**
  - Cajas: `.box .boxs .b1…b6 .bv`. Líneas: `.ln .lnd .lg .l1…l6 .lv`. Rellenos: `.f1…f6 .fv .fi .fi2 .fg`.
  - Texto: `.ti .sm .xs .ser`, con color `.t1…t6 .tv .tc`.
  - Flechas: `#ar #ar1…#ar6 #arv #arg`, definidas al inicio del `<body>`.
- **Quiz:**
  - `.qi.vf` o `.qi.mo` con `data-a` (la clave: V, F o la letra). Cada botón lleva `data-k`.
  - Al elegir una opción se marcan la acertada y la errada, y se abre `details.qa`.
  - Un `.score` dentro de un `.quiz` cuenta aciertos. Si el quiz tiene 20 preguntas, da la calificación con la escala oficial.
- **Índice:** se genera con `data-toc`, agrupado por `data-parte` (0 intro, 1-6 módulos, 7 cierre), y muestra las estrellas de prioridad del chip `.chip.prio`.

## 9. Verificación

Desde la raíz del proyecto:

```bash
python3 -I doc/tools/check.py
python3 -I doc/tools/figs_preview.py          # o: ... figs_preview.py dark
for f in doc/tools/out/figs_*.html; do google-chrome --headless=new --no-sandbox --hide-scrollbars \
  --window-size=1360,2000 --virtual-time-budget=3000 --screenshot="${f%.html}.png" "file://$PWD/$f"; done
node doc/tools/cdp.mjs "file://$PWD/index.html" doc/tools/out/d 1400 900 "fleury:2500" "simulacro:400"
node doc/tools/cdp.mjs "file://$PWD/index.html" doc/tools/out/m 390 844 "subirats:2000"
```

`cdp.mjs` necesita Node ≥ 22 y `google-chrome`. Cada argumento es `idDeSección:desplazamientoEnPx`. A 390 px, `scrollWidth` tiene que ser igual a `innerWidth`.

`check.py` también verifica que cada pregunta V/F o de múltiple opción tenga una clave `data-a` que coincida con algún `data-k` y con el comienzo de su justificación.
