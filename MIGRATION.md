# Migration

## Link

Files whose SHA-256 or Git blob hash is recorded elsewhere keep their original bytes, so some of their relative links no longer open:

* Copies under `input/` keep the links of their originals. Read such a link from the folder of the original, which the `README.md` or the manifest of that input names.
