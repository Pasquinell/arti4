# Pendientes · Arti IV

Punto de partida para una sesión nueva. Leé esto primero y después `doc/README.md`, que describe la estructura del sitio, el diseño, el código y la verificación.

Estado al 10/11/2026:

- `index.html` está **terminado y verificado en local**: 21 bloques, 38 diagramas, 297 preguntas V/F o de múltiple opción, 48 de desarrollo y un simulacro de 20.
- Segunda iteración hecha: cada bloque tiene un párrafo de **esencia**, y siete textos se cotejaron con el original (Fleury, Repetto, Subirats, Coll-Planas, Buglioli et al., Fernández Castrillo y Giménez). Qué se confirmó y qué se corrigió: `doc/README.md` §5.
- **Todavía no está publicado.** El repo local ya existe (`main`); falta el remote y el push (punto 1).
- Quedan tres bloques provisorios y algunos datos sueltos (punto 2).

---

## 0. Contexto mínimo

- **Qué es.** Un sitio de estudio no oficial para *Articulación de saberes IV: Estado, sociedad y políticas públicas* (Psicología, Udelar, programa 2026). Es un scrollytelling de una sola página, en español rioplatense, con un bloque por autor y ordenado por módulo (I-VI).
- **Objetivo.** Aprobar el parcial individual: 20 preguntas de múltiple opción y V/F, se aprueba con 12. También aplicar los conceptos en el parcial grupal. Tiene que ser fácil de recordar: cada autor tiene una frase-ancla o sigla, y hay tablas para no confundir autores.
- **Reglas.**
  - No inventar datos, fechas ni citas.
  - Marcar las citas como ⚑ (literal verificada) o ≈ (paráfrasis).
  - Decir con reserva lo que no está confirmado y anotarlo en `doc/README.md` §5.
  - No citar `fuentes/` ni `evaluaciones/` en el sitio.
  - Respetar la temporalidad didáctica: nada se explica con conceptos de un módulo posterior sin un recuadro de Anticipación.
- **Cómo editar.** Se edita `index.html` directamente. Las partes con las que se armó ya no existen. Las plantillas HTML de cada componente y el vocabulario SVG están en `doc/privado/SPEC.md` y en `doc/README.md` §8.

### Material de trabajo (local, no se publica)

| Ruta | Qué es |
|---|---|
| `fuentes/` | Resúmenes de estudiantes de años anteriores (3 PDF). Gitignored. |
| `fuentes_que_faltaban/` | Originales de la segunda iteración: Fleury, Repetto, Subirats, Coll-Planas, Buglioli et al., Castrillo y Giménez (escaneo), más diapositivas del curso de las clases 1 del módulo I y 1-2 del módulo II. Gitignored. Con derechos de autor: no se publica ni se cita por nombre de archivo. |
| `evaluaciones/` | Parciales y exámenes 2021-2022 y sin fecha. Gitignored. |
| `doc/privado/exam_map.md` | **Lo más valioso.** Análisis de los exámenes reales: formato, trampas, prioridad de cada texto, unas 150 preguntas reales con su clave, las 35 ideas que más rinden y la tabla de confusiones entre autores. Gitignored. |
| `doc/privado/notas/m1.md`…`m6.md` | Notas de cada módulo: qué se verificó y dónde, datos en conflicto, preguntas reales reutilizadas, fuentes web. |
| `doc/privado/review.md` | Revisión final de contenido. Las 11 correcciones ya están aplicadas. |
| `doc/privado/SPEC.md` | Especificación con la que se redactó cada módulo: anatomía del bloque, plantillas HTML y vocabulario SVG. |

**Sugerencia:** guardá los textos nuevos en `fuentes/` o en `fuentes_que_faltaban/`. Las dos carpetas ya están en el `.gitignore`.

---

## 1. Publicar (no se hizo todavía)

El repo local ya existe, con un primer commit en `main`. Ese commit quedó firmado con la cuenta de trabajo, porque todavía no había remote.

1. **Vos:** creá en github.com, con la sesión de **Pasquinell**, un repo **vacío** llamado `arti4`, sin README, `.gitignore` ni licencia.
2. Desde `arti4/`, correr:

   ```bash
   git remote add origin git@github-pasquinell:Pasquinell/arti4.git   # nunca github.com ni HTTPS
   git config user.email          # tiene que decir purbanir@gmail.com; si no, parar
   git status                     # no deben aparecer fuentes/, fuentes_que_faltaban/, evaluaciones/, prompt.md ni doc/privado/
   git add . && git commit -m "…"
   git rebase -r --root --exec 'git commit --amend --no-edit --reset-author'   # reescribe el autor de todos los commits (solo antes del primer push)
   git log --format='%an <%ae>'   # todos: Pasquinell <purbanir@gmail.com>
   git push -u origin main
   ```

3. **Vos:** activá Pages en *Settings → Pages → `main` / (root)*. URL: `https://pasquinell.github.io/arti4/`.

No toques la configuración de git de la máquina.

---

## 2. Textos que faltan y qué hacer con cada uno

Están ordenados por impacto en el parcial. «≈ → ⚑» significa: cotejar las citas con el original, poner página y cambiar la marca a literal. Si una cita no aparece así en el texto, reescribirla o sacarla.

### 2.1 Textos ya cotejados (segunda iteración)

Fleury, Repetto, Subirats, Coll-Planas, Buglioli et al., Fernández Castrillo y Giménez ya se cotejaron con el original: el detalle está en `doc/README.md` §5. Quedan abiertos:

- **Coll-Planas:** la clave oficial de EX22 n.º 6 («teoría y estrategia»). Esa expresión no está en la guía.
- **Fernández Castrillo:**
  - Confirmar el título del libro, porque el PDF no tiene colofón.
  - Conseguir el capítulo complementario «Salud mental y políticas públicas» (2017) y reescribir su `.call.compl`.
  - La crítica de la CPU y «primera oportunidad para psicólogos» no están en el capítulo y quedan como claves de examen.
- **Giménez:** el año (2014 según el catálogo, 2015 según el programa), el título del libro y la editorial. El escaneo no trae portada.
- **Plan 2011:** los topes de sesiones son 16/48 según el decreto que sintetiza Castrillo, pero 12/24 en el cuadro del MSP. Cotejarlos con el decreto en IMPO.
- **De Lellis:** las diapositivas del curso destacan dos ideas que el bloque no tiene: la evaluación participativa examina la distribución del poder, y transferir buenas prácticas exige considerar redes, liderazgos y resistencias. Cotejarlas con el artículo (Revista IT, pp. 55-59) antes de sumarlas.
- **Diapositivas:** las del módulo I traen ideas de la clase que no están en las lecturas: las condiciones materiales de la ciudadanía social, la desmercantilización según Esping-Andersen y los tipos de Estado. Si se agregan, que sea con otra fuente.

### 2.2 Bloques marcados `provisorio` (chip rojo en el encabezado)

#### Intendencia de Montevideo (2026). *Plan por la Diversidad Afectiva, Sexual y de Género 2026-2030*

- **Bloque:** `#plan-diversidad` (n.º 10).
- **Situación:** el plan ya está publicado y se leyó el original. Es provisorio porque no figura en resúmenes ni en exámenes.
- **Qué hacer:** contrastar con lo que dé la cátedra (qué ejes o líneas se enfatizan) y agregar preguntas reales si aparecen. Después sacar el chip.

#### López-Gómez, Graña, Ramos y Benedet (2021). Política de prevención del embarazo en adolescentes. *RPSP* 45:e93

- **Bloque:** `#lopez-gomez` (n.º 12).
- **Situación:** se leyó el original (open access). Es provisorio por falta de datos de examen.
- **Qué hacer:** igual que con el plan de diversidad. Además, confirmar con el artículo la fecha de inicio de los servicios de IVE. Hoy dice «tras la Ley 18.987 de octubre de 2012».

#### Rydel, Dogmanas, Casal e Hidalgo (2022). El psicólogo en el primer nivel de atención. *PCS* 12(1)

- **Bloque:** `#rydel` (n.º 18).
- **Situación:** se leyó el original. Es provisorio porque el artículo **no define los niveles de prevención**: se usaron las definiciones clásicas, y así se avisa. Las preguntas de niveles de atención y de prevención de exámenes viejos (con Morales Calatayud, que salió del programa) se migraron a este bloque.
- **Qué hacer:**
  - Si la cátedra da material sobre niveles, verificar las definiciones.
  - Revisar la paginación: el programa dice 129-154 y el PDF, 132-158.
  - Sacar el chip.

### 2.3 Complementarios no conseguidos (recuadros `.call.compl`)

| Texto | Dónde está | Qué hacer |
|---|---|---|
| De Lellis y Di Nella (2007), *La perspectiva de DDHH en el campo de la salud mental* | `#schenck` | Hoy figura sólo como referencia, sin contenido. Resumirlo en un párrafo. |
| De Lellis, Saforcada y Mozobancyk (2010), «Gestión de salud positiva» | `#rydel` | Hoy se basa en ideas generales de los autores. Reescribirlo con el capítulo. |
| Montero (2012), «El concepto de intervención social…», *Rev. MEC-EDUPAZ* | `#alfaro` | El enlace del programa dio 403. Reescribirlo con el artículo. |
| Bang (2011), *Eä* 2(3) (otras fuentes dicen 3(2)) | `#gimenez` | Se resumió desde la versión de 2009 y desde revisiones. Verificar la tabla de etapas y el volumen. |
| Bottomore, en Marshall y Bottomore (1998) | `#fleury` | La distinción entre ciudadanía formal y sustantiva va como «lectura habitual». Verificarla en el texto. |
| OUD/SND (s. f.), *Regulación del mercado de cannabis en Uruguay. Segunda evaluación de la ley 19.172* | `#subirats` | Según las diapositivas del curso, esta es la complementaria, no el informe del IRCCA de 2025 que usa hoy el recuadro. Conseguirla y reescribir la `.call.compl`. |

### 2.4 Datos sueltos a confirmar (no requieren texto nuevo)

- **García Prince:** el PDF dice San Salvador, 2008; el programa dice Costa Rica. Se usó San Salvador.
- **Alfaro y Martin:** número de 2015 publicado en enero de 2016. Se usa 2016.
- **Chávez y Piquinela:** el programa dice pp. 87-98 y el PDF, 88-99.
- **JUNASA:** la unidad ejecutora cambió de nombre en 2020 y en 2025. Se mantiene «JUNASA», con una nota.

---

## 3. Cómo trabajar un texto nuevo (receta)

1. Leé el texto completo. Leé también la sección de ese autor en `doc/privado/exam_map.md` y la nota del módulo en `doc/privado/notas/mN.md`.
2. Ubicá el bloque en `index.html` con `grep -n 'id="<id>"' index.html` y leelo por rango de líneas.
3. Corregí contenido y citas (≈ → ⚑ con página). Si cambia una idea, buscá con grep si aparece en otro lado y alineá todas las apariciones:
   - la chuleta `#chuleta`;
   - la tabla de confusiones;
   - el simulacro `#simulacro`;
   - el glosario `#glosario`;
   - el repaso del módulo `#rN`.
4. Si el bloque era provisorio, sacá `<span class="chip prov">provisorio</span>` y el `<div class="call prov …">`.
5. Si agregás o cambiás preguntas, la clave va en `data-a` y cada opción en `data-k`. La justificación empieza con «Verdadero.», «Falso.» o la letra con paréntesis («c)»).
6. Si tocás un diagrama, el `data-s` máximo no puede superar la cantidad de pasos del scrolly.
7. Verificá:

   ```bash
   python3 -I doc/tools/check.py      # etiquetas, data-s, ids, enlaces, claves de las preguntas
   python3 -I doc/tools/figs_preview.py && python3 -I doc/tools/figs_preview.py dark   # y capturas (ver doc/README.md §9)
   node doc/tools/cdp.mjs "file://$PWD/index.html" doc/tools/out/m 390 844 "<id>:1500"   # 0 errores JS; scrollWidth = innerWidth
   ```

8. Actualizá `doc/README.md` §5 (sacá lo que quedó confirmado) y este archivo.
9. Publicá con `git add . && git commit -m "…" && git push`. Antes, revisá que `git config user.email` diga `purbanir@gmail.com`.
