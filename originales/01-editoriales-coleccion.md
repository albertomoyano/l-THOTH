# 01 — Editoriales, colección y serie

## Editorial principal (tabla `editorial`)

| Campo | Valor |
|---|---|
| nombre | Editorial Universitaria de Prueba |
| institucion | Universidad de Buenos Aires |
| ror | https://ror.org/0081fs513 |
| direccion | Av. Ficticia 1234 |
| region | Ciudad Autónoma de Buenos Aires |
| ciudad | Buenos Aires |
| pais / pais_codigo | Argentina / AR |
| url_portal | https://example.org/editorial-prueba/ |
| email | depositos@example.org |
| doi_prefix | 10.5555 |
| licencia_defecto | CC BY 4.0 |
| url_licencia_defecto | https://creativecommons.org/licenses/by/4.0/ |
| titular_copyright_defecto | Editorial Universitaria de Prueba |
| leyenda_distribucion | Publicación electrónica - distribución gratuita |
| aviso_responsabilidad | Las opiniones expresadas en los capítulos son responsabilidad exclusiva de sus autores. |

> La institución y su ROR son reales: es la forma de probar el ROR de la editorial en Crossref y en Thoth. El libro es de prueba y no se publica.

## Coeditora (tabla `editorial`)

Sin institución ni ROR, a propósito: prueba el caso sin identificador.

| Campo | Valor |
|---|---|
| nombre | Ediciones del Litoral Imaginario |
| institucion | (vacío) |
| ror | (vacío) |
| direccion | Calle Inventada 567 |
| region | Santa Fe |
| ciudad | Rosario |
| pais / pais_codigo | Argentina / AR |
| url_portal | https://example.org/litoral-imaginario/ |
| email | contacto@example.org |
| doi_prefix | (vacío) |

## Colección (tabla `colecciones`)

| Campo | Valor |
|---|---|
| nombre | Estudios del Libro y la Edición |
| nombre_abreviado | ELE |
| issn | 0000-0094 |
| director_coleccion | Carla Benítez |
| email_contacto | coleccion@example.org |
| descripcion | Colección dedicada a la historia y la práctica de la edición académica en América Latina. |
| area_conocimiento | Humanidades |
| disciplina | Estudios del libro |
| ano_inicio | 2020 |
| activa | Sí |
| url_coleccion | https://example.org/editorial-prueba/ele/ |

## Serie (tabla `series`, dentro de la colección)

Sin ISSN, a propósito.

| Campo | Valor |
|---|---|
| id_coleccion | Estudios del Libro y la Edición |
| nombre | Archivos |
| nombre_abreviado | ARC |
| issn | (vacío) |
| coordinador_serie | Martín Ocampo |
| descripcion | Serie sobre archivos editoriales y fuentes para la historia de la edición. |
| ano_inicio | 2024 |
| activa | Sí |
