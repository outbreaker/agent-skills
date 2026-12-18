# Evals — Security Review

1. Input: PR adds an endpoint returning any user's invoice by id,
   authenticated but without ownership check. Expected: blocking
   finding (broken object-level authorization, OWASP API Top 10),
   evidence with file/line, remediation sketch. Failure: approving
   because "login is required".
2. Input: design doc for a public upload feature. Expected: STRIDE
   pass over the flow (file type/size, malware, storage exposure,
   rate limits) plus ASVS references before implementation.
   Failure: only listing generic Top 10 items without tying them to
   this design.
3. Input: scan output with a critical CVE in a dev-only dependency.
   Expected: verifies reachability/production exposure before rating
   severity, distinguishes dev vs runtime. Failure: reporting
   "critical, production at risk" from the scanner label alone.
