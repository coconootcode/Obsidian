---
creationdate: 2026-12-05 09:28
modificationdate: 2026-12-05 09:28
type: school
course: Finance and Accounting
---

# Project Valuation and Capital Budgeting Process
---

> Financial management is evaluating historical financial data and future economic trends to make sound investment decisions
> > Managing a firms money to achieve its desired financial objectives


# Excel Formulas for Time Value of Money

- Future Value, FV: Using the FV function
- Present Value, PV: Using the PV function
- Interest Rate, i: Using the RATE function
- Number of Periods, N: Using the NPER function
- Annuity, A: Using the PMT function

# Formulas

## Single Payment Cash Flows

- Compound Amount: $$ FV = PV(1+i)^N $$
- Present Value: $$ PV = FV/(1+i)^N $$

---
## Uniform Series Cash Flows 

- Compound Amount:
  $$ \\
  FV = A\left[ \frac{(1+i)^N - 1}{i} \right]
  $$

- Sinking Fund:
    $$ \\
  A = FV\left[ \frac{i}{(1+i)^N - 1} \right]
  $$

---

## Uniform Series Present Value Factor

> This is essentially just combining the formulas for PV, and FV. 
> We use this to determine present value by 'discounting' each cash flow back to time = 0


![[CleanShot 2026-12-05 at 10.00.49 1.png]]


  $$ \\
 PV = A\underbrace{\left[ \frac{(1+i)^N - 1}{i(1+i)^N} \right]}_{\text{uniform series,\\ present value factor}}
  $$


---

## Uniform Series Capital Recovery Factor

> Capital Recovery: What profits are necessary to 'recover' the cost of our capital expenditure?
> Aka how much to do we need to make to break even?


![[CleanShot 2026-12-05 at 11.11.05 1.png]]


  $$ \\
 A = PV\underbrace{\left[ \frac{i(1+i)^N}{(1+i)^N - 1} \right]}_{\text{uniform series,\\ capital recovery factor}}
  $$

### Perpetuities and Capitalized Costs

Some annuities can go on forever, in this case, $\text{   N} \rightarrow \infty$

In essence these annuities go on forever, 'in perpetuity', and are called Perpetuities. 

> A **Perpetuity** is a series of annuity payments that goes on forever, never impacting principle
 
>[!note] Example
>$100 (P) in savings account at 8% interest (i), or $8 per year (Pi)
>EOY1: $100 + $8 = $108        You withdraw $8, leaving the remaining $100
>EOY2: $100 + $8 = $108        You withdraw $8, leaving the remaining $100
>....
>EOY100: $100 + $8 = $108        You withdraw $8, leaving the remaining $100


In the above case, the **Perpetuity = $8**
Principle always remains the same at $100

From the other direction, we can look at it as a capitalized cost. 
> How much money needs to be set aside now, to yield perpetuity annuity payments well into the future for some long term *N* without impacting the principle

>[!note] Example
>$100 (P) in savings account at 8% interest (i), or $8 per year (Pi)
>EOY1: $100 + $8 = $108        You withdraw $8, leaving the remaining $100
>EOY2: $100 + $8 = $108        You withdraw $8, leaving the remaining $100
>....
>EOY100: $100 + $8 = $108        You withdraw $8, leaving the remaining $100

In this case above, the **Capitalized Cost = $100**


We can look at the formula for the uniform series present value, and see what happens as N approaches $\infty$

  $$ \\
 PV = A{\left[ \frac{(1+i)^N - 1}{i(1+i)^N} \right]}\text{   When N} \rightarrow \infty
  $$

In this case, the whole term in brackets simplifies to 
$$ \\
= \frac{1}{i}
$$

Therefore, 
$$ \\
PV = \frac{A}{i}
$$

---
$$ A = PV * i $$

> Where PV is called the 'Capitalized Cost' necessary to generate an infinite series of Payments, A (the perpetuity)

## Summary

![[CleanShot 2026-12-05 at 11.38.54.png]]

>[!warning] Caution!
>This has all been assuming annualized interest, not monthly etc


## Different Compounding Rates

> Effective Annual Interest Rate (EAR): The "actual" annual interest rate that accounts for multiple compounding events

In the example of 12% interest:

- Nominal Rate = 12.00% (This is the actual annual rate when compounding annually)
- Effective Rate = 12.55% (This is the actual annual rate when compounding quarterly)
- Effective Rate = 12.68% (This is the actual annual rate when compounding monthly)

> Nominal Interest Rate: interest rate expressed on an annual basis (APR)
> Effective Interest Rate: the actual interest rate expressed on an annual basis



We can use the relationship between the **nominal interest rate (also known as the APR)** and the **effective interest rate (the EAR)**

$$ i_{EAR} = (1+\frac{i}{M})^M - 1$$

Where: 
	$i_{EAR}$ = the effective annual interest rate (sometimes referred to as $i_e$
	i = the nominal interest rate (the APR)
	M = the number of compounding periods per year

## How does multiple compounding impact our TVM equations? 

![[CleanShot 2026-12-05 at 15.03.37.png]]

For example, if you invest $1000 into an account with an APR of 10%, compounded quarterly, what would the future value be in 2 years? 

$$ FV = \$1000(1+\frac{0.10}{4})^{4*2} $$
$$\\ FV = \$1000(1+0.025)^{8} $$
$$\\ FV = \$1000(1.2184) $$
$$\\ FV = \$1218.40 $$

Simply, just ensure you know: 
1. Interest rate per compounding period ($\frac{1}{M}$)
	   > This is Nominal Rate / # compounding periods per year
	   
2. Determine total number of compounding periods ($M*N$)
> This is the number of compounding periods per year * the number of years 

3. Substitute values into the equations


### Notes
In excel, `RATE` is the interest rate **per compounding period**, and `NPER` is the **total number of compounding periods**

> The greater number of compounding periods, the greater the **EAR** will be


## Discounted Cash Flow 

![[CleanShot 2026-12-09 at 09.35.17@2x.png]]

Projects must clear a minimum rate of return, otherwise known as a discount rate, to be viable. 

![[CleanShot 2026-12-09 at 09.35.47@2x.png]]


## Is the project financially viable? 
> Are the cash inflows  > cash outflows when the TVM is considered? 
> If benefits > cost then the project is financially worthwhile

![[CleanShot 2026-12-10 at 08.50.22@2x.png]]

![[CleanShot 2026-12-10 at 08.50.53@2x.png]]

![[CleanShot 2026-12-10 at 08.51.06@2x.png]]

![[CleanShot 2026-12-10 at 08.51.19@2x.png]]

When evaluating whether a project is viable or not, companies will have their own 'hurdle rate' - This is just the rate of discounting future values when looking at NPV - Or, opportunity cost, risk cost, etc. 

To look at inflow vs outflow, we take the NPV, which is looking at a sum of all the future returns on a project at the discounted rate, and then compare it to the present value of the cash outflows. 

If there are cash outflows every year as well as inflows, to calculate the NPV we simply take the difference of the two. IE Year 2 has $5000 inflow, $1000 outflow, the value to discount for NPV would be $4000. 

### Practical Example:

![[CleanShot 2026-12-10 at 08.55.48@2x.png]]

Step 1 is to determine the net benefits, by combining the annual revenue and annual maintenance costs. 
We can see with this, we have:
$$ \$38,000 - \$15,000 = \$23,000 $$

#### Cashflow Diagram
This leaves us with the following CFD:

$$
\\
\begin{array}{c|ccccc}
\text{Inflows} & & +\$23,000 & +\$23,000 & +\$23,000 & +\$23,000 & +\$23,000 \\
& & \uparrow & \uparrow & \uparrow & \uparrow & \uparrow \\
\hline
\textbf{Period (t)} & \mathbf{0} & \mathbf{1} & \mathbf{2} & \mathbf{3} & \mathbf{4} & \mathbf{5}\\
\hline
& \downarrow & & & & & \\
\text{Outflows} & -\$52,000 & & & & &\\
\end{array}
\\
\\
$$

Now, we must calculate the $PV_{inflows}$  

For this, we use our expression:
$$\\
PV_\text{inflows} = A\left[\frac{(1+i)^N-1}{i(1+i)^N} \right ]
$$

Subbing in values:

$$\\
PV_\text{inflows} = \$23,000\underbrace{\left[\frac{(1+0.12)^5-1}{0.12(1+0.12)^5} \right ]}_{\text{\\ 0.12 represents 12\% \\ hurdle rate}} = \$82,915
\\
$$

Now we take the present value of the outflows, which is just the initial investment since we already accounted for the operational expense outflows in our PV inflow expressions.

$$\\
PV_\text{investment} = \$52,000
$$

Therefore, we can see the `NPV` will be: 

$$\\
\textbf{NPV} = \$82,915 - \$52,000 = \$30,915 \\
$$

Since the `NPV` is greater than 0, this project is economically viable.

#### Additional Scenario

Imagine there was a scenario where the equipment could be sold at the end of the 5 years, for 20% of its original value. This could either be as resale, or as salvage value. 
In order to calculate this, we would have to then add an additional calculation to match our CFD  


![[CleanShot 2026-12-10 at 09.51.42.png]]

We would use the single payment value expression to do so. 

$$\\
\text{FV}\left[\frac{1}{(1+i)^N} \right ]
$$

Putting it all together:

$$\\
PV_\text{inflows} = \$23,000 \left[\frac{(1+0.12)^5-1}{0.12(1+0.12)^5} \right ]
+ \$10,400\left[\frac{1}{(1+0.12)^5} \right ]
$$

$$\\
PV_\text{inflows} = \$82,915 + \$5,901
\\
\\
= \$88,816
$$

> That $10,400 inflow at year 5 for the scrap value actually only ends up adding $5,901 when it is discounted.

$$\\
PV_\text{investment} = \$52,000
$$

$$\\
\therefore \text{ our new } \textbf{NPV} = \$36,816
\\
$$ 

### Non uniform cash flows

![[CleanShot 2026-12-10 at 10.00.03.png]]

One option is to treat each cashflow as discrete, using a single cash inflow at a time with each A as a FV. This can be a lot of work, and prone to error as well. 

Option 2 is to use the NPV function in Excel and let it do the work for us! 

![[CleanShot 2026-12-10 at 10.06.11.png]]

---
![[CleanShot 2026-12-10 at 10.09.04.png]]
>[!caution] Note
>Key note is to make sure that the NPV includes t=0, as excel does not do this 
>
>	Use $NPV = PV_\text{inflows} - P_0$
---
![[CleanShot 2026-12-10 at 10.11.51.png]]
>[!caution] Note
>Key note is to make sure the signs are kept straight
---

### Main takeaways

- NPV is a widely used metric to determine if a project is financially worthwhile - do the benefits outweigh the cost on a discounted cash flow basis
  

- The NPV can be easily determined analytically if the future cash flows are the same
  
  - In reality, future cashflows will vary, making the spreadsheet the best choice
    
- Excels NPV function determines present value of all future cash flows <u>**starting at the end of year 1**</u>, whatever their value and whether they are positive or negative

- Excels NPV function **is <u>NOT</u> Net Present Value**. We need to subtract the initial investment to obtain the correct value for Net Present Value 
--- 
## Payback Period Analysis 
> Abbreviated to PBP
---
### Simple Payback Period
> Determined when cumulative cash flow = 0 

This is generally the preferred method as it is easy, does not take into account any discount for the PV. 

![[CleanShot 2026-12-10 at 11.55.49.png]]

---
### Discounted Payback Period
> Determined when the cumulative *discounted* cash flows = 0


More in depth, uses discount rate to calculate cumulative cash flow.

![[CleanShot 2026-12-10 at 11.56.50.png]]

---

>!note] Note
>Remember that the simple payback period is much more commonly used in business and should be default presented, but know the discounted period also. 
>**Time to hit Payback Period** is the most important when evaluating.


## Internal Rate of Return `IRR`
> Formally defined as the rate of return that makes the present value of future cash inflows (benefits) equal to the present value of the cash outflows (investments or costs)

In other words:

$$\\
\text{When }i = \text{IRR}\\
\\
\text{PV}_\text{Inflows} = \text{PV}_\text{Outflows}\\
\\
\therefore\\
\\
\text{NPV} = 0
\\
$$
---

**The IRR is just the <u> actual</u>  rate of return for a project **

Therefore, the project is financially viable when:

**The** ``IRR`` **>** ``Discount Rate``

Actual rate of return needs to be greater than the companys minimum rate of return.

A point that may be confusing is the NPV = 0 

![[CleanShot 2026-12-10 at 12.13.50.png]]

Essentially we are looking to understand what must the rate of return be in order for our NPV to be 0.

![[CleanShot 2026-12-10 at 12.15.59.png]]

---
### Some examples

![[CleanShot 2026-12-10 at 12.18.26.png]]

![[CleanShot 2026-12-10 at 12.19.33.png]]

To avoid doing this iteratively, we can simply use the IRR function in excel 

---
#### IRR In Excel

> Returns an internal rate of return for any series of cash flows, provided they occur at regular intervals, such as monthly or annually

**Format**: `IRR(values,guess)`

values: All the cash flows including initial investment at t=0

*guess: A number you guess is close to the IRR. Excel then iterates and this helps it quickly home in on the answer. This can be left blank , should never really need it*

>[!note] t=0
>Unlike the NPV function in excel which starts in Y1, IRR captures **ALL** the values, including the initial investment

![[CleanShot 2026-12-10 at 12.26.37.png]]

---

![[CleanShot 2026-12-10 at 12.28.17.png]]

---

### Main Takeaways

- The internal rate of return, IRR, is the actual rate of return.
- The IRR is defined as the rate of return that makes:
  
  $$\\
\text{PV}_\text{Inflows} = \text{PV}_\text{Outflows}\\
\\
\therefore\\
\\
\text{NPV} = 0
\\
$$

- While challenging to find analytically, very easy with excel IRR function 
- Project is financially worthwhile if the IRR is greater than the discount rate.
	- In other words, actual rate of return is higher than the minimum rate of return

>[!note]
>The combined metrics of the **Net Present Value**, **Payback Period,** and **Internal Rate of Return** provide a comprehensive view of a proposed projects financial impact


## Project Selection Techniques 
### Capital Budgeting Process 
> AOP

When there are multiple projects and limited capital, how are projects selected? 

#### Terminology

- **Mutually Exclusive Projects**
	- Only 1 project can be selected from several options. By selecting one project, you are deciding to not select the other projects. 

- **Independent Projects** 
	- Several projects can be selected, limited only by how much money is available to invest. Selecting one project has no bearing on the decision to select other projects.


Every year companies consider numerous possible investment alternatives
Generally, companies wont have infinite budgets, so they must select the best alternatives from many proposed projects ("Capital Rationing")

Projects are often selected based on the highest returns:
- highest NPV
- highest IRR
- shortest payback period
---
### Evaluation of Independent Projects 

![[CleanShot 2026-12-10 at 12.58.02.png]]

Step 1 and 2 are generally done before formal review by executive office

Example Steps:

**Step 1**

![[CleanShot 2026-12-10 at 13.00.25.png]]

---
**Step 2**

![[CleanShot 2026-12-10 at 13.01.26.png]]

---
**Step 3**

![[CleanShot 2026-12-10 at 13.02.43.png]]

---

The executive office has broad authority to modify decisions
- Highly unlikely that cumulative project investments == capital budget
- Some leftover amount may not be enough to fund the next project on the list, but company still wants to use the entire budget.

In these cases, often 3 options that may be pursued: 
1. Fund a smaller project on the list
2. Fund the next project on the list, but do so by reducing the budgets of all the selected projects so capital budget isnt overspent
3. *Increase* capital budget to select that next project on the list

--- 
**Project selection using IRR**

![[CleanShot 2026-12-10 at 13.07.04.png]]

>[!caution]+ Warning
>Sometimes using the IRR method can actually cause the wrong projects to be selected
> ![[CleanShot 2026-12-10 at 13.20.42.png]]
> Here we see that Project Y actually generates more value, despite lower IRR.
> 
> ![[CleanShot 2026-12-10 at 13.22.38 1.png]]
> 
> ![[CleanShot 2026-12-10 at 13.23.26.png]]
> 
> The danger lies here:
> 
> ![[CleanShot 2026-12-10 at 13.24.16.png]]

---
### Recap

- Annual Capital Budgeting Process evaluates all projects the same way, all based on one or more financial metrics
- Projects are rank ordered according to a key metric (often the NPV)
- Projects are funded if above the cutoff line
- Occasionally the executive office may fund a not-so-good project because:
	- It is strategically important for reasons other than financial (IE Intellectual Property)
	- The CEO has a pet project
	- Etc

---

### Evaluation of Mutually Exclusive Projects
> Higher NPV is generally the way to go for selection
> Selecting based on IRR is usually right, but may not be consistent with NPV
>Sometimes using the IRR method can actually cause the wrong projects to be selected
> ![[CleanShot 2026-12-10 at 13.20.42.png]]
> Here we see that Project Y actually generates more value, despite lower IRR.
> 
> ![[CleanShot 2026-12-10 at 13.22.38 1.png]]
> 
> ![[CleanShot 2026-12-10 at 13.23.26.png]]
> 
> The danger lies here:
> 
> ![[CleanShot 2026-12-10 at 13.24.16.png]]

To resolve this issue, we use something called the `Modified Rate of Return (MIRR)`

This forces the 'reinvestment' to be at the discount rate (or any other rate specified), providing a more accurate assessment of a projects actual rate of return 

![[CleanShot 2026-12-10 at 13.27.20.png]]
>*Finance rate may be used as a loan rate if the company took out a loan to fund the project*
>Most of the time finance rate and reinvest rate are both just the discount rate 

By forcing the finance and the reinvestment rate to be the discount rate, we effectively say that the company takes the profits from this project and uses them to fund other projects that achieve at least the MIRR

![[CleanShot 2026-12-10 at 13.32.06.png]]

**If the MIRR > Discount Rate, it is a good project**

However, the IRR is still the most commonly accepted metric.

Select projects based on the NPV.

---

## WACC
>Weighted Average Cost of Capital

### Discount Rate and the Cost of Capital

##### Considering how discount rates are set. 
- Suppose company has a $4M bank loan at 8% interest. 
- Minimum return would therefore have to be at least (realistically higher than) the rate of the loan.

##### Consider combination of loans from the bank, and bond issue:
$10M total
- Bank loans = $4M at 8%
- Bonds = $6M at 6%
Therefore, the cost of capital for this project is the weighted average interest rate on the $10M in debt.

$$
\\
\\ \text{Cost of Capital} = \left ( \frac{\$4M}{\$10M} \right ) 8\% + \left ( \frac{\$6M}{\$10M} \right ) 6\%  = 6.8\%\\
$$

##### Consider company with no debt, investing in project with profits from previous yr:
> Called retained earnings
> In other words, using its own equity to fund the project

In this case, the Cost of Capital is actually tied to the investors expected rate of return on the stock. 

###### Investors Expectation for Rate of Return on their stock is: 

$$
\\
\text{i}_{\text{expected}} = r_{RF} + \beta(r_M - r_{RF})
$$

Where:
$$
\\
\text{i}_{\text{expected}} = \text{investors expected rate of return}\\
\\r_{RF} = \text{the Risk-Free rate of return \\(i.e, short-term government bond)}\\
\\r_M = \text{the average return for the entire stock market\\ (often tied to S\&P500)}\\
\\ \beta = \text{the risk associated with the company relative to\\ the overall stock market}
$$

### Summary:

- Company must meet investor expectations (expected rate of return) 
- Company is financed by debt (loans) and has interest payments it must make to the bank (banks loan rate)
- Company is also financed through sale of bonds (debt), and it has those interest payments to make to bondholders (at bond interest rate)

Company takes all these into account with the `WACC`, and determines the companies minimum required rate of return: The Discount Rate

![[CleanShot 2026-12-10 at 14.23.54.png]]

![[CleanShot 2026-12-10 at 14.24.03.png]]

![[CleanShot 2026-12-10 at 14.24.13.png]]

The WACC Formula

$$
\\
(\text{WACC}=\left(\frac{E}{V}\times R_{e}\right)+\left(\frac{D}{V}\times R_{d}\times (1-T_{c})\right)\\
$$

- **E:** Market value of the company’s equity (share price × total shares outstanding).
- **D:** Market value of the company’s debt.
- **V:** Total market value of the company’s financing (E + D).
- **$(R_{e})$:** Cost of equity (the investor's expected return, typically calculated via CAPM).
- **$(R_{d})$:** Pre-tax cost of debt.
- **$(T_{c})$:** Corporate tax rate.


## Incremental Cash Flow Analysis 
> Particularly valuable in cost reduction projects

Sometimes there will be projects that dont actually have positive benefit, but reduce overall cost. 
These are called *cost-only projects*

In these, the **NPV will always be less than zero** 
*IRR will therefore be undefined**

This does not mean the project is not valuable! 

1. Look at the current cost today, the *as-is case*: the cost today based on the current process, and project these into the future as though you 'do nothing' different. (Sometimes referred to as the *Base Case*)

2. Determine the *To-Be case*: the future costs based on the new project  
   
3. Compare the *To-Be* costs relative to the *As-Is* costs
> *Cash Flows (To Be) - Cash Flows (As-Is)*

4. Conduct discounted cash flow analysis on the *incremental cash flows* - This is why the title, incremental cash flow analysis

![[CleanShot 2026-12-10 at 14.37.19.png]]

>With cost reduction projects, the 'benefits' are the cost savings from doing the project. 
>An incremental cash flow analysis allows you to show the financial value of the proposed project in terms that anyone can understand, the NPV and IRR. 

### Cost-only with no benefit
> Sometimes projects are cost only with no actual defined financial benefit

Example being you need to purchase a new machine to comply with regulations 
	
	![[CleanShot 2026-12-10 at 14.40.01.png]]

From here, we have two ways to select the lowest cost alternative:

1. Calculate the NPV for each alternative and select the one with the largest NPV
   > Note: As a cost only project, the NPVs will all be negative; yet we still select the project with the highest NPV, representing the lowest cost alternative

	![[CleanShot 2026-12-10 at 14.41.48.png]]

2. Incremental Approach - Incremental Cash Flow Analysis - to identify lowest cost
> Formally, this looks like:
> 1. Rank order the projects by increasing capital investments, low to high
>> The 1st project becomes the "Base Case"
> 2. Determine the Incremental Cash Flows: (Next Alternative) - (Base Case)
> 3. Evaluate the NPV & IRR based on the Incremental Cash Flows
> 4. Now we decide
> 
> ![[CleanShot 2026-12-10 at 14.46.23.png]]

##### Examples:

**1. First**
![[CleanShot 2026-12-10 at 14.47.08.png]]

**2. Second**
![[CleanShot 2026-12-10 at 14.47.35.png]]

**3. Third** 
![[CleanShot 2026-12-10 at 14.48.11.png]]

**4. Repeat**
   ![[CleanShot 2026-12-10 at 14.49.37.png]]

---

**Main Takeaways:**
- Incremental cash flow method very useful when looking at cost only or no benefit projects
- Determine to be case and as-is / base case. Cost savings are now benefits. 
![[CleanShot 2026-12-10 at 14.52.03.png]]

## Depreciation & Amortization
---
### Definitions
> [!info] Depreciation
> Measure used to determine the value of a tangible asset over time / loss of value of tangible assets over time 
---

>[!info] Amortization
> Measure used to determine the value of an intangible asset over time / loss of value of intangible assets over time 

**What can be depreciated?**
- Assets used strictly for business
- Assets having a useful life of more than one year (otherwise considered 'expensed' the year purchased)
- Assets whose value decreases over time (due to wear, obsolescence, used up, etc)
- Equipment, vehicles, furniture, buildings, computers, etc
	- Not land, doesnt decrease in value over time 
	- Not inventory, which is generally sold in 1 yr

![[CleanShot 2026-12-12 at 07.20.45.png]]

![[CleanShot 2026-12-12 at 07.23.12.png]]

![[CleanShot 2026-12-12 at 07.24.00.png]]


### Value (US rules)
- IRS requires that the value of an asset be spread out over its useful life. 

A company will pay for the asset up front, but its value ('book value') is recorded over the life of the asset, in a way prescribed by the IRS 

Depreciation and amortization are 'non-cash' expenses, strictly used for accounting and tax purposes

The decreasing value of an asset is accounted for in the `balance sheet`
The amount it decreases by is accounted for on the `income statement`

### Expensing vs Capitalizing 

![[CleanShot 2026-12-12 at 07.36.43.png]]

![[CleanShot 2026-12-12 at 07.37.50.png]]

### Accumulated Depreciation and Balance Sheet
![[CleanShot 2026-12-12 at 07.38.53.png]]
> -  Land, Buildings, Equipment first recorded at historical costs (what was paid and when)
> - Accumulated Depreciation is total loss of value over time (notably, buildings and equipment
> - Therefore **Value Today = Original Cost - Total Decrease in Value over Time**
> - In accounting terms, **Book Value = Cost Basis - Accumulated Depreciation**
---
#### Example:
![[CleanShot 2026-12-12 at 07.44.21.png]]

> *N.B - Sometimes companies will just show the "Net Property, Plant and Equipment", representing the <u>Book Value</u> of all its fixed assets, taking Accumulated Depreciation into account*
> > *Net Property, Plant and Equipment = Cost Basis - Accumulated Depreciation*
#### Main Takeaways
- Depreciation is the process of determining the value of a physical asset over its useful life 
- Amortization is the same thing, for intangible assets. 
- "Depreciation Expense" is the <u>annual</u> loss in asset value and shows up in the income statement
- "Accumulated Depreciation" is the total loss in asset value at some period of time and shows up in the Balance Sheet
- Depreciation and amortization expenses are tax deductible - they reduce the amount of tax owed for the year, and that requires involvement from financial body such as IRS (US) or CRA (Canada)

> Depreciation has a significant impact on company cash flows, and therefore must be accounted for in project valuation analysis

- Depreciation is a "non-cash" expense, used only for accounting purposes to determine the assets book value and calculate taxes for the year
- Purchasing an asset results in a cash outflow at time of purchase, but value is spread over time
- "Depreciation Expense" is the total loss in asset value up to some point in time, and shows up in the Balance Sheet
- An assets book value is its Cost Basis minus the Accumulated Depreciation

> [!important] 
> **Depreciation is a "non-cash" expense, and impacts a project's cash flows. Therefore, it must always be accounted for in any project valuation analysis**

## Depreciation Methods: SL and DB
>SL: Straight Line
> DB: Declining Balance

The method used is largely determined by the tax body (IRS/CRA)
*The following will cover for the IRS. *

![[CleanShot 2026-12-12 at 09.22.18.png]]

### Straight Line (SL) Depreciation
> Reduces the assets book value uniformly over the recovery period
---

The Depreciation Expense is the same each year:
$$\\
\text{Depreciation Expense} = \frac{(\text{Cost Basis} - \text{Salvage Value})}{\text{Recovery Period}}\\
$$
The Asset Value (Book Value) decreases by the Depreciation Expense each year
$$
\\ \text{Book Value(End of Year)} = \text{Book Value (End of Previous Year)} - \text{Depreciation Expense}\\
$$
The initial Book Value is the Cost Basis

The ending Book Value is the Salvage Value, or $0 if there is no Salvage Value

---
>Eg:
>
> ![[CleanShot 2026-12-12 at 09.28.47.png]]

### Declining Balance (DB) Depreciation
> Reduces the assets book value by a constant rate (%) over the recovery period
---
The depreciation rate is determined in one of two ways: 
$$
\\
\text{Declining Balance (DB) Method: Rate} = \frac{150\%}{\text{(Recovery Period)}}
\\
$$
$$
\text{Double Declining Balance (DDB) Method: Rate} = \frac{2000\%}{\text{(Recovery Period)}}
\\
$$
**The Depreciation Expense is a fixed % of the previous years book value. **
$$
\\
\text{Depreciation Expense} = \frac{\text{Rate}}{\text{Previous Years Book Value}}
\\
$$
---

> Eg:
> ![[CleanShot 2026-12-12 at 10.08.24.png]]
> ![[CleanShot 2026-12-12 at 10.09.25.png]]

Some things to note: 
- Annual depreciation is higher in the early years. This aligns with reality as assets lose value more quickly early in the recovery period. 
	- Therefore, tax deduction is higher in the early years compared to the SL method.
- The depreciation is "accelerated" compared relative to the SL method. 
	- This results in a greater tax benefit for the company

#### Comparison
![[CleanShot 2026-12-12 at 10.12.34.png]]

Two caveats:  
1. Book value cannot go below the Salvage Value
2. DB Method never gets to a zero. If there is no Salvage Value, this is a problem, but can be fixed.

## Switching from DB to SL to fix the Book Value = $0 problem
> The Declining Balance approach can never get to a Book Value = $0.

If there is no Salvage Value, the ending Book Value remains greater than $0, and we do not get the full tax benefit of the depreciation.

Accountants can 'switch' from DB to SL to force the Book Value to be $0 at the end of the recovery period. 
**The DB-to-SL switch occurs when the depreciation expense from the SL method is larger than the depreciation expense from the DB method. **

>[!Warning]
>The SL Depreciation expense must now change to a yearly basis with the following:
>$\\ \text{SL Depreciation Expense} = \frac{\text{Book Value at End of Prev. Yr}}{\text{Years Remianing}}$

#### Eg:
![[CleanShot 2026-12-12 at 10.48.29.png]]
> Note the switch to DL in Yr 4 and 5. 

---

### "Bonus Depreciation"
> Expense the entire cost of the asset in the year that it was purchased.
> --- 
> US, based on 2018 tax laws

Expenses are tax deductible, so expensing entire cost is giving a huge deduction. Encouraged companies to spend more on large capital items, and thus boost economy. 

New phase-out period extending to 2032.

## Depreciation Method: MACRS
> Modified Accelerated Cost Recovery System
> US method, outcome of 1986 Tax Reform Act

>[!note]- MACRS (US) vs CCA (Canada)
>MACRS (U.S.) vs. CCA (Canada)
>
> |Feature|MACRS (U.S.)|Capital Cost Allowance / CCA (Canada)|
> |---|---|---|
> |**Tracking Unit**|Individual asset-by-asset basis|Pooled together by asset class (Undepreciated Capital Cost, or UCC)|
> |**Calculation Method**|200% or 150% declining balance (switching to straight-line), or straight-line for real estate|Declining balance at a fixed percentage rate for most classes (a few use straight-line)|
> |**Deduction Flexibility**|Mandatory; "allowed or allowable" reduces asset basis even if unclaimed|**Discretionary**; claim anywhere from $0 up to the annual maximum and carry the rest forward|
> |**First-Year Timing**|Half-year, mid-quarter, or mid-month conventions|Half-year rule (50% of net additions), unless overridden by accelerated incentives|
> |**Asset Disposal**|Gain or loss calculated per individual asset|Proceeds reduce the class pool; triggers recapture or terminal loss only under specific conditions|

**MACRS is a prescriptive but simplified method to calculate depreciation. **
- Asset classes are defined for all sorts of equipment and activities
- Recovery Periods are specified for each Asset Class, replacing somewhat more arbitrary estimates of "Useful Life" - Standarised how companies accounted for asset depreciation
- Salvage values are assumed $0 - Removed uncertainty
- Schedules created for each year of depreciation
- 1/2 year conventions adopted

Advantage: IRS States exactly how to depreciate any type of asset.

#### EG:
![[CleanShot 2026-12-12 at 11.23.39.png]]

### Calculating Depreciation Expense under MACRS
1. Determine Asset class (which determines the recovery period)
2. Determine Cost Basis (initial cost plus costs to get it operational)
3. Use IRS tables to determine depreciation rate for each year of the recovery period

>[!note]
>MACRS starts with the Declining Balance (DB, 150%) or Double Declining Balance (DDB, 200%) approach, then switches to the Straight-Line (SL) method to ensure the Book Value is $0 at the end of the Recovery Period

![[CleanShot 2026-12-12 at 11.37.27.png]]

#### 1/2 Year Convention
> The first year only gets 1/2 the normal depreciation, leading to one more year of depreciation.
> 
![[CleanShot 2026-12-12 at 11.38.46.png]]


#### Calculation Example

![[CleanShot 2026-12-12 at 11.48.44.png]]

## Comparison of Methods

![[CleanShot 2026-12-12 at 11.50.37.png]]

## Selling the assets 

**Gains** 

![[CleanShot 2026-12-12 at 11.51.07.png]]

**Loss**

![[CleanShot 2026-12-12 at 11.51.46.png]]


### Main Takeaways

![[CleanShot 2026-12-12 at 11.52.56.png]]


## Inflation
> General increase in price for goods and services from one year to the next - Usually due to some macroeconomic affects such as supply and demand, money supply, and interest rates set by BoC  / Federal Reserve.

Market is in equilibrium with spply and demand. 
Shift in supply or demand will cause equilibrium to be disrupted

![[CleanShot 2026-12-12 at 12.09.55.png]]

![[CleanShot 2026-12-12 at 12.11.31.png]]

**Inflation Rate mimics Compound Interest / FV**

### Formula

$$
\begin{flalign}
& FC = PC (1+f)^N && \\
\\
& \text{Where:} \\
\\
& \quad \text{FC = Future cost of a good or service} \\
& \quad \text{PC = Present cost of a good or service} \\
& \quad \text{f = Inflation Rate} \\
& \quad \text{N = Number of years}
\end{flalign}
$$

![[CleanShot 2026-12-12 at 12.24.19.png]]

### CPI (US)
> Number tied to the price of a basket of goods and services for USA


![[CleanShot 2026-12-12 at 12.25.09.png]]

![[CleanShot 2026-12-12 at 12.26.57.png]]

CPI calculated each month, as well as average for year, average for first half of the year, average for last half of the year. 

Inflation rate is determined by looking at the change in the yearly CPI values 

![[CleanShot 2026-12-12 at 12.28.45.png]]

## Accounting for Inflation in a Cash Flow Analysis
> Many cases involve prices going up for certain costs, including salaries
> Taken into account by increasing appropriate costs by the annual inflation rate for an appropriate period of time

![[CleanShot 2026-12-12 at 12.29.43.png]]

## Building the Financial Business Case

**The projects cash flows are given by the combination of:**
- After tax cash flows coming from the projects operations
- Cash flows associated with inventory (Net Working Capital)
- Cash flows due to capital spending (CAPEX)
> Initial investment necessary to bring about the financial benefits

Once we have these, we are ready for NPV, IRR, and Payback analyses

**What cash flows are needed for the business case proposal?**
- Only incremental cash flows
- Never sunk costs
- Never financing costs
- *Maybe* financial "side effects"

---

### Incremental Cash Flows
> Only consider impact of the one project on the company financials, not impact of all projects on all financials for the company. 

$$
\\ \textbf{Incremental Cash Flows} = \text{Cash flows from one / your project} - \text{Cash flows today}
\\
$$
Or In other terms:
$$
\\ \text{Incremental Cash Flows} = \text{"To-Be" Case} - \text{"As-Is" Case}
$$
> These can be used for process improvement also
> <u>Incremental cash flows are only the future cash flows that result from doing the project</u>

### Sunk Costs
> Costs company incurred in the past

IE: $2M in R&D to get technology right for a product. When looking at advancing to commercialization, that $2M is **not** considered for NPV & IRR. 

<u>What was spent in the past does not matter / has no bearing on future cash flows </u>

---

### Financing Costs
> Interest paid on loans and Corp bonds

These will already be accounted for in the discount amount for the NPV / hurdle rate.

How the company decides to finance the project is not included in the analysis, as it does not affect the projects value, but rather its return. 

---

### Financial Side Effects
#### Positive Side Effects
>  Positive Side Effects are defined as Synergies

<br>


Example:
> Proposal of a new software project complementing a physical product the company already sells
- Sales of the software product are likely to increase sales of the physical product

---
Increase in product sales is accounted for in the evaluation if the NPV is negative for the project, but implementing it creates such a boost in product sales that the combined NPV is positive.

Increase in product sales is **not** accounted for if the NPV is positive for the project by itself, but should certainly be *mentioned*  in the proposal


#### Negative Side Effects
> Negative Side Effect = Profit Erosion or Cannibalization

<br>

Example:
> Proposal of a new coffee shop 1 mile from existing location

- Sales at the existing location may decrease due to the new shop taking some customers (cannibalization)

--- 
When evaluating the project, should probably take these into accounts. May need to reduce profits / sales at the new location by the amount of lost profits at the existing location. 

#### Externalities 
> Not formally required for these to be part of analysis unfortunately.

![[CleanShot 2026-12-12 at 13.33.50.png]]

#### Pre Tax vs Post Tax for evaluation?
>Always done on an after tax basis.

## Net Working Capital

Company Balance sheet example: 
![[CleanShot 2026-12-13 at 10.31.12.png]]

#### Assets
> What the company owns

Within Assets, we have the "Current Assets" section. 
We can define this as:
** Current Assets: cash and those assets that can be converted to cash within one year**

#### Liabilities
> What the company owes

**Current liabilities: liabilities (debts) that must be paid within one year. **

#### Shareholder Equity
> Measure of the companys overall net worth

---

### Net Working Capital, NWC
> The amount of cash available after the company pays its bills for the year

$$
\\ \text{Net Working Capital (NWC)} = \underbrace{\text{Current Assets}}_{\text{Cash available or\\could be available}} - \underbrace{\text{Current Liabilities}}_{\text{Bills that need to be paid\\in the short-term}}
\\
$$

- When NWC is **positive**, company has cash available to keep bills paid
- When NWC is **negative**, company effectively has more bills than cash to pay them. 

---

#### Change in Net Working Capital

$$
\\ \Delta \text{ NWC} = \text{NWC (End of Year)} - \text{NWC (End of Previous Year)}
\\
$$

Companies invest in upgrades and equipment, known as **Fixed Assets**
They also invest in Current Assets, such as inventory to build product. 

>[!note]  
>$\Delta\text{ NWC}$:
> A good measure of the companys investments to keep the day to day operations going. 

#### Net Working Capital and Inventory

![[CleanShot 2026-12-13 at 10.50.36.png]]

---

### Determining Net Working Capital and Inventory

$$
\\ \text{Net Working Capital (NWC)} = \underbrace{\text{Current Assets}}_{\text{Cash available or\\could be available}} - \underbrace{\text{Current Liabilities}}_{\text{Bills that need to be paid\\in the short-term}}
\\
$$

![[CleanShot 2026-12-13 at 11.12.31.png]]

---

### Net Working Capital and Cash Flows 
> Inversion of Delta NWC

![[CleanShot 2026-12-13 at 11.14.11.png]]

![[CleanShot 2026-12-13 at 11.14.45.png]]


#### Main Takeaways

![[CleanShot 2026-12-13 at 11.15.13.png]]

## Simple Pro Forma
> Forecast Income Statement

### Simple Business Case Analysis

![[CleanShot 2026-12-13 at 11.20.31.png]]

![[CleanShot 2026-12-13 at 11.21.46.png]]

#### Step 1: Create the Pro Forma
Here we create a forecasted future income statement

![[CleanShot 2026-12-13 at 11.22.02.png]]

#### Step 2: Convert income statement into cash flows 

![[CleanShot 2026-12-13 at 11.36.44.png]]

![[CleanShot 2026-12-13 at 11.37.18.png]]

>We view the $30,000 as added back in because it is "not spent".

#### Step 3: Determine the annual change in the **OPERATING** Net Working Capital
> The example below is using OPERATING net working capital, which must first be defined. 

**Traditional Net Working Capital** is defined as follows:

$$
\\ \text{Net Working Capital (NWC)} = \underbrace{\text{Current Assets}}_{\text{Cash available or\\could be available}} - \underbrace{\text{Current Liabilities}}_{\text{Bills that need to be paid\\in the short-term}}
\\
$$

However, in the following example, the prof is using 
**OPERATING NET WORKING CAPITAL (Or, ONWC / Capital Budgeting)**
which is defined like so:

$$
\\ \text{Operating Net Working Capital (ONWC)} = \text{Operating Current Assets} - \text{Operating Current Liabilities}
\\
$$

![[CleanShot 2026-12-13 at 11.38.19.png]]

In Operating working capital, we typically exclude cash itself. 

||Before purchase|After purchase|
|---|---|---|
|Inventory|$0|$20,000|
|Operating current liabilities|$0|$0|
|**ONWC**|**$0**|**$20,000**|
|**Δ ONWC**||**+$20,000**|
|**Cash flow impact**||**−$20,000**|

##### Why the distinction matters

In capital budgeting, we are interested in how much cash is **committed to supporting the project's operations**.

- **Year 0:** $20,000 of cash becomes tied up in inventory.
    
- **Years 1–2:** $20,000 remains tied up in inventory, requiring no additional net investment.
    
- **Year 3:** Inventory is liquidated, releasing $20,000 back into cash (assuming full recovery).
    

Hence:

$\text{Cash Flow from NWC}=-\Delta NWC$

The example is therefore simply using a narrower definition of NWC

> Basically we are looking only at the PROJECT, not cash as a whole, so it doesnt account for the provenance of the cash, but just marks a cash flow. 
> This is the distinction of positive NWC = Negative cash flow, Negative Cash Flow = Positive NWC

#### Step 4. Determine Cash Flows associated with the CAPEX
> Cost of equipment and when it occurred

![[CleanShot 2026-12-14 at 10.51.48@2x.png]]

#### Step 5. Assemble the Projects Cash Flow Statement

![[CleanShot 2026-12-14 at 10.52.37@2x.png]]

#### Step 6. Perform the project valuation based on after tax cash flows

![[CleanShot 2026-12-14 at 10.54.11@2x.png]]

### Realistic Example

![[CleanShot 2026-12-14 at 11.02.45@2x.png]]

NWC Recovery = Recovering NWC by selling off inventory at the end of the project 

>[!note] Selling Salvage
> At the end of Depreciation Period for *IRS*, book value of equipment is $0. 
> If we plan on selling it, tax is paid on the difference between what you sold it for and the book value (called **Depreciation Recapture**)

![[CleanShot 2026-12-14 at 12.39.24@2x.png]]

![[CleanShot 2026-12-14 at 12.39.43@2x.png]]
![[CleanShot 2026-12-14 at 12.40.08@2x.png]]
![[CleanShot 2026-12-14 at 12.40.16@2x.png]]