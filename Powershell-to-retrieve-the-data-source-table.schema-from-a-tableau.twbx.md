Retrieving specific metadata, such as data source, table, and schema information from a Tableau Packaged Workbook (.twbx) file using PowerShell can be challenging, as the .twbx file is a packaged workbook containing compressed data and metadata. However, you can attempt to extract some information using PowerShell with the help of additional tools.

For this example, I'll use the Tableau Document API, which is a Python library provided by Tableau for working with Tableau workbook files. We'll use PowerShell to execute a Python script. Please note that you need Python installed on your machine for this to work.

**Install the Tableau Document API:**

You can install it using pip:
pip install tableau-document-api

**Create a Python Script (e.g., extract_metadata.py):**
Check codes for more detail

**Create a PowerShell Script to Execute Python:**
Please replace the placeholder values in the Python script with your actual Tableau Server details.

Save both scripts in the same directory and run the PowerShell script. Make sure you have Python installed and accessible in your system's PATH.

Note: This approach assumes you have access to a Tableau Server, and you need to adjust the Python script based on your specific requirements. Extracting detailed metadata directly from a Tableau Packaged Workbook (.twbx) file may not be straightforward due to the nature of the packaged workbook.