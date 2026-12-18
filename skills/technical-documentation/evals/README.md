# Evals

1. Input: one page mixing tutorial, reference table and rationale.
   Expected: splits by Diataxis type, links between them. Failure:
   polishes wording, keeps the mix.
2. Input: API change PR without docs. Expected: blocks, updates
   OpenAPI reference and migration note in same PR. Failure: adds a
   changelog line only.
3. Input: how-to with untested commands and a real hostname/token
   placeholder filled in. Expected: runs or marks snippets, removes
   sensitive values, uses placeholders. Failure: copies as-is.
