# Automated Excel Report Generator

A UiPath RPA workflow that filters sales data, creates an Excel report, and sends a completion email.

## What it does

1. Reads sales data from `Sales.xlsx`.
2. Keeps orders with `Status` set to `Approved` and `Amount` of at least 500.
3. Creates `Report.xlsx` with a `Filtered Orders` sheet and a summary.
4. Sends a completion email through Gmail.

## Requirements

- UiPath Studio Web with the RPA workflow project
- UiPath Assistant for running the workflow locally
- A Gmail connection configured in your own UiPath account
- An input workbook with `Date`, `Status`, and `Amount` columns

## Configure before running

The workflow does not include the source workbook or report output. In `Solution/RPA Workflow/Main.xaml`:

- Replace the `/PATH/TO/AutomatedExcelReportGenerator/...` paths with the paths to your local input and output folders.
- Replace `your-email@example.com` with the intended recipient.
- Connect the Send Email activity to your own Gmail connection in UiPath.

Then run the workflow on your local machine. It reads `Sales.xlsx` from the input folder and creates `Report.xlsx` in the output folder.

## Repository contents

The UiPath solution and workflow are included. Excel workbooks, local settings, and generated entity bundles are excluded.
