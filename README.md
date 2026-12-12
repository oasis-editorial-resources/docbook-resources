# DocBook resources for OASIS editors

This repository manages stylesheets for producing OASIS work products from DocBook XML source files.

These stylesheets produce HTML deliverables and, with access to appropriate formatting tools, can be used to produce PDF deliverables.

See the [OASIS Docbook Templates](https://github.com/oasis-editorial-resources/docbook-templates) git repository for example templates and formatted results that utilize these stylesheets. When that git repository is a sibling of this git repository, then the template results there can be recreated locally.

In late 2026 this stylesheet library was refactored to remove the browser-based XML rendering paths based on the web browsers phasing out support for XSLT. Should the browsers change, this can be reintroduced into this library.

There are multiple layouts but new projects should use the latest layout, which at this time is the 2025 layout. This layout is the same for both specifications and notes. Legacy layout stylesheets exist in the directory but should not be used. Please use only the stylesheets documented here.

## Validation

There are two steps for validation: the mandatory DocBook schemas and an optional stylesheet checking a set of writing rules adopted by the UBL TC for documents that offer reliable navigation properties and limited content rules.

By choice an older DocBook 4.5 DTD is used in this publishing system because there are no requirements for the OASIS layouts that need any features beyond this version. Moreover, some committees have legacy documents that were written when this version was current. Of course, with stylesheets, the new layouts are accommodated without needing to change the XML.

Use the [DocBook V4.5 DTD](docbook/docbookx.dtd) for document structure validation.

Optionally use the [OASIS Committee stylesheet](oasis-spec-note.xsl) based on the [OASIS Committee Schematron](oasis-spec-note.sch) for validating document writing rules.

## Layout stylesheets

[stylesheets/oasis-2025-spec-note-html.xsl](stylesheets/oasis-2025-spec-note-html.xsl) for HTML OASIS 2025 layout

[stylesheets/oasis-2025-spec-note-fo-a4.xsl](stylesheets/oasis-2025-spec-note-fo-a4.xsl) for XSL-FO A4 OASIS 2025 layout

[stylesheets/oasis-2025-spec-note-fo-us.xsl](stylesheets/oasis-2025-spec-note-fo-us.xsl) for XSL-FO US-letter OASIS 2025 layout

Note that the XSL-FO stylesheets produce only the XSL-FO and it is up to the committee to produce the PDF files from the XSL-FO output files.

Note also that this stylesheet library does not include ISO Directives Part 2 layouts for PDF.

Please see the section below regarding the online SaaS publishing service for comments regarding PDF production.

The [publish.sh](https://github.com/oasis-editorial-resources/docbook-templates/blob/master/publish.sh) script in the templates repository runs validation and these stylesheets using only the tools in this repository (Java is required).

## OASIS markup conventions

The stylesheets give the following uses of DocBook markup an OASIS meaning. The DTD does not check them, so confirm visually that the rendered results are complete.

### Title page metadata

| Markup | Meaning |
|---|---|
| `<article status="…">` | the stage heading under the title; a `/` breaks it over lines |
| `articleinfo/productname`, `productnumber` | joined with a hyphen for the footer |
| `releaseinfo role="track"` | footer text, e.g. "Standards Track Work Product" |
| `releaseinfo role="OASIS-specification-this"` | a URI under "This stage" |
| `releaseinfo role="OASIS-specification-previous"` | a URI under "Previous stage" (shown as "N/A" when there is none) |
| `releaseinfo role="OASIS-specification-latest"` | a URI under "Latest stage" |
| role suffix `-authoritative` | appends "(Authoritative)" to the entry |
| role suffix `-draft` | renders the content as text, not as a link |
| `releaseinfo role="committee"` | the Technical Committee |
| `releaseinfo role="oasis-id"` | the OASIS identifier |
| `releaseinfo role="subject-keywords"` | subject keywords |
| `releaseinfo role="topic"` | the OASIS conceptual model topic area |
| `authorgroup/othercredit` (no role) | a chair |
| `authorgroup/othercredit role="secretary"` | a secretary |
| `authorgroup/editor`, `authorgroup/author` | editors, authors |
| `legalnotice role="citation"`, `"related"`, `"additional"`, `"namespaces"`, `"notices"` | the citation format, related work, additional artifacts, declared namespaces, and notices sections |

In the 2025 layout, `legalnotice role="status"` is not rendered; put the document status in an annex as the templates do.

### Body content

| Markup | Meaning |
|---|---|
| `condition="…"` | content whose `condition=` attribute is present but does not contain the case-sensitive string `oasis` is not rendered (for example `condition="isosts"` for ISO-only content) |
| `role="normative"`, `"non-normative"`, `"informative"` on a section or appendix | appends "(Normative)", "(Non-Normative)", or "(Informative)" to the title |
| `role="iso-normative"`, `"iso-informative"` | prefixes "(normative)" or "(informative)" |
| `<phrase role="keyword">` | text rendered in upper case (for BCP 14 key words) |
| `<table role="font-size-90%">`, `<programlisting role="font-size-80%">` | font size of the cell or listing text |
| `<?lb?>` | line break |
| `<?pb?>` | page break (PDF only) |
| `<para><revhistory>…` | a revision history table in the body |

### MathML

To use MathML, redefine the equation content models in the internal DTD subset and include the MathML DTD, as the templates do:

```
<!ENTITY % MATHML.prefixed "INCLUDE">
<!ENTITY % MATHML.prefix "mml">
<!ENTITY % equation.content "(alt?, (graphic+|mediaobject+|mml:math))">
<!ENTITY % inlineequation.content
                "(alt?, (inlinegraphic+|inlinemediaobject+|mml:math))">
<!ENTITY % mathml PUBLIC "-//W3C//DTD MathML 2.0//EN"
           "http://www.w3.org/Math/DTD/mathml2/mathml2.dtd">
%mathml;
```

HTML output includes MathJax for browsers without native MathML. PDF output requires an XSL-FO engine that supports MathML.

### Writing rules

The optional writing rules ([oasis-spec-note.sch](oasis-spec-note.sch), implemented in [oasis-spec-note.xsl](oasis-spec-note.xsl)) check that:

* a section or appendix with subsections contains no other content ("hanging" content)
* paragraphs have no leading white space, are not empty, and contain no lists or block quotations
* `<ulink>` content equals its `url=` value, unless `conformance="skip"` is present
* text contains no byte order mark character
* every bibliographic entry has an identifier and is cross-referenced, unless `conformance="skip"` is present

Additional style rules are engaged by name tokens in the `conformance=` attribute of `<article>`, e.g. `<article conformance="quotes eBuzzwords ids">`:

* `eBuzzwords`: a word such as "eCommerce" must be marked `<phrase lang="none">` so as not to interfere with spell checking
* `ids`: every section, appendix, table and figure has an `id=` derived from its title (upper case, word characters and digits only, spaces and slashes as hyphens) prefixed with `S-`, `A-`, `T-` or `F-`, unless `conformance="skip"` is present
* `quotes`: ASCII quotation marks in non-literal text are flagged in favour of typographic quotation marks

## Maintainers

This repository is maintained by Kees Duvekot (kduvekot), SiPiCo, [kees@sipico.com](mailto:kees@sipico.com) and G. Ken Holman (gkholman), Crane Softwrights Ltd., [gkholman@CraneSoftwrights.com](gkholman@CraneSoftwrights.com).

## Contributions

Contributions to this repository are subject to the terms of the [IPR Mode](https://www.oasis-open.org/policies-guidelines/ipr#def-ipr-mode) ([Non-Assertion Mode](https://www.oasis-open.org/policies-guidelines/ipr#Non-Assertion-Mode) ). Feedback from those who are not members of OASIS is also governed by the terms of the [OASIS Feedback License](https://www.oasis-open.org/policies-guidelines/ipr#appendixa).

## Licensing

Please see the [LICENSE](https://github.com/oasis-editorial-resources/docbook-resources/blob/master/LICENSE.md) file for description of the license terms and OASIS policies applicable to the work in this GitHub project. 

## Online SaaS publishing service

[Réalta Online Publishing Solutions Inc.](https://RealtaOnline.com) </a> of Ireland offers to OASIS Technical Committees no-charge access to their OASIS document publishing service for TC publications.

This service includes production of both the OASIS layouts in HTML and A4 PDF and, if needed, the ISO Directives Part 2 layout in A4 PDF.

Contact [support@realtaonline.com](mailto:support@realtaonline.com) to describe your committee requirement and obtain credentials and API details.

## Contact

Please send questions or comments about OASIS Editorial Resources to the [Technical Community Steward](mailto:tc-admin@oasis-open.org).  For questions about content in this repository, please create an [issue](issues/).
