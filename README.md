#  Smart Data Analytics System

##  Overview

The Smart Data Analytics System is a web-based application built using **Flask (Python)** that allows users to upload CSV datasets, process them, and visualize insights through an interactive dashboard.

This project demonstrates the use of advanced Python concepts along with modern web technologies to build a complete data processing and visualization system.

---

##  Features

*  User Authentication (Login & Signup)
*  Upload CSV Dataset
*  Input Validation using Regular Expressions
*  Data Processing using:

  * Multithreading
  * Multiprocessing
*  Interactive Dashboard:

  * KPI Cards (Rows, Columns, Sum)
  * Bar Chart
  * Line Chart
*  Download Processed Data (JSON)
*  Upload Multiple Datasets
*  Clean and Responsive UI

---

##  Technologies Used

###  Backend

* Python (Flask)
* Pandas
* NumPy

###  Frontend

* HTML
* CSS
* Chart.js

###  Other Concepts

* Regular Expressions (Regex)
* JSON Serialization
* Multithreading & Multiprocessing
* Object-Oriented Programming (OOP)

---

##  Project Structure

smart_data_system/

├── app.py
├── requirements.txt

├── templates/
│   ├── login.html
│   ├── signup.html
│   ├── index.html
│   └── dashboard.html

├── static/
│   ├── style.css
│   └── script.js

├── modules/
│   ├── processing.py
│   ├── validation.py
│   ├── threading_tasks.py
│   ├── multiprocessing_tasks.py
│   └── serialization.py

├── utils/
│   ├── decorators.py
│   ├── iterators.py
│   ├── generators.py
│   ├── mixins.py
│   └── abstract_processor.py

├── data/
│   ├── users.json
│   └── datasets.json

---

##  How to Run the Project

### 1️ Install Dependencies

pip install -r requirements.txt

### 2️ Run the Application

python app.py

### 3️ Open in Browser

http://127.0.0.1:5000/

---

##  Default Login Credentials

Email: [admin@gmail.com](mailto:admin@gmail.com)
Password: Admin123

---

##  How It Works

1. User logs in or signs up
2. Uploads a CSV dataset
3. Data is validated and processed
4. Results are displayed on dashboard
5. User can download processed data

---

##  Concepts Implemented

* Iterators and Generators
* Decorators and Closures
* Abstract Classes and Inheritance
* Mixins (Multiple Inheritance)
* Multithreading and Multiprocessing
* Regular Expressions (Regex Validation)
* JSON Serialization
* Modular Programming

---

##  Future Improvements

* Database integration (MySQL/MongoDB)
* User profile management
* Real-time data processing
* Deployment on cloud platforms

---

##  Screenshots

<img width="1365" height="629" alt="Screenshot 2026-04-02 085109" src="https://github.com/user-attachments/assets/7cf3d33f-7a1e-45ec-8995-fc46d49052c2" />
<img width="1364" height="622" alt="Screenshot 2026-04-02 085300" src="https://github.com/user-attachments/assets/68461d18-2205-4705-b852-2cc2f4781615" />
<img width="1353" height="630" alt="Screenshot 2026-04-02 085201" src="https://github.com/user-attachments/assets/eba8eb8e-64db-4b2e-bb0f-94d2b36d0604" />
<img width="1361" height="633" alt="Screenshot 2026-04-02 085243" src="https://github.com/user-attachments/assets/8d9069d2-e958-4d3e-8b32-b781ba198290" />







---

##  Author

Developed as part of internship project submission.

---

##  Conclusion

This project demonstrates how advanced Python concepts can be combined with web technologies to build a scalable and user-friendly data analytics system.
