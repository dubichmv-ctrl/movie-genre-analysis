## Movie Genre Analysis: Profit vs ROI

### Project Goal
To identify which film genres are the most effective for investment on a streaming platform — based on absolute profit and return on investment (ROI).

Tools
BigQuery (SQL), Google Sheets, Tableau Public

Data
Movie Dataset — 50 films after cleaning zero values, 17 genres.

Methodology

	•	Data cleaning: filtering out zero budgets and revenues
	•	Aggregation by genre: COUNT, AVG, HAVING
	•	Filter: genres with 10+ films and ROI above average (3.51)
	•	ROI calculation = Avg Revenue / Avg Budget
	•	What-if analysis: budget forecast to achieve target profit

### Key Findings

	•	Horror: highest ROI (5.15) with the smallest budget (~$15M) — most cost-efficient genre
	•	Adventure: highest absolute profit (~$226M) but lower efficiency
	•	4 genres passed both filters: Horror, Thriller, Sci-Fi, Adventure

### Limitations
Dataset is limited — conclusions are indicative and do not reflect the real market.

### Visualization
[Movie Genre Analysis on Tableau Public](https://public.tableau.com/app/profile/marina.dubich)


