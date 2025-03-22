# Import Excel
The **Import Excel** feature allows users to directly import data from an Excel file into the Accounting System, making data entry faster and more convenient. Instead of manually encoding entries one by one, users can format their file and upload it, making the process faster and more efficient, especially when handling large amounts of data.

## 📌 Formatting Guidelines for Excel Import
### 1️⃣ ID Number/Account Number and Name are Mandatory
- Column **A:** Must contain the **ID Number** or **Account Number.**
- Column **B:** Must contain the **Name** of the account.

### 2️⃣ Amount Columns
- After **Column B,** all columns represent **amount values.**
- You can have as many columns as needed, as long as they match the **Account Titles** when uploading.

### 3️⃣ (Optional) Remark Column
- A **remarks column** can be added at the **very end** if needed.

### 4️⃣ Header Names Are for User Reference Only
- The **header names** (e.g., "AR Trade", "AP Trade", "Sales") do **NOT** affect the Account Titles in the system.
- These headers are for easier identification when mapping to system Account Titles.

### 5️⃣ First Row Must Be the Header
- The first row should contain column headers to help the user identify and map their data correctly during import.

## 📜 Step-by-Step Guide
### ✔ Prepare and Format the Excel File
- Ensure there are no **extra formatting, merged cells, or special styles** in the columns and rows.
- Select at least **20 columns or more** if needed, then **delete** the selected columns.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Upload%20from%20Excel/01.%20Clear%20columns.png)

- Select at least **20 rows or more** if needed, then **delete** the selected rows.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Upload%20from%20Excel/02.%20Clear%20rows.png)

### ✔ Cell Formatting
- Select the range of cells that include the amounts, even if some are empty.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Upload%20from%20Excel/03.%20Highlight%20Cells%20to%20format.png)

- Format the cells.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Upload%20from%20Excel/04.%20Format%20Cells.png)

- Select **Number** in the Category.
- Set to **2 Decimal Places.**
- **Uncheck** the **"Use 1000 Separator (,)"** option to avoid formatting issues.
- Click **OK.**

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Upload%20from%20Excel/05.%20Format%20to%20Number.png)

### ✔ Fill Blanks with Zero
- Click **Find & Select.**
- Click **Go To Special.**

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Upload%20from%20Excel/06.%20Go%20To%20Special.png)

- Select 🔘 **Blanks.**
- Click **OK.**

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Upload%20from%20Excel/07.%20Select%20Blanks.png)

- This will highlight the blanks only in the range.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Upload%20from%20Excel/08.%20Blanks%20selected.png)

- Press **0** (zero).
- Press **Ctrl + Enter** key to fill all the blanks with 0 (zero).
- **Save** the file.

>[!TIP]
>### Ctrl + Enter
>Hold down **Ctrl** key, then press **Enter** to fill all selected blank cells with 0.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Upload%20from%20Excel/09.%20Fill%20Blanks%20with%20zero.png)

### ✔ Upload Excel file
- Open the desired form in the Accounting System, such as [**Acknowledgement Receipt**](https://github.com/2keicy7/JumpStartITSolutionsWiki/wiki/Acknowledgement-Receipt), [**Cash/Check Voucher**](https://github.com/2keicy7/JumpStartITSolutionsWiki/wiki/Cash-Check-Voucher), or [**Journal Voucher**](https://github.com/2keicy7/JumpStartITSolutionsWiki/wiki/Journal-Voucher).
- In this example, we will upload data into the Acknowledgement Receipt form.
- Click **Import Excel button.**

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Upload%20from%20Excel/10.%20Click%20Import%20Excel.png)

### ✔ Locate the file
- Click **Browse** button.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Upload%20from%20Excel/11.%20Import%20Excel%20form.png)

- Locate the excel file.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Upload%20from%20Excel/12.%20Locate%20the%20excel%20file.png)

### ✔ Match Account Titles
- Match the number of **Account Titles** from the Excel file.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Upload%20from%20Excel/13.%20Match%20Account%20Title.png)

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Upload%20from%20Excel/18.%20Match%20Account%20Title.png)

- Click **OK.**

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Upload%20from%20Excel/14.%20Verification%20Successful.png)

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Upload%20from%20Excel/15.%20Hooray%20your%20entry%20is%20a%20success.png)

## ⚠ Common Issues
### 🗺 Column Mapping does not match

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Upload%20from%20Excel/16.%20Column%20mapping%20does%20not%20match..png)

- **Issue :** This occurs when the number of formatted columns does not match the number of account titles selected in the **Upload Options** form.
- **Solution :** Ensure that the number of columns with amounts in your Excel file corresponds exactly to the number of account titles chosen in the Upload Options. Adjust the selection and try again.
- Review 
  - [**Formatting Guidelines for Excel Import**](https://github.com/2keicy7/JumpStartITSolutionsWiki/wiki/Import-Excel#-formatting-guidelines-for-excel-import)
  - [**Prepare and Format Excel File**](https://github.com/2keicy7/JumpStartITSolutionsWiki/wiki/Import-Excel/_edit#-prepare-and-format-the-excel-file)
  - [**Cell Formatting**](https://github.com/2keicy7/JumpStartITSolutionsWiki/wiki/Import-Excel#-cell-formatting)
  - [**Fill Blanks with Zero**](https://github.com/2keicy7/JumpStartITSolutionsWiki/wiki/Import-Excel#-fill-blanks-with-zero)
  - [**Match Account Titles.**](https://github.com/2keicy7/JumpStartITSolutionsWiki/wiki/Import-Excel#-match-account-titles)

### 📃 Importing names that does not exist

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Upload%20from%20Excel/17.%20Missing%20names.png)

- **Issue :** When uploading an Excel file, a form appears listing names that are not found in the database.
- **Solutions :**
  - Verify that the IDs or Account Numbers in the Excel file are correct and match existing records.
  - If the IDs or Account Numbers are correct but missing from the system, add them manually in [**Customer Library**](https://github.com/2keicy7/JumpStartITSolutionsWiki/wiki/Customer-Library) before re-uploading the file.