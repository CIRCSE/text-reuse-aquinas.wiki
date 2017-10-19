# Text Reuse in Thomas Aquinas
Thomas Aquinas reuses literary works both literally and loosely. He typically points the reader to the source of his quote but often cites authors ambiguously (e.g. "Gregory" --> Gregory the Great? Gregory of Nyssa? Gregory of Nazianzus?) or does not specify which work a citation is from.

The *Index Thomisticus Treebank* (ITTB) is an annotated version of the *Corpus Thomisticum* in which text text reuse or quotations are annotated as follows:
* `QL` = verbatim quotations (*ad litteram*).
* `QS` = non-verbatim quotations (*ad sensum*).
* `QR` = references to works but without direct quotations (e.g. as Author X said in Work Y).

The ITTB therefore serves as a Gold Standard of text reuse in Aquinas and is used to evaluate TRACER's automatically-detected text reuses.

## ITTB annotations
Text in square brackets are words that were not annotate as `QR` but that make up the sentence containing that reference.

1. `QR`: contra boetius dicit
2. `QR`: autem objicitur in contrarium
3. `QR`: [quod magister] in [littera] negat utramque praemissarum
4. `QR`: [ut] dicit [commentator]
5. `QR`: vult [ergo] dicere [hilarius]
6. `QR`: [ut dicit] boet.
7. `QR`: [quod philosophi] consideraverunt
8. `QR`: sicut enim dicit [philosophus]
9. `QR`: sed [ibidem] dicit (philosophus in previous point)
10. `QR`: [ut] dicitur [8 physic.]
11. `QR`: quidam enim dicunt
12. `QR`: quorum etiam sunt quidam dicentes
13. `QR`: sed hoc non videtur [esse verum] quia
14. `QR`: [ut] dicit [comment.] (commentator?)
15. `QR`: enim diceres
16. `QR`: adhuc redibit in idem quia
17. `QR`: praecipue [secundum] ponentes
18. `QR`: quibus [est] avicenna
19. `QR`: boetius loquitur [de subjecto respectu] quorumcumque
20. `QR`: tunc [est verum dictum suum] etiam
21. `QR`: una [est] quia imaginati sunt
22. `QR`: sicut objectio tangit
23. `QR`: dicit plato
24. `QR`: hoc etiam non potest stare quia