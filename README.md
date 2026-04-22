# ☕ Izmir Coffee Strategy: Location Intelligence & Optimization

A comprehensive **Business Intelligence** and **Decision Support System** that determines the most profitable investment points for the coffee market in Izmir, Turkey, leveraging **Izmir Metropolitan Municipality's Open Data Portal**.

🔗 **[Live Interactive Map Demo](https://izmir-coffee-strategy.netlify.app)**

---

## 🚀 Project Overview
As a **Management Information Systems (MIS)** student, I developed this project to demonstrate how raw data can be transformed into strategic business decisions. By combining library location data (targeting student density) with competitor analysis, this model mathematically identifies 5 optimal branch locations.

## 🛠 Tech Stack
- **Optimization:** IBM ILOG CPLEX (Docplex)
- **Decision Making:** Analytic Hierarchy Process (AHP - Saaty Method)
- **Mapping & Visualization:** Folium, Leaflet.js, Branca
- **Data Science:** Pandas, NumPy, Geopy

---

## 📸 Project Gallery & Dashboards

| 🚀 Strategy Dashboard | 🌙 Night Mode Analysis |
| :---: | :---: |
| ![Dashboard](./info) | ![Dark Mode](./dark_mode) |
| **🛰 Satellite View & Popups** | **🏙 Full City Coverage** |
| ![Satellite](./satellite) 

---

## 🧪 Methodology & Workflow
1. **Data Sourcing:** Extracted library locations and capacities from Izmir's Open Data Portal to identify high-potential student hubs.
2. **Data Cleaning:** Implemented distance-based algorithms to filter out "dead zones" or areas overly dominated by major competitors.
3. **AHP Modeling:** Weighted critical criteria (Student Capacity, Accessibility, Rent Advantage, and Competition Score) to score each potential site.
4. **Mathematical Optimization:** Fed the processed dataset into the **IBM CPLEX** engine to solve the "Maximum Coverage" problem for 5 strategic branches.

## 👨‍💻 How to Run
1. Install requirements: `pip install docplex folium pandas numpy geopy`
2. Run the main script to generate the analysis.
3. Open `index.html` to explore the interactive results.

---
**Developed by Abdullah - 3rd Year MIS Student at Adnan Menderes University**
