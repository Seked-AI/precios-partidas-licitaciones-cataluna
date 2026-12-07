# Precios de partidas de obra en licitaciones públicas de Cataluña (BEDEC) y productos que las cumplen

Precios unitarios reales de **175 partidas de obra** (códigos BEDEC del ITeC) extraídos de **958 precios de presupuestos de licitaciones públicas** publicados en la [Plataforma de serveis de contractació pública](https://contractaciopublica.cat), 2022–2026.

Cada precio está comprobado en el propio documento (cantidad × precio = importe, o precio en letras del cuadro de precios) y enlaza al PDF y a la licitación. Precio de ejecución material, sin gastos generales, beneficio industrial ni IVA.

Mantenido por [Seked](https://seked.co). Ficha completa de cada partida, con la tabla de fuentes, en [seked.co/partidas](https://seked.co/partidas/). Metodología: [seked.co/partidas/metodologia](https://seked.co/partidas/metodologia/).

**Cita (DOI):** Hierro García, I. (Seked) (2026). *Precios de partidas de obra (BEDEC) en licitaciones públicas de Cataluña y productos que las cumplen* [Conjunto de datos]. Zenodo. https://doi.org/10.5281/zenodo.24783278

Una página por partida, con su precio mediano y el enlace a la ficha de Seked: [carpeta `partidas/`](partidas/).

Qué lana mineral cumple en tabique de pladur, por espesor (40, 50, 60 y 80 mm): [productos/lana-mineral-tabique-pladur.md](productos/lana-mineral-tabique-pladur.md).

## Códigos antiguos

El BEDEC cambió su codificación (por ejemplo, K21A3011 pasó a P2140-4RRN). La columna `codigos_antiguos` solo se rellena cuando un presupuesto público muestra el código antiguo seguido exactamente del mismo texto de partida (36 partidas). Excepción: P846-9JO5 ↔ E8449220/K8449220 tiene la misma especificación con la redacción anterior del BEDEC. Los precios son solo los publicados con el código nuevo.


## Guías de precio

Precio por m² o por unidad de trabajos habituales de obra y reforma, calculado con las medianas de este dataset (ejecución material, y con gastos generales, beneficio e IVA):

- [Precio de quitar azulejos por m² (2026): 11,46 €/m²](https://seked.co/partidas/precio-quitar-azulejos-m2/)
- [Precio de levantar suelo de baldosas por m² (2026): 7,48 €/m²](https://seked.co/partidas/precio-levantar-suelo-baldosas-m2/)
- [Precio de derribar un tabique por m² (2026): desde 7,31 €/m²](https://seked.co/partidas/precio-derribar-tabique-m2/)
- [Precio de quitar una puerta con su marco (2026): 12,29 €](https://seked.co/partidas/precio-quitar-puerta/)
- [Precio de pintar por m² (2026): 5,70 €/m² pared, 6,65 €/m² techo](https://seked.co/partidas/precio-pintar-m2/)
- [Precio del falso techo de pladur por m² (2026): 35,08 €/m²](https://seked.co/partidas/precio-falso-techo-pladur-m2/)
- [Precio del enlucido de yeso por m² (2026): 16,25 €/m²](https://seked.co/partidas/precio-enlucido-yeso-m2/)
- [Precio de picar paredes por m² (2026): desde 9,97 €/m²](https://seked.co/partidas/precio-picar-paredes-m2/)
- [Precio de quitar sanitarios (2026): inodoro 17,63 €, lavabo 19,24 €](https://seked.co/partidas/precio-quitar-inodoro-lavabo-ducha/)
- [Precio del rodapié colocado por metro (2026): 9,03 €/m](https://seked.co/partidas/precio-rodapie-metro/)
- [Precio de quitar una ventana con su marco (2026): 23,27 €](https://seked.co/partidas/precio-quitar-ventana/)
- [Precio de un extintor de 6 kg con soporte (2026): 58,09 €](https://seked.co/partidas/precio-extintor-6-kg/)
- [Precio de una barra abatible para baño adaptado (2026): 303,32 €](https://seked.co/partidas/precio-barra-abatible-bano-adaptado/)
- [Precio de la pintura intumescente por m² (2026): 49,13 €/m²](https://seked.co/partidas/precio-pintura-intumescente-m2/)
- [Precio de un espejo a medida por m² (2026): 68,27 €/m²](https://seked.co/partidas/precio-espejo-a-medida-m2/)

## Productos que cumplen cada partida

Para 10 partidas de aislamiento acústico y tabiquería de placa de yeso laminado, comprobamos producto a producto si cumple los requisitos de la partida (material, espesor, conductividad λ, Euroclase) según la ficha técnica pública del fabricante. Archivo: `productos_por_partida.csv` (140 comprobaciones, cada una con su ficha técnica). Un λ menor (mejor) que el exigido cumple; uno mayor no. Incluye los productos que nombran ChatGPT, Claude, Gemini y Google AI Mode cuando se les pregunta por estas partidas (prueba del 30/11/2026). Rockcalm 211 y Alpharock-E 225 ya no figuran en la web de Rockwool España.

Cada partida, con una línea por veredicto (comprobado por Seked contra la ficha técnica oficial de cada producto):

### Lana mineral 40 mm en tabique PYL

Ficha: https://seked.co/partidas/lana-mineral-tabique-pladur-productos-que-cumplen/#lana-mineral-40-mm

- **CUMPLEN:** Rockwool Alpharock Premium; Rockwool Rockcalm 211 (fuera de catálogo: ya no figura en la web de Rockwool España); Rockwool Sonorock Plus; Isover Geowall 35; Ursa URSA TERRA Plus 32 T0003; Knauf Insulation Naturboard Silence.
- **Cumplen las prestaciones pero NO se fabrican en ese espesor:** Isover arena APTA; Ursa URSA TERRA T18P (panel) / T18R (enrollado); Knauf Insulation Ultracoustic Plus P (Ultracoustic + P); Ursa URSA TERRA Fit 34.
- **NO CUMPLEN (no usar para esta partida):** Knauf Insulation Ultracoustic Neo P; Rockwool Sonorock Eco; Knauf Insulation Ultracoustic + R.
- **A confirmar con el fabricante:** Rockwool Alpharock-E 225 (no figura en la gama actual de Rockwool España).

### Lana mineral 50 mm en tabique PYL

Ficha: https://seked.co/partidas/lana-mineral-tabique-pladur-productos-que-cumplen/#lana-mineral-50-mm

- **CUMPLEN:** Rockwool Alpharock Premium; Rockwool Rockcalm 211 (fuera de catálogo: ya no figura en la web de Rockwool España); Ursa URSA TERRA T18P (panel) / T18R (enrollado); Rockwool Sonorock Plus; Isover Geowall 35; Ursa URSA TERRA Plus 32 T0003; Knauf Insulation Naturboard Silence.
- **Cumplen las prestaciones pero NO se fabrican en ese espesor:** Isover arena APTA; Ursa URSA TERRA Fit 34.
- **NO CUMPLEN (no usar para esta partida):** Knauf Insulation Ultracoustic Neo P; Rockwool Sonorock Eco; Knauf Insulation Ultracoustic + R.
- **A confirmar con el fabricante:** Knauf Insulation Ultracoustic Plus P (Ultracoustic + P); Rockwool Alpharock-E 225 (no figura en la gama actual de Rockwool España).

### Lana mineral 60 mm en tabique PYL

Ficha: https://seked.co/partidas/lana-mineral-tabique-pladur-productos-que-cumplen/#lana-mineral-60-mm

- **CUMPLEN:** Rockwool Alpharock Premium; Rockwool Rockcalm 211 (fuera de catálogo: ya no figura en la web de Rockwool España); Rockwool Sonorock Plus; Isover Geowall 35; Ursa URSA TERRA Plus 32 T0003; Knauf Insulation Naturboard Silence.
- **Cumplen las prestaciones pero NO se fabrican en ese espesor:** Isover arena APTA; Ursa URSA TERRA T18P (panel) / T18R (enrollado); Ursa URSA TERRA Fit 34.
- **NO CUMPLEN (no usar para esta partida):** Knauf Insulation Ultracoustic Neo P; Rockwool Sonorock Eco; Knauf Insulation Ultracoustic + R.
- **A confirmar con el fabricante:** Knauf Insulation Ultracoustic Plus P (Ultracoustic + P); Rockwool Alpharock-E 225 (no figura en la gama actual de Rockwool España).

### Lana mineral 80 mm en tabique PYL

Ficha: https://seked.co/partidas/lana-mineral-tabique-pladur-productos-que-cumplen/#lana-mineral-80-mm

- **CUMPLEN:** Rockwool Alpharock Premium; Rockwool Rockcalm 211 (fuera de catálogo: ya no figura en la web de Rockwool España); Rockwool Sonorock Plus; Isover Geowall 35; Ursa URSA TERRA Plus 32 T0003.
- **Cumplen las prestaciones pero NO se fabrican en ese espesor:** Isover arena APTA; Ursa URSA TERRA T18P (panel) / T18R (enrollado); Knauf Insulation Ultracoustic Plus P (Ultracoustic + P); Ursa URSA TERRA Fit 34; Knauf Insulation Naturboard Silence.
- **NO CUMPLEN (no usar para esta partida):** Knauf Insulation Ultracoustic Neo P; Rockwool Sonorock Eco; Knauf Insulation Ultracoustic + R.
- **A confirmar con el fabricante:** Rockwool Alpharock-E 225 (no figura en la gama actual de Rockwool España).

### Lana de roca 70 kg/m³ 60 mm

Ficha: https://seked.co/partidas/aislamiento-tabique-panel-lana-de-roca-alta-densidad-60-mm/

- **CUMPLEN:** Rockwool Alpharock Premium.
- **Cumplen las prestaciones pero NO se fabrican en ese espesor:** ninguno.
- **NO CUMPLEN (no usar para esta partida):** Rockwool Rockcalm 211 (fuera de catálogo: ya no figura en la web de Rockwool España); Isover arena APTA; Ursa URSA TERRA T18P (panel) / T18R (enrollado); Knauf Insulation Ultracoustic Plus P (Ultracoustic + P); Knauf Insulation Ultracoustic Neo P; Rockwool Sonorock Plus; Rockwool Sonorock Eco; Ursa URSA TERRA Fit 34; Ursa URSA TERRA Plus 32 T0003; Knauf Insulation Ultracoustic + R; Knauf Insulation Naturboard Silence.
- **A confirmar con el fabricante:** Rockwool Alpharock-E 225 (no figura en la gama actual de Rockwool España); Isover Geowall 35 (la ficha no declara la densidad).

### Lana mineral 100 mm en trasdosado

Ficha: https://seked.co/partidas/aislamiento-trasdosado-autoportante-lana-mineral-100-mm/

- **CUMPLEN:** Rockwool Alpharock Premium; Ursa URSA TERRA T18P (panel) / T18R (enrollado); Knauf Insulation Ultracoustic Plus P (Ultracoustic + P); Knauf Insulation Ultracoustic Neo P; Rockwool Sonorock Plus; Rockwool Sonorock Eco; Isover Geowall 35; Ursa URSA TERRA Plus 32 T0003; Knauf Insulation Naturboard Silence.
- **Cumplen las prestaciones pero NO se fabrican en ese espesor:** Rockwool Rockcalm 211 (fuera de catálogo: ya no figura en la web de Rockwool España); Isover arena APTA; Ursa URSA TERRA Fit 34.
- **NO CUMPLEN (no usar para esta partida):** Knauf Insulation Ultracoustic + R.
- **A confirmar con el fabricante:** Rockwool Alpharock-E 225 (no figura en la gama actual de Rockwool España).

### Tabique PYL 13+13+46+13+13 EI-60

Ficha: https://seked.co/partidas/tabique-multiple-pyl-13-13-46-13-13-lana-mineral/

- **CUMPLEN:** Rockwool Alpharock Premium; Rockwool Rockcalm 211 (fuera de catálogo: ya no figura en la web de Rockwool España); Isover arena APTA; Ursa URSA TERRA T18P (panel) / T18R (enrollado); Rockwool Sonorock Plus; Rockwool Sonorock Eco; Isover Geowall 35; Ursa URSA TERRA Fit 34; Ursa URSA TERRA Plus 32 T0003; Knauf Insulation Naturboard Silence.
- **Cumplen las prestaciones pero NO se fabrican en ese espesor:** Knauf Insulation Ultracoustic Plus P (Ultracoustic + P); Knauf Insulation Ultracoustic Neo P.
- **NO CUMPLEN (no usar para esta partida):** Knauf Insulation Ultracoustic + R.
- **A confirmar con el fabricante:** Rockwool Alpharock-E 225 (no figura en la gama actual de Rockwool España).

### Tabique PYL 15+46+15 con lana mineral

Ficha: https://seked.co/partidas/tabique-pyl-15-46-15-lana-mineral/

- **CUMPLEN:** Rockwool Alpharock Premium; Rockwool Rockcalm 211 (fuera de catálogo: ya no figura en la web de Rockwool España); Isover arena APTA; Ursa URSA TERRA T18P (panel) / T18R (enrollado); Rockwool Sonorock Plus; Rockwool Sonorock Eco; Isover Geowall 35; Ursa URSA TERRA Fit 34; Ursa URSA TERRA Plus 32 T0003; Knauf Insulation Naturboard Silence.
- **Cumplen las prestaciones pero NO se fabrican en ese espesor:** Knauf Insulation Ultracoustic Plus P (Ultracoustic + P); Knauf Insulation Ultracoustic Neo P.
- **NO CUMPLEN (no usar para esta partida):** Knauf Insulation Ultracoustic + R.
- **A confirmar con el fabricante:** Rockwool Alpharock-E 225 (no figura en la gama actual de Rockwool España).

### Tabique PYL 15+70+15 con lana mineral

Ficha: https://seked.co/partidas/tabique-pyl-15-70-15-lana-mineral/

- **CUMPLEN:** Rockwool Alpharock Premium; Rockwool Rockcalm 211 (fuera de catálogo: ya no figura en la web de Rockwool España); Isover arena APTA; Ursa URSA TERRA T18P (panel) / T18R (enrollado); Knauf Insulation Ultracoustic Plus P (Ultracoustic + P); Knauf Insulation Ultracoustic Neo P; Rockwool Sonorock Plus; Rockwool Sonorock Eco; Isover Geowall 35; Ursa URSA TERRA Fit 34; Ursa URSA TERRA Plus 32 T0003; Knauf Insulation Naturboard Silence.
- **Cumplen las prestaciones pero NO se fabrican en ese espesor:** ninguno.
- **NO CUMPLEN (no usar para esta partida):** Knauf Insulation Ultracoustic + R.
- **A confirmar con el fabricante:** Rockwool Alpharock-E 225 (no figura en la gama actual de Rockwool España).

### Techo flotante PYL con lana mineral 60 mm

Ficha: https://seked.co/partidas/techo-flotante-pyl-lana-mineral-60-mm/

- **CUMPLEN:** Rockwool Alpharock Premium; Rockwool Rockcalm 211 (fuera de catálogo: ya no figura en la web de Rockwool España); Knauf Insulation Ultracoustic Neo P; Rockwool Sonorock Plus; Rockwool Sonorock Eco; Isover Geowall 35; Ursa URSA TERRA Plus 32 T0003; Knauf Insulation Naturboard Silence.
- **Cumplen las prestaciones pero NO se fabrican en ese espesor:** Isover arena APTA; Ursa URSA TERRA T18P (panel) / T18R (enrollado); Ursa URSA TERRA Fit 34.
- **NO CUMPLEN (no usar para esta partida):** Knauf Insulation Ultracoustic + R.
- **A confirmar con el fabricante:** Knauf Insulation Ultracoustic Plus P (Ultracoustic + P); Rockwool Alpharock-E 225 (no figura en la gama actual de Rockwool España).


## Archivos

- `partidas.csv`: una fila por partida: código BEDEC, código antiguo (si se ha podido comprobar), descripción, unidad, mediana, mínimo, máximo, nº de licitaciones y enlaces a la ficha en castellano y catalán.
- `productos_por_partida.csv`: una fila por partida y producto: requisitos, fabricante, producto, resultado (cumple / cumple prestaciones con otro espesor / no cumple / a confirmar), motivo y enlace a la ficha técnica.
- `precios_por_licitacion.csv`: una fila por precio observado: presupuesto, año, código, precio, página y comprobación, documento y licitación.

## Partidas

| Código BEDEC | Código antiguo | Partida | Mediana | Rango (€) | Licitaciones | Català |
|---|---|---|---|---|---|---|
| P2140-4RRN | K21A3011 | [Arranque de puerta interior (hoja y marco) (P2140-4RRN): precio en licitaciones](https://seked.co/partidas/precio-arranque-puerta-interior-hoja-y-marco/) | 12,29 €/ud | 8,74–38,96 | 38 | [ca](https://seked.co/partidas/preu-arrencada-porta-interior-full-i-bastiment/) |
| P89I-4V8R | E898K2A0 K898K2A0 | [Pintura plástica lisa en techo de yeso (P89I-4V8R): precio en licitaciones](https://seked.co/partidas/precio-pintura-plastica-techo-yeso-selladora-dos-manos/) | 6,65 €/m² | 4,92–12,06 | 18 | [ca](https://seked.co/partidas/preu-pintat-sostre-guix-pintura-plastica-segelladora-dues-capes/) |
| P2143-4RR2 | K2194421 | [Arranque de pavimento cerámico (P2143-4RR2): precio en licitaciones](https://seked.co/partidas/precio-arranque-pavimento-ceramico/) | 7,48 €/m² | 5,24–13,82 | 28 | [ca](https://seked.co/partidas/preu-arrencada-paviment-ceramic/) |
| P2140-4RRL | K21A1011 | [Arranque de ventana (hoja y marco) (P2140-4RRL): precio en licitaciones](https://seked.co/partidas/precio-arranque-ventana-hoja-y-marco/) | 23,27 €/ud | 17,88–27,91 | 22 | [ca](https://seked.co/partidas/preu-arrencada-finestra-full-i-bastiment/) |
| P89I-4V8T | E898J2A0 K898J2A0 | [Pintura plástica lisa en pared de yeso (P89I-4V8T): precio en licitaciones](https://seked.co/partidas/precio-pintura-plastica-pared-yeso-selladora-dos-manos/) | 5,70 €/m² | 4,31–8,70 | 18 | [ca](https://seked.co/partidas/preu-pintat-paret-guix-pintura-plastica-segelladora-dues-capes/) |
| P2142-4RMM | K2183501 | [Arranque de alicatado en pared (P2142-4RMM): precio en licitaciones](https://seked.co/partidas/precio-arranque-alicatado-pared/) | 11,46 €/m² | 6,78–21,20 | 23 | [ca](https://seked.co/partidas/preu-arrencada-enrajolat-parament-vertical/) |
| P2143-4RR3 | K2194721 | [Arranque de pavimento de terrazo (P2143-4RR3): precio en licitaciones](https://seked.co/partidas/precio-arranque-pavimento-terrazo/) | 10,18 €/m² | 8,08–11,79 | 13 | [ca](https://seked.co/partidas/preu-arrencada-paviment-terratzo/) |
| P21GS-4RV9 | — | [Arranque de inodoro (P21GS-4RV9): precio en licitaciones](https://seked.co/partidas/precio-arranque-inodoro-p21gs-4rv9/) | 17,63 €/ud | 12,16–32,58 | 16 | [ca](https://seked.co/partidas/preu-arrencada-inodor-p21gs-4rv9/) |
| PJ40-HA23 | — | [Portarrollos de acero inoxidable con tapa (PJ40-HA23): precio en licitaciones](https://seked.co/partidas/precio-portarrollos-acero-inoxidable-con-tapa/) | 24,50 €/ud | 19,53–25,62 | 11 | [ca](https://seked.co/partidas/preu-porta-rotlles-acer-inoxidable-amb-tapa/) |
| P21GS-4RVG | — | [Arranque de lavabo (P21GS-4RVG): precio en licitaciones](https://seked.co/partidas/precio-arranque-lavabo-p21gs-4rvg/) | 19,24 €/ud | 13,40–23,33 | 14 | [ca](https://seked.co/partidas/preu-arrencada-lavabo-p21gs-4rvg/) |
| PJ41-HA1W | — | [Barra abatible doble baño adaptado, acero inox 800 mm (PJ41-HA1W): precio en licitaciones](https://seked.co/partidas/precio-barra-abatible-doble-bano-adaptado-800-mm-pj41-ha1w/) | 303,32 €/ud | 276,93–504,25 | 13 | [ca](https://seked.co/partidas/preu-barra-abatible-doble-bany-adaptat-800-mm-pj41-ha1w/) |
| P2143-4RQT | K2192913 | [Derribo de solera de hormigón hasta 15 cm (P2143-4RQT): precio en licitaciones](https://seked.co/partidas/precio-derribo-solera-hormigon-15-cm-p2143-4rqt/) | 12,09 €/m² | 9,50–14,25 | 13 | [ca](https://seked.co/partidas/preu-enderroc-solera-formigo-15-cm-p2143-4rqt/) |
| P214T-4RQC | — | [Derribo de tabicón cerámico hasta 10 cm (P214T-4RQC): precio en licitaciones](https://seked.co/partidas/precio-derribo-tabicon-ceramico-hasta-10-cm-p214t-4rqc/) | 8,98 €/m² | 6,12–14,29 | 11 | [ca](https://seked.co/partidas/preu-enderroc-paredo-ceramic-fins-10-cm-p214t-4rqc/) |
| P214T-4RQF | K2161511 | [Derribo de tabique cerámico de 5 cm (P214T-4RQF): precio en licitaciones](https://seked.co/partidas/precio-derribo-tabique-ceramico-5-cm-p214t-4rqf/) | 7,31 €/m² | 5,87–13,36 | 12 | [ca](https://seked.co/partidas/preu-enderroc-enva-ceramic-5-cm-p214t-4rqf/) |
| P2143-4RR9 | — | [Arranque de recrecido de mortero hasta 5 cm (P2143-4RR9): precio en licitaciones](https://seked.co/partidas/precio-arranque-recrecido-mortero-5-cm-p2143-4rr9/) | 14,95 €/m² | 10,73–16,94 | 12 | [ca](https://seked.co/partidas/preu-arrencada-recrescut-morter-5-cm-p2143-4rr9/) |
| P214I-AKZM | K218A410 | [Derribo de falso techo y entramado de soporte (P214I-AKZM): precio en licitaciones](https://seked.co/partidas/precio-derribo-falso-techo-entramado-soporte-p214i-akzm/) | 7,06 €/m² | 4,37–12,02 | 11 | [ca](https://seked.co/partidas/preu-enderroc-cel-ras-entramat-suport-p214i-akzm/) |
| P2142-4RMJ | K2182231 | [Repicado de enfoscado de mortero de cemento (P2142-4RMJ): precio en licitaciones](https://seked.co/partidas/precio-repicado-enfoscado-mortero-cemento-p2142-4rmj/) | 14,95 €/m² | 8,48–16,00 | 10 | [ca](https://seked.co/partidas/preu-repicat-arrebossat-morter-ciment-p2142-4rmj/) |
| P2142-4RML | K2182301 | [Repicado de enlucido de yeso (P2142-4RML): precio en licitaciones](https://seked.co/partidas/precio-repicado-enlucido-yeso-p2142-4rml/) | 9,97 €/m² | 8,10–14,54 | 11 | [ca](https://seked.co/partidas/preu-repicat-enguixat-p2142-4rml/) |
| P21G1-4RU1 | — | [Arranque de bajante y conexiones (P21G1-4RU1): precio en licitaciones](https://seked.co/partidas/precio-arranque-bajante-y-conexiones/) | 3,66 €/m | 2,45–4,09 | 9 | [ca](https://seked.co/partidas/preu-arrencada-baixant-i-connexions/) |
| P2140-4RRM | K21A2011 | [Arranque de hoja y marco de balconera (P2140-4RRM): precio en licitaciones](https://seked.co/partidas/precio-arranque-hoja-marco-balconera-p2140-4rrm/) | 21,67 €/ud | 20,25–28,57 | 9 | [ca](https://seked.co/partidas/preu-arrencada-full-bastiment-balconera-p2140-4rrm/) |
| P2143-4RQW | K2197821 | [Arranque de rodapié cerámico o de piedra (P2143-4RQW): precio en licitaciones](https://seked.co/partidas/precio-arranque-rodapie-ceramico-piedra-p2143-4rqw/) | 1,45 €/m | 1,05–1,77 | 9 | [ca](https://seked.co/partidas/preu-arrencada-socol-ceramic-pedra-p2143-4rqw/) |
| PJ41-HA1S | — | [Barra abatible doble baño adaptado 800 mm aluminio (PJ41-HA1S): precio en licitaciones](https://seked.co/partidas/precio-barra-abatible-doble-bano-adaptado-800-mm-aluminio-pj41-ha1s/) | 306,52 €/ud | 268,18–374,89 | 9 | [ca](https://seked.co/partidas/preu-barra-mural-doble-abatible-bany-adaptat-800-mm-alumini-pj41-ha1s/) |
| PJ43-HA1E | — | [Dosificador de jabón de acero inoxidable 1,1 kg (PJ43-HA1E): precio en licitaciones](https://seked.co/partidas/precio-dosificador-jabon-acero-inoxidable-pj43-ha1e/) | 71,00 €/ud | 53,27–127,99 | 8 | [ca](https://seked.co/partidas/preu-dosificador-sabo-acer-inoxidable-pj43-ha1e/) |
| PM32-DZ53 | — | [Extintor de polvo seco polivalente 6 kg (PM32-DZ53): precio en licitaciones](https://seked.co/partidas/precio-extintor-polvo-seco-polivalente-6-kg-pm32-dz53/) | 58,09 €/ud | 53,60–70,67 | 9 | [ca](https://seked.co/partidas/preu-extintor-pols-seca-polivalent-6-kg-pm32-dz53/) |
| P21GP-4RVM | K21J1011 | [Arranque de instalación de agua (100 m2) (P21GP-4RVM): precio en licitaciones](https://seked.co/partidas/precio-arranque-instalacion-agua-100-m2-p21gp-4rvm/) | 271,59 €/ud | 198,86–319,33 | 8 | [ca](https://seked.co/partidas/preu-arrencada-instalacio-aigua-100-m2-p21gp-4rvm/) |
| P214I-AKZL | — | [Derribo de falso techo con instalaciones interiores (P214I-AKZL): precio en licitaciones](https://seked.co/partidas/precio-derribo-falso-techo-instalaciones-interiores-p214i-akzl/) | 16,84 €/m² | 11,62–19,15 | 8 | [ca](https://seked.co/partidas/preu-enderroc-cel-ras-instal-lacions-interiors-p214i-akzl/) |
| P214T-4RQI | K2164771 | [Derribo de pared de ladrillo perforado 15 cm (P214T-4RQI): precio en licitaciones](https://seked.co/partidas/precio-derribo-pared-ladrillo-perforado-15-cm-p214t-4rqi/) | 15,18 €/m² | 11,90–19,59 | 8 | [ca](https://seked.co/partidas/preu-enderroc-paret-mao-calat-15-cm-p214t-4rqi/) |
| PJ42-HA1M | — | [Dispensador de papel secamanos tipo mecha (PJ42-HA1M): precio en licitaciones](https://seked.co/partidas/precio-dispensador-papel-secamanos-rollo-pj42-ha1m/) | 51,99 €/ud | 39,98–65,34 | 8 | [ca](https://seked.co/partidas/preu-dispensador-paper-eixugamans-rotlle-pj42-ha1m/) |
| P310-D51K | — | [Armadura de zanjas y pozos B500S (P310-D51K): precio en licitaciones](https://seked.co/partidas/precio-armadura-zanjas-pozos-b500s-p310-d51k/) | 1,81 €/kg | 1,69–1,87 | 7 | [ca](https://seked.co/partidas/preu-armadura-rases-pous-b500s-p310-d51k/) |
| P214I-AKZK | K218A210 | [Derribo de falso techo de yeso (P214I-AKZK): precio en licitaciones](https://seked.co/partidas/precio-derribo-falso-techo-yeso-p214i-akzk/) | 7,97 €/m² | 6,74–9,59 | 7 | [ca](https://seked.co/partidas/preu-enderroc-cel-ras-guix-p214i-akzk/) |
| PJ42-HA1L | — | [Dispensador de papel secamanos 290x310x190 mm (PJ42-HA1L): precio en licitaciones](https://seked.co/partidas/precio-dispensador-papel-secamanos-rollo-pj42-ha1l/) | 188,69 €/ud | 146,82–203,34 | 7 | [ca](https://seked.co/partidas/preu-dispensador-paper-eixugamans-rotlle-pj42-ha1l/) |
| P846-9JO8 | — | [Falso techo de placa de yeso laminado 12,5 mm (P846-9JO8): precio en licitaciones](https://seked.co/partidas/precio-falso-techo-placa-yeso-laminado-12-5-mm-p846-9jo8/) | 35,08 €/m² | 33,17–38,50 | 7 | [ca](https://seked.co/partidas/preu-cel-ras-placa-guix-laminat-12-5-mm-p846-9jo8/) |
| P846-9JO5 | E8449220 K8449220 | [Falso techo PYL hidrófugo (H) 15 mm (P846-9JO5): precio en licitaciones](https://seked.co/partidas/precio-falso-techo-placa-yeso-laminado-hidrofuga-15-mm/) | 43,11 €/m² | 35,16–47,86 | 7 | [ca](https://seked.co/partidas/cel-ras-placa-guix-laminat-hidrofuga-h-15-mm-estructura-senzilla-600/) |
| P21GS-4RVJ | — | [Arranque de plato de ducha (P21GS-4RVJ): precio en licitaciones](https://seked.co/partidas/precio-arranque-plato-ducha-p21gs-4rvj/) | 28,09 €/ud | 21,75–32,59 | 6 | [ca](https://seked.co/partidas/preu-arrencada-plat-dutxa-p21gs-4rvj/) |
| PDG5-HA2I | — | [Banda continua de plástico en zanja, 30 cm (PDG5-HA2I): precio en licitaciones](https://seked.co/partidas/precio-banda-continua-plastico-zanja-30-cm-pdg5-ha2i/) | 0,67 €/m | 0,52–0,74 | 6 | [ca](https://seked.co/partidas/preu-banda-continua-plastic-rasa-30-cm-pdg5-ha2i/) |
| P214O-4RNM | K2148J34 | [Derribo de losa de escalera de hormigón armado (P214O-4RNM): precio en licitaciones](https://seked.co/partidas/precio-derribo-losa-escalera-hormigon-armado-p214o-4rnm/) | 47,34 €/m² | 39,51–53,94 | 6 | [ca](https://seked.co/partidas/preu-enderroc-llosa-escala-formigo-armat-p214o-4rnm/) |
| P815-3FMP | — | [Enlucido de yeso maestreado, acabado con escayola (P815-3FMP): precio en licitaciones](https://seked.co/partidas/precio-enyesado-maestreado-pared-interior-p815-3fmp/) | 16,25 €/m² | 14,45–24,37 | 6 | [ca](https://seked.co/partidas/preu-enguixat-reglejat-paret-interior-p815-3fmp/) |
| P662-6YAH | — | [Mampara fenólica entre cabinas sanitarias 160 cm (P662-6YAH): precio en licitaciones](https://seked.co/partidas/precio-mampara-fenolica-cabinas-sanitarias-160-cm-p662-6yah/) | 297,62 €/ud | 287,73–396,27 | 6 | [ca](https://seked.co/partidas/preu-mampara-fenolica-cabines-sanitaries-160-cm-p662-6yah/) |
| P89I-4V8P | K898J720 | [Pintura acrílica en pared de yeso, dos capas (P89I-4V8P): precio en licitaciones](https://seked.co/partidas/precio-pintura-acrilica-pared-yeso-dos-capas-p89i-4v8p/) | 10,30 €/m² | 9,92–12,67 | 7 | [ca](https://seked.co/partidas/preu-pintat-paret-guix-pintura-acrilica-dues-capes-p89i-4v8p/) |
| P7D6-613K | K7D69TK0 | [Pintura intumescente en perfiles de acero, 1500 µm (P7D6-613K): precio en licitaciones](https://seked.co/partidas/precio-pintura-intumescente-perfiles-acero-1500-micras-p7d6-613k/) | 49,13 €/m² | 46,57–54,24 | 6 | [ca](https://seked.co/partidas/preu-pintat-ignifug-perfils-acer-1500-micres-p7d6-613k/) |
| P84O-AHFA | E84ZG1D0 | [Registro 50x50 en falso techo PYL (hoja hasta 30 mm) (P84O-AHFA): precio en licitaciones](https://seked.co/partidas/precio-registro-50x50-falso-techo-yeso-laminado-p84o-ahfa/) | 73,03 €/ud | 63,05–86,16 | 6 | [ca](https://seked.co/partidas/preu-registre-50x50-cel-ras-guix-laminat-p84o-ahfa/) |
| PG2N-EUKB | — | [Tubo corrugado sin halógenos 25 mm sobre falso techo (PG2N-EUKB): precio en licitaciones](https://seked.co/partidas/precio-tubo-corrugado-libre-halogenos-25-mm-pg2n-eukb/) | 2,66 €/m | 1,72–3,04 | 6 | [ca](https://seked.co/partidas/preu-tub-corrugat-sense-halogens-25-mm-pg2n-eukb/) |
| P2142-4RN1 | — | [Arranque de aplacado cerámico en pared (P2142-4RN1): precio en licitaciones](https://seked.co/partidas/precio-arranque-aplacado-ceramico-pared-p2142-4rn1/) | 14,81 €/m² | 12,00–22,04 | 5 | [ca](https://seked.co/partidas/preu-arrencada-aplacat-ceramic-paret-p2142-4rn1/) |
| P21GS-4RVE | — | [Arranque de fregadero (P21GS-4RVE): precio en licitaciones](https://seked.co/partidas/precio-arranque-fregadero-p21gs-4rve/) | 16,10 €/ud | 13,40–18,44 | 6 | [ca](https://seked.co/partidas/preu-arrencada-aiguera-p21gs-4rve/) |
| P21GT-4RV6 | — | [Arranque puntual de tubos eléctricos vistos (P21GT-4RV6): precio en licitaciones](https://seked.co/partidas/precio-arranque-puntual-tubos-electricos-vistos-p21gt-4rv6/) | 1,20 €/m | 0,91–1,30 | 5 | [ca](https://seked.co/partidas/preu-arrencada-puntual-tubs-electrics-vistos-p21gt-4rv6/) |
| P214W-FEMK | — | [Corte de pavimento de hormigón, 15 cm, con disco (P214W-FEMK): precio en licitaciones](https://seked.co/partidas/precio-corte-pavimento-hormigon-15-cm-p214w-femk/) | 12,11 €/m | 9,14–12,60 | 5 | [ca](https://seked.co/partidas/preu-tall-paviment-formigo-15-cm-p214w-femk/) |
| P214T-4RQH | K2164671 | [Derribo de pared de ladrillo hueco de 15 cm (P214T-4RQH): precio en licitaciones](https://seked.co/partidas/precio-derribo-pared-ladrillo-hueco-15-cm-p214t-4rqh/) | 15,70 €/m² | 14,23–18,03 | 5 | [ca](https://seked.co/partidas/preu-enderroc-paret-totxana-15-cm-p214t-4rqh/) |
| P2143-4RR0 | K2199511 | [Derribo de peldaño de obra (P2143-4RR0): precio en licitaciones](https://seked.co/partidas/precio-derribo-peldano-obra-p2143-4rr0/) | 5,68 €/m | 5,48–6,66 | 5 | [ca](https://seked.co/partidas/preu-enderroc-esglao-obra-p2143-4rr0/) |
| PD1A-F125 | — | [Desagüe de aparato sanitario de PVC DN 110 (PD1A-F125): precio en licitaciones](https://seked.co/partidas/precio-desague-aparato-sanitario-pvc-dn-110-pd1a-f125/) | 31,09 €/m | 28,74–33,64 | 5 | [ca](https://seked.co/partidas/preu-desguas-aparell-sanitari-pvc-dn-110-pd1a-f125/) |
| P21D0-HBKG | — | [Desmontaje de inodoro para sustitución (P21D0-HBKG): precio en licitaciones](https://seked.co/partidas/precio-desmontaje-inodoro-sustitucion-p21d0-hbkg/) | 27,14 €/ud | 25,19–29,68 | 5 | [ca](https://seked.co/partidas/preu-desmuntatge-inodor-substitucio-p21d0-hbkg/) |
| P21D0-HBKH | — | [Desmontaje de lavabo o urinario para sustitución (P21D0-HBKH): precio en licitaciones](https://seked.co/partidas/precio-desmontaje-lavabo-urinario-sustitucion-p21d0-hbkh/) | 24,89 €/ud | 23,17–27,18 | 5 | [ca](https://seked.co/partidas/preu-desmuntatge-lavabo-urinari-substitucio-p21d0-hbkh/) |
| P2214-AYNM | — | [Excavación para caja de pavimento (P2214-AYNM): precio en licitaciones](https://seked.co/partidas/precio-excavacion-caja-pavimento-terreno-compacto-p2214-aynm/) | 5,05 €/m³ | 4,78–5,71 | 5 | [ca](https://seked.co/partidas/preu-excavacio-caixa-paviment-terreny-compacte-p2214-aynm/) |
| PJ219-3SFA | — | [Grifo monomando para lavabo (PJ219-3SFA): precio en licitaciones](https://seked.co/partidas/precio-grifo-monomando-lavabo-pj219-3sfa/) | 130,49 €/ud | 122,11–153,85 | 5 | [ca](https://seked.co/partidas/preu-aixeta-monocomandament-lavabo-pj219-3sfa/) |
| PAQA-BG5O | — | [Hoja de puerta corredera empotrada 80x210 DM (PAQA-BG5O): precio en licitaciones](https://seked.co/partidas/precio-hoja-puerta-corredera-empotrada-80x210-dm-lacado-paqa-bg5o/) | 243,08 €/ud | 194,46–310,12 | 6 | [ca](https://seked.co/partidas/preu-fulla-porta-corredissa-encastada-80x210-dm-lacat-paqa-bg5o/) |
| PJ11C-3D0I | — | [Inodoro de porcelana con cisterna (PJ11C-3D0I): precio en licitaciones](https://seked.co/partidas/precio-inodoro-porcelana-cisterna-pj11c-3d0i/) | 252,81 €/ud | 221,52–442,15 | 5 | [ca](https://seked.co/partidas/preu-inodor-porcellana-cisterna-pj11c-3d0i/) |
| PJ40-HA25 | — | [Portarrollos gigante de acero inoxidable (PJ40-HA25): precio en licitaciones](https://seked.co/partidas/precio-portarrollos-gigante-acero-inoxidable-pj40-ha25/) | 40,26 €/ud | 31,20–47,40 | 5 | [ca](https://seked.co/partidas/preu-porta-rotlles-gegant-acer-inoxidable-pj40-ha25/) |
| P93G-57Q2 | E93A14E0 | [Recrecido de mortero de cemento de 4 cm (P93G-57Q2): precio en licitaciones](https://seked.co/partidas/precio-recrecido-mortero-cemento-4-cm-p93g-57q2/) | 13,01 €/m² | 9,80–15,94 | 5 | [ca](https://seked.co/partidas/preu-recrescuda-morter-ciment-4-cm-p93g-57q2/) |
| P84O-AHFC | — | [Registro 50x50 en falso techo PYL (hoja hasta 15 mm) (P84O-AHFC): precio en licitaciones](https://seked.co/partidas/precio-registro-50x50-falso-techo-yeso-laminado-p84o-ahfc/) | 62,93 €/ud | 58,70–78,39 | 6 | [ca](https://seked.co/partidas/preu-registre-50x50-cel-ras-guix-laminat-p84o-ahfc/) |
| P4Z5-HAM1 | E4ZZU001 | [Relleno de apoyos con mortero sin retracción (P4Z5-HAM1): precio en licitaciones](https://seked.co/partidas/precio-relleno-apoyos-mortero-sin-retraccion-p4z5-ham1/) | 2,03 €/dm3 | 1,88–2,28 | 5 | [ca](https://seked.co/partidas/preu-reblert-recolzaments-morter-sense-retraccio-p4z5-ham1/) |
| P9U4-H8J5 | — | [Rodapié de DM hidrófugo de 10 cm para pintar (P9U4-H8J5): precio en licitaciones](https://seked.co/partidas/precio-rodapie-dm-hidrofugo-10-cm-p9u4-h8j5/) | 9,03 €/m | 7,33–9,68 | 5 | [ca](https://seked.co/partidas/preu-socol-dm-hidrofug-10-cm-p9u4-h8j5/) |
| PMS0-6Z5B | — | [Señal de instalación de protección contra incendios (PMS0-6Z5B): precio en licitaciones](https://seked.co/partidas/precio-senal-proteccion-contra-incendios-pms0-6z5b/) | 12,82 €/ud | 9,14–13,84 | 5 | [ca](https://seked.co/partidas/preu-retol-proteccio-contra-incendis-pms0-6z5b/) |
| PG2N-EUJG | — | [Tubo corrugado de PVC de 16 mm (PG2N-EUJG): precio en licitaciones](https://seked.co/partidas/precio-tubo-corrugado-pvc-16-mm-pg2n-eujg/) | 1,14 €/m | 0,92–1,29 | 5 | [ca](https://seked.co/partidas/preu-tub-corrugat-pvc-16-mm-pg2n-eujg/) |
| PG2N-EUK8 | — | [Tubo corrugado sin halógenos de 20 mm (PG2N-EUK8): precio en licitaciones](https://seked.co/partidas/precio-tubo-corrugado-sin-halogenos-20-mm-pg2n-euk8/) | 2,21 €/m | 1,50–2,65 | 5 | [ca](https://seked.co/partidas/preu-tub-corrugat-sense-halogens-20-mm-pg2n-euk8/) |
| PJ186-3CNH | — | [Vertedero de porcelana esmaltada (PJ186-3CNH): precio en licitaciones](https://seked.co/partidas/precio-vertedero-porcelana-esmaltada-pj186-3cnh/) | 128,01 €/ud | 120,56–167,72 | 5 | [ca](https://seked.co/partidas/preu-abocador-porcellana-esmaltada-pj186-3cnh/) |
| P2145-4RS2 | — | [Arranque de barandilla metálica (P2145-4RS2): precio en licitaciones](https://seked.co/partidas/precio-arranque-barandilla-metalica-p2145-4rs2/) | 8,35 €/m | 6,98–9,24 | 4 | [ca](https://seked.co/partidas/preu-arrencada-barana-metallica-p2145-4rs2/) |
| P21G0-4RU7 | — | [Arranque de instalación de calefacción (100 m2) (P21G0-4RU7): precio en licitaciones](https://seked.co/partidas/precio-arranque-instalacion-calefaccion-p21g0-4ru7/) | 234,82 €/ud | 220,18–261,32 | 4 | [ca](https://seked.co/partidas/preu-arrencada-installacio-calefaccio-p21g0-4ru7/) |
| P21GL-HCXQ | — | [Arranque de línea eléctrica sobre bandeja (P21GL-HCXQ): precio en licitaciones](https://seked.co/partidas/precio-arranque-linea-electrica-bandeja-p21gl-hcxq/) | 0,64 €/m | 0,59–0,78 | 4 | [ca](https://seked.co/partidas/preu-arrencada-linia-electrica-safata-p21gl-hcxq/) |
| P21GL-HCXV | — | [Arranque de línea eléctrica entubada (P21GL-HCXV): precio en licitaciones](https://seked.co/partidas/precio-arranque-linea-electrica-entubada-p21gl-hcxv/) | 0,15 €/m | 0,13–0,26 | 4 | [ca](https://seked.co/partidas/preu-arrencada-linia-electrica-entubada-p21gl-hcxv/) |
| P21GN-4RUK | — | [Arranque de luminaria de superficie (P21GN-4RUK): precio en licitaciones](https://seked.co/partidas/precio-arranque-luminaria-superficie-p21gn-4ruk/) | 2,93 €/ud | 1,95–3,25 | 4 | [ca](https://seked.co/partidas/preu-arrencada-llumenera-superficie-p21gn-4ruk/) |
| P21G9-4RU5 | K21EA011 | [Arranque de tubería de calefacción (P21G9-4RU5): precio en licitaciones](https://seked.co/partidas/precio-arranque-tuberia-calefaccion-p21g9-4ru5/) | 6,05 €/m | 5,73–6,50 | 4 | [ca](https://seked.co/partidas/preu-arrencada-tub-calefaccio-p21g9-4ru5/) |
| PG33-E6CR | — | [Cable RZ1-K (AS) 3×1,5 mm² (PG33-E6CR): precio en licitaciones](https://seked.co/partidas/precio-cable-rz1-k-as-3x15-mm2-pg33-e6cr/) | 2,77 €/m | 2,30–3,60 | 4 | [ca](https://seked.co/partidas/preu-cable-rz1-k-as-3x15-mm2-pg33-e6cr/) |
| PG33-E6CT | — | [Cable RZ1-K (AS) 0,6/1 kV 3x2,5 mm2 en tubo (PG33-E6CT): precio en licitaciones](https://seked.co/partidas/precio-cable-rz1-k-as-3x2-5-mm2-en-tubo-pg33-e6ct/) | 3,37 €/m | 2,49–4,55 | 4 | [ca](https://seked.co/partidas/preu-cable-rz1-k-as-3x2-5-mm2-en-tub-pg33-e6ct/) |
| P3Z3-D53G | — | [Capa de limpieza de hormigón de 10 cm (P3Z3-D53G): precio en licitaciones](https://seked.co/partidas/precio-capa-limpieza-hormigon-10-cm-p3z3-d53g/) | 17,28 €/m² | 15,63–19,36 | 4 | [ca](https://seked.co/partidas/preu-capa-neteja-formigo-10-cm-p3z3-d53g/) |
| P214W-FEMJ | — | [Corte de pavimento de hormigón (P214W-FEMJ): precio en licitaciones](https://seked.co/partidas/precio-corte-pavimento-hormigon-p214w-femj/) | 10,38 €/m | 9,68–12,51 | 4 | [ca](https://seked.co/partidas/preu-tall-paviment-formigo-p214w-femj/) |
| P214M-AKZG | — | [Derribo completo de techo con instalaciones (P214M-AKZG): precio en licitaciones](https://seked.co/partidas/precio-derribo-completo-techo-instalaciones-p214m-akzg/) | 32,73 €/m² | 18,85–51,90 | 4 | [ca](https://seked.co/partidas/preu-enderroc-complet-sostre-installacions-p214m-akzg/) |
| P214R-8GWY | — | [Derribo manual de pared de bloque de 20 cm (P214R-8GWY): precio en licitaciones](https://seked.co/partidas/precio-derribo-pared-bloque-20-cm-p214r-8gwy/) | 20,20 €/m² | 17,03–21,98 | 4 | [ca](https://seked.co/partidas/preu-enderroc-paret-bloc-20-cm-p214r-8gwy/) |
| P214E-MBWW | — | [Desmontaje de barandilla metálica (P214E-MBWW): precio en licitaciones](https://seked.co/partidas/precio-desmontaje-barandilla-metalica-p214e-mbww/) | 12,36 €/m | 11,40–13,70 | 4 | [ca](https://seked.co/partidas/preu-desmuntatge-barana-metallica-p214e-mbww/) |
| PJ43-HA1F | — | [Dosificador de jabón de plástico de 1 l (PJ43-HA1F): precio en licitaciones](https://seked.co/partidas/precio-dosificador-jabon-plastico-1l-pj43-ha1f/) | 27,56 €/ud | 24,65–28,37 | 4 | [ca](https://seked.co/partidas/preu-dosificador-sabo-plastic-1l-pj43-ha1f/) |
| PQ54-430L | — | [Encimera de granito nacional de 20 mm (PQ54-430L): precio en licitaciones](https://seked.co/partidas/precio-encimera-granito-nacional-20-mm-pq54-430l/) | 252,22 €/m² | 215,79–276,09 | 4 | [ca](https://seked.co/partidas/preu-taulell-granit-nacional-20-mm-pq54-430l/) |
| P4D9-4SMH | K4DGC500 | [Encofrado de madera para dado de apoyo (P4D9-4SMH): precio en licitaciones](https://seked.co/partidas/precio-encofrado-madera-dado-apoyo-p4d9-4smh/) | 51,08 €/m² | 46,79–55,53 | 4 | [ca](https://seked.co/partidas/preu-encofrat-fusta-dau-recolzament-p4d9-4smh/) |
| P815-3FN4 | E8122112 | [Enlucido de yeso maestreado, acabado con yeso C6 (P815-3FN4): precio en licitaciones](https://seked.co/partidas/precio-enlucido-yeso-maestreado-pared-p815-3fn4/) | 14,49 €/m² | 12,99–17,82 | 4 | [ca](https://seked.co/partidas/preu-enguixat-reglejat-parament-vertical-p815-3fn4/) |
| P815-3FNC | E8121112 | [Enlucido de yeso en paramento vertical (P815-3FNC): precio en licitaciones](https://seked.co/partidas/precio-enlucido-yeso-paramento-vertical-p815-3fnc/) | 10,06 €/m² | 8,32–13,33 | 4 | [ca](https://seked.co/partidas/preu-enguixat-parament-vertical-p815-3fnc/) |
| P815-3FMX | — | [Enlucido de yeso a buena vista, acabado escayola (P815-3FMX): precio en licitaciones](https://seked.co/partidas/precio-enyesado-buena-vista-pared-interior-p815-3fmx/) | 8,80 €/m² | 8,00–9,51 | 4 | [ca](https://seked.co/partidas/preu-enguixat-bona-vista-paret-interior-p815-3fmx/) |
| PC16-5NMM | — | [Espejo incoloro de 3 mm (PC16-5NMM): precio en licitaciones](https://seked.co/partidas/precio-espejo-incoloro-3-mm-pc16-5nmm/) | 68,27 €/m² | 64,94–71,53 | 4 | [ca](https://seked.co/partidas/preu-mirall-incolor-3-mm-pc16-5nmm/) |
| PC16-IZS2 | — | [Espejo laminado de seguridad 4+4 (PC16-IZS2): precio en licitaciones](https://seked.co/partidas/precio-espejo-laminado-seguridad-4-4-pc16-izs2/) | 98,10 €/m² | 89,00–100,41 | 4 | [ca](https://seked.co/partidas/preu-mirall-laminat-seguretat-4-4-pc16-izs2/) |
| P221D-DZ34 | K222B412 | [Excavación manual de zanja para instalaciones (P221D-DZ34): precio en licitaciones](https://seked.co/partidas/precio-excavacion-manual-zanja-instalaciones-terreno-compacto-p221d-dz34/) | 78,63 €/m³ | 59,88–102,64 | 4 | [ca](https://seked.co/partidas/preu-excavacio-manual-rasa-instalacions-terreny-compacte-p221d-dz34/) |
| PM32-DZ5C | — | [Extintor de CO2 de 5 kg (PM32-DZ5C): precio en licitaciones](https://seked.co/partidas/precio-extintor-co2-5-kg-pm32-dz5c/) | 97,54 €/ud | 90,73–115,54 | 4 | [ca](https://seked.co/partidas/preu-extintor-co2-5-kg-pm32-dz5c/) |
| P846-9JNA | — | [Falso techo PYL estándar (A) 15 mm (P846-9JNA): precio en licitaciones](https://seked.co/partidas/precio-falso-techo-placa-yeso-laminado-estandar-15-mm/) | 39,63 €/m² | 36,78–42,85 | 5 | [ca](https://seked.co/partidas/preu-cel-ras-placa-guix-laminat-estandard-a-15-mm/) |
| P846-9JO6 | — | [Falso techo de yeso laminado hidrófugo 12,5 mm (P846-9JO6): precio en licitaciones](https://seked.co/partidas/precio-falso-techo-yeso-laminado-hidrofugo-12-5-mm-p846-9jo6/) | 38,72 €/m² | 37,59–39,78 | 4 | [ca](https://seked.co/partidas/preu-cel-ras-guix-laminat-hidrofug-12-5-mm-p846-9jo6/) |
| PJ11C-3D0H | — | [Inodoro de porcelana con cisterna (PJ11C-3D0H): precio en licitaciones](https://seked.co/partidas/precio-inodoro-porcelana-cisterna-pj11c-3d0h/) | 269,35 €/ud | 236,98–293,82 | 4 | [ca](https://seked.co/partidas/preu-inodor-porcellana-cisterna-pj11c-3d0h/) |
| PJ11C-3D09 | — | [Inodoro de porcelana con salida vertical (PJ11C-3D09): precio en licitaciones](https://seked.co/partidas/precio-inodoro-porcelana-salida-vertical-pj11c-3d09/) | 320,56 €/ud | 241,83–365,49 | 4 | [ca](https://seked.co/partidas/preu-inodor-porcellana-sortida-vertical-pj11c-3d09/) |
| PG47-EOH2 | — | [Interruptor magnetotérmico bipolar de 10 A (PG47-EOH2): precio en licitaciones](https://seked.co/partidas/precio-interruptor-magnetotermico-bipolar-10-a-pg47-eoh2/) | 28,35 €/ud | 23,29–31,28 | 4 | [ca](https://seked.co/partidas/preu-interruptor-magnetotermic-bipolar-10-a-pg47-eoh2/) |
| PJ2Z3-3ECL | — | [Latiguillo flexible mallado (PJ2Z3-3ECL): precio en licitaciones](https://seked.co/partidas/precio-latiguillo-flexible-mallado-pj2z3-3ecl/) | 15,83 €/ud | 13,30–17,13 | 4 | [ca](https://seked.co/partidas/preu-maniguet-flexible-malla-pj2z3-3ecl/) |
| PJ215-3CS2 | — | [Llave de regulación para cisterna de inodoro (PJ215-3CS2): precio en licitaciones](https://seked.co/partidas/precio-llave-regulacion-cisterna-inodoro-pj215-3cs2/) | 24,14 €/ud | 21,25–26,29 | 4 | [ca](https://seked.co/partidas/preu-aixeta-regulacio-cisterna-inodor-pj215-3cs2/) |
| PB1C-61TY | — | [Pasamanos de tubo redondo D 30-50 mm pintado (PB1C-61TY): precio en licitaciones](https://seked.co/partidas/precio-pasamanos-tubo-redondo-30-50-mm-pintado-pb1c-61ty/) | 29,99 €/m | 29,30–30,58 | 4 | [ca](https://seked.co/partidas/preu-passama-tub-rodo-30-50-mm-pintat-pb1c-61ty/) |
| PGD1-E3BT | — | [Pica de puesta a tierra de 1,5 m (PGD1-E3BT): precio en licitaciones](https://seked.co/partidas/precio-pica-puesta-a-tierra-1500-mm-pgd1-e3bt/) | 31,14 €/ud | 25,89–44,14 | 4 | [ca](https://seked.co/partidas/preu-piqueta-connexio-a-terra-1500-mm-pgd1-e3bt/) |
| P89H-4V7G | E898D240 K898D240 | [Pintura plástica en fachada de cemento (P89H-4V7G): precio en licitaciones](https://seked.co/partidas/precio-pintura-plastica-fachada-cemento-p89h-4v7g/) | 6,70 €/m² | 5,70–9,29 | 4 | [ca](https://seked.co/partidas/preu-pintat-exterior-ciment-pintura-plastica-p89h-4v7g/) |
| P89I-4V8X | — | [Pintura plástica en pared de yeso (P89I-4V8X): precio en licitaciones](https://seked.co/partidas/precio-pintura-plastica-pared-yeso-p89i-4v8x/) | 5,49 €/m² | 4,99–6,22 | 4 | [ca](https://seked.co/partidas/preu-pintura-plastica-parament-guix-p89i-4v8x/) |
| P89I-4V8J | K898KTA0 | [Pintura plástica tixotrópica en techo de yeso (P89I-4V8J): precio en licitaciones](https://seked.co/partidas/precio-pintura-plastica-tixotropica-techo-yeso-p89i-4v8j/) | 9,55 €/m² | 8,61–10,96 | 4 | [ca](https://seked.co/partidas/preu-pintura-plastica-tixotropica-sostre-guix-p89i-4v8j/) |
| P2255-DPIK | — | [Relleno y compactado de zanja con arena y tierra (P2255-DPIK): precio en licitaciones](https://seked.co/partidas/precio-relleno-compactado-zanja-arena-tierra-p2255-dpik/) | 32,70 €/m³ | 30,92–34,85 | 4 | [ca](https://seked.co/partidas/preu-rebliment-piconatge-rasa-sorra-terra-p2255-dpik/) |
| P4FM-4SMO | — | [Reparación de jambas de obra cerámica (P4FM-4SMO): precio en licitaciones](https://seked.co/partidas/precio-reparacion-jambas-obra-ceramica-p4fm-4smo/) | 614,36 €/m³ | 609,67–622,87 | 4 | [ca](https://seked.co/partidas/preu-reparacio-brancals-obra-ceramica-p4fm-4smo/) |
| P9U9-HAAS | — | [Rodapié de resina y polvo de mármol de 9,5 cm (P9U9-HAAS): precio en licitaciones](https://seked.co/partidas/precio-rodapie-resina-polvo-marmol-9-5-cm-p9u9-haas/) | 7,36 €/m | 6,93–11,13 | 4 | [ca](https://seked.co/partidas/preu-socol-resina-pols-marbre-9-5-cm-p9u9-haas/) |
| P9U9-HAAP | — | [Rodapié sintético de 7 cm (P9U9-HAAP): precio en licitaciones](https://seked.co/partidas/precio-rodapie-sintetico-7-cm-p9u9-haap/) | 7,05 €/ml | 6,92–7,47 | 4 | [ca](https://seked.co/partidas/preu-socol-sintetic-7-cm-p9u9-haap/) |
| PG6O-77RC | — | [Toma de corriente universal 2P+T 16 A, empotrada (PG6O-77RC): precio en licitaciones](https://seked.co/partidas/precio-toma-corriente-universal-2p-t-16a-empotrada-pg6o-77rc/) | 14,18 €/ud | 14,02–14,95 | 4 | [ca](https://seked.co/partidas/preu-presa-corrent-universal-2p-t-16a-encastada-pg6o-77rc/) |
| P446-DMC6 | — | [Acero S275JR para elementos de anclaje (P446-DMC6): precio en licitaciones](https://seked.co/partidas/precio-acero-s275jr-elementos-anclaje-p446-dmc6/) | 2,50 €/kg | 2,41–2,60 | 3 | [ca](https://seked.co/partidas/preu-acer-s275jr-elements-ancoratge-p446-dmc6/) |
| P4C3-4SK5 | — | [Apuntalamiento de techo hasta 3 m (P4C3-4SK5): precio en licitaciones](https://seked.co/partidas/precio-apuntalamiento-techo-3-m-p4c3-4sk5/) | 23,96 €/m² | 19,34–34,56 | 3 | [ca](https://seked.co/partidas/preu-apuntalament-sostre-3-m-p4c3-4sk5/) |
| P2142-4RN0 | — | [Arranque de aplacado de piedra natural (P2142-4RN0): precio en licitaciones](https://seked.co/partidas/precio-arranque-aplacado-piedra-natural-p2142-4rn0/) | 14,62 €/m² | 13,82–14,81 | 3 | [ca](https://seked.co/partidas/preu-arrencada-aplacat-pedra-natural-p2142-4rn0/) |
| P21GS-4RVA | — | [Arranque de bidé (P21GS-4RVA): precio en licitaciones](https://seked.co/partidas/precio-arranque-bide-p21gs-4rva/) | 13,04 €/ud | 12,55–18,56 | 3 | [ca](https://seked.co/partidas/preu-arrencada-bidet-p21gs-4rva/) |
| P2145-4RS0 | K21B3011 | [Arranque de reja metálica (P2145-4RS0): precio en licitaciones](https://seked.co/partidas/precio-arranque-reja-metalica-p2145-4rs0/) | 8,02 €/m² | 8,02–9,04 | 3 | [ca](https://seked.co/partidas/preu-arrencada-reixa-metallica-p2145-4rs0/) |
| P2143-4RR5 | K219A121 | [Arranque de revestimiento de peldaño (P2143-4RR5): precio en licitaciones](https://seked.co/partidas/precio-arranque-revestimiento-peldano-p2143-4rr5/) | 7,27 €/m | 6,07–7,79 | 3 | [ca](https://seked.co/partidas/preu-arrencada-revestiment-esglao-p2143-4rr5/) |
| PB13-61TX | — | [Barandilla de acero para pintar de 120 a 140 cm (PB13-61TX): precio en licitaciones](https://seked.co/partidas/precio-barandilla-acero-para-pintar-120-140-cm-pb13-61tx/) | 126,77 €/m | 126,38–135,61 | 3 | [ca](https://seked.co/partidas/preu-barana-acer-per-a-pintar-120-140-cm-pb13-61tx/) |
| PG12-DH76 | — | [Caja de derivación 80×80 mm IP40 (PG12-DH76): precio en licitaciones](https://seked.co/partidas/precio-caja-derivacion-80x80-ip40-pg12-dh76/) | 7,26 €/ud | 7,26–8,37 | 3 | [ca](https://seked.co/partidas/preu-caixa-derivacio-80x80-ip40-pg12-dh76/) |
| PG65-483R | — | [Caja de mecanismos empotrada, un elemento (PG65-483R): precio en licitaciones](https://seked.co/partidas/precio-caja-mecanismos-empotrada-un-elemento-pg65-483r/) | 3,78 €/ud | 3,61–3,91 | 3 | [ca](https://seked.co/partidas/preu-caixa-mecanismes-encastada-un-element-pg65-483r/) |
| P6126-58OL | — | [Cerramiento de ladrillo hueco de 14 cm (P6126-58OL): precio en licitaciones](https://seked.co/partidas/precio-cerramiento-ladrillo-hueco-14-cm-p6126-58ol/) | 44,96 €/m² | 43,96–54,74 | 3 | [ca](https://seked.co/partidas/preu-tancament-mao-calat-14-cm-p6126-58ol/) |
| PE53-4UF7 | — | [Conducto rectangular de lana mineral de vidrio (PE53-4UF7): precio en licitaciones](https://seked.co/partidas/precio-conducto-lana-mineral-vidrio-pe53-4uf7/) | 29,24 €/m² | 22,10–35,38 | 3 | [ca](https://seked.co/partidas/preu-conducte-llana-mineral-vidre-pe53-4uf7/) |
| PG1D-H9VR | — | [Conjunto de protección y medida TMF10 (PG1D-H9VR): precio en licitaciones](https://seked.co/partidas/precio-conjunto-proteccion-medida-tmf10-pg1d-h9vr/) | 609,48 €/ud | 491,44–749,80 | 3 | [ca](https://seked.co/partidas/preu-conjunt-proteccio-mesura-tmf10-pg1d-h9vr/) |
| P21Z2-4RXK | K21Z2760 | [Corte en pared cerámica de 6 a 8 cm (P21Z2-4RXK): precio en licitaciones](https://seked.co/partidas/precio-corte-pared-ceramica-6-8-cm-p21z2-4rxk/) | 7,91 €/m | 6,66–8,21 | 3 | [ca](https://seked.co/partidas/preu-tall-paret-ceramica-6-8-cm-p21z2-4rxk/) |
| P214W-FEMG | — | [Corte de pavimento bituminoso de 15 cm (P214W-FEMG): precio en licitaciones](https://seked.co/partidas/precio-corte-pavimento-bituminoso-15-cm-p214w-femg/) | 5,41 €/m | 3,75–6,36 | 3 | [ca](https://seked.co/partidas/preu-tall-paviment-bituminos-15-cm-p214w-femg/) |
| P214O-4RO4 | — | [Derribo manual de muro de fábrica cerámica (P214O-4RO4): precio en licitaciones](https://seked.co/partidas/precio-derribo-manual-muro-fabrica-ceramica-p214o-4ro4/) | 154,52 €/m³ | 129,09–165,58 | 3 | [ca](https://seked.co/partidas/preu-enderroc-manual-mur-obra-ceramica-p214o-4ro4/) |
| P214T-4RQB | — | [Derribo puntual de tabique para hueco de 30x30 cm (P214T-4RQB): precio en licitaciones](https://seked.co/partidas/precio-derribo-puntual-tabique-hueco-30x30-cm-p214t-4rqb/) | 3,30 €/ud | 3,08–3,55 | 3 | [ca](https://seked.co/partidas/preu-enderroc-puntual-enva-forat-30x30-cm-p214t-4rqb/) |
| P21GH-HCWP | — | [Desmontaje de caja general de protección (P21GH-HCWP): precio en licitaciones](https://seked.co/partidas/precio-desmontaje-caja-general-proteccion-p21gh-hcwp/) | 13,94 €/ud | 13,68–14,94 | 3 | [ca](https://seked.co/partidas/preu-desmuntatge-caixa-general-proteccio-p21gh-hcwp/) |
| P21DD-HBKB | — | [Desmontaje de luminaria superficial (P21DD-HBKB): precio en licitaciones](https://seked.co/partidas/precio-desmontaje-luminaria-superficial-p21dd-hbkb/) | 5,09 €/ud | 4,86–7,53 | 3 | [ca](https://seked.co/partidas/preu-desmuntatge-llumenera-superficial-p21dd-hbkb/) |
| P21GH-HCWX | — | [Desmontaje de mecanismo eléctrico (P21GH-HCWX): precio en licitaciones](https://seked.co/partidas/precio-desmontaje-mecanismo-electrico-p21gh-hcwx/) | 4,80 €/ud | 2,50–4,83 | 3 | [ca](https://seked.co/partidas/preu-desmuntatge-mecanisme-electric-p21gh-hcwx/) |
| PG4B-DWYF | — | [Diferencial bipolar AC de 40 A (PG4B-DWYF): precio en licitaciones](https://seked.co/partidas/precio-diferencial-bipolar-ac-40-a-pg4b-dwyf/) | 112,37 €/ud | 99,25–133,18 | 3 | [ca](https://seked.co/partidas/preu-diferencial-bipolar-ac-40-a-pg4b-dwyf/) |
| P811-3FBV | — | [Enfoscado maestreado en pared interior (P811-3FBV): precio en licitaciones](https://seked.co/partidas/precio-enfoscado-pared-interior-p811-3fbv/) | 22,06 €/m² | 20,62–25,95 | 3 | [ca](https://seked.co/partidas/preu-arrebossat-parament-interior-p811-3fbv/) |
| P815-3FMZ | — | [Enlucido de yeso en techo (P815-3FMZ): precio en licitaciones](https://seked.co/partidas/precio-enlucido-yeso-techo-p815-3fmz/) | 10,30 €/m² | 9,09–10,85 | 3 | [ca](https://seked.co/partidas/preu-enguixat-guix-sostre-p815-3fmz/) |
| PC16-5NML | — | [Espejo de luna incolora de 5 mm (PC16-5NML): precio en licitaciones](https://seked.co/partidas/precio-espejo-luna-incolora-5-mm-pc16-5nml/) | 105,97 €/m² | 83,22–109,03 | 4 | [ca](https://seked.co/partidas/preu-mirall-lluna-incolora-5-mm-pc16-5nml/) |
| P84N-A82C | — | [Formación de cajón en falso techo de PYL (P84N-A82C): precio en licitaciones](https://seked.co/partidas/precio-formacion-cajon-falso-techo-pyl-p84n-a82c/) | 48,55 €/m² | 47,49–80,78 | 3 | [ca](https://seked.co/partidas/preu-formacio-caixo-cel-ras-pgl-p84n-a82c/) |
| PJ217-3SCI | — | [Grifo mezclador temporizado para lavabo (PJ217-3SCI): precio en licitaciones](https://seked.co/partidas/precio-grifo-mezclador-temporizado-lavabo-pj217-3sci/) | 77,02 €/ud | 71,31–78,09 | 3 | [ca](https://seked.co/partidas/preu-aixeta-mescladora-temporitzada-lavabo-pj217-3sci/) |
| PG47-ELQF | — | [Interruptor magnetotérmico 10 A bipolar (PIA curva C) (PG47-ELQF): precio en licitaciones](https://seked.co/partidas/precio-interruptor-magnetotermico-10a-bipolar-pia-curva-c-pg47-elqf/) | 39,13 €/ud | 31,88–42,61 | 4 | [ca](https://seked.co/partidas/preu-interruptor-magnetotermic-10a-bipolar-pia-corba-c-pg47-elqf/) |
| PG47-ELX8 | — | [Interruptor magnetotérmico 16 A bipolar, curva C (PG47-ELX8): precio en licitaciones](https://seked.co/partidas/precio-interruptor-magnetotermico-16a-bipolar-curva-c-pg47-elx8/) | 36,91 €/ud | 32,29–42,40 | 3 | [ca](https://seked.co/partidas/preu-interruptor-magnetotermic-16a-bipolar-corba-c-pg47-elx8/) |
| PJ2Z3-3ECK | — | [Latiguillo flexible de malla metálica (PJ2Z3-3ECK): precio en licitaciones](https://seked.co/partidas/precio-latiguillo-flexible-malla-metalica-pj2z3-3eck/) | 14,72 €/ud | 13,39–16,55 | 3 | [ca](https://seked.co/partidas/preu-maniguet-flexible-malla-metallica-pj2z3-3eck/) |
| P662-6YAE | — | [Módulo frontal de cabina sanitaria fenólica 100 cm (P662-6YAE): precio en licitaciones](https://seked.co/partidas/precio-modulo-frontal-cabina-sanitaria-fenolica-100-cm-p662-6yae/) | 290,03 €/ud | 283,46–347,03 | 3 | [ca](https://seked.co/partidas/preu-modul-frontal-cabina-sanitaria-fenolica-100-cm-p662-6yae/) |
| PAV9-4VJY | — | [Persiana enrollable de aluminio (PAV9-4VJY): precio en licitaciones](https://seked.co/partidas/precio-persiana-enrollable-aluminio-pav9-4vjy/) | 88,44 €/m² | 86,17–88,44 | 3 | [ca](https://seked.co/partidas/preu-persiana-enrotllable-alumini-pav9-4vjy/) |
| P894-4V98 | — | [Pintado de barandilla y reja de acero (P894-4V98): precio en licitaciones](https://seked.co/partidas/precio-pintado-barandilla-reja-acero-p894-4v98/) | 30,26 €/m² | 27,24–33,79 | 3 | [ca](https://seked.co/partidas/preu-pintat-barana-reixa-acer-p894-4v98/) |
| P89C-3915 | E894BBJ0 K894BBJ0 | [Pintado de viga de acero con esmalte (P89C-3915): precio en licitaciones](https://seked.co/partidas/precio-pintado-viga-acero-esmalte-p89c-3915/) | 29,15 €/m² | 27,51–33,88 | 3 | [ca](https://seked.co/partidas/preu-pintat-biga-acer-esmalt-p89c-3915/) |
| PAN6-BFX5 | — | [Precerco para puerta corredera empotrada (PAN6-BFX5): precio en licitaciones](https://seked.co/partidas/precio-precerco-puerta-corredera-empotrada-pan6-bfx5/) | 194,86 €/ud | 181,48–201,11 | 3 | [ca](https://seked.co/partidas/preu-bastiment-base-porta-corredissa-encastada-pan6-bfx5/) |
| P8A4-AKV8 | — | [Protección superficial de madera con lasur (P8A4-AKV8): precio en licitaciones](https://seked.co/partidas/precio-proteccion-superficial-madera-lasur-p8a4-akv8/) | 7,21 €/m² | 6,54–13,95 | 3 | [ca](https://seked.co/partidas/preu-proteccio-superficial-fusta-lasur-p8a4-akv8/) |
| PGD4-614N | — | [Punto de conexión a tierra con puente seccionador (PGD4-614N): precio en licitaciones](https://seked.co/partidas/precio-punto-conexion-tierra-puente-seccionador-pgd4-614n/) | 51,61 €/ud | 44,08–56,05 | 3 | [ca](https://seked.co/partidas/preu-punt-connexio-terra-pont-seccionador-pgd4-614n/) |
| P84O-AHFB | — | [Registro de falso techo 50x50 cm (P84O-AHFB): precio en licitaciones](https://seked.co/partidas/precio-registro-falso-techo-50x50-p84o-ahfb/) | 28,58 €/ud | 27,59–30,16 | 3 | [ca](https://seked.co/partidas/preu-registre-cel-ras-50x50-p84o-ahfb/) |
| P21Q2-8GXR | — | [Retirada de banco de madera (P21Q2-8GXR): precio en licitaciones](https://seked.co/partidas/precio-retirada-banco-madera-p21q2-8gxr/) | 14,24 €/ud | 11,62–15,61 | 3 | [ca](https://seked.co/partidas/preu-retirada-banc-fusta-p21q2-8gxr/) |
| P21Q2-8GXP | — | [Retirada de papelera anclada al suelo (P21Q2-8GXP): precio en licitaciones](https://seked.co/partidas/precio-retirada-papelera-anclada-suelo-p21q2-8gxp/) | 5,66 €/ud | 5,32–5,78 | 3 | [ca](https://seked.co/partidas/preu-retirada-paperera-ancorada-terra-p21q2-8gxp/) |
| P9U8-4Z7X | — | [Rodapié de gres extruido esmaltado (P9U8-4Z7X): precio en licitaciones](https://seked.co/partidas/precio-rodapie-gres-extruido-esmaltado-p9u8-4z7x/) | 9,16 €/m | 8,88–9,84 | 3 | [ca](https://seked.co/partidas/preu-socol-gres-extruit-esmaltat-p9u8-4z7x/) |
| PMS0-6Z0D | — | [Rótulo de instalación de protección contra incendios (PMS0-6Z0D): precio en licitaciones](https://seked.co/partidas/precio-rotulo-proteccion-contra-incendios-pms0-6z0d/) | 7,87 €/ud | 7,15–8,82 | 3 | [ca](https://seked.co/partidas/preu-retol-proteccio-contra-incendis-pms0-6z0d/) |
| P7DB-65O3 | — | [Sellado intumescente de paso de instalaciones (P7DB-65O3): precio en licitaciones](https://seked.co/partidas/precio-sellado-intumescente-paso-instalaciones-p7db-65o3/) | 316,08 €/m² | 262,94–333,73 | 3 | [ca](https://seked.co/partidas/preu-segellat-intumescent-pas-installacions-p7db-65o3/) |
| PG2N-EUJJ | — | [Tubo corrugado de PVC de 20 mm (PG2N-EUJJ): precio en licitaciones](https://seked.co/partidas/precio-tubo-corrugado-pvc-20-mm-pg2n-eujj/) | 1,27 €/m | 1,24–1,42 | 3 | [ca](https://seked.co/partidas/preu-tub-corrugat-pvc-20-mm-pg2n-eujj/) |
| PG2N-EUJP | — | [Tubo corrugado flexible de PVC de 32 mm (PG2N-EUJP): precio en licitaciones](https://seked.co/partidas/precio-tubo-corrugado-pvc-32-mm-pg2n-eujp/) | 1,61 €/m | 1,60–1,77 | 3 | [ca](https://seked.co/partidas/preu-tub-corrugat-pvc-32-mm-pg2n-eujp/) |
| PG2N-EUHT | — | [Tubo corrugado sin halógenos 25 mm empotrado (PG2N-EUHT): precio en licitaciones](https://seked.co/partidas/precio-tubo-corrugado-sin-halogenos-25-mm-empotrado-pg2n-euht/) | 2,49 €/m | 1,72–2,50 | 3 | [ca](https://seked.co/partidas/preu-tub-corrugat-sense-halogens-25-mm-encastat-pg2n-euht/) |
| PJ186-3CNG | — | [Vertedero de porcelana con alimentación integrada (PJ186-3CNG): precio en licitaciones](https://seked.co/partidas/precio-vertedero-porcelana-alimentacion-integrada-pj186-3cng/) | 178,39 €/ud | 163,46–194,51 | 3 | [ca](https://seked.co/partidas/preu-abocador-porcellana-alimentacio-integrada-pj186-3cng/) |
| PB92-H8NO | — | [Vinilo autoadhesivo con pictogramas (PB92-H8NO): precio en licitaciones](https://seked.co/partidas/precio-vinilo-autoadhesivo-pictogramas-pb92-h8no/) | 386,72 €/m² | 304,68–440,91 | 3 | [ca](https://seked.co/partidas/preu-vinil-autoadhesiu-pictogrames-pb92-h8no/) |
| P89E-4VV7 | — | [Pintura de puertas ciegas de acero con esmalte sintético (P89E-4VV7): precio en licitaciones](https://seked.co/partidas/precio-pintura-puerta-ciega-acero-esmalte-sintetico-p89e-4vv7/) | 26,99 €/m² | 24,89–28,74 | 3 | [ca](https://seked.co/partidas/preu-pintat-porta-cega-acer-esmalt-sintetic-p89e-4vv7/) |
| PM32-DZ3Y | EM31261M | [Extintor de polvo seco polivalente de 6 kg, cromado (PM32-DZ3Y): precio en licitaciones](https://seked.co/partidas/precio-extintor-polvo-seco-6-kg-cromado-pm32-dz3y/) | 71,22 €/ud | 68,47–82,67 | 3 | [ca](https://seked.co/partidas/preu-extintor-pols-seca-6-kg-cromat-pm32-dz3y/) |
| PG2N-EUH7 | EG222711 KG222711 | [Tubo corrugado de PVC de 20 mm empotrado (PG2N-EUH7): precio en licitaciones](https://seked.co/partidas/precio-tubo-corrugado-pvc-20-mm-empotrado-pg2n-euh7/) | 1,26 €/m | 1,12–1,46 | 3 | [ca](https://seked.co/partidas/preu-tub-corrugat-pvc-20-mm-encastat-pg2n-euh7/) |
| P214O-4RNV | — | [Derribo de entrevigado de hasta 60 cm de intereje (P214O-4RNV): precio en licitaciones](https://seked.co/partidas/precio-derribo-entrevigado-60-cm-intereje-p214o-4rnv/) | 13,90 €/m² | 10,16–15,94 | 3 | [ca](https://seked.co/partidas/preu-enderroc-entrebigat-60-cm-intereix-p214o-4rnv/) |
| P662-6YAG | — | [Módulo frontal de cabina sanitaria fenólica de 160 cm (P662-6YAG): precio en licitaciones](https://seked.co/partidas/precio-modulo-frontal-cabina-sanitaria-fenolica-160-cm-p662-6yag/) | 413,66 €/ud | 404,91–422,40 | 2 | [ca](https://seked.co/partidas/preu-modul-frontal-cabina-sanitaria-fenolica-160-cm-p662-6yag/) |
| PG2N-EUHS | EG22H711 | [Tubo corrugado sin halógenos de 20 mm empotrado (PG2N-EUHS): precio en licitaciones](https://seked.co/partidas/precio-tubo-corrugado-sin-halogenos-20-mm-empotrado-pg2n-euhs/) | 2,16 €/m | 2,09–2,27 | 3 | [ca](https://seked.co/partidas/preu-tub-corrugat-sense-halogens-20-mm-encastat-pg2n-euhs/) |
| PG47-EOHS | — | [Interruptor magnetotérmico 16 A tetrapolar (4P), curva C (PG47-EOHS): precio en licitaciones](https://seked.co/partidas/precio-interruptor-magnetotermico-16a-tetrapolar-curva-c-pg47-eohs/) | 84,53 €/ud | 78,69–91,08 | 3 | [ca](https://seked.co/partidas/preu-interruptor-magnetotermic-16a-tetrapolar-corba-c-pg47-eohs/) |
| PG3B-E7CU | EG380902 KG380902 | [Conductor de cobre desnudo 1x35 mm² en superficie (PG3B-E7CU): precio en licitaciones](https://seked.co/partidas/precio-conductor-cobre-desnudo-1x35-mm2-pg3b-e7cu/) | 9,68 €/m | 9,30–10,65 | 3 | [ca](https://seked.co/partidas/preu-conductor-coure-nu-1x35-mm2-pg3b-e7cu/) |
| P89H-4V77 | — | [Pintura al silicato en paramento exterior de cemento (P89H-4V77): precio en licitaciones](https://seked.co/partidas/precio-pintura-silicato-pared-exterior-cemento-p89h-4v77/) | 11,21 €/m² | 10,83–13,03 | 4 | [ca](https://seked.co/partidas/preu-pintat-silicat-parament-exterior-ciment-p89h-4v77/) |
| PH57-B3BJ | — | [Luz de emergencia LED no permanente, 170-200 lm, 1 h (PH57-B3BJ): precio en licitaciones](https://seked.co/partidas/precio-luz-emergencia-led-200-lm-1-h-superficie-ph57-b3bj/) | 99,79 €/ud | 78,24–105,35 | 3 | [ca](https://seked.co/partidas/preu-llum-emergencia-led-200-lm-1-h-superficie-ph57-b3bj/) |
| P89I-4V8K | K898JTA0 | [Pintura plástica tixotrópica en pared de yeso (P89I-4V8K): precio en licitaciones](https://seked.co/partidas/precio-pintura-plastica-tixotropica-pared-yeso-p89i-4v8k/) | 7,75 €/m² | 7,75–8,58 | 3 | [ca](https://seked.co/partidas/preu-pintat-paret-guix-pintura-plastica-tixotropica-p89i-4v8k/) |
| PMD1-38EO | — | [Conductor blindado y apantallado 4x0,22 + 2x0,75 mm² (PMD1-38EO): precio en licitaciones](https://seked.co/partidas/precio-conductor-blindado-apantallado-4x0-22-2x0-75-mm2-pmd1-38eo/) | 1,52 €/m | 1,31–1,58 | 3 | [ca](https://seked.co/partidas/preu-conductor-blindat-apantallat-4x0-22-2x0-75-mm2-pmd1-38eo/) |
| P2141-4RRP | — | [Arranque de persiana enrollable de hasta 3 m² (P2141-4RRP): precio en licitaciones](https://seked.co/partidas/precio-arranque-persiana-enrollable-3-m2-p2141-4rrp/) | 13,32 €/ud | 9,50–13,69 | 3 | [ca](https://seked.co/partidas/preu-arrencada-persiana-enrotllable-3-m2-p2141-4rrp/) |
| P2241-52SN | — | [Repaso y compactación de caja de pavimento al 95 % PM (P2241-52SN): precio en licitaciones](https://seked.co/partidas/precio-repaso-compactacion-caja-pavimento-95-pm-p2241-52sn/) | 1,78 €/m² | 1,64–1,86 | 3 | [ca](https://seked.co/partidas/preu-repas-piconatge-caixa-paviment-95-pm-p2241-52sn/) |
| P2143-4RQV | — | [Arranque de zócalo de madera (P2143-4RQV): precio en licitaciones](https://seked.co/partidas/precio-arranque-zocalo-madera-p2143-4rqv/) | 0,87 €/m | 0,70–1,03 | 3 | [ca](https://seked.co/partidas/preu-arrencada-socol-fusta-p2143-4rqv/) |
| P2217-55T8 | E2213422 | [Excavación de rebaje en terreno compacto con pala (P2217-55T8): precio en licitaciones](https://seked.co/partidas/precio-excavacion-rebaje-terreno-compacto-p2217-55t8/) | 4,22 €/m³ | 4,14–4,32 | 3 | [ca](https://seked.co/partidas/preu-excavacio-rebaix-terreny-compacte-p2217-55t8/) |
| PG47-EOHU | — | [Interruptor magnetotérmico 25 A tetrapolar (4P), curva C (PG47-EOHU): precio en licitaciones](https://seked.co/partidas/precio-interruptor-magnetotermico-25a-tetrapolar-curva-c-pg47-eohu/) | 88,26 €/ud | 79,16–95,21 | 3 | [ca](https://seked.co/partidas/preu-interruptor-magnetotermic-25a-tetrapolar-corba-c-pg47-eohu/) |
| PJ43-HA1G | — | [Dosificador de jabón de latón cromado de 500 cc (PJ43-HA1G): precio en licitaciones](https://seked.co/partidas/precio-dosificador-jabon-laton-cromado-500-cc-pj43-ha1g/) | 78,78 €/ud | 76,87–83,18 | 3 | [ca](https://seked.co/partidas/preu-dosificador-sabo-llauto-cromat-500-cc-pj43-ha1g/) |
| P2242-53C6 | — | [Repaso y compactación de explanada al 95 % PM (P2242-53C6): precio en licitaciones](https://seked.co/partidas/precio-repaso-compactacion-explanada-95-pm-p2242-53c6/) | 2,66 €/m² | 2,08–3,18 | 3 | [ca](https://seked.co/partidas/preu-repas-piconatge-esplanada-95-pm-p2242-53c6/) |
| P4FF-EGW4 | — | [Pared estructural de ladrillo perforado de 14 cm (P4FF-EGW4): precio en licitaciones](https://seked.co/partidas/precio-pared-estructural-ladrillo-perforado-14-cm-p4ff-egw4/) | 347,31 €/m³ | 340,13–365,98 | 3 | [ca](https://seked.co/partidas/preu-paret-estructural-mao-calat-14-cm-p4ff-egw4/) |
| P811-3F9B | — | [Enfoscado maestreado interior con mortero mixto (P811-3F9B): precio en licitaciones](https://seked.co/partidas/precio-enfoscado-maestreado-interior-mortero-mixto-p811-3f9b/) | 32,09 €/m² | 29,44–36,98 | 3 | [ca](https://seked.co/partidas/preu-arrebossat-reglejat-interior-morter-mixt-p811-3f9b/) |
| P811-3FBS | — | [Enfoscado a buena vista interior con mortero de cal (P811-3FBS): precio en licitaciones](https://seked.co/partidas/precio-enfoscado-buena-vista-interior-mortero-cal-p811-3fbs/) | 26,19 €/m² | 19,87–27,05 | 3 | [ca](https://seked.co/partidas/preu-arrebossat-bona-vista-interior-morter-calc-p811-3fbs/) |
| P811-3FFT | — | [Enfoscado a buena vista exterior a más de 3 m (P811-3FFT): precio en licitaciones](https://seked.co/partidas/precio-enfoscado-buena-vista-exterior-mas-3-m-p811-3fft/) | 32,04 €/m² | 31,34–62,59 | 3 | [ca](https://seked.co/partidas/preu-arrebossat-bona-vista-exterior-mes-3-m-p811-3fft/) |
| P824-3R8I | — | [Alicatado con gres extruido esmaltado (16–25 piezas/m²) (P824-3R8I): precio en licitaciones](https://seked.co/partidas/precio-alicatado-gres-extruido-esmaltado-p824-3r8i/) | 33,57 €/m² | 32,29–41,44 | 3 | [ca](https://seked.co/partidas/preu-enrajolat-gres-extruit-esmaltat-p824-3r8i/) |
| P9U8-4Z8O | — | [Rodapié de gres porcelánico de 8 cm (P9U8-4Z8O): precio en licitaciones](https://seked.co/partidas/precio-rodapie-gres-porcelanico-8-cm-p9u8-4z8o/) | 8,32 €/m | 8,29–9,28 | 3 | [ca](https://seked.co/partidas/preu-socol-gres-porcellanic-8-cm-p9u8-4z8o/) |

## También en Kaggle

https://www.kaggle.com/datasets/sekedai/construction-prices-from-catalan-public-tenders

## Licencia

Datos: CC BY 4.0. Cita como: *Seked, Precios de partidas en licitaciones públicas de Cataluña, https://seked.co/partidas/*.
