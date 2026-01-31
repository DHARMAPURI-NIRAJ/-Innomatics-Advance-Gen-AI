Food Delivery Data Integration & Analysis

📌 Project Overview
This project demonstrates real-world data integration and analysis by combining
transactional, user, and restaurant datasets provided in different formats.

📂 Datasets Used
 *orders.csv*– Transactional order data (CSV)
 *users.json*– User master data (JSON)
 *restaurants.sql*– Restaurant master data (SQL)

 🔧 Tools & Technologies
  Python
  Pandas
  SQLite
  Google Colab

The complete analysis notebook is available here:

👉 *innomatics_Gen_AI_.ipynb*.

🧩 Key Steps Performed as:
1. Loaded CSV, JSON, and SQL datasets
2. Executed SQL script to extract restaurant data
3. Performed LEFT JOINs using Pandas:
   `orders.user_id → users.user_id`
   `orders.restaurant_id → restaurants.restaurant_id`.
4. Created a final merged dataset
5. Performed revenue, user, city, cuisine, and membership analysis


📊 Final Output
 `final_food_delivery_dataset.csv`.

Thankyou
DHARMAPURI NIRAJ.

contact me here: https://niraj-portf.vercel.app/
