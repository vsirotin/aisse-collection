<!-- Title: the observed symptom, not the fix; at most about 80 characters; a known id in parentheses at the end. -->

## 1. Problem

<!-- Two or three sentences: what goes wrong, for whom, in which situation. -->

**Severity: <critical | major | minor>.** <!-- Who is affected, how often or under which conditions, what it costs. -->

## 2. How to reproduce

**Preconditions:** <!-- Versions of all participating systems, configuration, data, environment (network, browser, device). -->

<!-- One action or event per step; say who acts. The behaviour of an external system is a step of its own.
     Write the observed result at the step where it appears. If it cannot be reproduced at will, say so and how it was seen. -->

1. <User / client / server / external service>: ...
2. ...
3. ... **Observed:** ...

## 3. Evidence

<!-- Optional: logs, ids, data of a concrete case; only the lines that carry the point; secrets and personal data masked. -->

## 4. Expected behaviour

<!-- For each wrong step; name the source of the expectation (specification section, test concept). -->

- **On step N:** ... (source: ...)

**Open decisions:** <!-- Optional: what the fix has to decide, with the options. -->

## 5. Cause (<version>, <confirmed | assumed>)

<!-- The chain from the trigger to the wrong result: path, Class.function, what it does wrong. Or: "Not yet found." -->

## 6. Task

- [ ] Failing test that reproduces the bug (steps ...).
- [ ] Fix.
- [ ] All tests and checks pass.
- [ ] Integration tests: <candidate in <test project> (where) | no candidate (why)>.

**Acceptance:** <!-- The observable result that ends the work. -->
