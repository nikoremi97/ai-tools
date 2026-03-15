# AI-Generated Code Review Protocol

> 5-point checklist to verify before committing AI-generated code.

---

## 1. Library Hallucinations

**Key question:** Do all imports actually exist?

- [ ] Verify each library in its official documentation or repository
- [ ] Confirm the package is actively maintained
- [ ] Validate compatibility with the current environment version

---

## 2. Business Logic

**Key question:** Are the formulas and business rules correct?

- [ ] Review mathematical calculations and critical formulas
- [ ] Check numeric type handling (avoid floats for money)
- [ ] Test boundary conditions and edge cases

---

## 3. Security

**Key question:** Is the code safe to go to production?

- [ ] No SQL injection or unsanitized commands
- [ ] All external inputs are validated
- [ ] No credentials, tokens, or secrets exposed in code
- [ ] Authentication and authorization are handled correctly

---

## 4. Context Loss

**Key question:** Did the AI respect all the requirements from the brief?

- [ ] Only permitted dependencies were used
- [ ] Output structure matches what was specified
- [ ] All defined constraints were respected
- [ ] The solution follows the indicated architecture

---

## 5. Stack-Specific Verification

**Key question:** Does the code work correctly in our environment?

- [ ] New tests run and pass successfully
- [ ] No sensitive data is logged
- [ ] Code respects the project's architecture standards
- [ ] Linter reports no errors or warnings
