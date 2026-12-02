# Privacy review

This review records filename and document-metadata signals found during repository inspection. It does not reproduce suspected personal values, and no files were changed as part of this review. A signal needs human review; it is not a determination that the resource contains sensitive information.

## Filename signals

A repeated numeric suffix in filenames looks like a student identifier. The inspection matched approximately 149 filenames with identifier-like numeric patterns; some patterns can be ambiguous, so verify each file before taking action. Review these collections before public distribution and consider replacing identifiers with neutral experiment numbers only after confirming the files do not depend on them:

- `sy-extc/sem3-bec_lab/exp-*_<student-identifier>.*` or related `doc-*` / `pynb-*` submissions
- `sy-extc/sem3-dld_lab/exp-*_<student-identifier>.*` or related `doc-*` / `pynb-*` submissions
- `sy-extc/sem3-dsa_lab/exp-*_<student-identifier>.*` or related `doc-*` / `pynb-*` submissions
- `sy-extc/sem3-mpmc_lab/exp-*_<student-identifier>.*` or related `doc-*` / `pynb-*` submissions
- `sy-extc/sem3-mpmc/exp-*_<student-identifier>.*` or related `doc-*` / `pynb-*` submissions
- `sy-extc/sem3-mce/exp-*_<student-identifier>.*` or related `doc-*` / `pynb-*` submissions
- `sy-extc/sem3-iks/exp-*_<student-identifier>.*` or related `doc-*` / `pynb-*` submissions
- `sy-extc/sem4-adm_lab/exp-*_<student-identifier>.*` or related `doc-*` / `pynb-*` submissions
- `sy-extc/sem4-ae_lab/exp-*_<student-identifier>.*` or related `doc-*` / `pynb-*` submissions
- `sy-extc/sem4-cs_lab/exp-*_<student-identifier>.*` or related `doc-*` / `pynb-*` submissions
- `sy-extc/sem4-psot_lab/exp-*_<student-identifier>.*` or related `doc-*` / `pynb-*` submissions
- `ty-extc/sem5-ccn_lab/exp-*_<student-identifier>.*` or related `doc-*` / `pynb-*` submissions
- `ty-extc/sem5-dbms_lab/exp-*_<student-identifier>.*` or related `doc-*` / `pynb-*` submissions
- `ty-extc/sem5-dcom_lab/exp-*_<student-identifier>.*` or related `doc-*` / `pynb-*` submissions
- `ty-extc/sem5-dsp_lab/exp-*_<student-identifier>.*` or related `doc-*` / `pynb-*` submissions
- `ty-extc/sem5-os_lab/exp-*_<student-identifier>.*` or related `doc-*` / `pynb-*` submissions
- `hn-datasc_for_ea/sem3-hn_dv_lab/exp-*_<student-identifier>.*` or related `doc-*` / `pynb-*` submissions
- `hn-datasc_for_ea/sem4-hn_ada_lab/exp-*_<student-identifier>.*` or related `doc-*` / `pynb-*` submissions
- `hn-datasc_for_ea/sem5-hn_dmw_lab/exp-*_<student-identifier>.*` or related `doc-*` / `pynb-*` submissions

Related assignment or lab submission files may also contain names, contact details, screenshots or account details inside the document even when their filename does not signal it. Prioritize student-submission files in the folders above.

## Document metadata signals

Inspection found populated author/creator metadata in PDF files across multiple collections, including college documents and course resources. In addition, 148 DOCX files had a populated creator or last-modified-by field in their core properties. This is common for contributed documents and may be generic or identifying; inspect the property values in the original document before publishing. Metadata was not copied into this report.

Recommended review:

1. Check document properties for author, last modified by, title and organization fields.
2. Review lab reports and assignment submissions for names, student numbers, email addresses, phone numbers, credentials and identifying screenshots.
3. For a confirmed issue, ask the resource owner to provide a clean copy or approved redaction. Do not silently edit, rename or delete the source.
4. Record the review outcome and keep the academic resource date and subject identifiable.

## Public repository note

A repository disclaimer does not remove personal information already present in a publicly accessible file. Review flagged resources before making new public releases or redistributing them.

[Back to repository homepage](README.md)
