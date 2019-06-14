## Command line
>**example:** node cucumber-perf.js -p ${workspaceRoot}\\test\\plans\\ --plan-tags @simPos -f progress -f chartpoints:C:\\test\\cp|_#001.csv -f logger:C://test/log.txt -f summary:C://test/summary^|#0001#01-#001(@HHmmss)_#01.text ${workspaceRoot}\\test\\features\\

## Plugins
### Display Formatters
1. Progress
   This plugin will write out a single line summary of execution.
   > **Example:** -f progress

### Output Formatter Plugins
  These support postfix's for file names. 
  The | char separates the path from the postfix.

  A auto incremented number with padding is supported:
  > **format:**  #[PADDING_ZEROS][START_NUM] example: #0001

  Time stamps are also supported:
  > **format:**  @[JAVA_DATE_FORMAT] example: @HHmmss

1. Summary Formatter
   Creates a file with the text from the default summary.
   > **Example:** -f summary:C:/test/summary

2. Chartpoints Formatter
   Creates a csv file with points for creating charts.
   > **Example:** -f chartpoints:C:/test/chartpoints

   You can also specify the number of points for the chart.
   > **Example:** -f chartpoints:C:/test/chartpoints:10

### Logger
  This plugin outputs a run time log to a output file.
  > **Example:** -f logger:C:/test/log.txt

  This plugin can also process an existing log file.
    Run any additional formatters
  > **Example:** -f logger::\test\log.txt -f summary:\test\summary.txt
