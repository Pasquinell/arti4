# Pendientes · Arti IV

Punto de partida para una sesión nueva. Leé esto primero y después `doc/README.md`, que describe la estructura del sitio, el diseño, el código y la verificación.

Estado al 9/11/2026:

- `index.html` está **terminado y verificado en local**: 21 bloques, 38 diagramas, 286 preguntas V/F o de múltiple opción, 48 de desarrollo y un simulacro de 20.
- **Todavía no está publicado.** Falta crear el repo (punto 1).
- Ocho bloques o recuadros se armaron sin el texto original (punto 2).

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
| `evaluaciones/` | Parciales y exámenes 2021-2022 y sin fecha. Gitignored. |
| `doc/privado/exam_map.md` | **Lo más valioso.** Análisis de los exámenes reales: formato, trampas, prioridad de cada texto, unas 150 preguntas reales con su clave, las 35 ideas que más rinden y la tabla de confusiones entre autores. Gitignored. |
| `doc/privado/notas/m1.md`…`m6.md` | Notas de cada módulo: qué se verificó y dónde, datos en conflicto, preguntas reales reutilizadas, fuentes web. |
| `doc/privado/review.md` | Revisión final de contenido. Las 11 correcciones ya están aplicadas. |
| `doc/privado/SPEC.md` | Especificación con la que se redactó cada módulo: anatomía del bloque, plantillas HTML y vocabulario SVG. |

**Sugerencia:** guardá los textos nuevos en `fuentes/2026/`. Así quedan fuera de git sin tocar el `.gitignore`.

---

## 1. Publicar (no se hizo todavía)

1. **Vos:** creá en github.com, con la sesión de **Pasquinell**, un repo **vacío** llamado `arti4`, sin README, `.gitignore` ni licencia.
2. Desde `arti4/`, correr:

   ```bash
   git init -b main
   git remote add origin git@github-pasquinell:Pasquinell/arti4.git   # nunca github.com ni HTTPS
   git config user.email          # tiene que decir purbanir@gmail.com
   git status                     # no deben aparecer fuentes/, evaluaciones/, prompt.md ni doc/privado/
   git add . && git commit -m "Sitio de estudio Arti IV" && git push -u origin main
   ```

3. **Vos:** activá Pages en *Settings → Pages → `main` / (root)*. URL: `https://pasquinell.github.io/arti4/`.

No toques la configuración de git de la máquina.

---

## 2. Textos que faltan y qué hacer con cada uno

Están ordenados por impacto en el parcial. «≈ → ⚑» significa: cotejar las citas con el original, poner página y cambiar la marca a literal. Si una cita no aparece así en el texto, reescribirla o sacarla.

### 2.1 Prioridad alta (textos ★★★ o ★★ sin original)

#### Fleury, S. (2003). *Políticas sociales y ciudadanía*. *Umbrales* 11, CIDES-UMSA

- **Bloque:** `#fleury` (n.º 2). Es el autor más preguntado del curso.
- **Situación:** todo sale de resúmenes. Las citas van con ≈ y la editorial y el año están en duda (INDES-BID; otra fuente dice 1999).
- **Qué hacer con el texto:**
  - Pasar las citas de ≈ a ⚑.
  - Confirmar las **cinco conceptualizaciones** (finalísticas, sectoriales, funcionales, operacionales, relacionales), las seis dimensiones y los cinco determinantes del campo. Son preguntas de examen con números: un error acá cuesta puntos.
  - Verificar «campo de lucha», «principio de justicia», «desmercantilización», «"política" + "social" = contradicción» y la distinción entre exclusión y desigualdad.
  - Corregir la referencia en las Fuentes del bloque y en `#bibliografia`.

#### Coll-Planas, G. y Solà-Morales, R. (2019). *Guía para incorporar la interseccionalidad en las políticas locales*

- **Bloque:** `#coll-planas` (n.º 9). Apareció en todos los parciales de la primera mitad.
- **Situación:** el original está en catalán y no se pudo descargar. Las citas van con ≈ y salen de resúmenes.
- **Qué hacer con el texto** (en la versión castellana que use el curso):
  - Pasar las citas de ≈ a ⚑.
  - Verificar los **tres modelos** (monofocal, discriminación múltiple, interseccional) y que se define como «teoría y estrategia».
  - Verificar el rechazo del «coeficiente», las dos simplificaciones («ciudadanía en general» y un solo eje) y las fases de aplicación: diagnóstico participativo y evaluación en dos dimensiones.
  - Decidir si se agrega el origen histórico. Hoy se omite porque un resumen dice «fines de los 90», que choca con Crenshaw (1989).

#### Repetto, F., Filgueira, F. y Papadopulos, J. (2006). «La política» de la política social latinoamericana

- **Bloque:** `#repetto` (n.º 5).
- **Situación:** el original no está en línea. Las citas van con ≈ y la editorial «INDES-BID, Washington» no está verificada.
- **Qué hacer con el texto:**
  - Pasar las citas de ≈ a ⚑.
  - Verificar «extrae, entrega, regula», la definición de política social por el **riesgo social** (y que no es «únicamente» eso) y el régimen de bienestar (Estado, mercado, familia, comunidad).
  - Verificar los actores en escenarios formales e informales y el «déficit democrático». El simulacro (preg. 19) depende de esto último.

#### Subirats, J. et al. (2008). *Análisis y gestión de políticas públicas*, caps. 1 y 2

- **Bloque:** `#subirats` (n.º 6).
- **Situación:** no se consultó el libro. Dos citas van con ≈ y sin página.
- **Qué hacer con el texto:**
  - Paginar las citas y pasarlas a ⚑.
  - Verificar la definición de política pública, sus **ocho elementos constitutivos** y las **tres corrientes** (teoría del Estado, funcionamiento de la acción pública, evaluación).
  - Verificar los modelos de Mény y Thoenig.

#### Fernández Castrillo, B. (2017). *Texto, pretexto y contexto de las innovaciones en política de salud mental en el Uruguay progresista*. CSIC

- **Bloque:** `#castrillo` (n.º 14).
- **Situación:** se armó con resúmenes y con dos artículos de la autora (2014 y 2018).
- **Qué hacer con el texto:**
  - Verificar la balanza avances/límites del plan 2011.
  - Verificar la crítica de la CPU al plan («rol pasivo»). Hoy va con ≈ y sale sólo de claves de examen.
  - Verificar si «primera oportunidad para psicólogos» es de la autora. En su texto de 2014 dice que es la primera vez que se incorpora oficialmente a trabajadores sociales.
  - Verificar el año de convocatoria de la CATP (2005 según Castrillo; el plan 2011 la ubica en el plan de 1986).
  - Agregar citas ⚑.
- **Complementaria:** el capítulo «Salud mental y políticas públicas» (2017) tampoco se consultó. Su `.call.compl` resume el artículo de 2018 como aproximación: reescribirlo con el capítulo.

#### Buglioli, Severi, Ribeiro y Schenck (2019). «Uruguai», en *Sistemas híbridos de saúde*. CEBES

- **Bloque:** `#sistema-salud` (n.º 13). Tiene un `.call.prov` (el recuadro rojo punteado) sin chip.
- **Situación:** el PDF de cebes.org.br da 404. Lo atribuido a los autores sale de resúmenes; el resto, de la OPS 2021 y de las leyes.
- **Qué hacer con el texto:**
  - Verificar lo que se les atribuye: FONASA, JUNASA, ASSE, FNR, PIAS, los tres ejes (atención, gestión, financiamiento) y los tres espacios de participación.
  - Confirmar las iniciales de los autores.
  - Si todo cierra, sacar el `.call.prov`.
  - Verificar el período mínimo de permanencia en un prestador (movilidad regulada). Hoy el sitio no da un número porque cambió con los años.

### 2.2 Bloques marcados `provisorio` (chip rojo en el encabezado)

#### Giménez, L. (2015). «¿Como un jarrón? Participación de usuarios en la reforma de la salud». Trilce, pp. 249-263

- **Bloque:** `#gimenez` (n.º 17).
- **Situación:** se armó con el resumen de una ponencia del autor sobre el mismo tema. Leer el «jarrón» como participación decorativa es **interpretación nuestra del título**, y así está rotulado en la frase-ancla, en el paso 4 del diagrama y en el desarrollo. La «escalera de poder» del segundo diagrama es una síntesis didáctica propia.
- **Qué hacer con el texto:**
  - Confirmar o corregir la metáfora y los argumentos.
  - Reemplazar las citas de la ponencia por citas del capítulo.
  - Revisar si la escalera sigue sirviendo o si el autor propone su propia tipología.
  - La cita de Rebellato y Giménez sobre autonomía (≈) salió de un TFG: verificarla.
  - Aclarar el año: el programa dice 2015 y el catálogo, 2014.
  - Sacar el chip y el `.call.prov`.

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
| IRCAA/IRCCA (2025), regulación del cannabis | `#subirats` | Se usó el informe «Mercado regulado del cannabis al 31/12/25» (OUD/IRCCA). Confirmar que es el documento del programa. El informe da dos cifras de clubes (457 y 557) y se omitieron. |

### 2.4 Datos sueltos a confirmar (no requieren texto nuevo)

- **Giorgi (2006):** en qué publicación salió. Se usó una copia sin fecha del INAU.
- **Rodríguez et al.:** el texto hallado es la ponencia del 26/10/2011. El chip dice 2012, como el programa.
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
