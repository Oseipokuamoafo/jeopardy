# Testing

- **Test Plan**: [Howard_Trivia_Test_Plan.docx](Howard_Trivia_Test_Plan.docx). What we test, how (validation and
  verification), who does what, when testing is done, bug handling and risks. No results.
- **Test Report** (course template, with results): [Howard_Trivia_Test_Report.docx](Howard_Trivia_Test_Report.docx).
  Open either in Word, or upload to Google Drive and open with Google Docs.
- **Raw evidence** from the final run (December 2, 2026), referenced by the Testing Doc:
  - `evidence/vitest-output.txt`: every Vitest test name and result, plus the coverage table (203 tests, all passed)
  - `evidence/vitest-junit.xml`: the same results as JUnit XML
  - `evidence/coverage-summary.json`: per-file coverage numbers
  - `evidence/selenium-local-output.txt`: Python `unittest -v` report of the 23 Selenium tests against the production build
  - `evidence/selenium-live-output.txt`: the same 23 tests against the live GitHub Pages site
- Traceability matrix: [../TRACEABILITY.md](../TRACEABILITY.md)
