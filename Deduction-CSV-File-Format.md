__CSV Heading:__ Category,Product,Due Date,Time Scale,Savings,Total Cost

* __Category__ - the general allocation the deduction belongs to
* __Product__ - the name of the specific thing being paid off
* __Due Date__ - the date this thing is do this can be one of the following
  1. This can be a single number that corresponds to a day of the month (ie: 9 is 9th of every month)
  2. This can be a single number corresponding to an hour of a day (ie: 9 is 9am and 13 is 1pm)
    - _Side Note:_ This can be some added enhancement but is not implemented in the main feature. When the enhancement is made then this can be figured out and described in this page.
  3. This can be a month and day. For example, 12/15, which means this charge happens on December 15th
* __Time scale__ - this is how often the charge occurs
  * Time scale can be one of the following:
    - Monthly _(Case i.)_
    - Hourly _(Case ii.)_ _[Not implemented yet]_
    - Yearly _(Case iii.)_
* __Savings__ - How much money has been accrued
* __Total Cost__ - The total amount of money that it costs for the time scale specified
  * For example if the _Total Cost_ is 30 and _Time Scale_ is _Monthly_ and _Due Date_ is 1. This means that every first of the month you need to pay $30.00.