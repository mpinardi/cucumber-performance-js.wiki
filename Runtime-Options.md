**Usage**
* -p <GLOB|DIR|FILE[:LINE]> [options] [<GLOB|DIR|FILE[:LINE]>...]

**Cucumber Performance Options**
* **Plans**
  * **Description:** Where your plan files are located.
  * **Command line prefix**: -p <GLOB|DIR|FILE[:LINE]>
* **Plan Tags**
  * **Description:** Only execute the features or scenarios with tags matching the expression (repeatable)
  * **Command line prefix**: --plan-tags <EXPRESSION>
* **Perf Name**
  * **Description:** Only execute the simulations with name matching the expression (repeatable)
  * **Command line prefix**: --perf-name <REGEXP>
* **Perf Profile**
  * **Description:** Specify the profile to use (repeatable)
  * **Command line prefix**: --perf-profile <NAME>
* **Plans**
  * **Description:** Path to plans
  * **Command line prefix**: -p, --plans <GLOB|DIR|FILE[:LINE]>
* **Perf Format**
  * **Description:** Specify the a performance formatter. Optionally supply PATH to redirect formatter output and any options (repeatable)
  * **Command line prefix**: -f, --perf-format <TYPE[:PATH]>
* **Perf Format Options**
  * **Description:** Provide options for cucumber per formatters (repeatable)
  * **Command line prefix**: --perf-format-options
* **Strict Stats**
  * **Description:** Enable including failed results in statistics
  * **Command line prefix**: --no-strict-stats
* **Exit**
  * **Description:** Force shutdown of the event loop when the test run has finished: will call process.exit
  * **Command line prefix**: --exit
* **Perf Dry Run**
  * **Description:** Invoke formatters without executing runner processes
  * **Command line prefix**: --perf-dry-run
* **Version**
  * **Description:** Version of cucumber performance
  * **Command line prefix**: -v, --version

**Cucumber Options**
* **Fail Fast**
  * **Description:** Abort the cucumber runtime on first failure
  * **Command line prefix**: --fail-fast
* ...
 