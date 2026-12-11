# 📦 StockWise – AI-Based Smart Warehouse Inventory Management System

## 📌 Project Overview

**StockWise** is an AI-powered Smart Warehouse Inventory Management System designed to simplify and improve warehouse operations. It helps warehouse managers monitor stock levels, manage products, track inventory, and predict future stock requirements using Machine Learning.

The system aims to reduce manual work, avoid stock shortages and overstocking, and improve inventory management through intelligent predictions and real-time stock tracking.

## 🎯 Objectives

- Automate warehouse inventory management.
- Maintain accurate product and stock information.
- Monitor available stock levels.
- Predict future inventory requirements using Machine Learning.
- Reduce overstocking and stock shortages.
- Improve warehouse efficiency and decision-making.

## 🚨 Problem Statement

Traditional warehouse inventory management systems often depend on manual records and basic stock tracking. This can lead to inaccurate inventory information, stock shortages, overstocking, and difficulties in predicting future demand.

StockWise aims to overcome these challenges by providing a centralized inventory management platform with AI-based stock prediction capabilities.

## 💡 Proposed Solution

StockWise provides a centralized platform where warehouse administrators and inventory managers can manage products, monitor stock levels, track inventory movements, and analyze stock requirements.

Machine Learning helps predict future stock demand based on historical inventory data, supporting better inventory planning and decision-making.

## ✨ Key Features

- **Product Management:** Add, update, view, and manage product information.
- **Inventory Tracking:** Monitor available stock quantities.
- **Stock Management:** Maintain and update inventory records.
- **Stock Prediction:** Use Machine Learning to estimate future stock requirements.
- **Low Stock Monitoring:** Identify products that require restocking.
- **Inventory Reports:** View inventory-related information for better decision-making.
- **Centralized Management:** Maintain warehouse information in one system.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java | Backend application development |
| Spring Boot | Backend framework |
| REST API | Communication between frontend and backend |
| MySQL | Database management |
| HTML | Frontend structure |
| CSS | Frontend styling |
| Machine Learning | Stock demand prediction |
| Random Forest | Machine Learning prediction algorithm |

## 🏗️ System Architecture

The application follows a layered architecture:

1. **Frontend Layer:** HTML and CSS provide the user interface.
2. **Controller Layer:** Spring Boot REST controllers handle incoming requests.
3. **Service Layer:** Contains business logic and inventory operations.
4. **Repository Layer:** Handles database operations.
5. **Database Layer:** MySQL stores product and inventory information.
6. **Machine Learning Layer:** Analyzes historical inventory data and predicts future stock requirements.

## 🔄 How the System Works

1. The user accesses the StockWise application.
2. The user manages product and inventory details.
3. The backend processes requests using Spring Boot.
4. Product and inventory information is stored in MySQL.
5. Historical stock data is used for Machine Learning analysis.
6. The prediction model estimates future stock requirements.
7. The system displays inventory information and prediction results to help users make decisions.

## 👥 Target Users

- **Warehouse Administrators:** Manage warehouse information and oversee warehouse operations.
- **Warehouse Managers:** Monitor overall inventory and warehouse activities.
- **Inventory Managers:** Track product quantities and manage stock levels.
- **Stock Handling Employees:** Update stock information and maintain inventory records.

## 📂 Project Structure

```text
StockWise/
│
├── backend/
│   └── src/
│       └── main/
│           ├── java/
│           │   └── com/stockwise/
│           │       ├── controller/
│           │       ├── service/
│           │       ├── repository/
│           │       ├── entity/
│           │       └── StockWiseApplication.java
│           │
│           └── resources/
│               └── application.properties
│
├── frontend/
│   ├── index.html
│   ├── css/
│   └── js/
│
├── machine-learning/
│   └── model/
│
├── database/
│   └── schema.sql
│
└── README.md
```

*Note: This is a suggested folder structure. Update it according to your actual project implementation.*

## ⚙️ Installation and Setup

### Prerequisites

Install the following tools:

- Java JDK
- IntelliJ IDEA or Eclipse
- Spring Boot
- MySQL Server
- MySQL Workbench
- Maven
- Web Browser

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/StockWise.git
```

### Step 2: Open the Project

Open the cloned project in IntelliJ IDEA or your preferred IDE.

### Step 3: Configure MySQL

Create a database:

```sql
CREATE DATABASE stockwise;
```

Update the database configuration in `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/stockwise
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### Step 4: Run the Application

Run the main Spring Boot application class:

```text
StockWiseApplication.java
```

### Step 5: Access the Application

Open your browser and access the frontend application using its configured local URL.

## 🤖 Machine Learning Integration

StockWise uses Machine Learning to predict future stock requirements based on historical inventory data.

The Random Forest algorithm can analyze different inventory-related factors and help estimate future demand.

**Benefits:**
- Better stock planning.
- Reduced inventory shortages.
- Improved demand forecasting.
- Data-driven inventory decisions.

## 🌍 Real-World Applications

- Warehouses and distribution centers.
- E-commerce businesses.
- Retail stores.
- Manufacturing industries.
- Logistics and transportation companies.
- Supply chain management systems.

## 🚀 Future Enhancements

- Real-time inventory updates.
- Email and SMS notifications for low stock.
- Advanced demand forecasting.
- Barcode and QR code integration.
- Multiple warehouse management.
- Interactive inventory analytics dashboard.
- Cloud deployment.

## 👨‍💻 Project Team

**Project Name:** StockWise

**Project Type:** AI-Based Web Application

**Domain:** Logistics and Transportation

**Project Contributors:** 2 Members

## 📌 Conclusion

StockWise aims to make warehouse inventory management smarter, easier, and more efficient by combining Java-based web development, database management, and Machine Learning.

It helps organizations maintain better control over their inventory, reduce stock-related problems, and make informed decisions.

---

⭐ **If you find this project interesting, don't forget to star the repository!**
