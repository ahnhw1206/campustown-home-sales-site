# Agent log

Add a dated entry each time you work with your AI coding agent, with the newest entry at the bottom. Each entry records what you asked the agent, what it produced, and what you checked or changed. Paste your key prompts in exactly as you typed them. Include at least one time the agent got something wrong, and how you caught it.

Copy this outline for each entry:

```markdown
## YYYY-MM-DD: What you worked on

- **Asked:** "Paste your prompt here."
- **Agent produced:** What it made or changed.
- **Checked or changed:** How you checked it, and what you fixed.
```

## 2026-12-08: Answering Q1 with city median prices

- **Asked:** Q1 is "Which city has the highest median sale price?". Place this question next to "Q1, then answer the question below it. Bold the City and the median price and include the sales number. then show the median sales price of every city in a bar graph and highlight the highest one.
- **Agent produced:** Added the Q1 prompt, a bolded data-driven answer with qualifying sales count, and a bar chart for all cities with the highest median highlighted.
- **Checked or changed:** Computed Q1 using the documented inclusive $10,000-$5,000,000 price range and city-plus-state grouping: Davis, CA, $889,000 across 941 sales; 18 cities and 35,371 qualifying sales total. Kept the existing overview table's separate $100,000 minimum rule unchanged.

## 2026-12-08: Explaining and charting the mean-median gap

- **Asked:** "For \"What causes it\", be more descriptive and detailed and bold the city name, prices, and percentages. Then below it, add a line graph titled \"Mean and median sales price by city, all rows\", where Median is an empty circle and Mean is a closed circle. Connect the dots with a line and add a Gap column on the very right with the corresponding percentages. Bold the city and the percentage with the highest gap and highlight it on the graph with an orange color."
- **Agent produced:** Expanded Q2's data-driven explanation, bolded its city, prices and percentage, and added a responsive all-row dumbbell chart with open median markers, filled mean markers, connecting lines, and a right-side gap column. The highest-gap city and chart marks are highlighted in orange.
- **Checked or changed:** Verified all 18 city groups use all 35,442 rows; confirmed Athens, GA has the highest gap (32.80%), a $370,000 median, a $491,377 mean and a recorded $81,510,000 sale. Checked the rendered page and chart in a browser.

## 2026-12-08: Comparing mean-price city ranks for Q3

- **Asked:** "Q3 is "Which cities change rank by mean sale price one the price rule is applied?". Rank the cities by mean sale price twice: once using all rows, and once using only sales with a sale_price from $10,000 to $5,000,000, inclusive. Answer the question below the question in 3 to 4 sentences and bold the city, rank, and how many positions it changed. then below the answer, graph it using slope chart and highlight the highest rank change with orange."
- **Agent produced:** Added a computed three-sentence Q3 answer and accessible slope chart comparing each city's all-row mean rank with its rank after the inclusive price rule; the largest movement is orange.
- **Checked or changed:** Computed all 18 city-and-state rankings from the CSV. Athens, GA moved from 9th to 11th (2 places), while Madison, WI moved from 10th to 9th and State College, PA from 11th to 10th (1 place each). Confirmed these are computed from raw sale prices for all rows and qualifying rows for the price-rule ranking; verified the three-sentence answer, 18 chart lines, orange highlight and error-free rendering in a browser.

## 2026-12-08: Comparing campus-area median prices for Q4

- **Asked:** `Q4 is "How did the median sale price change from 2024 to 2025 in each campus area?". For each campus area, what was the percent change in median sale price from 2024 to 2025? Which campus area had the largest increase, and which campus areas had a decrease? provide the answer to these questions below Q4 and make sure to bold the campus area, percentages, and sale prices. title the bar graph "Change in median sale price from 2024 to 2025, by campus area". Highlight the largest increase as green, decrease as red, and other increases as gray.`
- **Agent produced:** Added a per-campus answer with bold median prices and percent changes, plus a diverging bar chart with the largest increase in green, decreases in red, and other increases in gray.
- **Checked or changed:** Calculated medians from sale-date years 2024 and 2025, grouped by university, using the inclusive $10,000-$5,000,000 price rule. Verified all 11 campus areas have qualifying sales in both years; the University of Illinois Urbana-Champaign had the largest increase (7.55%), and the University of North Carolina at Chapel Hill (-4.63%) and University of California, Davis (-1.67%) decreased. Confirmed in a browser that all 11 answers render with bold campus names, prices and percentages; the chart applies the green, red and gray colors correctly, and the console has no errors.

## 2026-12-08: Documenting graded-question rules

- **Asked:** "Use these rules for all graded questions unless a question says otherwise."
- **Agent produced:** Added the analysis defaults and exceptions to `AGENTS.md` and the visible analysis methodology on the site. Kept the separate overview table's $100,000 cutoff unchanged.
- **Checked or changed:** Confirmed the documented rules distinguish Q2 and Q3's all-row calculations, define city and campus-area groups, specify date handling, preserve repeated-address sales, and require reporting ties.

## 2026-12-14: Adding a bedroom selector and box chart for Q7

- **Asked:** "Q7 is "For a chosen number of bedrooms, which city has the lowest median sale price?". the answer should answer this question: For a selected number of bedrooms (exactly that number), which city has the lowest median sale price? Show every city's median sale price and number of sales for that bedroom count. make it so that the user can select from different bedroom numbers (drop down selection options), and the answer changes accordingly. and make the chart a box chart that also changes based on the bedroom number the user chooses."
- **Agent produced:** Added an exact-bedroom dropdown, a data-driven lowest-median answer with ties supported, a table of qualifying city medians and sales counts, and a responsive box-and-whisker chart that updates with the selection.
- **Checked or changed:** Recomputed and compared every displayed city, median, sales count, answer, and chart box against the CSV for all 19 available bedroom counts. Verified the answer and chart update on selection, checked the compact chart layout, and confirmed the browser console has no errors.

## 2026-12-14: Changing the Q7 chart to bars

- **Asked:** "use a bar chart instead of a box plot. the table isnt necessary. and title the bar chart "Median sale price of (selected bedroom number) - bedroom homes by city. and subtitle it "Homes with exactly (selected bedroom number) bedrooms, sold from $10,000 to $5,000,000. Lowest median is highlighted""
- **Agent produced:** Removed the Q7 table and box plot, replacing them with a responsive horizontal bar chart. The title and subtitle update for the selected bedroom count, the lowest median is highlighted, and each city's median and sales count remain visible in the chart.
- **Checked or changed:** Compared the chart title, subtitle, all city bars, median prices, sales counts, and lowest-city highlight against the CSV for all 19 available bedroom counts. Verified the compact chart layout and confirmed the previous table and box plot are gone.
