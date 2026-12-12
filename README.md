# 📦 Python Inventory List Analyzer

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Project](https://img.shields.io/badge/Project-Inventory%20Analyzer-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

A simple and interactive **Inventory List Analyzer** built using Python. This project allows users to enter inventory items, manage their quantities, and generate a summary containing useful stock statistics.


## Explanation Video 🎥:

https://drive.google.com/file/d/1feYz6q5zdiMk6LviVaBrRbhN1AH277ZZ/view?usp=sharing

## Screen Shot 📸:

<img width="660" height="683" alt="Screenshot 2026-12-11 at 11 48 37 PM" src="https://github.com/user-attachments/assets/a35be22e-1099-4078-8f3e-efbdfda56f9d" />

<img width="936" height="742" alt="Screenshot 2026-12-11 at 11 48 48 PM" src="https://github.com/user-attachments/assets/146df86c-4777-4a12-a820-332a82f1740d" />



## 📌 About The Project

The Python Inventory List Analyzer is a command-line application developed to demonstrate fundamental Python programming concepts such as lists, loops, conditional statements, user input, built-in functions, and basic data analysis.

Users can enter multiple inventory items along with their categories and quantities. After entering the data, the program generates an inventory summary with calculations and explanations.

## ✨ Features

- **Add Inventory Items:** Enter multiple item names, categories, and quantities.
- **Total Items:** Calculate the total number of different inventory items.
- **Total Stock Quantity:** Calculate the sum of all item quantities.
- **Average Quantity:** Calculate the average quantity per item.
- **Most Stocked Item:** Identify the item with the highest quantity.
- **Least Stocked Item:** Identify the item with the lowest quantity.
- **Inventory Summary:** Display a complete summary of the entered inventory.
- **Calculation Explanations:** Show how the total and average quantities are calculated.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Core programming language |
| Python Lists | Store item names and quantities |
| While Loop | Accept multiple inventory entries |
| Conditional Statements | Control program execution |
| Built-in Functions | Perform inventory calculations |
| User Input | Collect inventory information |

## 📂 Project Structure

```text
Final-Exam-Python/
│
├── Final.py       # Main Python application
│
└── README.md      # Project documentation
```

## ⚙️ Installation & Setup

Follow these steps to run the project on your computer.

### 1. Clone the Repository

```bash
git clone https://github.com/JAYRAJSINH2703/Final-Exam-Python.git
```

### 2. Navigate to the Project Directory

```bash
cd Final-Exam-Python
```

### 3. Run the Python Program

```bash
python Final.py
```

If your system uses Python 3 through the `python3` command, run:

```bash
python3 Final.py
```

## 💻 How to Use

1. Run the Python program.
2. Enter the name of an inventory item.
3. Enter its category.
4. Enter the quantity available.
5. Choose whether you want to add more items.
6. Enter `y` to continue adding items or `n` to generate the inventory summary.
7. View the calculated inventory statistics.

## 📊 Example Output

```text
Welcome to Inventory List Analyzer !

Enter item name: Laptop
Enter category: Electronics
Enter quantity: 10

Do you want to add more items (y/n): y

Enter item name: Mouse
Enter category: Accessories
Enter quantity: 20

Do you want to add more items (y/n): y

Enter item name: Keyboard
Enter category: Accessories
Enter quantity: 15

Do you want to add more items (y/n): n

========== INVENTORY SUMMARY ==========

Total Different Items: 3

Item Names Like : Laptop, Mouse, Keyboard

Total Quantity in Stock: 45

Average quantity per Item : 15.0

Most Stocked Item : Mouse (20 units)

Least Stocked Item : Laptop (10 units)
```

*Note: The example illustrates the intended inventory calculations. The program also prints additional calculation explanations and a reverse-alphabetical item list.*

## 🧠 Python Concepts Demonstrated

This project demonstrates several important Python programming concepts:

- Variables and data types
- Lists and list methods (`append()`)
- While loops
- If statements and conditional logic
- User input using `input()`
- Type conversion using `int()`
- Mathematical operations
- Built-in functions such as:
  - `len()`
  - `sum()`
  - `max()`
  - `min()`
  - `sorted()`
- String formatting using f-strings
- List indexing and the `index()` method

## 🚀 Future Improvements

Some features that could be added to make this project more powerful:

- [ ] Add input validation for item quantities.
- [ ] Display inventory items sorted by quantity (highest to lowest).
- [ ] Use categories to organize inventory.
- [ ] Prevent duplicate item entries or combine their quantities.
- [ ] Add options to update and delete inventory items.
- [ ] Save inventory information to a CSV or text file.
- [ ] Create a graphical user interface (GUI).
- [ ] Add low-stock alerts.

## 🎯 Project Objective

The main objective of this project is to strengthen basic Python programming skills through a practical inventory management example.

It demonstrates how Python lists, loops, conditions, and built-in functions can be used to collect, process, and analyze real-world data.

## 👨‍💻 Author

**Jayrajsinh Barad**

- GitHub: [@JAYRAJSINH2703](https://github.com/JAYRAJSINH2703)
- Project Repository: [Final-Exam-Python](https://github.com/JAYRAJSINH2703/Final-Exam-Python)

---

⭐ If you find this project useful, consider giving the repository a star!

**Thank you for visiting my project!**
