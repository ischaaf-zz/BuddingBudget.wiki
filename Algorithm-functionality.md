The algorithm basically tries to maximize your daily budget without ever going in debt.

When tracking the amount spent and it is different from the proposed budget, there are three options to select from: **Disperse** the amount to the remaining days, Add or **take it from savings**, or **roll it over** to the next day.

* Computationally to disperse the amount there is no special handling as there will be more or less money in the savings and the dispersing takes place by itself as the next days get calculated.

* To add or take it from savings is pretty straight forward and puts the tracked difference on the savings.

* For the rollover we just use a variable to indicate how much gets rolled over from the last day, that then gets added on the budget the next day.


The algorithm uses the following steps to calculate the maximum amount to spend on a given day, factoring in all oncoming changes due to income or payments:

* It maps out all the upcoming changes until the end date and saves them in a dictionary mapping dates with changes.

* As days with a charge are not really dependent on when they happen after a certain income, we can propagate them forwards in time to the income and subtract them from it.

* Finally we use a optimistic stance and assume we would get all the income already in the start and calculate a daily budget accordingly. We then simulate all the time until the end date and if that work until the end without running out we are done. If we run out before, we just assume we get all the income before the day we run of money, being a little less optimistic. At least before the first income we must have a valid daily budget that never goes below zero, as well as maximizes the budget for that.