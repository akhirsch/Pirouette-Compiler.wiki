
# Onboarding Guide: Running and Using Bisect with Dune

Bisect_ppx is an OCaml code coverage tool that works with Dune to help you see which parts of your code are being tested. Follow these steps to run your tests with Bisect_ppx instrumentation and generate a coverage report.

## Step-by-Step Instructions

1. **Clean Up Previous Coverage Data**
   - Remove the existing coverage directory (if it exists) to ensure you start with fresh data:
     ```bash
     rm -r _coverage
     ```

2. **Clean Build Artifacts**
   - Run a clean build with Dune to remove any old artifacts:
     ```bash
     dune clean
     ```

3. **Build Your Project**
   - Build your project to compile the latest changes:
     ```bash
     dune build
     ```

4. **Run Tests with Instrumentation**
   - Execute your tests with Bisect_ppx instrumentation. This command will run your tests and gather coverage data:
     ```bash
     dune runtest --instrument-with bisect_ppx
     ```

5. **Generate the Coverage Report**
   - **HTML Report:** To generate a detailed HTML report and save it in the `_coverage` directory:
     ```bash
     bisect-ppx-report html
     ```
   - **Summary Report:** Alternatively, if you prefer to see a quick summary in your terminal:
     ```bash
     bisect-ppx-report summary
     ```

6. **View the HTML Report (Optional)**
   - If you generated the HTML report, open it in your default web browser:
     ```bash
     open _coverage/index.html
     ```

## Additional Notes

- **Configuration:** Ensure that the libraries you wish to test (e.g., in `lib/ast_utils`) have the proper instrumentation settings in their Dune files:
  ```lisp
  (instrumentation (bisect_ppx))
