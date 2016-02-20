In the code base we subtract the actual savings and the budget program savings the user has and get a diff.

The equation is as follows:

`diff = actualSavings - budgetSavings`

Here are all the cases for why this works:

```python
			if actualSavings < Decimal("0.00") and budgetSavings > Decimal("0.00"):
				# (-) - (+) = (ie: -8000 - 7000 = -15000)
				diff = actualSavings - budgetSavings
			if actualSavings < Decimal("0.00") and budgetSavings < Decimal("0.00"):
				# (-) - (-) = (-) + (+) (ie: -8000 - -7000 = -1000, -7000 - -8000 = 1000) (TODO: FIX?)
				diff = actualSavings - budgetSavings
			if actualSavings < Decimal("0.00") and budgetSavings = Decimal("0.00"):
				# (-) - (0) = (ie: -8000 - 0 = -8000)
				diff = actualSavings - budgetSavings

			if actualSavings = Decimal("0.00") and budgetSavings > Decimal("0.00"):
				# (0) - (+) = (ie: 0 - 8000 = -8000) [subtract down to 0]
				diff = actualSavings - budgetSavings
			if actualSavings = Decimal("0.00") and budgetSavings < Decimal("0.00"):
				# (0) - (-) = (ie: 0 - -8000 = 8000) [add up to 0]
				diff = actualSavings - budgetSavings
			if actualSavings = Decimal("0.00") and budgetSavings = Decimal("0.00"):
				# diff is already 0 here so nothing is added
				pass

			if actualSavings > Decimal("0.00") and budgetSavings > Decimal("0.00"):
				# (+) - (+) = (ie: 8000 - 7000 = 1000, 7000 - 8000 = -1000)
				diff = actualSavings - budgetSavings
			if actualSavings > Decimal("0.00") and budgetSavings < Decimal("0.00"):
				# (+) - (-) = (ie: 8000 - -7000 = 15000) [add up to the correct amount]
				diff = actualSavings - budgetSavings
			if actualSavings > Decimal("0.00") and budgetSavings = Decimal("0.00"):
				# (+) - (0) = (ie: 8000 - 0 = 8000) [add up to the correct amount]
				diff = actualSavings - budgetSavings
```