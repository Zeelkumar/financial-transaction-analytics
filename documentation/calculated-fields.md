# Tableau Calculated Fields

## 1. Income Band

Segments customers according to annual income.

```tableau
IF [AnnualIncome] < 60000 THEN "Low Income"
ELSEIF [AnnualIncome] < 120000 THEN "Medium Income"
ELSE "High Income"
END
```

## 2. Year

```tableau
YEAR([TransactionDate])
```

## 3. Month

```tableau
DATENAME('month', [TransactionDate])
```

## 4. Month Number

```tableau
MONTH([TransactionDate])
```

## 5. Holiday Season Flag

```tableau
IF MONTH([TransactionDate]) = 11
OR MONTH([TransactionDate]) = 12 THEN 1
ELSE 0
END
```

## 6. Income and Channel Interaction

```tableau
[Income Band] + "-" + [Channel]
```

## 7. Total Transaction Amount

```tableau
SUM([Amount])
```

## 8. Previous Month Amount

```tableau
LOOKUP(SUM([Amount]), -1)
```

## 9. Month-over-Month Change

```tableau
SUM([Amount]) - LOOKUP(SUM([Amount]), -1)
```

## 10. Month-over-Month Percentage Change

```tableau
(SUM([Amount]) - LOOKUP(SUM([Amount]), -1))
/ ABS(LOOKUP(SUM([Amount]), -1))
```

## 11. Scenario Parameters

| Parameter | Original Value |
|---|---:|
| Fee Adjustment % | -6 |
| Interest Rate Change % | -3 |
| High Income Digital Growth % | 8 |

## 12. Interest Rate Scenario

```tableau
SUM([Amount]) *
(1 - [Interest Rate Change %] / 100)
```

## 13. Fee Adjustment Scenario

```tableau
SUM([Amount]) *
(1 + [Fee Adjustment %] / 100)
```

## 14. Original Income Growth Scenario

```tableau
IF [Income Band] = "High"
AND [Channel] = "Digital" THEN
    [Amount] *
    (1 + [High Income Digital Growth %] / 100)
ELSE
    [Amount]
END
```

## 15. Proposed Income Growth Correction

Static inspection identified two category mismatches.

Income Band generates "High Income", not "High".

The dataset contains ATM, Branch, Mobile and Online
channels, rather than a category named "Digital".

A proposed correction, assuming digital transactions
include Mobile and Online, is:

```tableau
IF [Income Band] = "High Income"
AND ([Channel] = "Mobile" OR [Channel] = "Online")
THEN
    [Amount] *
    (1 + [High Income Digital Growth %] / 100)
ELSE
    [Amount]
END
```

This correction has not been implemented or tested.

## 16. Proposed Scenario Total Amount

```tableau
SUM([Scenario Amount - Income Growth])
* (1 - [Interest Rate Change %] / 100)
* (1 + [Fee Adjustment %] / 100)
```

## 17. Scenario Impact

```tableau
[Scenario Total Amount] - SUM([Amount])
```

## 18. Scenario Impact Percentage

```tableau
([Scenario Total Amount] - SUM([Amount]))
/ SUM([Amount])
```

## Validation Notes

The formulas were inspected directly from the packaged
Tableau workbook. Internal calculation and parameter
identifiers have been replaced with readable display names.

The proposed corrections require Tableau execution and
validation before being used as updated project results.




