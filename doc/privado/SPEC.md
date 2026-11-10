# SPEC · sitio «Arti IV» (para los agentes que redactan módulos)

Sitio de estudio NO oficial para **Articulación de saberes IV: Estado, sociedad y políticas públicas** (Facultad de Psicología, Udelar, Montevideo, 2026). Lectores: estudiantes de la materia (2.º-4.º año de Psicología), que la encuentran aburrida. Objetivo número uno: **aprobar el parcial individual** (20 preguntas de múltiple opción y V/F; se aprueba con 12) y poder aplicar los conceptos a ejemplos de políticas en el parcial grupal. Que sea **fácil de recordar**.

Directorio de trabajo: `S=/tmp/claude-1000/-home-pasqui-Projects-sandbox-ps-arti4/1a23f31c-9636-4939-bd8c-63cb181f4c79/scratchpad`.

## Insumos
- `$S/exam_map.md`: mapa de prioridades hecho a partir de exámenes reales. **Leelo primero.** Lo que más se pregunta va con más espacio, más preguntas y más mnemotecnias.
- `$S/txt/*.txt`: texto de los resúmenes de estudiantes de años anteriores (`ARTICULACION IV Joaqui-1.txt`, `MAS 4 Resumen MM.txt`, `Resumen-1.txt`) y de las evaluaciones (`EV_*.txt`). Grep por autor y leé por rangos. Son resúmenes, no la fuente: cuando dudes, verificá en la web.
- Los PDF originales están en `/home/pasqui/Projects/sandbox/ps/arti4/fuentes/` y `.../evaluaciones/` (sólo lectura).
- Web (WebSearch/WebFetch): para los textos que los resúmenes no cubren, buscá el texto original (casi todos son open access: artículos en SciELO/Redalyc, leyes en impo.com.uy, planes en gub.uy, OPS en paho.org, CEPAL en repositorio.cepal.org). Preferí la fuente original. Si no la encontrás, usá fuentes serias y marcá la reserva.

## Reglas de contenido (no negociables)
1. **No inventes datos, fechas, cifras ni citas.** Citas: `<span class="mk lit">⚑</span>` si es literal verificada (la viste en el original o en el resumen la transcribe entre comillas con página), `<span class="mk sus">≈</span>` si es paráfrasis fiel no verificada como literal. Si algo no está confirmado, decilo con reserva en el texto («según el resumen de cátedra…», «no pudimos confirmar…») y anotalo en tu archivo de notas.
2. **No se cita `fuentes/` ni los resúmenes por nombre** en el sitio. Se citan autores y obras originales. En «Fuentes de este bloque» van las obras originales y los enlaces web que usaste.
3. **Temporalidad didáctica**: no expliques una idea con un concepto que el lector todavía no vio en el recorrido (el orden es Módulo I → VI y, dentro de cada módulo, el orden de la lista). Si hace falta, usá un recuadro **Anticipación** (`.call.ant`) que diga dónde se ve después, con enlace `#id`. Para volver atrás y comparar, **Recontextualización** (`.call.rec`).
4. Bloques cuyo texto no está en los resúmenes y se armó con web: agregá el chip `<span class="chip prov">provisorio</span>` y un `.call.prov` breve («Armado con fuentes públicas; se revisará con el texto de la bibliografía»). Anotalo.
5. Español rioplatense (vos), claro, cercano pero serio. Frases cortas. Nada de relleno. Ejemplos uruguayos concretos (MIDES, SNIS, FONASA, ASSE, Plan Ceibal, ley de cannabis, etc.) cuando sirvan y estén verificados.
6. Hacé que se recuerde: una **frase-ancla** por autor, siglas o imágenes cuando haya listas (n tipos, n etapas), y una tabla o diagrama que muestre **en qué se diferencia de otros autores parecidos** (la confusión de autores es el error más caro en múltiple opción).

## Anatomía de cada bloque (un autor o texto = un bloque)
1. Encabezado: número, chips (año, tipo de texto, prioridad para el parcial `.chip.prio` con ★★★/★★/★, `provisorio` si aplica), título con el nombre del autor y la idea central.
2. `.cols2` con **Contexto** (`.card.ctx`: quién es, desde dónde escribe, cuándo) y **El problema** (`.card.prob`: la pregunta que el texto responde, en una frase grande).
3. **Frase-ancla** (`.ancla`).
4. **Scrolly** con diagrama SVG que se arma de a poco: explica relaciones (procesos, ciclos, tipologías, comparaciones, causas). 3-6 pasos. Uno por bloque como mínimo; dos si el texto es ★★★ y tiene dos ideas fuertes.
5. **Ficha del texto** (`.ficha`): 6 celdas (Idea central · Conceptos clave · Tipologías/listas · Con quién dialoga o discute · Para aplicar a una política · Lo que más se pregunta).
6. Un **ejemplo o caso** (`.call.caso`; si es inventado, agregá `ficticio` a la clase).
7. Recuadros: `.call.nota`, `.call.trampa` (trampas de examen), `.call.ant`, `.call.rec`, `.call.parcial` (qué cayó y cómo), `.call.compl` (bibliografía complementaria del módulo que encaje acá: resumida en un párrafo o tabla, marcada «complementaria»).
8. Citas (`.quotes > blockquote`) sólo si están verificadas o marcadas ≈.
9. **Errores frecuentes** (`.errores`).
10. **Práctica para el parcial** (`.quiz`): mínimo **4 V/F, 3 múltiple opción y 2 de desarrollo** por bloque (más si es ★★★). Todas respondidas con argumentación. Imitá el estilo y las trampas de los exámenes reales (ver exam_map). Si una pregunta es real de un examen, podés usarla (reescrita mínimamente) y anotalo en notas, no en el sitio.
11. **Fuentes de este bloque** (`details.fuentes`).

Al final del módulo: **Repaso** (`section.repaso`): flashcards (`details.flash`) de los conceptos del módulo, una tabla «¿de quién es?» que distinga autores del módulo y un mini-quiz mixto de 6-8 preguntas que mezcle autores del módulo (preguntas tipo «¿Qué autor sostiene…?»).

## HTML: plantillas exactas
El color del módulo sale de la clase `mN` en la sección (`m1`…`m6`). Usá ids semánticos en minúscula y sin tildes (`giorgi`, `fleury`, `abramovich`, …). Todos los ids deben ser únicos en todo el sitio: prefijá los ids internos con el id del bloque si hace falta.

### Divisor de módulo
```html
<section class="parte m2" id="mod2" data-title="Módulo II · Introducción a las políticas públicas" data-parte="2">
  <div class="wrap">
    <div class="eyebrow">Módulo II</div>
    <h2>Introducción a las políticas públicas</h2>
    <p>Una o dos frases: qué se aprende y por qué importa para el parcial.</p>
    <div class="who"><span>De Lellis</span><span>Repetto, Filgueira y Papadopulos</span>…</div>
  </div>
  <div class="num">II</div>
</section>
```

### Bloque
```html
<section class="bloque m2" id="subirats" data-title="Subirats · análisis de políticas públicas" data-parte="2" data-toc="Subirats: qué es una política pública">
  <div class="wrap">
    <div class="bhead rv">
      <div class="bnum">6</div>
      <div class="chips"><span class="chip yr">2008</span><span class="chip topic">Libro · caps. 1 y 2</span><span class="chip prio">★★★ cae siempre</span></div>
      <h3>Subirats: …</h3>
    </div>
    <div class="cols2">
      <div class="card ctx rv"><h4>Contexto</h4><p>…</p></div>
      <div class="card prob rv"><h4>El problema</h4><p>¿Pregunta central?</p><p>…</p></div>
    </div>
    <div class="ancla rv"><span class="lab">Para acordarte</span><p class="fr">Frase corta memorable.</p><p>Por qué funciona / cómo usarla.</p>
      <div class="sigla"><span><b>A</b>…</span><span><b>B</b>…</span></div></div>

    <div class="scrolly">            <!-- o "scrolly flip" para el diagrama a la izquierda -->
      <div class="steps">
        <div class="step"><div class="sc"><h5>1 · Título</h5><p>…</p></div></div>
        <div class="step"><div class="sc"><h5>2 · Título</h5><p>…</p></div></div>
      </div>
      <div class="fig"><div class="frame">
        <svg viewBox="0 0 600 420" role="img" aria-label="Descripción del diagrama">
          <g data-s="1">…aparece en el paso 1…</g>
          <path pathLength="1" class="l2 draw" data-s="2" d="…" marker-end="url(#ar2)"/>
          <g data-s="1" data-off="3" class="fade">…se atenúa desde el paso 3…</g>
        </svg>
        <div class="cap">Pie del diagrama.</div>
      </div></div>
    </div>

    <div class="ficha rv"><div class="fh"><b>Ficha del texto</b><span>Subirats et al. (2008)</span></div><div class="fg">
      <div class="fc"><h6>Idea central</h6><p>…</p></div>
      <div class="fc"><h6>Conceptos clave</h6><ul><li>…</li></ul></div>
      <div class="fc"><h6>Tipologías y listas</h6><p>…</p></div>
      <div class="fc"><h6>Con quién dialoga</h6><p>…</p></div>
      <div class="fc"><h6>Para aplicar a una política</h6><p>…</p></div>
      <div class="fc"><h6>Lo que más se pregunta</h6><p>…</p></div>
    </div></div>

    <div class="call caso rv"><span class="lab">Caso · …</span>…</div>
    <div class="call trampa rv"><span class="lab">Trampa de examen</span>…</div>
    <div class="call parcial rv"><span class="lab">En el parcial</span>…</div>
    <div class="call ant rv"><span class="lab">Anticipación · …</span>… (ver <a href="#stolkiner">Stolkiner</a>)</div>

    <div class="quotes"><blockquote class="rv"><p class="q">…</p><cite>Autor (año), p. N <span class="mk lit">⚑</span></cite></blockquote></div>

    <div class="errores rv"><h4>Errores frecuentes</h4><ul><li>…</li></ul></div>

    <div class="quiz rv"><h4>Práctica para el parcial</h4>
      <p class="qintro">Tocá una opción: se marca y aparece la justificación.</p>
      <div class="qi vf" data-a="F"><p class="qq">Enunciado V/F.</p>
        <div class="opts"><button data-k="V">Verdadero</button><button data-k="F">Falso</button></div>
        <details class="qa"><summary>Justificación</summary><div><span class="k">Falso.</span> Argumento…</div></details></div>
      <div class="qi mo" data-a="c"><p class="qq">Pregunta de múltiple opción…</p>
        <ul class="opts"><li><button data-k="a"><b>a)</b>…</button></li><li><button data-k="b"><b>b)</b>…</button></li><li><button data-k="c"><b>c)</b>…</button></li><li><button data-k="d"><b>d)</b>…</button></li></ul>
        <details class="qa"><summary>Justificación</summary><div><span class="k">c)</span> Por qué es c y por qué no las otras…</div></details></div>
      <details class="preg"><summary>Pregunta de desarrollo…</summary><div class="ans">Respuesta modelo argumentada (6-12 líneas), con conceptos del autor aplicados.</div></details>
    </div>

    <details class="fuentes"><summary>Fuentes de este bloque</summary><ol><li>Autor (año). <em>Obra</em>. <a href="…">enlace</a></li></ol></details>
  </div>
</section>
```

### Repaso de módulo
```html
<section class="repaso m2" id="r2" data-title="Repaso del módulo II" data-parte="2" data-toc="Repaso del módulo II">
  <div class="wrap">
    <div class="eyebrow">Repaso · Módulo II</div><h3>…</h3>
    <div class="rgrid"><details class="flash"><summary>Concepto o pregunta</summary><p>Respuesta.</p></details>…</div>
    <div class="tablewrap"><table class="tb wide"><caption>¿De quién es?</caption><tr><th>Autor</th><th>Idea-marca</th><th>No confundir con</th></tr>…</table></div>
    <div class="quiz">…6-8 preguntas mixtas…</div>
  </div>
</section>
```

Otros elementos disponibles: `table.tb` (dentro de `.tablewrap`; `.wide` si tiene muchas columnas), `.cols3`, `.legend`, `.rgrid .card` con `.y` y `h5`, `<span class="stars">★★★</span>`.

## SVG: vocabulario (ya está en el CSS)
- Cajas: `.box` (neutra), `.boxs` (gris), `.b1`…`.b6` (color de cada módulo, relleno suave), `.bv` (rojo alerta). Usá sobre todo el color de tu módulo y el neutro; otros colores sólo para distinguir categorías.
- Líneas: `.ln`, `.lnd` (punteada), `.lg` (guía), `.l1`…`.l6`, `.lv`. Flechas: `marker-end="url(#ar)"`, `#ar1`…`#ar6`, `#arv`, `#arg`.
- Rellenos: `.f1`…`.f6`, `.fv`, `.fi`, `.fi2`, `.fg` (dorado). Texto: `.ti` (título 15px negrita), `.sm` (11px gris), `.xs` (9.5px), `.ser` (serif itálica 19px), color `.t1`…`.t6`, `.tv`, `.tc` (color de tarjeta, para texto sobre relleno fuerte). `<g class="xs">` achica todos sus textos.
- Mecánica: `data-s="N"` aparece desde el paso N; `.draw` + `pathLength="1"` anima un trazo; `data-off="N"` + `class="fade"` atenúa desde N.
- **Invariante: el `data-s` máximo de un diagrama ≤ cantidad de `.step` de ese scrolly.**
- `viewBox` de ancho 600 y alto 360-460. Texto mínimo 9.5px. Dejá margen de 10px a los bordes. **Ningún texto puede pisar cajas ajenas ni líneas**: calculá anchos (≈ 6.6 px por carácter a 13px, 5.6 a 11px, 4.9 a 9.5px) y partí líneas largas en varios `<text>`. Este fue el defecto más frecuente en proyectos anteriores.
- No uses `<foreignObject>`, ni fuentes ni colores fuera del vocabulario (excepto `opacity` y `style="font-weight:600"`).

## Cómo verificar tu módulo (obligatorio antes de terminar)
```bash
cd $S && python3 -I build.py NN             # NN = prefijo de tu parte (10, 20…); arma $S/test_NN/index.html con la cabecera + tu parte
cd $S/test_NN && python3 -I doc/tools/check.py                 # balance de etiquetas, data-s, ids, #enlaces (los enlaces a otros módulos van a figurar rotos: ignoralos sólo si apuntan a ids de la lista de abajo)
python3 -I doc/tools/figs_preview.py && for f in doc/tools/out/figs_*.html; do google-chrome --headless=new --no-sandbox --user-data-dir=$S/chrome_NN --hide-scrollbars --window-size=1360,2600 --virtual-time-budget=3000 --screenshot="${f%.html}.png" "file://$PWD/$f"; done
python3 -I doc/tools/figs_preview.py dark && …   # idem en oscuro
```
Mirá cada PNG con Read y corregí solapamientos. Después probá scroll real (corren otros agentes en paralelo: usá tu propio puerto y perfil): `CDP_PORT=93NN CHROME_PROFILE=$S/cdp_NN node doc/tools/cdp.mjs "file://$PWD/index.html" shot 1400 900 "<id>:1200"` y `... mob 390 844 "<id>:1200"`: 0 errores de JS y `scrollWidth` = `innerWidth` a 390.

## Ids de bloques en todo el sitio (para enlaces de Anticipación/Recontextualización)
- Intro: `inicio`, `como-usar`, `mapa`, `parcial`.
- M I: `mod1`, `giorgi`, `fleury`, `abramovich`, `r1`.
- M II: `mod2`, `delellis`, `repetto`, `subirats`, `rodriguez`, `r2`.
- M III: `mod3`, `garcia-prince`, `coll-planas`, `plan-diversidad`, `schenck`, `lopez-gomez`, `r3`.
- M IV: `mod4`, `sistema-salud` (Buglioli et al. 2019 + OPS 2021: el SNIS), `castrillo`, `marco-sm` (Plan de prestaciones 2011, Ley 19.529, Plan Nacional de SM 2020-2027), `r4`.
- M V: `mod5`, `anzalone`, `gimenez`, `r5`.
- M VI: `mod6`, `rydel`, `stolkiner`, `alfaro`, `chavez`, `r6`.
- Cierre: `cierre`, `chuleta`, `simulacro`, `glosario`, `bibliografia`.
La numeración `bnum` es correlativa en todo el sitio: M I 1-3, M II 4-7, M III 8-12, M IV 13-15, M V 16-17, M VI 18-21.
La bibliografía complementaria se integra como `.call.compl` en el bloque que corresponda (no lleva bloque propio).

## Entregables de cada agente
1. `$S/parts/<NN>_mN.html` con divisor + bloques + repaso del módulo (sólo HTML de secciones, sin `<html>`/`<head>`). NN: m1→`10`, m2→`20`, m3→`30`, m4→`40`, m5→`50`, m6→`60` (p. ej. `30_m3.html`). Corré build.py con el prefijo (`30`).
2. `$S/notes/mN.md` con: datos no confirmados o en conflicto, decisiones tomadas, bloques provisorios y qué falta para cerrarlos, preguntas que salieron de exámenes reales, fuentes web usadas.
3. Respuesta final breve (≤ 15 líneas): qué hiciste, qué verificaste, qué quedó dudoso.
