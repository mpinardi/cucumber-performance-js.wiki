## Formatters
Use -f, --perf-format <TYPE[:PATH:OPTIONS]> to specify a way to format result data. Formats accept a path which will be used for output. If no path is provided then StdOut is used.
Some formats also take additional options which are specific to that formatter.

>**example:** .\node_modules\.bin\cucumber-perf -p ${workspaceRoot}\\test\\plans\\ --plan-tags @simPos -f progress -f chartpoints:C:\\test\\cp|_#001.csv -f logger:C://test/log.txt -f summary:C://test/summary^|#0001#01-#001(@HHmmss)_#01.text ${workspaceRoot}\\test\\features\\

### Display Formatters
1. Progress
   This plugin will write out a single line summary of execution.
   
   **Type:** progress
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
   
   **Type:** summary
   > **Example:** -f summary:C:/test/summary

2. Chartpoints Formatter
   Creates a csv file with points for creating charts.

   **Type:** chartpoints
   > **Example:** -f chartpoints:C:/test/chartpoints

   You can also specify the number of points for the chart.
   > **Example:** -f chartpoints:C:/test/chartpoints:10

### Logger
  This plugin outputs a run time log to a output file.
   
   **Type:** logger
  > **Example:** -f logger:C:/test/log.txt

  This plugin can also import an existing log file.
    Run any additional formatters to process the imported results.
  > **Example:** -f logger::\test\log.txt -f summary:\test\summary.txt
