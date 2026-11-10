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
| `.gitignore` | Excluye `fuentes/`, `evaluaciones/`, `prompt.md`, `doc/tools/out/` y `doc/privado/`. |
| `README.md` | Presentación del repo y créditos. |
| `PENDIENTE.md` | Qué falta (publicación, textos por conseguir) y qué hacer con cada texto. Punto de partida para otra sesión. |
| `doc/privado/` | **No se publica** (gitignored): análisis de exámenes (`exam_map.md`), notas por módulo, especificación de redacción y revisión final. |
| `doc/tools/check.py` | Chequeos estáticos: balance de etiquetas, `data-s` vs. pasos, ids duplicados, enlaces `#` rotos, imágenes ausentes. |
| `doc/tools/figs_preview.py` | Genera páginas con todos los diagramas en estado final (claro u oscuro). |
| `doc/tools/cdp.mjs` | Chrome headless por DevTools: scroll real, capturas, errores de JS y desborde horizontal. Admite `CDP_PORT` y `CHROME_PROFILE` para correr varias pruebas a la vez. |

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
2. Contexto y El problema.
3. **Frase-ancla** (`.ancla`): una mnemotecnia o sigla, para no confundir autores.
4. Uno o dos scrollies con diagrama SVG.
5. **Ficha del texto**, con seis casilleros.
6. Caso (`.call.caso`, con la clase `ficticio` si es ilustrativo).
7. Recuadros: Trampa (`.call.trampa`), En el parcial (`.call.parcial`), Anticipación, Recontextualización, Nota, Complementaria (`.call.compl`) y Provisorio (`.call.prov`).
8. Citas con ⚑ o ≈.
9. Errores frecuentes.
10. **Práctica para el parcial** (`.quiz`): V/F y múltiple opción interactivas (se marca la opción y se abre la justificación), más preguntas de desarrollo con respuesta modelo en `<details class="preg">`.
11. Fuentes del bloque.

Cada repaso trae flashcards (`details.flash`), una tabla «¿de quién es?» y un mini-quiz mixto.

**Cifras:** 21 bloques, 38 diagramas, 286 preguntas V/F o de múltiple opción (181 V/F: 96 F y 85 V; 105 de múltiple opción con las claves a-d repartidas) y 48 preguntas de desarrollo.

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

**Textos que no se pudieron leer en el original.** Su contenido sale de resúmenes de cátedra o de estudiantes y de fuentes secundarias:

- **Fleury (2003):** no se pudo cotejar el texto: citas con ≈. Se cita la edición del programa (*Umbrales*, 11, CIDES-UMSA); circuló antes como material del INDES-BID (otra fuente lo fecha en 1999). Buscar esa edición para pasar las citas a ⚑.
- **Repetto, Filgueira y Papadopulos (2006):** editorial INDES-BID sin verificar. Citas con ≈.
- **Subirats et al. (2008):** citas con ≈, sin página.
- **Coll-Planas y Solà-Morales (2019):** la guía original está en catalán y no se pudo descargar. Citas con ≈. No se indica década de origen de la interseccionalidad: un resumen dice «fines de los 90», lo que no cuadra con Crenshaw (1989).
- **Buglioli et al. (2019):** el PDF de CEBES da 404. Lleva `.call.prov` y se completó con la OPS y las leyes.
- **Fernández Castrillo (2017):** se usaron el resumen y dos artículos de la autora (2014 y 2018). El capítulo complementario no se consultó.
- **Giménez (2015):** bloque `provisorio`. Se usó el resumen de una ponencia de 2015 sobre el mismo tema. Leer el «jarrón» como participación decorativa es nuestra interpretación del título, y el sitio lo dice. El catálogo del libro dice 2014.
- **Bang (2011):** el sitio de la revista está caído. Se resumió desde la versión de 2009 y desde revisiones. El volumen figura como 2(3) o 3(2) según la fuente.
- **De Lellis y Di Nella (2007), De Lellis, Saforcada y Mozobancyk (2010), Montero (2012):** no se consiguieron. Las complementarias lo aclaran y no inventan contenido.
- **Bottomore, ciudadanía formal y sustantiva:** figura como «lectura habitual», sin verificar en el texto.
- **Crítica de la CPU al plan 2011 («rol pasivo»):** sólo aparece en claves de examen. Va con ≈.

**Bloques `provisorio` porque son nuevos en el programa** (no hay preguntas de examen; el contenido sale del texto original público):

- `plan-diversidad`
- `lopez-gomez`
- `rydel` (el artículo no define los niveles de prevención: se usaron las definiciones clásicas y se avisa)
- `gimenez`

**Fechas y páginas que difieren del programa:**

- García Prince: el PDF dice San Salvador, 2008; el programa dice Costa Rica.
- Rodríguez et al.: el texto hallado es la ponencia de octubre de 2011; se mantiene 2012, como el programa.
- Alfaro y Martin: número de 2015 publicado en enero de 2016; se usa 2016.
- Rydel et al.: el programa dice pp. 129-154 y el PDF, 132-158.
- Chávez y Piquinela: el programa dice pp. 87-98 y el PDF, 88-99. Se cita según el PDF.

**IRCCA 2025:** se usó el informe «Mercado regulado del cannabis al 31/12/25». El informe da dos cifras distintas de clubes (457 y 557), así que el número se omitió.

**Anzalone:** el cap. 6 dice que antes de 2005 nadie participaba en la conducción de los efectores. El cap. 7 menciona mutualistas que ya tenían representantes de trabajadores y usuarios. Se usó la frase del cap. 6, que es la que se pregunta.

## 6. Pendiente

- Cuando lleguen los textos 2026 de la bibliografía: revisar los bloques provisorios y los de la lista anterior. Si se confirma la letra de las citas ≈, pasarlas a ⚑.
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
