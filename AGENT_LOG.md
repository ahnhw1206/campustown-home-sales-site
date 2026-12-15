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

## 2026-12-14: Adding interactive price ranges for Q8

- **Asked:** `Q8 is going to be "For a chosen price range, which city has the shortest median days on the market?". users should be able to enter any amount (for example with number inputs), not only a few preset ranges. Ranges and limits include their end values, so a maximum budget of $400,000 includes a $400,000 sale. so add a space where they can type in "Minimum price" and "Maximum price". and add a description saying "Both ends are included, so a maximum of $400,000 includes a $400,000 sale." the answer to the question should also update based on the inputs the user enters. add a dot chart and title it "Median days on the market by city" and the shortest median should be highlighted.`
- **Agent produced:** Added minimum and maximum price inputs with inclusive bounds, a computed shortest-median answer that updates as either input changes, and a responsive city dot chart highlighting every city tied for the shortest median.
- **Checked or changed:** Verified against the CSV that the default $10,000-$5,000,000 range has 28,028 eligible sales and five cities tied at 7 days. Confirmed an exact $400,000-$400,000 range includes matching sales in 16 cities and reports Iowa City, IA at 5 days across 10 sales. Tested empty, reversed and no-match ranges, checked the chart at 375px with no text outside its viewBox, and confirmed the browser console has no errors.

## 2026-12-14: Adding interactive monthly sales for Q9

- **Asked:** `Q9 is "For a chosen city and year, how many sales were recorded in each month?". add a "City" and "Year" area and allow the user to select the city and year based on the data. the answer to the question: for a selected city and year, how many sales were recorded in each month, January to December? Use all rows with a sale date. Identify the month with the most sales, should update based on the city and year the user chooses. add a column chart and title it "Sales recorded each month in (the city user selected), (the year user selected). subtitle it "All rows with a sale date, by month of sale. No price rule. Busiest month highlighted."`
- **Agent produced:** Added city and year selectors based on dated sales, a live answer with January-to-December counts and the busiest month, and a column chart that updates and highlights the busiest month.
- **Checked or changed:** Confirmed the CSV has 35,436 rows with a sale date across 18 cities. Independently checked Gainesville, FL in 2025 against all monthly counts (121, 114, 148, 200, 211, 223, 169, 145, 158, 146, 115, 168) and its busiest month, June. Tested the changing selectors and chart in a browser and confirmed no console errors.

## 2026-12-15: Explaining missing days-on-market dates

- **Asked:** "Pick one data-quality problem from the "Five things that will bite youLinks to an external site." section of the data description sheet (docs/data_description_sheet.mdLinks to an external site.). Explain how you handled the problem and how it changed your analysis results, if it did. Show the effect with numbers, for example a median, a mean, or a ranking before and after your rule, and include at least one chart or table.

  for this, use the first problem, which is "Days on market needs both dates, a blank is not zero, and the blanks are not random."

  this answer should be about 150 to 300 words"
- **Agent produced:** Added a CSV-computed explanation under Data Quality and a comparison table showing the median when both dates are present versus the deliberately incorrect zero-fill result. Included computed evidence that date missingness differs by listing status and city.
- **Checked or changed:** Confirmed the 184-word explanation and table render with 28,028 eligible sales at an 11-day median versus 35,371 zero-filled sales at a 6-day median; verified 7,343 qualifying records lack at least one date and the displayed missingness rates against the CSV. During review, caught and fixed an initial `daysOnMarket` variable shadowing bug before browser verification; checked the rendered page and confirmed no console errors.

## 2026-12-15: Filtering home features and sharing filter views

- **Asked:** "add a filter that filters by garage, basement, or fireplace. Treat blanks as unknown, not as "no": offer Any, Yes, No, and Unknown as choices. Also, make it so that the current filter settings are saved in the page address, so opening a copied link shows the same view."
- **Agent produced:** Added Any/Yes/No/Unknown selectors for garage, basement and fireplace, with blank data matching only Unknown. Filter settings are encoded in the page query string, restored on page load, and removed when reset to defaults.
- **Checked or changed:** Compared the displayed counts for all four choices on each feature against independent CSV counts; verified a copied URL restores the selected feature, city and price filters, changing a selector updates the URL, and Reset filters clears it.

## 2026-12-15: Adding sortable results and responsive methods

- **Asked:** "below the map, add a sortable table it should be a results table that sorts when a column header is clicked. then, add a data and methods section, this section should state the rules you used (the price rule, how days on market is computed, and how missing values are handled) and cites the dataset. This website also should be a responsive layout. The layout, charts, and controls adapt to desktop, tablet, and phone screens. On a phone, nothing should need sideways scrolling."
- **Agent produced:** Added a paginated, filter-aware sales table with clickable sort headers; documented the inclusive $10,000-$5,000,000 price scope, days-on-market rule, missing-value handling and dataset citation. Updated the city overview to use the documented inclusive price scope and adjusted charts, controls and tables for narrow screens.
- **Checked or changed:** Verified price and city sorting, pagination, city-filter updates, 20-row pages, and the 35,371 default matching-sales count in a browser. The first 320px layout check exposed horizontal overflow from the city summary table and Q10 campus selector; converted the summary table to compact mobile rows and constrained selectors. Rechecked 320px, 768px and 1280px widths with no page overflow, and confirmed JavaScript syntax, clean diff formatting and zero browser console errors.
