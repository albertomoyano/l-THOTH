# 04 — Partes y piezas (FMetadatosCapitulos, tablas `partes_libro`, `capitulos`, `capitulo_autor`)

## Partes (`partes_libro`)

| orden | titulo | subtitulo | doi_parte |
|---|---|---|---|
| 1 | Materialidades del archivo | (vacío) | (vacío) |
| 2 | Circulaciones | (vacío) | (vacío) |

`doi_parte` queda vacío: las partes con DOI son un pendiente de crossref-libros.md.

## Mapa de piezas

| nombre_archivo | tipo_capitulo | parte | DOI | .md | autores (`capitulo_autor`) |
|---|---|---|---|---|---|
| fm-00-PORTADILLA | portadilla | | | no | |
| fm-01-PORTADA | portada | | | no | |
| fm-02-CREDITOS | creditos | | | no | |
| fm-03-DEDICATORIA | dedicatoria | | | sí | |
| fm-10-PROLOGO | prologo | | (sin DOI) | sí | Elena Rivas Montes (autor) |
| fm-11-INTRODUCCION | introduccion | | 10.5555/lthoth.2027.00 | sí | Martín Ocampo (autor) |
| a-01-CATALOGOS | capitulo | 1 | 10.5555/lthoth.2027.01 | sí | Lucía Ferreyra Ibarra, Martín Ocampo (autor) |
| a-02-IMPRENTAS | capitulo | 1 | 10.5555/lthoth.2027.02 | sí | Valeria Sosa Quiroga (autor) |
| a-03-DEPOSITO-LEGAL | capitulo | 2 | 10.5555/lthoth.2027.03 | sí | (ninguno: autor corporativo) |
| a-04-TRADUCCIONES | capitulo | 2 | 10.5555/lthoth.2027.04 | sí | Ana Beatriz Moreira (autor), Diego Herrera Paz (traductor) |
| bm-10-APENDICE | apendice | | (sin DOI) | sí | Lucía Ferreyra Ibarra, Martín Ocampo (autor) |
| bm-20-SOBRE-AUTORES | sobre_autores | | (sin DOI) | sí | |
| bm-99-COLOFON | colofon | | | no | |

Los cuatro `capitulo` llevan DOI: F5 frena un capítulo sin DOI cuando hay al menos uno.

Valores comunes a todas las piezas con .md, salvo que se indique otra cosa:

| Campo | Valor |
|---|---|
| idioma_capitulo | es |
| licencia | CC BY 4.0 |
| url_licencia | https://creativecommons.org/licenses/by/4.0/ |
| copyright_year | 2027 |
| estado_capitulo | en_produccion |
| url_capitulo | https://example.org/l-thoth/h-{nombre_archivo}.html (la regla F4) |
| url_pdf | https://example.org/l-thoth/{nombre_archivo}.pdf |

En `capitulo_autor`, la afiliación «del momento» copia la actual de cada autor (ver `02-autores.md`).

---

## fm-10-PROLOGO

- titulo_capitulo: Prólogo
- copyright_holder: Elena Rivas Montes
- Sin resumen ni palabras clave.

## fm-11-INTRODUCCION

- titulo_capitulo: Introducción
- subtitulo: Leer los archivos de la edición
- doi: 10.5555/lthoth.2027.00
- copyright_holder: Martín Ocampo
- resumen_1 (es): La introducción presenta el problema común del volumen —la dispersión de los archivos editoriales— y explica cómo se organizan los capítulos.
- palabras_clave_1 (es): archivos editoriales; historia del libro

## a-01-CATALOGOS

Prueba: dos autores con ORCID y ROR, tres idiomas, financiamiento con ROR y forma abreviada de la autoría.

- titulo_capitulo: Catálogos que ya no existen
- subtitulo: Reconstruir el fondo de una editorial universitaria
- titulo_corto: Catálogos que ya no existen
- doi: 10.5555/lthoth.2027.01
- autoria_apertura: L. Ferreyra Ibarra; M. Ocampo
- copyright_holder: Lucía Ferreyra Ibarra; Martín Ocampo
- resumen_1 · idioma_resumen_1 `es`: El capítulo reconstruye el catálogo de una editorial universitaria cerrada en 1976 a partir de fuentes indirectas: reseñas, avisos de prensa, fichas de bibliotecas y registros de depósito legal. Propone un método para estimar cuántos títulos faltan y evaluar la confiabilidad de cada fuente.
- resumen_2 · idioma_resumen_2 `en`: This chapter reconstructs the catalogue of a university press closed in 1976 from indirect sources: reviews, press advertisements, library records and legal deposit registers. It proposes a method to estimate missing titles and to assess the reliability of each source.
- resumen_3 · idioma_resumen_3 `pt`: O capítulo reconstrói o catálogo de uma editora universitária fechada em 1976 a partir de fontes indiretas: resenhas, anúncios de imprensa, fichas de bibliotecas e registros de depósito legal.
- palabras_clave_1 `es`: catálogos editoriales; edición universitaria; fuentes indirectas
- palabras_clave_2 `en`: publishers' catalogues; university presses; indirect sources
- palabras_clave_3 `pt`: catálogos editoriais; edição universitária; fontes indiretas
- financiamiento: Agencia Nacional de Promoción Científica y Tecnológica (https://ror.org/03stxzb56)
- numero_proyecto: PICT-2099-00001 (ficticio)
- funding_statement: Este trabajo fue financiado por la Agencia Nacional de Promoción Científica y Tecnológica, proyecto PICT-2099-00001.
- conflictos_interes: Los autores declaran no tener conflictos de interés. · tiene_conflictos: No

## a-02-IMPRENTAS

Prueba: autora sin ORCID y afiliación sin ROR; resumen en un solo idioma.

- titulo_capitulo: Libros de imprenta como fuente
- doi: 10.5555/lthoth.2027.02
- copyright_holder: Valeria Sosa Quiroga
- resumen_1 `es`: A partir de los libros de trabajo de tres imprentas locales, el capítulo muestra qué datos de producción —tiradas, papel, plazos— pueden recuperarse cuando falta el archivo de la editorial.
- palabras_clave_1 `es`: imprentas; libros de trabajo; tiradas

## a-03-DEPOSITO-LEGAL

Prueba: autor corporativo, sin filas en `capitulo_autor`.

- titulo_capitulo: El depósito legal como archivo involuntario
- doi: 10.5555/lthoth.2027.03
- autor_corporativo: Colectivo de Estudios del Libro
- grupo_autores: (vacío)
- autoria_apertura: Colectivo de Estudios del Libro
- copyright_holder: Colectivo de Estudios del Libro
- resumen_1 `es`: El capítulo examina los registros de depósito legal como un archivo que nadie se propuso armar y discute sus límites como fuente para la historia de la edición.
- resumen_2 `en`: The chapter examines legal deposit records as an archive no one set out to build and discusses their limits as a source for publishing history.
- palabras_clave_1 `es`: depósito legal; bibliotecas nacionales
- palabras_clave_2 `en`: legal deposit; national libraries

## a-04-TRADUCCIONES

Prueba: capítulo traducido del portugués, con autora y traductor.

- titulo_capitulo: Traducir para circular
- subtitulo: Libros académicos entre Brasil y la Argentina
- titulo_traducido: Traduzir para circular: livros acadêmicos entre o Brasil e a Argentina
- idioma_titulo_traducido: pt
- doi: 10.5555/lthoth.2027.04
- copyright_holder: Ana Beatriz Moreira
- resumen_1 `es`: La autora analiza los programas de traducción que hicieron circular libros académicos brasileños en la Argentina entre 1990 y 2020, y los criterios con que las editoriales eligieron qué traducir.
- resumen_2 `pt`: A autora analisa os programas de tradução que fizeram circular livros acadêmicos brasileiros na Argentina entre 1990 e 2020.
- palabras_clave_1 `es`: traducción; circulación del libro; Brasil; Argentina
- palabras_clave_2 `pt`: tradução; circulação do livro; Brasil; Argentina
- author_notes: Traducción del portugués de Diego Herrera Paz.

> `capitulos` no tiene un campo «título original»; usé `titulo_traducido` para el título en portugués. Si ese campo significa otra cosa en tu modelo, avisame: es justo el dato que Thoth espera como TRANSLATED_FROM.

## bm-10-APENDICE

- titulo_capitulo: Apéndice
- subtitulo: Guía para describir un fondo editorial
- copyright_holder: Lucía Ferreyra Ibarra; Martín Ocampo
- Sin resumen.

## bm-20-SOBRE-AUTORES

- titulo_capitulo: Sobre los autores
- Sin resumen.
