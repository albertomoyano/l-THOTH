# 03 — El libro (FMetadatosLibro, tabla `libros_md`)

## Identificación

| Campo | Valor |
|---|---|
| titulo_libro | Territorios del archivo |
| subtitulo | Prácticas editoriales y memoria del libro en América Latina |
| titulo_abreviado | Territorios del archivo |
| titulo_original / idioma_titulo_original | (vacío: el libro es original en español) |
| tipo_libro | obra_colectiva |
| lugar_bibliografia | por_capitulo |
| edicion | Primera edición |
| numero_edicion | 1 |
| idioma_principal | es |
| idiomas_publicacion | es; pt |
| estado_publicacion | en_preparacion |
| estado_libro | en_produccion |
| fecha_publicacion_completa | 2027-03-15 |
| ano_publicacion | 2027 |
| mes_publicacion | marzo |

## Identificadores

| Campo | Valor |
|---|---|
| isbn_impreso | 978-987-00-0081-5 |
| isbn_electronico | 978-987-00-0082-2 |
| doi_libro | 10.5555/lthoth.2027 |
| handle_prefix | (vacío) |
| identificador_scielo | (vacío) |

`978-987-00-0083-9` queda de reserva, también válido, por si probás un tercer formato.

## Colección

| Campo | Valor |
|---|---|
| id_coleccion | Estudios del Libro y la Edición |
| numero_en_coleccion | IV |
| id_serie | Archivos |
| numero_en_serie | 2 |

`IV` prueba un número no entero (P10 del relevamiento).

## Editoriales (`libro_editorial`)

| orden | editorial |
|---|---|
| 1 | Editorial Universitaria de Prueba |
| 2 | Ediciones del Litoral Imaginario |

## Autoría del libro (`libro_autor`)

| orden_autoria | autor | rol_libro | afiliacion_momento | ror_afiliacion_momento |
|---|---|---|---|---|
| 1 | Lucía Ferreyra Ibarra | compilador | Universidad de Buenos Aires | https://ror.org/0081fs513 |
| 2 | Martín Ocampo | compilador | Consejo Nacional de Investigaciones Científicas y Técnicas | https://ror.org/03cqe8w59 |
| 3 | Julián Paredes | editor | Universidad de Buenos Aires | https://ror.org/0081fs513 |
| 4 | Elena Rivas Montes | prologuista_externo | Universidad Nacional de La Plata | https://ror.org/01tjs6929 |
| 5 | Diego Herrera Paz | traductor | Universidad Nacional Autónoma de México | https://ror.org/01tmp8f25 |
| 6 | Tomás Aguirre | ilustrador | (vacío) | (vacío) |
| 7 | Carla Benítez | director_coleccion | Universidad Nacional de La Plata | https://ror.org/01tjs6929 |

| Campo | Valor |
|---|---|
| leyenda_autoria | compiladores |

## Contenido

**descripcion_libro** (menos de 350 caracteres, para el resumen SHORT de Thoth):

> Investigadoras e investigadores de Argentina, Brasil y México recorren archivos de editoriales, imprentas y bibliotecas para preguntarse qué queda de un libro cuando su catálogo desaparece y cómo se reconstruye su historia.

**resumen_libro** (español, LONG):

> Este volumen reúne investigaciones sobre los archivos de la edición en América Latina. Los capítulos analizan catálogos, correspondencia, libros de imprenta y registros de depósito legal para reconstruir cómo se produjeron, circularon y conservaron los libros académicos durante el siglo XX. La primera parte se ocupa de la materialidad de los archivos y de los problemas de su conservación; la segunda, de la circulación de libros y traducciones entre Argentina, Brasil y México. El libro propone, además, un conjunto de criterios para describir fondos editoriales con metadatos abiertos.

**resumen_traducido** · idioma_resumen_traducido: `en`

> This volume brings together research on publishing archives in Latin America. The chapters examine catalogues, correspondence, printing ledgers and legal deposit records to reconstruct how academic books were produced, circulated and preserved during the twentieth century. The first part deals with the materiality of archives and the problems of their preservation; the second, with the circulation of books and translations between Argentina, Brazil and Mexico.

**resumen_traducido_2** · idioma_resumen_traducido_2: `pt`

> Este volume reúne pesquisas sobre os arquivos da edição na América Latina. Os capítulos analisam catálogos, correspondência, livros de tipografia e registros de depósito legal para reconstruir como os livros acadêmicos foram produzidos, circularam e foram preservados durante o século XX.

| Campo | Valor |
|---|---|
| palabras_clave_libro | archivos editoriales; historia del libro; edición universitaria; América Latina; metadatos |
| palabras_clave_traducidas · idioma `en` | publishing archives, book history, university publishing, Latin America, metadata |
| palabras_clave_traducidas_2 · idioma `pt` | arquivos editoriais, história do livro, edição universitária, América Latina, metadados |
| area_conocimiento | Humanidades |
| disciplina | Estudios del libro |
| subdisciplina | Historia de la edición |
| clasificacion_oecd | 5.8 |
| clasificacion_unesco | (vacío, o el código que uses habitualmente) |
| objetivos_alcance | Ofrecer un estado de la cuestión sobre los archivos de la edición académica latinoamericana y proponer criterios comunes para describirlos. |

`5.8` es Media and communications en la clasificación FORD de la OCDE; cambialo si usás otro código para Estudios del libro.

## Acceso y licencia

| Campo | Valor |
|---|---|
| tipo_acceso | abierto |
| licencia_defecto | CC BY 4.0 |
| url_licencia | https://creativecommons.org/licenses/by/4.0/ |
| politica_acceso_abierto | Acceso abierto inmediato, sin cargos para autores ni lectores. |
| periodo_embargo | 0 |

## Direcciones

| Campo | Valor |
|---|---|
| url_libro | https://example.org/l-thoth/ |
| url_descarga_pdf | https://example.org/l-thoth/l-thoth.pdf |
| url_descarga_epub | https://example.org/l-thoth/l-thoth.epub |
| url_compra | (vacío) |
| destino_html | autonomo |
| repositorio_produccion_url | https://github.com/albertomoyano/l-THOTH |

`libro_venta`: ninguna tienda (acceso abierto).

## Lo que no se carga a mano

- `numero_paginas` y las páginas de las piezas: las escribe la composición (SC-109).
- `crossref_fecha_deposito`: queda vacío. Este libro no se deposita.
- Textos de catalogación y legales: con tus marcadores habituales (SC-25).
