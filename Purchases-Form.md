# Purchases
The **Purchases** form is used to record transactions related to the acquisition of **goods** or **services** from **suppliers.** It allows users to enter purchase details, including **supplier** information, **items** purchased, **quantities**, **costs**, and **payment terms**, ensuring accurate tracking of expenses and inventory updates.

## How to access the form
Transactions -> Purchases

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Transactions/Purchases/Screenshot_1.png)

## Purchases Form

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Transactions/Purchases/Purchases.png)

## 📜 Step-by-Step Guide
### 📝 Creating a New Purchase Entry
- Click **New (F2)** to start a new purchase entry.
- Select a **Function.**

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Transactions/Purchases/Select%20Function.png)

- Select the **Date** of the transaction.
- Enter an **Invoice No.** (Receipt No. from Supplier).
- Select a Supplier by clicking the **Select (F7)** button.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Transactions/Purchases/Search%20Supplier.png)

- If the supplier does not exist, click **New (F8)** button to add a supplier.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Transactions/Purchases/Add%20New%20Supplier.png)

- Provide a **Note** for the transaction (e.g., "Terms ...").
- Click **Add** button to add an item.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Transactions/Purchases/Purchase%20Item%20Form.png)

- Use the barcode scanner (if available) to scan the item's barcode or Search the item name by clicking the **Search Item (F1)** button.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Transactions/Purchases/Search%20Item.png)

- Search the item and Press **Insert (F1)** button.
- If the item does not exist, Click the **New (F2)** button to add an item.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Transactions/Purchases/Search%20Item%20New.png)

- Enter **Retail Quantity** and **Cost.**
- Add Pricing levels in **Price Structure.**
- Click **Add (F2)** button.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Transactions/Purchases/Purchase%20Item%20Form%20Item%20Selected.png)

- Click the **Set Accounts** button to add an entry for the Accounting System.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Transactions/Purchases/Set%20and%20Edit%20Accounts.png)

- Click [Add/Insert](https://github.com/2keicy7/JumpStartITSolutionsWiki/wiki/Add-or-Edit-Entry) to input a new entry.
- Click **Close** button when you're done.
- Click **Save (F5)** to save the transaction.

>[!IMPORTANT]
Ensure that the total **Debit** and **Credit** amounts match the total amount purchased.

>[!NOTE]
>If you encounter an issue where you can't **save**, it may be due to **MSDTC** not being enabled or a **firewall blocking** the connection between the **Server** and **Client.**
>
> Refer to [this troubleshooting guide](https://github.com/2keicy7/JumpStartITSolutionsWiki/wiki/Troubleshooting-Guide) for possible solutions.
>
> ![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Troubleshooting%20guide/MSDTC.png)

### ✏️ Editing an Existing Purchases Entry
- Select a transaction from the **Transaction List.**
- Click **Edit (F3)** to modify the receipt details.
- Modify the **Date**, **Invoice No.**, **Supplier** or **Note** as needed.
- Click **Add Item** to add more items.
- Click **Edit** to edit the quantity or other details of an item.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Transactions/Purchases/Edit%20Quantity%20Confirmation.png)

- Click **Delete** to delete an item.
- Click **Save (F5)** to apply the changes.

>[!IMPORTANT]
When editing a Purchases entry, if there are **changes** in the **amount,** you must also **update** the **Debit** and **Credit** amounts. Click the **Edit Accounts** button to make the necessary adjustments.

### 🖨️ Printing Receipts
- Select a transaction from the **Transaction List.**
- Click **Print (F1).**
- Press ⌨ **Esc** when you're done.

### 💡 Additional Features & Tips
- 🔍 **Using Filters** 
  - Users can filter transactions by **Date Range** and sort by **Date** or **Reference No.** to quickly locate transactions.
  - Users can search for a specific Reference No. by entering the number only (e.g., entering "150" to find "RR-000000150") and pressing **Enter**. The system will automatically match the full reference number based on the entered digits. For a more comprehensive search, click "View All Records" to allow the system to search the entire range.
