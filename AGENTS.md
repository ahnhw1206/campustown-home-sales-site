# Project instructions

Project: a data website built from the College-town home sales dataset.

Rules:
- Plain HTML, CSS and JavaScript is the default, and libraries loaded with a script tag are fine. A framework that needs a build step, such as React, Vue, Svelte, Astro or Next.js, is allowed if I ask for one. If we switch to one, update .github/workflows/pages.yml so it builds the site and publishes the build output, and update these rules to match. Don't add server-side code unless I ask for it.
- GitHub Pages publishes the site from the repository root. Use relative paths (data/file.csv, not /data/file.csv) and match the exact upper and lower case of file names.
- The data is in data/college_town_home_sales.csv. Read docs/data_description_sheet.md before writing any analysis code, and follow its warnings. Read zipcode, county_fips and parcel_number as text.
- The same data is also in data/ as Excel, SQLite, DuckDB and Parquet files. Never edit any of the five dataset files (data/college_town_home_sales.*). Save any file made from them under a new name, and put the script that makes it in scripts/.
- Never invent or estimate numbers. Compute every number on the site from the data.
- For graded questions, use these analysis rules unless the question explicitly says otherwise:
  - Include sales with `sale_price` from $10,000 to $5,000,000, inclusive. This is an analysis scope, not a claim that prices outside the range are necessarily wrong.
  - Questions 2 and 3 use all rows when they say so; for Question 3, compare the all-row result with the result using the inclusive price range.
  - A city is the combination of `city` and `state` (18 groups); a campus area is a value of `university` (11 groups).
  - Use the median unless a question asks for the mean. Derive year and month from `sale_date`.
  - Days on market is `contract_date` minus `list_date`, in days; include only rows with both dates, and never treat a blank date as zero.
  - Keep distinct sales even when street addresses repeat. `listing_id`, not the address, is the row key.
  - Report every city or campus area when the highest or lowest result is tied.
- Work in small steps. Before a large change, describe your plan and wait for my approval.
- After each change, tell me what you changed and how I can check it in my browser, on the live site or in the pull request. I don't install tools, run code or start a local server on my own computer, so don't ask me to.
- Never put passwords, API keys or other secrets in any file.
- .github/workflows/pages.yml publishes the repository's files to GitHub Pages, as they are, each time main is pushed. Only add a build step to it if we move to a framework that needs one.
