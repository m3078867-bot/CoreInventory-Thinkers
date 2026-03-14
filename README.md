# 📦 Stock Management System

A comprehensive web based inventory management system built with Django that helps businesses efficiently manage stock levels orders sales deliveries and analytics. The system provides a clean dashboard to track inventory monitor transactions and manage users in real time.

---

# 🚀 Features

## 🔐 Authentication System

Secure user authentication with unique credentials
Password recovery functionality
User activity tracking

## 📦 Inventory Management

Add and manage stock items
Dynamic category selection
Edit search and delete inventory items
Stock reordering functionality
Upload images for stock items

## 🔄 Stock Transactions

Issue stock to customers
Receive stock deliveries
Track stock movement history

## 📊 Analytics Dashboard

Real time charts for inventory orders and sales
Interactive analytics for business insights
Visual reports using charts

## 📋 Advanced Data Tables

Search inventory instantly
Sort and filter records
Pagination for large datasets
Export inventory data to CSV

## 📈 Stock History

Complete transaction history
Date range filtering
Export filtered history to CSV reports

## 🌐 Dynamic Forms

AJAX based dependent dropdowns
Example Country State City selection
Dynamic updates without page refresh

## 👥 Contact Management

Store supplier and customer contacts
Contact directory with image support

## 📱 Responsive UI

Mobile friendly responsive interface
Clean dashboard layout
Light and dark mode support

---

# 🛠 Technology Stack

Backend Django
Database MySQL
Frontend HTML CSS JavaScript Bootstrap
Charts Chart.js
Forms Django Crispy Forms
Authentication Django Registration

---

# ⚙️ Installation

## 1 Clone the repository

```bash
git clone https://github.com/USERNAME/stock-management-system.git
cd stock-management-system
```

## 2 Create a virtual environment

```bash
python -m venv venv
```

## 3 Activate the virtual environment

### Windows

```bash
venv\Scripts\activate
```

### Linux or Mac

```bash
source venv/bin/activate
```

## 4 Install dependencies

```bash
pip install -r requirements.txt
```

## 5 Apply database migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

## 6 Create an admin user

```bash
python manage.py createsuperuser
```

## 7 Run the development server

```bash
python manage.py runserver
```

## 8 Open the application

```
http://127.0.0.1:8000
```

---

# 🧑‍💻 Usage

1 Login with your credentials
2 Create product categories
3 Add inventory items
4 Track stock movements
5 Monitor analytics dashboard
6 Export reports as CSV

---

# 📁 Project Structure

```
stock-management-system
│
├── manage.py
│
├── stockmgtr
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── stock
│   ├── models.py
│   ├── views.py
│   ├── forms.py
│   ├── urls.py
│   ├── templates
│   └── static
│
├── templates
├── static
├── media
└── requirements.txt
```

---

# 📊 Future Improvements

REST API integration
Role based user permissions
Barcode scanner integration
Automated low stock alerts
Docker deployment

---

# 📄 License

This project is licensed under the MIT License.
