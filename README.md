# ⚡ Electro Store – Second-Hand Electronics

A Streamlit + MySQL based web application that enables users to buy and sell second-hand electronic products.

This project demonstrates integration of frontend (Streamlit) and backend (MySQL database) in a DBMS-based web application.

---

## 🚀 Features

- Interactive Streamlit web interface
- Add and view second-hand electronic products
- MySQL database integration
- SQL-based data storage and retrieval
- Basic product management system

---

## 🧠 Tech Stack

- Python
- Streamlit
- MySQL
- SQL
- DBMS Concepts

---

## 📁 Project Structure

electronic.py → Main Streamlit application  
secondhandelectronic.sql → Database schema  
logo.jpeg → Project logo  

---

## ⚙️ Setup Instructions

### 1. Clone Repository

git clone https://github.com/Podamala-Pragna/secondhand-electronics-streamlit.git  
cd secondhand-electronics-streamlit  

### 2. Install Dependencies

pip install streamlit mysql-connector-python  

### 3. Setup MySQL Database

CREATE DATABASE secondhandelectronic;  
USE secondhandelectronic;  

mysql -u root -p secondhandelectronic < secondhandelectronic.sql  

### 4. Configure Database Credentials

Update credentials inside `electronic.py`:

host="localhost"  
user="root"  
password="your_password"  
database="secondhandelectronic"  

### 5. Run the Application

streamlit run electronic.py  

App will open at:  
http://localhost:8501  

---

## 🎯 Learning Outcomes

- Built a database-driven web application
- Connected Python backend with MySQL
- Designed relational database schema
- Implemented DBMS project workflow

