# [Odoo 18 Extension] Sale Price From Purchase - ERP Implementation for Biti's

[![Odoo](https://img.shields.io/badge/Odoo-18.0-714B67.svg)](https://www.odoo.com/)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![VLU](https://img.shields.io/badge/University-Van%20Lang-red)](https://www.vlu.edu.vn/)

## 📝 Project Overview
This project is part of the **Enterprise Resource Planning (ERP)** course at **Van Lang University**. Our team designed and developed a custom Odoo module tailored for **Biti's**, a leading footwear brand in Vietnam, to solve critical pricing and profit margin management issues[cite: 1].

*   **Target Company:** Biti's (Binh Tien Consumer Goods Manufacturing Co., Ltd)[cite: 1].
*   **Platform:** Odoo 18 Community Edition[cite: 1].
*   **Business Focus:** Sales, Inventory, Purchase, and Manufacturing[cite: 1].

## ⚠️ The Business Gap & Pain Points
Through business analysis, we identified that the default Odoo Sales module lacked control over **Profit Margins**:
1.  **Manual Pricing Errors:** Sales staff had to calculate prices manually (often via Excel), leading to inconsistent pricing across retail and wholesale channels[cite: 1].
2.  **Margin Leakage:** No automated mechanism to prevent selling below cost or failing to meet KPI margins for strategic lines like *Biti's Hunter*[cite: 1].
3.  **Lack of Centralized Control:** Pricing policies were difficult to enforce across diverse product categories[cite: 1].

## 💡 The Solution: "Sale Price From Purchase" Module
We developed a custom module that automates suggested selling prices based on **Markup Percentages**[cite: 1].

### Key Features:
*   **Global & Category-specific Markup:** Admin can set a default margin for the whole system or specific margins for different product categories[cite: 1].
*   **Automated Price Calculation:** When a product is selected in a Sales Order, the system automatically calculates the price using the formula:  
    `Suggested Price = Purchase Price * (1 + Markup %)`[cite: 1].
*   **Access Control:** Strict permissions ensuring only Sales Managers or Admins can modify margin configurations[cite: 1].
*   **Real-time Processing:** Uses Odoo's `onchange` mechanism for instant price updates[cite: 1].

## 🛠 Technical Stack & Architecture
*   **Backend:** Python (Odoo ORM, API decorators)[cite: 1].
*   **Frontend:** XML (Inheriting and extending Odoo standard views)[cite: 1].
*   **Process Modeling:** BPMN 2.0[cite: 1].

## 🚀 My Contributions (Phạm Thanh Phi)
As a key member of the team, my responsibilities included:
*   **Business Analysis:** Conducting the initial problem analysis and identifying the "Business Gap" in Odoo's default workflow[cite: 1].
*   **Process Operation Scenarios:** Designing operational scripts for the "Order-to-Cash" and Manufacturing workflows[cite: 1].
*   **Quality Assurance:** Editing and refining the final technical report[cite: 1].
*   **Media Production:** Editing project demonstration videos to showcase the module's functionality[cite: 1].

## 👥 Authors
*   **Hồ Quốc Biên:** Workflow design, BPMN, Odoo implementation[cite: 1].
*   **Phạm Thanh Phi:** Business Analysis, operational scenarios, video/report editing[cite: 1].
*   **Lê Đặng Phước Thọ:** Module architecture, Python coding, technical documentation[cite: 1].
*   **Võ Quốc Thành:** Price update workflow, Chapter 5 content[cite: 1].

---
*Completed in 2025 as a Final Project for the ERP Course at Van Lang University.*