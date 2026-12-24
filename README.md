# Sales and market reports in Power BI

Two reports with the DAX behind them. The first finds which products really make a beverage company money. The second tests whether income predicts what a clothing chain's customers spend.

Both are Udacity Nanodegree projects from 2023, and both companies are fictional.

## 1. Beverage company: sales and profit

**Question:** Which products and customers really make the company money?

**Finding:** Scholar's brings in 16.1% of sales but only 0.3% of gross profit, so its price needs a review. Henan Hops brings in 7.5% of sales and 20.2% of gross profit.

![Share of sales and gross profit by product](images/beverage-company.png)

I combined twelve monthly sales files, a customer list, a price list and daily exchange rates into a star schema:

```mermaid
erDiagram
    CUSTOMERS ||--o{ SALES : "Customer ID"
    PRODUCT ||--o{ SALES : "Product ID"
    DATE ||--o{ SALES : "Sales Date"
    EXCHANGE_RATES ||--o{ SALES : "Sales Date"
```

Measures: [beverage-company/measures.dax](beverage-company/measures.dax)

## 2. Clothing chain: income and spending

**Question:** Do customers in richer states spend more, and are better-rated products returned less?

**Finding:** Yes to both. State income explains 78% of the variation in average spending between states (R² 0.78). Products with better ratings are returned less often (R² 0.69).

![Average income and average spending by state](images/clothing-chain.png)

The report matches 1,000 customers with US census income by state. I wrote the regression slope and intercept in DAX instead of reading them off a chart, then used the line to estimate income and suggest a product for each customer.

Measures and columns: [clothing-chain/measures.dax](clothing-chain/measures.dax)

**Limits:** The regression uses state averages, so it describes states better than individual people. The estimated income of a single customer is a rough guide only.

## About the files

The datasets and `.pbix` files aren't included, because the data belongs to the course. I redrew the charts above from the data models.
