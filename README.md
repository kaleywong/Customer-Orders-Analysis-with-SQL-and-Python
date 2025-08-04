# Customer Orders Analysis with SQL and Python

This project demonstrates how to analyze retail transaction data using SQL within a Jupyter Notebook environment. It includes creating a relational database schema, inserting sample data, running insightful SQL queries, and visualizing the results with Python.

---

## Project Overview

- Created four tables: `customers`, `products`, `orders`, and `order_items` to model a retail sales database.
- Inserted realistic sample data representing customers, their orders, and purchased products.
- Performed SQL queries to:
  - Calculate total spending per customer.
  - Rank customers by revenue using window functions.
  - Identify at-risk customers who have not ordered in the last 90 days.
- Visualized total customer spending using a bar chart with Matplotlib.

---

## Skills Demonstrated

- Writing SQL DDL statements to create relational tables with constraints.
- Inserting data and establishing relationships through foreign keys.
- Advanced SQL querying using joins, aggregations, Common Table Expressions (CTEs), and window functions.
- Combining SQL and Python in Jupyter Notebook to analyze and visualize data.
- Data storytelling by identifying top customers and at-risk segments for potential business actions.


---

## Tools Used

- SQLite (in-memory database via Python’s `sqlite3` module)
- Python (Pandas, Matplotlib)
- Jupyter Notebook

---

## Future Enhancements

- Expand dataset with more customers, products, and orders.
- Add customer segmentation and churn prediction.
- Integrate interactive visualizations with Plotly or Tableau.
- Connect to a full-fledged PostgreSQL or MySQL database for scalable analysis.



