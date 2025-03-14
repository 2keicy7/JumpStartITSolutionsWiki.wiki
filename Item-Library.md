# Item Library
The Item Library form is used to record and manage a list of items. It features flexible search and filter options, allowing users to look up items by description or code, refine results by category, function, or status (Active or Inactive), and sort the list in ascending or descending order. 

## How to access the form
Reference Table -> Item Library

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Item%20Library/Screenshot_1.png)

## Add New Item
- Click New button

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Item%20Library/Screenshot_2.png)

- Input all the details.
- Click Save when you're done.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Item%20Library/Screenshot_3.png)

| Field | Description |
| --- | --- |
| Item No. | System generated number. |
| Item/Bar Code | A unique identifier assigned to an item for quick and accurate scanning.  |
| Item Desc. | The name or details of an item, helping users identify products easily.  |
| Date Added | Records the date an item is added to the list.  |
| Expiration | Stores the expiration date of an item. Users can add multiple expiration dates to track per batch and view the recorded dates using the "Show List" button.   |
| Retail Unit | Specifies the unit of measurement for the item (e.g., piece, box, kilogram). Users can add a new unit if it is not available in the list using the "New" button.  |
| Re-Order | Specifies the minimum stock level at which the item should be reordered. Helps track which items are due for repurchase.  |
| Cost | The purchase price of the item per unit, used for pricing and profitability calculations.  |
| Markup (%) | A percentage value that suggests a selling price based on the item's cost, helping users determine pricing without manual calculations.  |
| Price Structure | Allows users to define multiple price levels for an item, such as retail or wholesale, using price names from the [Price Name Library](https://github.com/2keicy7/JumpStartITSolutionsWiki/wiki/Price-Name-Library). Users can add, edit, or delete price levels as needed.  |

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Item%20Library/Screenshot_4.png)

| Field | Description |
| --- | --- |
| Function |Specifies the function or business area the item belongs to, such as Pharmacy, Grocery, or Bakery. This helps categorize items based on their respective functions for better organization and reporting. Functions can be managed in the [Function Library](https://github.com/2keicy7/JumpStartITSolutionsWiki/wiki/Function-Library), allowing users to add new functions as needed. |
| Category | Specifies the category the item belongs to, helping to classify items based on their type. Categories can be managed in the [Category Library](https://github.com/2keicy7/JumpStartITSolutionsWiki/wiki/Category-Library), and new categories can be added using the New button.  |
| Cash Account and Charge Account | These fields automatically populate the default debit and credit accounts based on the settings in the [Category Library](https://github.com/2keicy7/JumpStartITSolutionsWiki/wiki/Category-Library), reducing the need for manual selection and ensuring consistency. However, users can modify these accounts if necessary, but they should do so with caution to avoid incorrect financial postings.  |

## Edit an Item
- Select the item to edit.
- Click Details button.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Item%20Library/Screenshot_5.png)

- Click Edit button.
- Update the necessary details.
- Click Save to apply the changes.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Item%20Library/Screenshot_6.png)

## Delete an Item
- Select the item that you want to delete.
- Click Delete button.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Item%20Library/Screenshot_7.png)

## View Item History
- Select the item you want to review.
- Click the **History** button.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Item%20Library/Screenshot_10.png)

- Use the **User Name** dropdown to filter by user, or check **All** to view all records.
- Set the **Start Date** and **End Date** to refine the time range.
- Click **Search** to display the transaction history.
- Navigate through the different tabs (e.g., Stock Card, Purchases, Sales, Returns, etc.) to view specific transaction types.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Item%20Library/Screenshot_8.png)

## Print Item List
- Filter the item list.
- Click the Print button.
- An Excel file will open containing the list of items displayed on the screen.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Item%20Library/Screenshot_9.png)

## Copy Item
The Copy button allows users to duplicate an existing item and assign it to a different function. This feature helps users avoid manually encoding the same item multiple times for different functions. Instead of re-entering all the details, users can quickly copy an item and make necessary adjustments, ensuring consistency across different functions while saving time.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Item%20Library/Screenshot_11.png)

## Copy Item Editor 
Allows users to copy items from one function to another, making it easier to manage items across multiple functions without manually re-entering them.

**Steps to Copy an Item:**
- Select the **From Function** (source function where the item is currently listed).
- Choose the item from the list.
- Select the **To Function** (destination function where the item should be copied).
- Adjust the **Default Chart of Accounts** if necessary.
- Click the **Add** button to copy the item to the new function.

**Steps to Remove an Item:**
- Select the item from the **To Function** list.
- Click the **Remove** button to delete the copied item from the destination function.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Item%20Library/Screenshot_12.png)

> [!CAUTION]
Ensure that you assign the correct chart of accounts, as all items within this category will inherit them when transactions are forwarded to the Accounting System. Incorrect entries may lead to inconsistencies in your records.