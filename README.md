# TIF Financial Evaluation Template

**A simple Excel tool that answers one question: if a city borrows money to improve a neighborhood, will the extra tax money it collects later be worth more than the cost of the borrowing?**

## What is this about?

Cities sometimes want to improve a run-down neighborhood with new roads, parks or buildings. To pay for it, they can borrow money by issuing a **bond**, which is like a big loan. They then pay the loan back using the **extra property tax** the improved neighborhood brings in. This approach is called **Tax Increment Financing (TIF)**.

The risk is that the improvements may not raise property values enough to cover the loan. This tool helps you check that before any money is spent.

## How does it work?

The tool compares two futures for the same neighborhood:

1. **Business as usual (BAU):** nothing is done, and property values grow slowly.
2. **With TIF:** the city invests, and property values grow faster.

For each future, it adds up the property tax collected over the years. The difference between the two is the **extra tax money the investment creates**. The tool then subtracts the cost of the loan, which is the interest paid each year plus the original amount borrowed. What is left is the answer.

Because money today is worth more than the same money years from now, the tool converts all future amounts into **today's value** (this is called "present value"). That makes the comparison fair.

## The answer: NPV

The final number is called the **NPV** (Net Present Value). Think of it as the profit or loss of the investment, in today's money.

- **NPV above zero:** the extra tax money is more than the cost of the loan. The investment pays off.
- **NPV below zero:** the loan costs more than the extra tax money. The investment does not pay off.

## Screenshots

**The Dashboard, where you type in your assumptions (orange cells) and see the results**

![Dashboard inputs and results](screenshots/dashboard-inputs-results.png)

**Example results for the sample neighborhood (Lakefront)**

![Results chart](screenshots/results-chart.png)

**The Intro sheet, which explains every term inside the workbook**

![Intro sheet](screenshots/intro-sheet.png)

## An example, in plain numbers

The file comes with sample numbers for a neighborhood called Lakefront:

| What we found out | Amount (in today's money) |
|---|---|
| Tax collected if nothing is done | $194.9 million |
| Tax collected with the TIF investment | $258.6 million |
| **Extra tax money created by the TIF** | **$63.7 million** |
| Cost of the loan (interest plus repaying the amount borrowed) | $48.0 million |
| **Profit after paying for the loan (NPV)** | **$15.7 million** |

In this example, the investment pays off, with about $15.7 million to spare.

## How to use it

1. **Download** the file `TIF_FINANCIAL_TEMPLATE.xlsm` from this page and open it in **Microsoft Excel on a computer**.
2. **Click "Enable Macros"** (or "Enable Content") when Excel asks. This is needed for the Refresh button to work. If Excel blocks the file, right-click it, choose **Properties**, tick **Unblock** and click **OK**, then open it again.
3. Go to the **Dashboard** sheet and change the **orange cells** to match your situation.
4. Click the **REFRESH** button. The results and chart update.
5. Look at the **NPV**. Above zero is good, below zero is not.

> **Using Excel in a web browser?** The Refresh button does not work there. Instead, change the orange cells, click anywhere inside the small results table, then choose **Data → Refresh All**.

## What do the orange cells mean?

| Setting | Plain-English meaning | Sample value |
|---|---|---|
| Tax Rate | How much property tax is charged each year, as a percentage of the property's value | 2.23% |
| Discount Rate | How much less future money is worth compared with money today (the higher it is, the less future money counts) | 8% |
| Number of Years | How many years into the future you want to look | 20 |
| BAU Assessed Value Growth Rate | How fast property values rise each year if the city does nothing | 2.5% |
| TIF Assessed Value Growth Rate | How fast property values are expected to rise each year if the city invests | 5% |
| Coupon Rate | The yearly interest rate on the loan (bond) | 5% |
| Bond Face Value | The amount of money borrowed | $68,000,000 |
| Initial Assessed Value | What all the properties in the neighborhood are worth right now | $500,000,000 |
| Neighbourhood | The name of the area being studied | Lakefront |

## What is inside the Excel file?

| Sheet | What it is for |
|---|---|
| **Intro** | Instructions and a glossary explaining every term |
| **Dashboard** | Where you enter your numbers and see the results and chart |
| **Calculations** | The year-by-year maths behind the scenes (please don't edit) |

## Things to keep in mind

- **The answer depends on a guess.** The biggest factor is how much faster property values are expected to grow with the investment. If that guess is too optimistic, the result will be too.
- **The loan is assumed to last as long as the time period you choose** (20 years in the example).
- **Tax collected after the chosen period is also counted.** The tool assumes it continues at the same level forever, and this makes up a large part of the totals.
- **Some real-world costs are left out,** such as inflation, people who don't pay their taxes, changes to the tax rate over time, and the fees for issuing the bond.

## What you need

Microsoft Excel on a Windows or Mac computer, with macros allowed.
