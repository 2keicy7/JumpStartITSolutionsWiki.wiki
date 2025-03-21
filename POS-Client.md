# POS Client
The **POS Client (Terminal)** serves as the cashier's interface for processing sales transactions.

## POS Client Form

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/POS%20Client/Screenshot_1.png)

| Button | Description |
| ------ | ----------- |
| **Search Item (F1)** | Opens the item search window, allowing the cashier to look up products by name. |
| **Search Customer (F2)** | Opens the customer search window to select a customer. |
| **Input Qty (F3)** | Allows manual entry of quantity for an item instead of scanning multiple times. |
| **Cash Receipt (F4)** | Processes a transaction where the customer pays in cash. |
| **Charge Receipt (F5)** | Processes a transaction using the customer’s credit line. |
| **Remove Item (F6)** | Removes the selected item from the transaction list in case of an incorrect entry. |
| **Remove All (F7)** | Clears all items from the transaction list, effectively resetting the current transaction. |
| **Quick Pick (F8)** | Adds a frequently sold item to the transaction without searching. The item is pre-configured with a hotkey for fast access. |
| **Mode (F9)** | Toggles between different price levels such as Retail and Wholesale, adjusting item prices accordingly. |
| **Suspend or Resume (F10)** | Suspends a transaction temporarily so the cashier can process another transaction first, then resumes the suspended transaction later. |
| **Scan Code (Ctrl + S)** | Activates barcode scanning mode to quickly input products without manual entry. |
| **Add Serial # (Ctrl + N)** | Opens a field to input a serial number for items that require tracking, such as electronics. |
| **Enter Cash (Ctrl + C)** | Used primarily in gasoline station transactions, where customers specify an amount instead of a quantity. The cashier inputs the cash amount first, and the system automatically calculates the corresponding liters based on the current fuel price. |
| **Override Account (Ctrl + O)** | Enables the cashier to override the default Debit and Credit accounts used in the transaction, allowing for special accounting adjustments. |
| **Reprint Receipt (Ctrl + R)** | Allows the cashier to reprint a previous receipt. The cashier can select which receipt to reprint from the Transactions Panel, making it useful for handling printer issues or customer requests. |
| **Exit (F12)** | Closes the POS transaction window |


## 📜 Step-by-Step Guide
This guide provides a step-by-step walkthrough of POS Client features.

### 📌 Table of Contents
- 💵 Cash Transactions
- 💳 Charge Transactions
- ⏩ Quick Pick
- 🛑 Suspend or Resume

### 📦 Add an Item
- Click **Scan Code (Ctrl + S)** if the focus is not in the **Product ID** field to enable barcode scanning mode.
- If the product has no barcode, Click **Search Item (F1).**
- Enter the **Item Description.**
- Use the **Up** and **Down** arrow keys to navigate through the item list.
- Press **Enter** to add the item of your choice.

>[!TIP]
Press **Esc** key to close a form.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/POS%20Client/Search%20Item.png)

### 🛒 Input Quantity
- Click **Input Qty (F3)** button.
- Enter a **quantity.**

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/POS%20Client/Input%20Quantity.png)

### 🔎 Search Customer
- Click **Search Customer (F2).**
- Search the **Customer** name.

>[!TIP]
You can search for a customer by **Account Number**, **Name**, or **ID Number**. Use **F1** to search by Account Number, **F2** to search by Name, and **F3** to search by ID Number. Press the corresponding shortcut key to switch between options.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/POS%20Client/Search%20Customer.png)

- To add a Customer, Click **New (F4)** button.
- Provide the **Last Name**, **First Name** and **Middle Name** of the Customer.
- Click **Save (F1)**.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/POS%20Client/New%20Customer.png)

### 💵 Cash Transaction
- If you are done adding items, Click **Cash Receipt (F4)** to process the transaction as cash.
- Modify **Received By** as needed.
- Press **Enter.**

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/POS%20Client/Cash%20Receipt%20Tender.png)

- Enter Customer's payment.
- Press **Enter.**

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/POS%20Client/Cash%20Receipt%20Amount%20Entered.png)

- If you don't have a printer, Press **N** for No.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/POS%20Client/Cash%20Receipt%20Print%20Receipt.png)

>[!IMPORTANT]
Please see this [**link**](https://github.com/2keicy7/JumpStartITSolutionsWiki/wiki/Receipt-Options#recommended-printers) for recommended printer.

- Press **Enter** to begin new transaction.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/POS%20Client/Cash%20Receipt%20Done.png)

### 💳 Charge Transaction
- If you are done adding items, Click **Charge Receipt (F5)** to process the transaction as charge.
- Press **Y** for Yes, **N** for No.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/POS%20Client/Charge%20Confirmation.png)

- Modify **Received By** as needed.
- Press **Enter.**
- If you don't have a printer, Press **N** for No.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/POS%20Client/Charge%20Receipt%20Print%20Receipt.png)

- Press **Enter** to begin new transaction.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/POS%20Client/Charge%20Receipt%20Done.png)