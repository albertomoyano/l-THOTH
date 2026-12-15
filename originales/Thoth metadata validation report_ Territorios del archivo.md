# **Thoth metadata validation report: Territorios del archivo**

13 December 2026

## **Summary**

The metadata file for *Territorios del archivo* (edited book plus nine child works) is valid against the Thoth GraphQL API: no field, enum, identifier format or database rule would cause Thoth to reject it. Before it goes into production, four groups of items need attention:

> 1. **Institutions and series placement.** Thoth already holds all five affiliated institutions under their ROR IDs. Three of them are stored under English names that differ from the names in the file. The series issueOrdinal values also look like list positions rather than the book's place in each series.  
> 2. **Content inconsistencies.** Portuguese is declared as an original language of the book, one biography carries the wrong locale, and one translated title is structured differently from the canonical title.  
> 3. **Test values.** DOIs, URLs and ORCID iDs are placeholders and must be replaced with registered values.  
> 4. **Import prerequisites.** The imprint, the publisher and both series are not yet in Thoth, so they must be set up before the book can be created.

Optional enrichments, such as missing ORCID iDs, chapter DOIs, Thema and BISAC subject codes, are listed at the end.

## **Scope and method**

| Item | Detail   |
| :---- | :---- |
| File validated | thoth-l-THOTH.json, generated 12 December 2026 |
| Work | *Territorios del archivo: Prácticas editoriales y memoria del libro en América Latina*, EDITED\_BOOK, FORTHCOMING, publication date 15 March 2027 |
| Records checked | 1 book, 9 child works (HAS\_CHILD), 6 book-level contributions, 4 publications, 2 series issues |
| Schema | Live schema at [api.thoth.pub/schema.graphql](https://api.thoth.pub/schema.graphql), retrieved 13 December 2026 |
| Model rules | Database constraints and validation code in [thoth-pub/thoth](https://github.com/thoth-pub/thoth) v1.19.0 (11 December 2026\) |
| Live lookups | Read-only queries against [api.thoth.pub/graphql](https://api.thoth.pub/graphql) for DOIs, ISBNs, ISSN, ORCID iDs and ROR IDs |
| Second check | Introspection through GraphiQL (api.thoth.pub/graphiql), 13 December 2026: output types, API input types and enums, plus read-only lookups of the imprint, publisher, series, contributors and institutions |

The checks covered field names and nullability on every object; enum values; DOI, ORCID, ROR, ISSN and URL formats; ISBN checksums and hyphenation; identifier check digits; rules for chapters versus books (edition, page ranges, ISBNs); status and date rules; one canonical title, abstract, biography and location per record; ordinal and locale uniqueness; and the 350-byte limit on short abstracts. No data was written to Thoth.

Findings are graded as follows:

> * **Error:** Thoth would reject the record. None were found.  
> * **Warning:** Thoth would accept the record, but the data is likely wrong or would be changed on import. 14 findings are listed in the appendix.  
> * **Note:** an optional improvement or a placeholder marker. 20 findings are listed in the appendix.  
> * **Prerequisite:** something that must exist in Thoth before the file can be imported. 2 findings are listed in the appendix.

## **Import prerequisites**

The live API has no records yet for the book's imprint, publisher or series, so these must be created before the book can be imported. Every work in Thoth needs an existing imprint, and every series is created under one.

| Record | Status in Thoth | What is needed |
| :---- | :---- | :---- |
| Imprint "Editorial Universitaria de Prueba" and publisher "Universidad de Buenos Aires" | Not found | Set up the publisher and imprint in Thoth before importing. |
| Series *Estudios del Libro y la Edición* and *Archivos* | Not found | Create both series under the new imprint, then add the book to them. |
| 9 contributors (8 people and one collective) | None found by ORCID iD or by name | Create them as new contributor records. The file gives each name only on the credit itself, so the import copies the names to the new records. |
| Institution "Archivo Regional de Villa Ficticia" | Not found; no ROR ID | Create it as a new institution, or replace it if it is a placeholder. |

Thoth also needs a text format for each title, abstract, biography and series description it creates. The file does not specify one; plain text fits all of its content.

## **Items to correct before import**

### **Institution names**

Thoth keeps one shared institution record per ROR ID. All five RORs in the file already exist in Thoth, so affiliations will link to those records and the names in the file will not be stored as written.

| ROR | Name in the file | Name held in Thoth | Result   |
| :---- | :---- | :---- | :---- |
| [0081fs513](https://ror.org/0081fs513) | Universidad de Buenos Aires · departamento: Instituto de Investigaciones Bibliotecológicas; also Universidad de Buenos Aires | University of Buenos Aires (ARG) | Conflicting |
| [03cqe8w59](https://ror.org/03cqe8w59) | Consejo Nacional de Investigaciones Científicas y Técnicas | National Scientific and Technical Research Council (ARG) | Conflicting |
| [01tjs6929](https://ror.org/01tjs6929) | Universidad Nacional de La Plata | National University of La Plata (ARG) | Conflicting |
| [01tmp8f25](https://ror.org/01tmp8f25) | Universidad Nacional Autónoma de México | Universidad Nacional Autónoma de México (MEX) | Exact match |
| [036rp1748](https://ror.org/036rp1748) | Universidade de São Paulo | Universidade de São Paulo (BRA) | Exact match |

Recommended action: give Lucía Ferreyra Ibarra's department, *Instituto de Investigaciones Bibliotecológicas*, in the affiliation's position field. Keep the institution name as the plain university name. This affects her book-level editor credit and the chapters *Catálogos que ya no existen* and *Apéndice*. The English names stored in Thoth come from ROR. If Spanish display names are needed, raise this separately rather than changing it in the import file.

### **Series issue ordinals**

In Thoth, issueOrdinal is the book's position among all works in a given series, and it must be unique within that series. issueNumber is the published number. The file gives these values:

| Series | issueOrdinal | issueNumber   |
| :---- | :---- | :---- |
| Estudios del Libro y la Edición (ISSN 0000-0094) | 1 | 4 |
| Archivos | 2 | 2 |

Ordinals 1 and 2 appear to number the series on this record rather than place the book within each series. Neither series exists in Thoth yet, so nothing clashes today, but the ordinals decide where later volumes sit. Recommended action: set each issueOrdinal to the book's actual position in that series, normally the same as issueNumber (4 and 2).

## **Content inconsistencies**

Thoth accepts each of these as written, but each would publish inaccurate metadata to downstream platforms.

| Record | Field | Value in the file | Issue | Suggested correction   |
| :---- | :---- | :---- | :---- | :---- |
| Book | languages | SPA ORIGINAL; POR ORIGINAL | The only Portuguese material is the chapter *Traducir para circular*, which is marked as translated from Portuguese into Spanish. | Remove POR ORIGINAL unless parts of the book are published in Portuguese. |
| *Traducir para circular*: Ana Beatriz Moreira | biography localeCode | ES | The biography text ("Professora de Ciência da Informação…") is Portuguese. | Set localeCode to PT, or add a Spanish biography as the canonical one. |
| *Traducir para circular* | PT title | title holds the full title; subtitle is empty | The canonical ES title splits title and subtitle. The PT title does not. | title: *Traduzir para circular*; subtitle: *livros acadêmicos entre o Brasil e a Argentina* |
| Book, HTML edition | location fullTextUrl | https\://example.org/l-thoth/ | Same URL as the landing page, so it is not a direct link to the full text. | Point to the HTML reading entry point, if it differs from the landing page. |
| Book | long abstract (EN) | — | The English long abstract leaves out the final Spanish sentence on criteria for describing publishing archives with open metadata. | Add the missing sentence to the English version. |

## **Test and placeholder values**

Several identifiers and URLs are test values. They pass Thoth's format checks but must be replaced with registered values before the record goes live. None of them clash with existing Thoth records.

| Value | Where it appears | Why it needs replacing   |
| :---- | :---- | :---- |
| DOI prefix 10.5555 | Book (10.5555/lthoth.2027) and five chapters (.00 to .04) | 10.5555 is Crossref's test prefix and cannot be registered. |
| example.org | Book landing page, cover image, all publication locations, all nine chapter landing pages | Reserved example domain. |
| ORCID iDs 0000-0000-0000-10xx | Five contributors | Their check digits are valid, but they are not real ORCID records. |
| ISSN 0000-0094 | Series *Estudios del Libro y la Edición* | Valid check digit, but appears to be a placeholder. |
| "Editorial Universitaria de Prueba" | Imprint name | Reads as a test imprint. |
| "Archivo Regional de Villa Ficticia" | Affiliation of Valeria Sosa Quiroga | Reads as a placeholder institution. |

The two ISBNs, 978-987-00-0081-5 (paperback) and 978-987-00-0082-2 (PDF), have valid checksums and correct hyphenation, and are not yet in Thoth.

## **Optional enrichments**

None of these are required, but each would improve discovery and the quality of downstream feeds.

> * **Contributor identifiers:** add ORCID iDs for Julián Paredes (editor) and Valeria Sosa Quiroga (author of *Libros de imprenta como fuente*). Add a biography for Julián Paredes.  
> * **Chapter DOIs:** *Dedicatoria*, *Prólogo*, *Apéndice* and *Sobre los autores* have no DOI. At least *Prólogo* and *Apéndice*, which have named authors, are candidates.  
> * **ISBN for the EPUB:** the EPUB edition has no ISBN. The HTML edition normally does not need one.  
> * **Series ISSN:** the series *Archivos* has no ISSN.  
> * **Print location:** the paperback has no location, such as a retailer or the publisher's order page.  
> * **Thema and BISAC subject codes:** the book has custom subjects and keywords only. A Thema code would help aggregators and library systems that classify by Thema, and a BISAC code would help retailers and distributors that classify by BISAC, particularly in North America.  
> * **Institution country:** country codes are empty in the file. Thoth already holds them for all five institutions, so this resolves on import.  
> * **Punctuation:** none of the three book-level abstracts ends with a full stop.  
> * **Pagination:** pages 6–8 are not assigned to any child work, possibly a part divider. Pages 10, 12 and 14 are probably blank versos. Please confirm whether a part-title page should be recorded.

## **Appendix: full findings list**

This list has one row per finding. Findings that repeat across many records (placeholder URLs, test DOIs, empty country codes) are counted in a single row. Rows 31 to 36 come from the second check through GraphiQL.

| \# | Grade | Record | Field | Value in the file | Finding | Basis   |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| 1 | Warning | Book and chapters | institution (ROR 0081fs513) | Universidad de Buenos Aires; Universidad de Buenos Aires · departamento: Instituto de Investigaciones Bibliotecológicas | Two different names for one ROR. Thoth holds it as "University of Buenos Aires" (ARG). | One institution per ROR; live API lookup |
| 2 | Warning | Book: Lucía Ferreyra Ibarra | institutionName | Universidad de Buenos Aires · departamento: … | Department in the institution name; belongs in the affiliation's position. | Thoth data model |
| 3 | Warning | *Catálogos que ya no existen*: Lucía Ferreyra Ibarra | institutionName | Universidad de Buenos Aires · departamento: … | As row 2 | Thoth data model |
| 4 | Warning | *Apéndice*: Lucía Ferreyra Ibarra | institutionName | Universidad de Buenos Aires · departamento: … | As row 2 | Thoth data model |
| 5 | Warning | Book and chapters: Martín Ocampo | institution (ROR 03cqe8w59) | Consejo Nacional de Investigaciones Científicas y Técnicas | Thoth holds it as "National Scientific and Technical Research Council" (ARG). | Live API lookup |
| 6 | Warning | Book and *Prólogo*: Elena Rivas Montes | institution (ROR 01tjs6929) | Universidad Nacional de La Plata | Thoth holds it as "National University of La Plata" (ARG). | Live API lookup |
| 7 | Warning | Book, series *Estudios del Libro y la Edición* | issueOrdinal | 1 (issueNumber 4\) | Ordinal looks like a list position, not the book's place in the series. | Issue.issueOrdinal definition; unique per series |
| 8 | Warning | Book, series *Archivos* | issueOrdinal | 2 (issueNumber 2\) | As row 7 | Issue.issueOrdinal definition; unique per series |
| 9 | Warning | Book | languages | POR, ORIGINAL | The only Portuguese material is a chapter translated from Portuguese. | Consistency with chapter languages |
| 10 | Warning | *Traducir para circular*: Ana Beatriz Moreira | biography localeCode | ES | Text is Portuguese. | Locale accuracy |
| 11 | Warning | *Traducir para circular* | PT title | Traduzir para circular: livros acadêmicos entre o Brasil e a Argentina | Subtitle is kept inside the title field. The canonical title splits them. | Consistency |
| 12 | Warning | Book, HTML edition | location fullTextUrl | https\://example.org/l-thoth/ | Identical to the landing page. | Data quality |
| 13 | Warning | Book and five chapters | doi | 10.5555/lthoth.2027 and .00 to .04 | 6 DOIs use Crossref's test prefix. | DOI registration |
| 14 | Warning | Book and all child works | landingPage, coverUrl, locations | example.org | 11 work-level URLs (and all location URLs) use a placeholder domain. | Data quality |
| 15 | Note | Book | jsonGeneratedAt | 2026-12-12T16:56:14Z | Not a Thoth field. It is ignored on import. | Schema |
| 16 | Note | Book | abstracts (SHORT ES, LONG ES, LONG EN) | — | None of the three ends with a full stop. | Data quality |
| 17 | Note | Book | abstract LONG EN | — | The final sentence of the Spanish version is missing. | Consistency |
| 18 | Note | Book: Julián Paredes | orcid, biography | empty | Editor has no ORCID iD or biography. | Completeness |
| 19 | Note | *Libros de imprenta como fuente*: Valeria Sosa Quiroga | orcid | empty | Author has no ORCID iD. | Completeness |
| 20 | Note | *El depósito legal como archivo involuntario*: Colectivo de Estudios del Libro | biography | empty | Corporate author has no description. | Completeness |
| 21 | Note | Child works | doi | empty | *Dedicatoria*, *Prólogo*, *Apéndice* and *Sobre los autores* have no DOI. | Completeness |
| 22 | Note | Book, EPUB edition | isbn | empty | No ISBN. | Completeness |
| 23 | Note | Book, paperback | locations | empty | No location. | Completeness |
| 24 | Note | Series *Archivos* | ISSN | empty | No ISSN. | Completeness |
| 25 | Note | Book | subjects | custom and keyword only | No Thema, BIC or BISAC code. | Completeness |
| 26 | Note | Book and chapters | institution countryCode | empty (14 affiliations) | Thoth already holds country codes for all five institutions. | Completeness |
| 27 | Note | Child works | page ranges | pp. 6–8, 10, 12, 14 | Pages not assigned to any child work. | Consistency |
| 28 | Note | Book and chapters | institutions UNAM, USP | as in file | Names match the existing Thoth records exactly. | Live API lookup |
| 29 | Note | Book | DOIs, ISBNs, ISSN, ORCID iDs | as in file | None already exist in Thoth, so there are no duplicate clashes. ISBN checksums and hyphenation are valid. | Live API lookup |
| 30 | Note | Book and chapters | imprint, ORCID iDs, ISSN, an institution | "de Prueba", 0000-0000-0000-10xx, 0000-0094, "Villa Ficticia" | Test or placeholder values. | Data quality |
| 31 | Prerequisite | Book | imprint, publisher | Editorial Universitaria de Prueba; Universidad de Buenos Aires | Not in Thoth. The book cannot be created until the imprint exists. | Live API lookup |
| 32 | Prerequisite | Book | series | Estudios del Libro y la Edición; Archivos | Not in Thoth. Both must be created under the imprint. | Live API lookup |
| 33 | Note | Book and chapters | contributors | 9 contributors | None found by ORCID iD or by name; all would be new records. | Live API lookup |
| 34 | Note | Book and chapters | contributor names | ORCID iD and website only | Names sit on each credit; the import copies them to the new contributor records. | API input types |
| 35 | Note | *Libros de imprenta como fuente*: Valeria Sosa Quiroga | institution | Archivo Regional de Villa Ficticia | Not in Thoth and has no ROR ID; would be created as a new institution. | Live API lookup |
| 36 | Note | Book and chapters | titles, abstracts, biographies, series | — | Thoth needs a text format when creating these; the file has none. Plain text fits. | API input types |

