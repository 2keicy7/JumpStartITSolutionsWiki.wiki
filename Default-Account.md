# Default Account
The Default Account settings allow predefined Chart of Accounts to be assigned to specific transaction types, such as Cash, Charge, and Customer Return. When a transaction is recorded, the corresponding default account is automatically used, reducing manual entry and ensuring consistency across transactions. However, this serves only as a suggestion and can be changed at the user's discretion.

## How to access the form
System Administration -> Options

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Options/Screenshot_1.png)

## Cash
- Click Cash
- Click the **Browse** button for debit account.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Options/Screenshot_2.png)

- Find and select the account you want to set as the default for Cash transactions.
- Click Select.
- Repeat the same steps to set a default account for the credit side of Cash transactions.

>[!TIP]
If you want to clear your selection, just click the **C** button on either the debit or credit side.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Options/Screenshot_9.png)


>[!TIP]
The **Cash and Charge** setup in this form acts as the highest-tier default. When adding a **category**, the Cash and Charge accounts set here will be suggested (unless changed). If no default account is set in the category, then when an **item** is assigned to that category, the system will retrieve the default from this form. This ensures a seamless flow of default accounts, reducing manual entry.

## Charge

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Options/Screenshot_3.png)

## Customer Return

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Options/Screenshot_4.png)

## Purchase Return

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Options/Screenshot_5.png)

## Transfer In and Out

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/POS/Options/Screenshot_6.png)

> [!WARNING]
Ensure that you assign the correct chart of accounts, as all transactions will inherit them when transactions are forwarded to the Accounting System. Incorrect entries may lead to inconsistencies in your records.
