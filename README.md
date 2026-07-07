# Cafe Billing System

## Introduction

The Cafe Billing System is a Python console application designed to simplify the ordering and billing process in a cafe. Customers can select items from a predefined menu, specify quantities, and receive an automatically generated bill that includes the subtotal, GST, and final payable amount.

This project demonstrates the implementation of fundamental Python programming concepts through a practical billing application.

---

## Features

* Displays a predefined cafe menu
* Accepts multiple customer orders
* Validates menu items
* Calculates the subtotal automatically
* Applies 18% GST to the total amount
* Generates the final bill
* Handles invalid item selections gracefully

---

## Technology Stack

* **Language:** Python 3
* **Core Concepts:**

  * Dictionaries
  * Loops
  * Conditional Statements
  * User Input Handling
  * Arithmetic Operations

---

## Project Structure

```text
cafe-billing-system/
├── cafe_billing.py
└── README.md
```

---

## Menu

| Item       | Price (₹) |
| ---------- | --------: |
| Coffee     |       120 |
| Pizza      |       200 |
| Burger     |       100 |
| Cold Drink |        80 |

---

## How It Works

1. The application displays the available menu items and their prices.
2. The user enters the number of items they want to order.
3. For each item, the application verifies its availability.
4. The customer enters the desired quantity.
5. The system calculates:

   * Subtotal
   * GST (18%)
   * Final Bill
6. The final invoice is displayed.

---

## Sample Output

```text
Welcome to My Cafe

Menu:
Coffee      ₹120
Pizza       ₹200
Burger      ₹100
Cold Drink   ₹80

Enter the number of items: 2

Item: Pizza
Quantity: 2

Item: Coffee
Quantity: 1

Subtotal: ₹520
GST (18%): ₹93.6
Final Bill: ₹613.6

Thank you for visiting our Cafe.
```

---

## Learning Outcomes

This project demonstrates:

* Dictionary-based data management
* Order processing logic
* Billing calculations
* Input validation
* Console-based application development
* Practical use of loops and conditional statements

---

## Future Enhancements

* Customer name and contact details
* Item removal and order modification
* Discount and coupon support
* Digital invoice generation
* Receipt export to PDF
* Data storage using CSV or SQLite
* Graphical User Interface (Tkinter)
* Payment method integration

---

## License

This project is developed for educational purposes and Python programming practice.

---

## Author

**Sakshi Panchal**

Aspiring Data Analyst | Python | SQL | Excel | Power BI | Data Analytics
