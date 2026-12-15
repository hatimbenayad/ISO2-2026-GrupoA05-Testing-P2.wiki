# ISO2-2026-GrupoA05-Testing-P2: University Scholarship Eligibility (ET.02.03)

Welcome to the official documentation wiki for **Problem 2 (`ET.02.03`: University Scholarship Eligibility)** of Software Engineering II (Academic Year 2026/27, UCLM ESI).

This repository forms part of **Delivery 2 (Theoretical Exercise 2 & Testing Practicum)**, executed by Group **A.05** under the **Independent Verification Rule** (*"Developers responsible for writing the code should not perform the testing"*).

---

## Responsibility & Rotational Matrix

| Stage | Scope & Deliverable | Assigned Pair | Members | Branch | Status |
| :--- | :--- | :---: | :--- | :---: | :---: |
| **Step 1** | **Program Implementation**<br>Profile model, rule engine, enum metadata, decoupled CLI | **Pair 2** | Mina Özdoğan (`@minaOZ`)<br>Ayça Görgülü (`@aycagorgulu0`) | `develop` | Completed |
| **Step 2** | **Test Case Design (TW.02.01)**<br>Theory report `ISO2-2026-GrupoA05-Testing-P2.pdf` (Q1–Q10 + PICT + mutation analysis) | **Pair 3** | Berke Taha Özdemir (`@berquepica`)<br>Beyza Nur Balota (`@beyzabalota1`) | PDF Report | Completed |
| **Step 3** | **JUnit 5 & JaCoCo Implementation**<br>Automated test suite achieving $\ge 80\%$ line coverage | **Pair 1** | Hatim Ben Ayad (`@hatimbenayad`)<br>Felipe Dionisio (`@Felipe-Dionisio`) | `hotfix` | **Completed (100% Coverage)** |

---

## Problem Specification (`ET.02.03`)

Evaluates a student profile (`gpa`, `familyIncome`, `campusDistanceKm`, `disabilityPercentage`, `numberOfSiblings`) and assigns a single `ScholarshipCategory` in strict priority order:

1. **Validation (`StudentProfile`):**
   - `gpa`: finite `double` in `[0.0, 10.0]`
   - `familyIncome`: non-null `BigDecimal`, `>= 0` (compared via `compareTo`)
   - `campusDistanceKm`: finite `double`, `>= 0.0`
   - `disabilityPercentage`: finite `double` in `[0.0, 100.0]`
   - `numberOfSiblings`: `int >= 0`
   - Invalid inputs or `evaluate(null)` throw `InvalidStudentProfileException`.
2. **Priority-Ordered Rules (`ScholarshipEvaluator.evaluate`):**
   1. `EXCELLENCE`: `gpa >= 8.5` AND `familyIncome < 30000`
   2. `INCLUSION`: `disabilityPercentage >= 33.0` AND `gpa >= 5.0`
   3. `RESIDENCE`: `6.5 <= gpa < 8.5` AND `familyIncome < 20000` AND `campusDistanceKm > 50.0`
   4. `LARGE_FAMILY`: `gpa >= 5.0` AND `familyIncome < 15000` AND `numberOfSiblings >= 3`
   5. Otherwise: `NONE`
3. **Decoupled UI (`cli.ScholarshipCLI`):**
   - Reads standard input, handles invalid/malformed tokens, and prints category details.

---

## Package Layout (`es.uclm.esi.iso2.scholarship`)

* **Production (`develop`):**
  * `InvalidStudentProfileException.java`
  * `ScholarshipCategory.java`
  * `StudentProfile.java`
  * `ScholarshipEvaluator.java`
  * `cli/ScholarshipCLI.java`
* **Tests (`hotfix`):**
  * `ScholarshipEvaluatorTest.java` (44 tests — `MC01–MC28` including `MC20/MC22` masking pair, priority overlaps `EG11–EG15`, edge cases, `ScholarshipCategory` enum metadata)
  * `StudentProfileTest.java` (58 tests — `BV01–BV36`, `EG01–EG17`, accessors, `toString()`)
  * `cli/ScholarshipCLITest.java` (18 tests — valid/invalid console input flows via redirected streams)

---

## Step 2 Deliverable — Theory PDF

* **Report File:** [`docs/ISO2-2026-GrupoA05-Testing-P2.pdf`](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P2/blob/hotfix/docs/ISO2-2026-GrupoA05-Testing-P2.pdf)
* **Authors:** Pair 3 — Beyza Nur Balota & Berke Taha Özdemir (verified against `develop` commit `63676aa`, 54 mutants analyzed, 53/53 killable mutants killed by BVA + Error Guessing).

---

## Step 3 Verification Results (`hotfix` — Surefire & JaCoCo)

Executed via `mvn clean verify` on branch `hotfix` (commit `379f40c`, JUnit Jupiter `5.10.2`, JaCoCo `0.8.12`, minimum line coverage gate `80%`):

> **Branching Note:** All Step 3 JUnit 5 suites (`120` tests) and the Step 2 Theory PDF (`docs/ISO2-2026-GrupoA05-Testing-P2.pdf`) reside on the dedicated `hotfix` branch (`0f78fab` / `379f40c`). `PR #7` (`7afc2e3`) also integrated the verified JUnit test suite into `develop` while the Theory PDF remains exclusively on `hotfix`.

* **Tests Run:** **120 tests** (`0` failures, `0` errors, `0` skipped)
* **Build Status:** **BUILD SUCCESS** (`All coverage checks have been met.`)

| Class | Instructions Covered | Branches Covered | Lines Covered | Methods Covered |
| :--- | :---: | :---: | :---: | :---: |
| `ScholarshipEvaluator` | 90 / 90 (**100%**) | 24 / 24 (**100%**) | 22 / 22 (**100%**) | 3 / 3 (**100%**) |
| `StudentProfile` | 121 / 121 (**100%**) | 22 / 22 (**100%**) | 25 / 25 (**100%**) | 7 / 7 (**100%**) |
| `ScholarshipCategory` | 71 / 71 (**100%**) | — | 14 / 14 (**100%**) | 5 / 5 (**100%**) |
| `ScholarshipCLI` | 158 / 158 (**100%**) | 18 / 18 (**100%**) | 53 / 53 (**100%**) | 6 / 6 (**100%**) |
| `InvalidStudentProfileException` | 4 / 4 (**100%**) | — | 2 / 2 (**100%**) | 1 / 1 (**100%**) |
| **Total Bundle** | **444 / 444 (100%)** | **64 / 64 (100%)** | **116 / 116 (100%)** | **22 / 22 (100%)** |

---

## Project Cross-Links

* **Main Group Repository:** [hatimbenayad/2026-ISO2-A.05](https://github.com/hatimbenayad/2026-ISO2-A.05)
* **Main Wiki (`Testing Part`):** [Group A.05 Testing Part](https://github.com/hatimbenayad/2026-ISO2-A.05/wiki/Home#testing-part) · [Test Reports](https://github.com/hatimbenayad/2026-ISO2-A.05/wiki/Test-Reports)
* **Sibling Repositories:** [Testing-P1 (Parking)](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P1) · [Testing-P3 (Greenhouse)](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P3)
