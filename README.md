# TIF Financial Evaluation Template

**An Excel model that tests whether a Tax Increment Financing (TIF) project would pay for itself.**

![Dashboard](dashboard-inputs-results.png)

## The idea in brief

Cities often want to revitalise a neighborhood but lack the upfront money. One approach is **Tax Increment Financing (TIF)**: the city borrows money by issuing a **bond**, spends it on improvements such as streets, public spaces or site preparation, and repays the bond using the **additional property tax** that rising property values bring in.

This works only if the improvements really do lift property values enough to cover the cost of borrowing. This workbook lets you test that before committing to the project.

## How the model works

The model builds two pictures of the same neighborhood over the same number of years:

1. **Business as usual (BAU):** the city does nothing, and property values grow at a modest rate.
2. **With TIF:** the city invests, and property values grow faster.

Property tax is a fixed percentage of property value, so faster growth means more tax. The difference in tax collected between the two pictures is the **extra revenue created by the investment**.

The model then works out what the bond costs: the interest paid every year plus the repayment of the amount borrowed. If the extra revenue is bigger than the cost of the bond, the project pays for itself.

### Why "present value" matters

A dollar received in 20 years is worth less than a dollar today, because money today can be invested or spent now. To compare things fairly, the model converts every future amount into its **present value**: what it is worth in today's money. The rate used for this is the **discount rate**. A higher discount rate makes future money count for less.

### The final answer: NPV

**NPV (Net Present Value)** is the project's overall result in today's money:

> NPV = (extra tax revenue created by TIF) − (cost of the bond)

- **Positive NPV:** the extra revenue more than covers the bond.
- **Negative NPV:** the bond costs more than the extra revenue brings in.

## Example result

The file ships with sample inputs for a neighborhood called Lakefront. All figures are in today's money.

| Item | Amount |
|---|---|
| Tax collected with no investment (BAU) | $194.9 million |
| Tax collected with the TIF investment | $258.6 million |
| **Extra tax revenue created by TIF** | **$63.7 million** |
| Cost of the bond (interest plus repayment) | $48.0 million |
| **NPV** | **$15.7 million** |

With these assumptions, the project pays for itself with about $15.7 million to spare.

## How sensitive is the result?

The answer rests on assumptions, so it is worth seeing how much it moves when they change. The tables below change one assumption at a time and keep everything else at the sample values.

**If property values grow by a different amount with TIF** (the sample assumes 5% a year, against 2.5% without TIF):

| Growth with TIF | 3.0% | 3.5% | 4.0% | 4.5% | **5.0%** | 5.5% | 6.0% |
|---|---|---|---|---|---|---|---|
| NPV ($ million) | −37.0 | −25.2 | −12.6 | 1.1 | **15.7** | 31.5 | 48.5 |

The project breaks even at growth of roughly **4.5% a year**. If the improvements lift growth by less than that, the project loses money.

**If the discount rate is different** (the sample uses 8%):

| Discount rate | 5% | 6% | 7% | **8%** | 9% | 10% |
|---|---|---|---|---|---|---|
| NPV ($ million) | 65.5 | 41.1 | 25.8 | **15.7** | 9.0 | 4.3 |

The NPV stays positive across this range, but the result depends much more on how much faster values grow because of TIF than on the discount rate.

## What you can change

Everything you can change is in the orange cells on the **Dashboard** sheet.

| Setting | What it means | Sample value |
|---|---|---|
| Tax Rate | Property tax charged each year, as a percentage of property value | 2.23% |
| Discount Rate | How much less future money is worth compared with money today | 8% |
| Number of Years | How far into the future to look. This is also the length of the bond | 20 |
| BAU Assessed Value Growth Rate | Yearly growth in property values if the city does nothing | 2.5% |
| TIF Assessed Value Growth Rate | Yearly growth in property values if the city invests | 5% |
| Coupon Rate | Yearly interest rate on the bond | 5% |
| Bond Face Value | Amount borrowed | $68,000,000 |
| Initial Assessed Value | Total value of the neighborhood's properties today | $500,000,000 |
| Neighbourhood | Name of the area (a label only) | Lakefront |

## How to use the workbook

1. **Download** `TIF_FINANCIAL_TEMPLATE.xlsm` from this page and open it in **Microsoft Excel on a computer**.
2. **Enable macros** when Excel asks. If the file is blocked, right-click it, choose **Properties**, tick **Unblock**, click **OK**, then open it again.
3. On the **Dashboard** sheet, change only the **orange cells**.
4. Click **REFRESH** to update the results and chart.
5. Check the **NPV** in the results table.

**Using Excel in a web browser?** Macros do not run there, so the Refresh button will not work. Change the orange cells, click anywhere inside the results table, then choose **Data → Refresh All**.

The workbook has three sheets:

| Sheet | What it is for |
|---|---|
| **Intro** | Instructions and a glossary of every term |
| **Dashboard** | Where you enter assumptions and see results |
| **Calculations** | The year-by-year workings behind the results (please don't edit) |

## What to keep in mind

These are the main limits of the model. They matter when you interpret the result.

- **The result is only as good as the growth assumption.** The model does not predict how much a project will raise property values. You supply that number, and the answer is very sensitive to it.
- **A large part of the benefit comes after the period you choose.** The model assumes tax revenue after the final year continues at the same level forever. In the sample, this accounts for about half of the $63.7 million of extra revenue. A more cautious assumption would give a lower NPV.
- **The same discount rate is used for revenue and for the bond.** Because the bond's interest rate (5%) is lower than the discount rate (8%), the bond's cost in today's money ($48.0 million) is well below the $68 million actually borrowed. Using a different discount rate would change the result.
- **The bond is simple.** It pays the same interest each year and is repaid in full at the end. Issuance fees, reserve funds and other real-world costs are not included.
- **All extra revenue is assumed to be available** to pay for the project. In practice, rules about how much of the increase a city may keep, and how it is shared with other taxing bodies, can reduce this.
- **No uncertainty.** The model gives one answer for one set of inputs. It does not include inflation, unpaid taxes, changes in the tax rate, or economic ups and downs.
