---
title: Python Cheatsheet
date: 2026-08-04T13:22:00
category: Cheatsheets
tags: []
visibility: ''
---

Here is your ultimate **Python Cheat Sheet**. Whether you're learning programming, automating IT tasks, managing Active Directory, working with databases, or preparing for a Python developer role, this guide covers the essential concepts, syntax, and everyday commands you need.

## **1. Python Architecture & Core Concepts**

Python is a high-level, interpreted, general-purpose programming language widely used for automation, scripting, data analysis, cybersecurity and application development.

### **Essential Concepts**

- **Variables:** Store information and values.
- **Data Types:** Define the type of information being stored.
- **Lists:** Ordered collections of items that can be changed.
- **Tuples:** Ordered collections that cannot be changed.
- **Dictionaries:** Store information as key-value pairs.
- **Sets:** Store unique values.
- **Functions:** Reusable blocks of code.
- **Classes:** Blueprints for creating objects.
- **Modules:** Files containing reusable Python code.
- **Libraries:** Collections of pre-written functionality.
- **Exceptions:** Handle errors without crashing programs.
- **Loops:** Repeat operations automatically.

### **Python Data Types**

| Data Type | Example | Purpose |
| --- | --- | --- |
| `str` | `"Hello"` | Text |
| `int` | `25` | Whole numbers |
| `float` | `19.99` | Decimal numbers |
| `bool` | `True` | True/False |
| `list` | `[1, 2, 3]` | Changeable collection |
| `tuple` | `(1, 2, 3)` | Fixed collection |
| `dict` | `{"name": "John"}` | Key-value pairs |
| `set` | `{1, 2, 3}` | Unique values |
| `None` | `None` | No value |

## **2. Essential Python Commands**

### **Variables & Data Management**

```plain
# Create variablesname = "John"age = 30salary = 45000.50is_active = True# Print informationprint(name)print(age)# Check data typeprint(type(name))# Convert data typesage_string = str(age)salary_integer = int(salary)# Get user inputusername = input("Enter username: ")# Multiple variablesfirst, last = "John", "Doe"# String formattingprint(f"Hello {first} {last}")
```

### **Lists & Dictionaries**

```plain
# Create a listusers = ["John", "Sarah", "Mike"]# Add an itemusers.append("David")# Remove an itemusers.remove("Sarah")# Access an itemprint(users[0])# Sort a listusers.sort()# Loop through a listfor user in users:    print(user)# Create a dictionaryemployee = {    "name": "John",    "department": "IT",    "salary": 45000}# Retrieve a valueprint(employee["name"])# Add a valueemployee["location"] = "Dublin"# Update a valueemployee["salary"] = 50000# Display dictionary keys and valuesfor key, value in employee.items():    print(key, value)
```

## **3. Conditions, Loops & Functions**

### **Conditional Statements**

```plain
username = "admin"if username == "admin":    print("Administrator access")elif username == "user":    print("Standard user access")else:    print("Access denied")
```

### **Comparison Operators**

| Operator | Meaning |
| --- | --- |
| `==` | Equal to |
| `!=` | Not equal |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |
| `and` | Both conditions true |
| `or` | Either condition true |
| `not` | Reverses condition |

### **Loops**

```plain
# For loopfor number in range(1, 6):    print(number)# While loopcounter = 0while counter < 5:    print(counter)    counter += 1# Break a loopfor number in range(10):    if number == 5:        break    print(number)# Skip an iterationfor number in range(5):    if number == 2:        continue    print(number)
```

### **Functions**

```plain
# Create a functiondef greet_user(name):    print(f"Hello {name}")# Call the functiongreet_user("John")# Function returning a valuedef add_numbers(a, b):    return a + bresult = add_numbers(10, 20)print(result)# Function with a default parameterdef welcome(name="Guest"):    print(f"Welcome {name}")welcome()
```

## **4. File Management & System Administration**

Python is particularly useful for automating everyday IT administration tasks.

### **File Management**

```plain
import os# Get current directoryprint(os.getcwd())# List files and foldersprint(os.listdir())# Create a directoryos.mkdir("Reports")# Check whether a file existsprint(os.path.exists("report.txt"))# Rename a fileos.rename("old.txt", "new.txt")# Delete a fileos.remove("new.txt")# Read a filewith open("report.txt", "r") as file:    content = file.read()    print(content)# Write to a filewith open("report.txt", "w") as file:    file.write("Python administration report")
```

### **Operating System Commands**

```plain
import osimport platformimport subprocess# Get operating systemprint(platform.system())# Get computer nameprint(platform.node())# Get OS versionprint(platform.version())# Get logged-in usernameprint(os.getlogin())# Run a Windows commandresult = subprocess.run(    ["hostname"],    capture_output=True,    text=True,    check=True)print(result.stdout)
```

### **Network Administration**

```plain
import socketimport subprocess# Get hostnameprint(socket.gethostname())# Get local IP addresshostname = socket.gethostname()ip = socket.gethostbyname(hostname)print(ip)# Test network connectivity on Windowsresult = subprocess.run(    ["ping", "-n", "4", "8.8.8.8"],    capture_output=True,    text=True)print(result.stdout)# Check whether a TCP port is opensock = socket.socket()sock.settimeout(3)result = sock.connect_ex(("google.com", 443))if result == 0:    print("Port is open")else:    print("Port is closed or unreachable")sock.close()
```

## **5. Python & Active Directory Automation**

Python can interact with Active Directory using libraries such as `ldap3`.

Install the library:

```plain
pip install ldap3
```

### **Connect to Active Directory**

```plain
from ldap3 import Server, Connection, ALLserver = Server(    "dc01.domain.com",    get_info=ALL)connection = Connection(    server,    user="DOMAIN\\administrator",    password="YourPassword")if connection.bind():    print("Connected to Active Directory")else:    print("Connection failed")
```

### **Search for Active Directory Users**

```plain
from ldap3 import Server, Connection, SUBTREEserver = Server("dc01.domain.com")connection = Connection(    server,    user="DOMAIN\\administrator",    password="YourPassword",    auto_bind=True)connection.search(    search_base="DC=domain,DC=com",    search_filter="(&(objectCategory=person)(objectClass=user))",    search_scope=SUBTREE,    attributes=["cn", "mail", "department"])for user in connection.entries:    print(user)
```

_Security note: Use a dedicated account with read-only permissions for directory searches, encrypted LDAP connections (LDAPS), and secure credential storage. Avoid hardcoding passwords._

## **6. Python & SQL Server Integration**

Python can connect directly to Microsoft SQL Server using `pyodbc`.

Install:

```plain
pip install pyodbc
```

### **Connect to SQL Server**

```plain
import pyodbcconnection = pyodbc.connect(    "DRIVER={ODBC Driver 18 for SQL Server};"    "SERVER=SQL01;"    "DATABASE=CompanyDB;"    "Trusted_Connection=yes;"    "Encrypt=yes;"    "TrustServerCertificate=no;")cursor = connection.cursor()print("Connected to SQL Server")
```

### **Retrieve SQL Data**

```plain
cursor.execute("""    SELECT EmployeeID, FirstName, Department    FROM Employees""")for row in cursor.fetchall():    print(row)
```

### **Insert Data**

```plain
cursor.execute("""    INSERT INTO Employees    (FirstName, LastName, Department)    VALUES (?, ?, ?)""", ("John", "Doe", "IT"))connection.commit()print("Record inserted")
```

### **Close Connection**

```plain
cursor.close()connection.close()
```

## **7. Error Handling & Debugging**

### **Exception Handling**

```plain
try:    number = int(input("Enter a number: "))    result = 100 / number    print(result)except ValueError:    print("Please enter a valid number")except ZeroDivisionError:    print("Cannot divide by zero")except Exception as error:    print(f"Unexpected error: {error}")finally:    print("Program finished")
```

### **Logging**

```plain
import logginglogging.basicConfig(    filename="application.log",    level=logging.INFO,    format="%(asctime)s - %(levelname)s - %(message)s")logging.info("Application started")logging.warning("Warning detected")logging.error("An error occurred")
```

## **8. Python Security & Best Practices**

- **Virtual Environments:** Use separate environments for each project.
- **Least Privilege:** Avoid running scripts as Administrator or root unless necessary.
- **Credential Security:** Never hardcode passwords or API keys.
- **Input Validation:** Validate user input before processing.
- **Exception Handling:** Handle errors properly.
- **Logging:** Record important application events.
- **Code Reusability:** Use functions and modules.
- **Dependency Management:** Keep libraries updated.
- **Version Control:** Use Git to track changes.
- **Testing:** Test scripts before deploying them into production.

### **Essential Python Environment Commands**

```plain
# Check Python version
python --version

# Run a Python script
python script.py

# Install a package
pip install requests

# List installed packages
pip list

# Update a package
pip install --upgrade requests

# Create virtual environment
python -m venv venv

# Activate virtual environment (Windows)
venv\Scripts\activate

# Activate virtual environment (Linux/macOS)
source venv/bin/activate

# Deactivate environment
deactivate

# Save dependencies
pip freeze > requirements.txt

# Install dependencies
pip install -r requirements.txt
```

## **9. Essential Python Libraries to Remember**

| Library | Purpose |
| --- | --- |
| `os` | Operating system operations |
| `sys` | Python interpreter functions |
| `subprocess` | Execute system commands |
| `socket` | Network communication |
| `platform` | System information |
| `requests` | HTTP/API requests |
| `json` | JSON data processing |
| `csv` | CSV file handling |
| `pandas` | Data analysis |
| `openpyxl` | Excel automation |
| `pyodbc` | SQL Server connectivity |
| `ldap3` | Active Directory integration |
| `logging` | Application logging |
| `pathlib` | File and directory paths |
| `datetime` | Date and time operations |
| `psutil` | System resource monitoring |
