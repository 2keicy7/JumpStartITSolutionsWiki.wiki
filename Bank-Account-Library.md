# Bank Account Library
The Bank Account Library form is used to maintain a list of all banks where the entity has deposits.

## How to access the form
Reference Table -> Bank Account Library

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Bank%20Account%20Library/Screenshot_1.png)

## Add New Bank Name
- Click New button

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Bank%20Account%20Library/Screenshot_2.png)

- Input your desired bank name.
- Click Save when you're done.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Bank%20Account%20Library/Screenshot_3.png)

## Edit a Bank Name
- Select a bank name you want to edit.
- Click Details button.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Bank%20Account%20Library/Screenshot_4.png)

- Click Edit button.
- Edit the bank name.
- Click Save.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Bank%20Account%20Library/Screenshot_5.png)

## Delete a Bank Name
- Select a bank name you want to delete.
- Click Delete button.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Bank%20Account%20Library/Screenshot_6.png)

## Search a Bank Name
- Search Field - type the bank name you want to search.
- Sort (Values : Code or Name)
  - Code - This will show the bank names organized by their codes.
  - Name - This will show the bank names organized by their names.
- Show - this would limit the number of rows being shown.
- Previous and Next Button - These buttons help you navigate through the list of data shown.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Bank%20Account%20Library/Screenshot_7.png)

## Setup Check Fields
Allows users to configure check printing settings by adjusting the placement of key fields such as date, amount, payee name, etc. This ensures that printed checks align correctly with the bank’s check format when issued through the Cash/Check Voucher form.

- Select a bank name you want to setup.
- Click Setup button.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Bank%20Account%20Library/Screenshot_8.png)

- Adjust each field to align it precisely according to the bank’s check format.
- Click Save to apply changes.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Bank%20Account%20Library/Screenshot_9.png)

| Field | Description |
| --- | --- |
| Date (Month) | Month field of the date. |
| Date (Day) | Day field of the date. |
| Date (Year) | Year field of the date. |
| Amount | Check amount field. |
| Name | Payee name field. |
| Words | Amount in words field. |
| Others | Others field - Include (Amount, Voucher No., Check No.). |
| (0, 0) | Serves as check layout starting point. |
| Include (Amount) | Others additional detail. |
| Include (Voucher No.) | Others additional detail. |
| Include (Check No.) | Others additional detail. |
| Size | Font size of the field. |
| Spacing (Date Field) | Spacing between each number in each field (Month, Date, Year). |
| Separator (Date Field) | Separator between each field (Month, Date, Year). |

>[!TIP]
> ### 📌 Check Field Positioning Guide
> The **top-left corner** of the check layout serves as the **starting point (0,0)**. Each field has Left and Top values that determine its position:
> - **Left:** Increasing the value moves the field **to the right.**
> - **Top:** Increasing the value moves the field **downward.**
> - **Adjustment Tip:** To see noticeable changes, increase the value by at least **100**. Small increments like 1 may not be visible to the human eye.
>
> Use these values to align fields precisely according to the bank’s check format.