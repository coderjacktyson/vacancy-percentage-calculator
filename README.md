# Calculate Vacancy Percentage

Vacancy percentage tells a landlord, property manager, housing authority, or facilities team how much of a building or portfolio is sitting empty at a given moment. Knowing that share matters because empty units still carry costs: insurance, taxes, maintenance, utilities for common areas, and debt service continue whether rent is coming in or not. This repository contains a small, dependency-free calculator built with plain HTML, CSS, and JavaScript. If you want a quick online version with the same method, try this [vacancy percentage calculator](https://percentagedecreasecalculator.com/vacancy-percentage-calculator/) and compare the result with the worked examples below.

## What is vacancy percentage?

Vacancy percentage is the proportion of rentable units that are unoccupied, expressed as a percent. A building with 200 apartments and 12 empty units is 6 percent vacant, which also means it is 94 percent occupied. The two figures are complements, and reporting both can prevent confusion in meetings where some people think in terms of occupancy and others think in terms of vacancy. The measure is a snapshot: it describes the position on the day you count, not how long each unit has been empty. For a fuller picture, managers also track average days vacant, turnover cost per unit, and rent lost during void periods. Still, the vacancy percentage is the headline number most owners ask for first, because it scales across properties of different sizes. A five-unit house and a five-hundred-unit complex can be compared fairly once both are expressed as percentages, and trends month to month become easy to chart.

## Formula

The formula is simple:

**Vacancy percentage = (vacant units / total units) x 100**

Count every unit that is available and unoccupied as vacant, and count every rentable unit in the property as the total. Divide the vacant count by the total, then multiply by 100 to convert the decimal into a percentage. If 12 of 200 units are vacant, the calculation is 12 / 200 = 0.06, and 0.06 x 100 = 6 percent. Some organizations define vacancy by rentable square feet instead of unit count, especially for offices and warehouses where units vary greatly in size. In that case the same formula applies with square feet in place of units: vacant square feet divided by total rentable square feet, multiplied by 100. Whichever basis you choose, state it clearly and use it consistently, because mixing unit-based and area-based figures in one report will distort comparisons between buildings and between reporting periods.

## Examples

Example one: a 200-unit apartment complex has 12 vacant units. Vacancy is 12 / 200 x 100 = 6 percent, so occupancy is 94 percent. Example two: a small landlord owns 8 rental houses and 1 is empty between tenants. Vacancy is 1 / 8 x 100 = 12.5 percent, a reminder that small portfolios show large percentage swings from a single move-out. Example three: an office building has 50,000 rentable square feet, of which 7,500 square feet are unlet. Vacancy by area is 7,500 / 50,000 x 100 = 15 percent. Example four: a student housing block with 400 beds has 20 beds unfilled at the start of term, giving 20 / 400 x 100 = 5 percent vacancy. In each case the arithmetic is identical; only the unit of counting changes. Rounding to one decimal place is usually enough for management reporting, while whole numbers are fine for a quick overview.

## How to use

Open `index.html` in any modern browser; no server, build step, or internet connection is required. Enter the number of vacant units in the first field and the total number of units in the second field, then press the calculate button. The result appears immediately below the form, rounded to two decimal places. Try the worked example first: enter 12 vacant units and 200 total units and confirm that the calculator returns 6 percent. Then replace those figures with your own counts. For an area-based calculation, enter vacant square feet and total rentable square feet instead; the math is unchanged. If the total is zero or the vacant count is larger than the total, the calculator asks you to check the inputs rather than showing a misleading number. Because the code is short and readable, you can also copy the calculation function into a spreadsheet workflow, a dashboard, or an internal reporting tool.

## Common mistakes

The most common mistake is counting units that are not actually rentable, such as a unit taken offline for major renovation, in the vacant total without noting the exclusion. A second mistake is using occupied units as the denominator instead of total units, which inflates the percentage. A third is confusing vacancy percentage with turnover rate: turnover counts how many tenants left during a period, while vacancy measures how many units are empty at a point in time. A building can have high turnover and low vacancy if units re-let quickly. Finally, avoid comparing percentages computed on different bases, for example unit count for one property and square footage for another, and avoid reporting a single day's figure as if it represented a whole quarter. Recording the count date alongside the percentage keeps the number honest and makes later audits much easier.

## FAQs

**What is a good vacancy percentage?** It depends on the market and property type. Many residential managers aim to stay below about 5 to 8 percent, while some commercial sectors tolerate higher figures during leasing cycles. Compare your result with local market reports rather than a universal target.

**How is occupancy percentage related?** Occupancy percentage equals 100 minus vacancy percentage. A 6 percent vacancy rate means 94 percent occupancy.

**Should I count a unit with a signed lease but no tenant yet?** Policies differ. Many managers count it as leased once the lease is signed, but note the convention you use so reports stay consistent.

**Can vacancy be zero?** Yes. If every unit is occupied, vacant units are zero and the formula returns 0 percent, although most operators budget for some vacancy over a full year.

## About this project

This project is a teaching example as much as a tool. The HTML provides labelled inputs, the CSS keeps the layout readable on phones and desktops, and the JavaScript validates the numbers before applying the formula. Fork it, adapt the labels for beds, desks, storage lockers, or parking spaces, and keep the same transparent arithmetic at its core.
