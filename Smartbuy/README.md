# Supermarket-Billing-System

A simple command-line **Supermarket Billing System** written in Python, built as the final group project for **IPG101 – Introduction to Programming** at Limkokwing University of Creative Technology, Sierra Leone.

---

## Project Description

SmartBuy Supermarket needed to replace its slow, error-prone manual billing process.  
This Python program automates the entire checkout workflow:

- Cashier enters product details (name, quantity, price per unit).
- The system calculates the cost of each product and the overall total.
- A 10 % discount is applied automatically when the purchase exceeds **Le 500**.
- A clean, formatted receipt is printed for the customer.
- The cashier can process multiple customers one after another without restarting.

---

## Features

| Feature | Detail |
|---|---|
| Multi-product input | Accepts any number of products per customer |
| Automatic calculation | Total per product + overall bill |
| Discount logic | 10 % off when subtotal > Le 500 |
| Formatted receipt | Clear, readable till-slip output |
| Multi-customer loop | Processes customers continuously until cashier exits |
| Input validation | Rejects empty names, non-numeric values, and zero/negative numbers |

---

## How the Program Works

1. The program starts and greets the cashier.
2. For each customer, the cashier enters products one by one (name, quantity, unit price).
3. Typing `done` finishes product entry for that customer.
4. The program calculates the subtotal, applies a discount if applicable, and prints the receipt.
5. The cashier is asked whether to serve the next customer.  Answering `no` closes the program.

---

## How to Run the Program

### Requirements
- Python 3.6 or higher (no external libraries needed)

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/Supermarket-Billing-System.git

# 2. Navigate into the folder
cd Supermarket-Billing-System

# 3. Run the program
python supermarket_billing.py
```

### Sample Session

```
************************************************
*   SMARTBUY SUPERMARKET BILLING SYSTEM    *
************************************************

--- Customer #1 ---
Enter purchased products (type 'done' when finished).

  Product name (or 'done'): Rice
  Quantity purchased : 2
  Price per unit (Le): 150
  Added: Rice  →  Le300.00

  Product name (or 'done'): Sugar
  Quantity purchased : 3
  Price per unit (Le): 80
  Added: Sugar  →  Le240.00

  Product name (or 'done'): done

================================================
         SMARTBUY SUPERMARKET
         Freetown, Sierra Leone
================================================
  Customer #: 1
------------------------------------------------
  PRODUCT            QTY    PRICE     TOTAL
------------------------------------------------
  Rice                 2  Le150.00  Le300.00
  Sugar                3  Le 80.00  Le240.00
------------------------------------------------
  Subtotal                           Le540.00
  Discount (10%)                     Le 54.00
  TOTAL TO PAY                       Le486.00
================================================
     Thank you for shopping with us!
================================================
```

---

## Programming Concepts Used

- **Variables** – storing names, prices, totals, discount amounts  
- **Arithmetic operators** – `*`, `-`, `/` for billing calculations  
- **Decision structures (if / else)** – discount logic based on subtotal  
- **Loops (while)** – product entry loop and multi-customer loop  
- **Arrays (Lists)** – `items` list stores all products for a customer  
- **Input / Output statements** – `input()` for data entry, `print()` for receipt display  
- **Functions** – modular design with `process_customer()`, `display_receipt()`, helper validators  

---

## License

This project is licensed under the **MIT License** – see [LICENSE](LICENSE) for details.

---

## Authors

Group Project – IPG101, Limkokwing University of Creative Technology (Sierra Leone Campus)  
Examiner: Ansumana Kabba  
Academic Year: March 2026 – July 2026
