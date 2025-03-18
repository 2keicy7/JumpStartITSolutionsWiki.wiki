# Aging of Accounts
**Aging of Accounts** is a financial report that categorizes outstanding balances based on the length of time they have been unpaid. It helps track due amounts, identify overdue accounts, and manage collections more effectively.

## How to access the form
Reports -> Aging of Accounts

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Reports/Aging%20of%20Accounts/Screenshot_1.png)

## Aging of Accounts Form

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Accounting%20System/Reports/Aging%20of%20Accounts/Screenshot_2.1.png)

| Field | Description |
| --- | --- |
| As of | End date of the report.  |
| GL Account | Select a [Chart of Accounts](https://github.com/2keicy7/JumpStartITSolutionsWiki/wiki/Chart-of-Accounts). |
| SL Account | The specific name linked to the General Account. |
| No. of Days | Set specific number of days (below 31 days is considered current). |
| Retrieve | Retrieve records. |
| Set | Apply the No. of Days set. |
| Print Report | Print the current retrieved records. |

>[!CAUTION]
> The **Aging of Accounts** report in the Accounting System may generate inconsistent results since it does not track scheduled payments like an amortization schedule in the Lending System. Any payment, regardless of the amount, will be considered as **current** if the last payment date falls within the selected range (e.g., 31 days or below). Users should carefully review payment histories to ensure accurate aging analysis.

