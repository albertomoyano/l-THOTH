# l-THOTH — libro de prueba con todos los datos

Libro ficticio para verificar las salidas de libros y la exportación a Thoth. Es el mismo esquema que usás en revistas: datos falsos, pero completos y con formato válido.

## Orden de carga

1. `01-editoriales-coleccion.md`: las dos editoriales, la colección y la serie. Van primero porque el libro las referencia.
2. `02-autores.md`: los nueve autores del ABM de autores.
3. `03-libro.md`: la ficha del libro (FMetadatosLibro) y sus vínculos con autores y editoriales.
4. `04-piezas.md`: las partes y las piezas (FMetadatosCapitulos), con autores, resúmenes y DOI.
5. Las piezas con texto (carpeta `piezas/`) se copian a `front-matter/`, `articulos/` y `back-matter/` del proyecto l-THOTH. Los nombres ya siguen SC-104.

`05-errores-provocados.md` NO se carga ahora: es la lista de valores erróneos para la prueba de Thoth, cuando cargue el libro limpio.

## Reglas de los datos ficticios

| Dato | Criterio | Por qué |
|---|---|---|
| DOI | Prefijo `10.5555` (cuenta de prueba de Crossref), sufijo `lthoth.…` | Ningún DOI parece tuyo. No se deposita nunca |
| ISBN | `978-987-00-008x-x`, con dígito de control válido | Pasan los controles de formato de gbpublisher y Thoth. No se puede garantizar que no exista un libro real con ese número: solo sirven para pruebas |
| ISSN | `0000-0094`, con dígito de control válido | Ídem |
| ORCID | `0000-0000-0000-xxxx`, con dígito de control válido (ISO 7064 11,2) | Ese rango no lo asigna ORCID: no le pertenece a ninguna persona real |
| ROR | Reales, verificados en api.ror.org el 02/12/2026 | Instituciones reales como afiliación; no hacen pasar a nadie por otro |
| URL | `https://example.org/…` | Dominio reservado para ejemplos (RFC 2606) |
| Correo | `…@example.org` | Ídem |
| Personas | Nombres inventados | |

## Lo que este libro recorre

- Obra colectiva con compiladores, coedición (editorial orden 2), colección con ISSN y serie sin ISSN, número de colección no entero.
- Todos los roles de `libro_autor`: autor, editor, compilador, prologuista externo, traductor, ilustrador, director de colección.
- Autores con ORCID y ROR, uno sin ORCID, una afiliación sin ROR, un capítulo de autor corporativo.
- Piezas sin cuerpo (portadilla, portada, créditos, colofón), dedicatoria, prólogo sin DOI, introducción con DOI, cuatro capítulos con DOI en dos partes, apéndice sin DOI, «sobre los autores».
- Un capítulo traducido del portugués, con título original.
- Resúmenes y palabras clave en tres idiomas; un resumen corto de menos de 350 caracteres (Thoth SHORT).
- Financiamiento con ROR del financiador en un capítulo.
- Estado «en preparación»: en Thoth se carga como FORTHCOMING, que todavía se puede editar y borrar.

## Lo que queda afuera en esta vuelta

- **Referencias bibliográficas.** Necesitan entradas en `bibtex`; se suman cuando probemos referencias.
- **Códigos temáticos (BISAC o Thema).** gbpublisher todavía no tiene el campo. Para cuando exista: BISAC `LAN027000` (Language Arts & Disciplines / Publishers & Publishing Industry) y Thema `KNTP` + `1KLSA` (Argentina). Los dos códigos Thema están en la lista que valida Thoth; el BISAC, Thoth no lo valida.
- **Textos de catalogación y legales** (SC-25): sus marcadores son tuyos; cargalos como en cualquier libro.
- **Páginas:** las escribe la composición (SC-109). No se cargan a mano.

## Marca de prueba

El proyecto se llama `l-THOTH` y la editorial es ficticia. Si en revistas usás otra marca (estado, nota interna), aplicala igual acá. Este libro no debe pasar a gbWeb ni depositarse en Crossref.
