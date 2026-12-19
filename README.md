# TIF Financial Evaluation Template

**A dynamic Excel dashboard for testing whether a Tax Increment Financing (TIF) project could pay for itself.** Enter your own assumptions and the results update.

> The numbers in the file are **illustrative placeholders**, not real data or findings. Replace them with your own inputs.

![Dashboard](dashboard-inputs-results.png)

## The idea in brief

Cities often want to revitalise a neighborhood but lack the upfront money. One approach is **Tax Increment Financing (TIF)**: the city borrows money by issuing a **bond**, spends it on improvements, and repays the bond using the **additional property tax** that rising property values bring in.

This only works if the improvements lift property values enough to cover the cost of borrowing. This template lets you test that for any neighborhood, using whatever assumptions you choose.

## What the template does

It builds two pictures of the same neighborhood over the same number of years:

1. **Business as usual (BAU):** the city does nothing, and property values grow at a modest rate.
2. **With TIF:** the city invests, and property values grow faster.

Property tax is a fixed percentage of property value, so faster growth means more tax. The difference between the two pictures is the **extra revenue created by the investment**. The template then calculates what the bond costs (the interest paid each year plus repaying the amount borrowed) and compares the two.

### Why "present value" matters

A dollar received in 20 years is worth less than a dollar today. To compare fairly, the template converts every future amount into **present value**, meaning what it is worth in today's money. The **discount rate** controls this: the higher it is, the less future money counts.

### The result: NPV

**NPV (Net Present Value)** is the overall result in today's money:

> NPV = (extra tax revenue created by TIF) − (cost of the bond)

- **Positive NPV:** the extra revenue more than covers the bond.
- **Negative NPV:** the bond costs more than the extra revenue.

## What you can change

Every input is an orange cell on the **Dashboard** sheet. The values shown are placeholders.

| Setting | What it means |
|---|---|
| Tax Rate | Property tax charged each year, as a percentage of property value |
| Discount Rate | How much less future money is worth compared with money today |
| Number of Years | How far into the future to look (also the length of the bond) |
| BAU Assessed Value Growth Rate | Yearly growth in property values if the city does nothing |
| TIF Assessed Value Growth Rate | Yearly growth in property values if the city invests |
| Coupon Rate | Yearly interest rate on the bond |
| Bond Face Value | Amount borrowed |
| Initial Assessed Value | Total value of the neighborhood's properties today |
| Neighbourhood | Name of the area (a label only) |

## What the dashboard shows

After you change the inputs and refresh, the Dashboard displays five results, all in present value:

| Result | Meaning |
|---|---|
| BAU Property Tax Revenue | Total tax collected if the city does nothing |
| TIF Property Tax Revenue | Total tax collected if the city invests |
| Difference BAU vs TIF | The extra tax revenue created by the investment |
| PV Bond | The cost of the bond (shown as a negative number) |
| NPV | The extra revenue minus the cost of the bond |

A chart of these results updates alongside the table.

## Try it yourself

The template is dynamic, so the quickest way to understand it is to experiment. For example:

- Raise the **TIF growth rate** and watch the NPV increase.
- Narrow the gap between the **TIF** and **BAU** growth rates and watch the NPV fall, possibly below zero.
- Raise the **discount rate** and see how the value of future revenue shrinks.
- Increase the **bond amount** or **coupon rate** and see the cost of the bond rise.

The result is usually most sensitive to how much faster property values grow with TIF than without it.

## How to use it

1. **Download** `TIF_FINANCIAL_TEMPLATE.xlsm` from this page and open it in **Microsoft Excel on a computer**.
2. **Enable macros** when Excel asks. If the file is blocked, right-click it, choose **Properties**, tick **Unblock**, click **OK**, then open it again.
3. On the **Dashboard** sheet, change the **orange cells**.
4. Click **REFRESH** to update the results and chart.

**Using Excel in a web browser?** Macros do not run there, so the Refresh button will not work. Change the orange cells, click anywhere inside the results table, then choose **Data → Refresh All**.

The workbook has three sheets:

| Sheet | What it is for |
|---|---|
| **Intro** | Instructions and a glossary of every term |
| **Dashboard** | Where you enter assumptions and see results |
| **Calculations** | The year-by-year workings behind the results (please don't edit) |

## What to keep in mind

- **Results are only as good as your assumptions.** The template does not predict how much a project will raise property values. You provide that number, and the answer is very sensitive to it.
- **Revenue after the chosen period is counted.** The template assumes tax revenue after the final year continues at the same level forever. This can make up a large share of the total, and a more cautious assumption would lower the NPV.
- **One discount rate is used for revenue and for the bond.** If the bond's interest rate is lower than the discount rate, the bond's cost in today's money will be lower than the amount actually borrowed.
- **The bond is simple.** It pays the same interest every year and is repaid in full at the end. Issuance fees, reserve funds and similar costs are not included.
- **All extra revenue is assumed to be available** to pay for the project. Real-world rules on how much of the increase a city can keep may reduce this.
- **No uncertainty.** The template gives one answer for one set of inputs. It does not include inflation, unpaid taxes, tax rate changes or economic ups and downs.
