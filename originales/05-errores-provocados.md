# 05 — Errores provocados (para la prueba en Thoth; NO se cargan ahora)

Se usan después de cargar el libro limpio en el imprint de prueba, en estado FORTHCOMING. Cada caso se prueba solo, y se anota el mensaje exacto de Thoth.

Los mensajes esperados salen de `thoth-errors/src/lib.rs` (v1.16.0). La columna «gbpublisher» dice si nuestro validador debería frenarlo antes.

| # | Caso | Valor erróneo | Mensaje esperado de Thoth | gbpublisher |
|---|---|---|---|---|
| E1 | ISBN con dígito de control errado | 978-987-00-0081-6 | «… is not a validly formatted ISBN and will not be saved» | Sí |
| E2 | DOI mal formado | 5555/lthoth.2027 (sin «10.») | «… is not a validly formatted DOI …» | Sí |
| E3 | ORCID mal formado | 0000-0000-1012 (faltan dígitos) | «… is not a validly formatted ORCID …» | Sí |
| E4 | ORCID con dígito de control errado | 0000-0000-0000-1013 | Ninguno: Thoth solo valida el formato, no el dígito | Sí: lo tiene que frenar gbpublisher |
| E5 | ROR mal formado | https://ror.org/0081fs51 (le falta un carácter) | «… is not a validly formatted ROR ID …» | Sí |
| E6 | Capítulo con ISBN | ISBN en la publicación PDF de a-01 | «Works of type Book Chapter cannot have ISBNs in their Publications.» | Sí (la exportación no lo genera) |
| E7 | ACTIVE sin fecha | estado publicado, fecha vacía | «Publication Date is required for Active, Withdrawn, and Superseded Works.» | Sí |
| E8 | Retirado sin fecha de retiro | estado descatalogado | «A Superseded or Withdrawn Work must have a Withdrawn Date.» | Sí (hoy no tenemos el campo) |
| E9 | Resumen corto largo | descripcion_libro de 400 caracteres | «Short abstract must be less than 350 characters.» | Sí |
| E10 | Código Thema inexistente | Thema `KNTPZ` | «KNTPZ is not a valid Thema code» | Sí, cuando exista el campo |
| E11 | Código BISAC inexistente | BISAC `LAN999999` | Ninguno: Thoth no valida BISAC | Opcional |
| E12 | Publicación sin ubicación principal | URL de PDF sin marcar como canónica | «Each Publication must have exactly one canonical Location.» | La exportación lo resuelve |
| E13 | ORCID repetido entre dos personas | mismo ORCID en A1 y A2 | Error de índice único (`orcid_uniq_idx`) | Sí |

## Cuidado

- No pasar el libro a ACTIVE hasta el final: un work publicado no se borra ni vuelve atrás, y sus publicaciones tampoco se pueden borrar.
- E7 se prueba intentando el cambio de estado sin fecha: Thoth lo rechaza y el libro sigue en FORTHCOMING.
