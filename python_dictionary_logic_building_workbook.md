# Python Dictionary Logic-Building Workbook

## Purpose

This workbook is designed to make working with Python dictionaries feel
natural through repeated problem-solving. The focus is not memorising
dictionary methods or applying formulas. The focus is learning to
inspect a data structure, decide what needs to be accessed, trace nested
values, update the correct place, and build reliable logic.

The questions progress from focused access and updates to multi-step
problems involving nested dictionaries, loops, validation, aggregation,
and data transformation.

**How to use this workbook**

1.  Solve the questions in order. The sequence is intentional.
2.  Write the solution yourself before looking for help.
3.  Use `print()` to inspect intermediate values while debugging.
4.  Do not immediately convert every problem into a one-liner. Prefer
    clear, readable logic.
5.  For each question, test the normal case, a missing key, and an
    unexpected value wherever relevant.
6.  Do not use pandas for these exercises. Use core Python dictionaries,
    lists, loops, conditionals, and functions.
7.  You may use `len()`, `sum()`, `min()`, `max()`, `sorted()`, and
    standard dictionary methods when appropriate.

**Suggested practice rule:** Spend 20--40 minutes on a question. If
stuck, write down the shape of the dictionary and the exact value you
need before changing your code.

------------------------------------------------------------------------

# Level 1 --- Read the dictionary confidently

These questions train you to understand dictionary structure and access
the correct value without guessing.

## Question 1 --- Employee information lookup

**Objective:** Access values using keys and distinguish between a key
and its value.

``` python
employee = {
    "emp_id": 1042,
    "name": "Ananya",
    "department": "Analytics",
    "salary": 65000,
    "location": "Pune"
}
```

**Tasks** 1. Print the employee's name. 2. Print the department and
location in one sentence. 3. Print the salary. 4. Print all keys. 5.
Print all values. 6. Print each key and its corresponding value using a
loop.

**Think about:** What happens if you try to access `"designation"` even
though it is not present?

## Question 2 --- Product catalogue lookup

**Objective:** Retrieve values from dictionaries and use the result in
conditional logic.

``` python
products = {
    "P101": {"name": "Keyboard", "price": 1200, "stock": 15},
    "P102": {"name": "Mouse", "price": 650, "stock": 0},
    "P103": {"name": "Monitor", "price": 9500, "stock": 7}
}
```

**Tasks** 1. Retrieve the name of product `P102`. 2. Retrieve the price
of product `P103`. 3. Check whether `P101` is in stock. 4. Print the
names of all products whose stock is greater than zero. 5. Print the
product ID and name for every product.

**Think about:** The outer dictionary's values are themselves
dictionaries. Which key gets you to the inner dictionary?

## Question 3 --- Safe access to optional information

**Objective:** Use `.get()` and understand the difference between direct
access and safe access.

``` python
customer = {
    "customer_id": 501,
    "name": "Rahul",
    "email": "rahul@example.com",
    "phone": None
}
```

**Tasks** 1. Print the customer's phone number. If it is `None`, print
`"Phone number not provided"`. 2. Retrieve the customer's city safely,
even though the key is absent. 3. Retrieve the customer's email. If it
is absent, use `"Email unavailable"`. 4. Add a new key called
`"membership"` with a default value of `"standard"` only if it does not
already exist. 5. Explain in a comment why `.get("city")` and
`customer["city"]` behave differently.

**Think about:** `.get()` returns a default value when a key is absent;
it does not automatically insert that key.

## Question 4 --- Student marks inspection

**Objective:** Access dictionary values while iterating through records.

``` python
students = {
    "S01": {"name": "Meera", "maths": 78, "science": 85},
    "S02": {"name": "Arjun", "maths": 91, "science": 73},
    "S03": {"name": "Ishita", "maths": 64, "science": 89}
}
```

**Tasks** 1. Print Meera's science marks. 2. Print Arjun's maths marks.
3. Print each student's name and maths marks. 4. Print the names of
students who scored at least 80 in science. 5. Print each student's
total marks.

**Think about:** When looping through `students.items()`, what do the
two loop variables represent?

------------------------------------------------------------------------

# Level 2 --- Update, insert, delete, and modify

These questions build confidence in changing dictionary contents
deliberately.

## Question 5 --- Update an employee record

**Objective:** Modify existing values and add new keys.

``` python
employee = {
    "emp_id": 204,
    "name": "Karan",
    "department": "Support",
    "salary": 42000,
    "active": True
}
```

**Tasks** 1. Change the department to `"Data Engineering"`. 2. Increase
the salary to `47000`. 3. Add a `"manager"` key with value `"Neha"`. 4.
Add a `"skills"` key containing a list of three skills. 5. Print the
updated dictionary. 6. Print only the employee's skills.

**Think about:** Updating an existing key and inserting a new key both
use assignment. How can you tell which happened?

## Question 6 --- Inventory correction

**Objective:** Update nested dictionary values using two levels of keys.

``` python
inventory = {
    "laptop": {"quantity": 10, "price": 55000},
    "phone": {"quantity": 5, "price": 22000},
    "tablet": {"quantity": 8, "price": 18000}
}
```

**Tasks** 1. Increase laptop quantity by 4. 2. Change phone price to
`23500`. 3. Reduce tablet quantity by 2. 4. Add a new product
`"headphones"` with quantity 12 and price 2500. 5. Print the final
inventory. 6. Print the total quantity of all products.

**Think about:** You are not replacing the entire inventory. You are
modifying a value inside one inner dictionary.

## Question 7 --- Remove discontinued products

**Objective:** Delete dictionary entries safely while iterating.

``` python
inventory = {
    "P01": {"name": "USB Cable", "stock": 12, "active": True},
    "P02": {"name": "Old Charger", "stock": 0, "active": False},
    "P03": {"name": "Wireless Mouse", "stock": 8, "active": True},
    "P04": {"name": "Old Keyboard", "stock": 0, "active": False}
}
```

**Tasks** 1. Identify products whose `active` value is `False`. 2.
Create a list containing their product IDs. 3. Remove those products
from the inventory. 4. Print the remaining inventory. 5. Print how many
products were removed.

**Constraint:** Do not modify the dictionary's size while directly
iterating over that same dictionary. Decide how you will safely perform
the deletion.

## Question 8 --- Maintain a shopping cart

**Objective:** Perform conditional updates to nested records.

``` python
cart = {
    "B101": {"name": "Burger", "price": 120, "quantity": 2},
    "S101": {"name": "Sandwich", "price": 90, "quantity": 1}
}
```

**Tasks** 1. Add one more burger to the cart. 2. Add two shakes, each
costing 80. If shakes are not already present, create the entry. 3.
Reduce the sandwich quantity by one. 4. If any item's quantity becomes
zero, remove that item. 5. Calculate and print the cart total. 6. Print
the cart in a readable format.

**Think about:** The logic for an existing item and a new item is
different. Handle both cases.

------------------------------------------------------------------------

# Level 3 --- Nested dictionaries and variable-depth thinking

These questions require you to understand the relationship between outer
keys, inner keys, and values.

## Question 9 --- Department employee directory

**Objective:** Navigate a dictionary containing departments, employees,
and employee attributes.

``` python
company = {
    "Analytics": {
        "E101": {"name": "Asha", "role": "Data Scientist", "salary": 70000},
        "E102": {"name": "Dev", "role": "Analyst", "salary": 52000}
    },
    "Engineering": {
        "E201": {"name": "Ravi", "role": "Python Developer", "salary": 68000},
        "E202": {"name": "Nisha", "role": "Backend Developer", "salary": 75000}
    }
}
```

**Tasks** 1. Print Ravi's role. 2. Print Asha's salary. 3. Print all
employee names in Engineering. 4. Print every employee's name,
department, and salary. 5. Find employees whose salary is above 65000.
6. Count the total number of employees across all departments.

**Think about:** You need two loops to inspect all employees. What does
each loop represent?

## Question 10 --- Monthly sales by city

**Objective:** Access and aggregate values across multiple nested
levels.

``` python
sales = {
    "Pune": {
        "January": {"laptop": 4, "phone": 10},
        "February": {"laptop": 6, "phone": 8}
    },
    "Delhi": {
        "January": {"laptop": 7, "phone": 5},
        "February": {"laptop": 3, "phone": 12}
    }
}
```

**Tasks** 1. Print the number of laptops sold in Pune in February. 2.
Print the number of phones sold in Delhi in January. 3. Calculate total
laptop sales across all cities and months. 4. Calculate total phone
sales across all cities and months. 5. Find which city sold the most
laptops overall. 6. Print each city's total sales across all products
and months.

**Think about:** Do not hardcode each city or month. Your loops should
work if another city or month is added.

## Question 11 --- Nested configuration reader

**Objective:** Access deeply nested values and handle missing
intermediate keys.

``` python
config = {
    "application": {
        "name": "WeatherLogger",
        "database": {
            "host": "localhost",
            "port": 3306,
            "credentials": {
                "username": "weather_user"
            }
        },
        "scheduler": {
            "interval_minutes": 2
        }
    }
}
```

**Tasks** 1. Print the database host. 2. Print the database port. 3.
Print the scheduler interval. 4. Retrieve the database password safely.
It is not currently present. 5. Add a password key with a placeholder
value. 6. Add a `"retry"` setting under `"scheduler"` with a value of 3.
7. Write a small function that retrieves a nested value without crashing
if an intermediate key is missing.

**Think about:** A missing key can occur at the first level, middle
level, or final level. Your function should account for all three.

## Question 12 --- Student performance report

**Objective:** Combine nested access, iteration, conditions, and
updates.

``` python
students = {
    "S101": {
        "name": "Aarav",
        "subjects": {"Python": 82, "SQL": 76, "Statistics": 91}
    },
    "S102": {
        "name": "Diya",
        "subjects": {"Python": 94, "SQL": 88, "Statistics": 79}
    },
    "S103": {
        "name": "Kabir",
        "subjects": {"Python": 68, "SQL": 72, "Statistics": 75}
    }
}
```

**Tasks** 1. Print each student's name and marks in every subject. 2.
Calculate each student's total marks. 3. Calculate each student's
average marks. 4. Add a `"performance"` key to each student:
`"Excellent"` for an average of at least 85, `"Good"` for an average of
at least 75, otherwise `"Needs Improvement"`. 5. Print the updated
student records. 6. Find the student with the highest average.

**Think about:** You are adding derived information to the existing
nested dictionary. Avoid accidentally replacing the existing
`"subjects"` dictionary.

------------------------------------------------------------------------

# Level 4 --- Logic building with dictionary transformations

Now you will construct new dictionaries from existing data. These
questions require planning, not just accessing values.

## Question 13 --- Convert a list of records into a dictionary

**Objective:** Choose the correct key and value while building a
dictionary.

``` python
employees = [
    {"emp_id": 101, "name": "Asha", "department": "Analytics"},
    {"emp_id": 102, "name": "Ravi", "department": "Engineering"},
    {"emp_id": 103, "name": "Meera", "department": "Analytics"}
]
```

**Tasks** 1. Create a dictionary where employee ID is the key and the
full employee record is the value. 2. Retrieve employee 102's name from
the new dictionary. 3. Print all employees belonging to Analytics. 4.
Add a new employee with ID 104. 5. Explain why employee ID is a useful
dictionary key in this situation.

## Question 14 --- Group transactions by customer

**Objective:** Build a nested dictionary dynamically.

``` python
transactions = [
    {"transaction_id": "T01", "customer": "Asha", "amount": 500},
    {"transaction_id": "T02", "customer": "Ravi", "amount": 800},
    {"transaction_id": "T03", "customer": "Asha", "amount": 300},
    {"transaction_id": "T04", "customer": "Meera", "amount": 1200},
    {"transaction_id": "T05", "customer": "Ravi", "amount": 200}
]
```

**Tasks** 1. Create a dictionary where each customer is a key and the
value is a list of their transactions. 2. Calculate the total amount
spent by each customer. 3. Find the customer with the highest total
spending. 4. Add a new transaction for Asha and update the grouped
dictionary. 5. Ensure your solution works if a completely new customer
appears.

**Think about:** When a customer appears for the first time, the key
does not exist. What should your code do before appending?

## Question 15 --- Reverse a mapping

**Objective:** Build a dictionary by examining values and handling
duplicate values.

``` python
employee_department = {
    "Asha": "Analytics",
    "Ravi": "Engineering",
    "Meera": "Analytics",
    "Dev": "Support",
    "Nisha": "Engineering"
}
```

**Tasks** 1. Create a new dictionary where department is the key and
employee names are stored in a list. 2. Print all employees in
Analytics. 3. Add another employee in Support. 4. Make sure departments
with multiple employees retain every employee. 5. Explain why a simple
key-value reversal would lose information.

## Question 16 --- Merge customer records carefully

**Objective:** Merge dictionaries while understanding overwrite
behaviour.

``` python
customer_basic = {
    "customer_id": 501,
    "name": "Rahul",
    "city": "Pune",
    "membership": "Silver"
}

customer_update = {
    "city": "Mumbai",
    "membership": "Gold",
    "email": "rahul@example.com"
}
```

**Tasks** 1. Create a merged customer record. 2. Ensure updated values
replace old values when keys overlap. 3. Ensure keys present only in the
original record are retained. 4. Print the final record. 5. Repeat the
task without modifying either original dictionary. 6. Explain which
dictionary's values take precedence in your approach.

## Question 17 --- Find duplicate values

**Objective:** Use a dictionary to track values encountered during
iteration.

``` python
orders = {
    "O101": {"customer": "Asha", "amount": 500},
    "O102": {"customer": "Ravi", "amount": 700},
    "O103": {"customer": "Asha", "amount": 300},
    "O104": {"customer": "Meera", "amount": 500},
    "O105": {"customer": "Ravi", "amount": 900}
}
```

**Tasks** 1. Create a dictionary that counts how many orders each
customer has placed. 2. Create another dictionary that stores the total
order amount for each customer. 3. Find customers who have placed more
than one order. 4. Find customers whose total order amount exceeds 1000.
5. Do not hardcode customer names.

**Think about:** Each time you encounter a customer, you need to check
whether that customer already has an entry in your result dictionary.

------------------------------------------------------------------------

# Level 5 --- Real-world dictionary problem solving

These are multi-step problems. Read the requirements carefully and break
each problem into smaller operations.

## Question 18 --- Inventory management system

**Objective:** Manage a collection of nested records through multiple
operations.

``` python
inventory = {
    "P101": {"name": "Laptop", "price": 55000, "quantity": 8, "category": "Electronics"},
    "P102": {"name": "Mouse", "price": 700, "quantity": 25, "category": "Accessories"},
    "P103": {"name": "Keyboard", "price": 1500, "quantity": 0, "category": "Accessories"}
}
```

**Tasks** 1. Add a new product. 2. Update the price of an existing
product. 3. Increase stock when new stock arrives. 4. Process a sale:
reduce quantity only if enough stock is available. 5. Reject a sale if
the product ID does not exist. 6. Reject a sale if requested quantity
exceeds available stock. 7. Remove a product only when its quantity is
zero. 8. Print the total inventory value, calculated as price multiplied
by quantity for every product. 9. Print all products belonging to a
given category.

**Extension:** Put the operations into separate functions that accept
the inventory dictionary as an argument.

## Question 19 --- Restaurant order management

**Objective:** Work with nested dictionaries and state changes.

``` python
orders = {
    "ORD101": {
        "customer": "Asha",
        "items": {
            "Burger": {"price": 120, "quantity": 2},
            "Fries": {"price": 80, "quantity": 1}
        },
        "status": "placed"
    },
    "ORD102": {
        "customer": "Ravi",
        "items": {
            "Sandwich": {"price": 100, "quantity": 2},
            "Shake": {"price": 90, "quantity": 1}
        },
        "status": "preparing"
    }
}
```

**Tasks** 1. Print the customer name for `ORD102`. 2. Calculate the bill
for each order. 3. Add an item to an existing order. 4. Change an
order's status to `"ready"`. 5. Change an order's status to
`"completed"`. 6. Find all orders that are not completed. 7. Calculate
total revenue from completed orders only. 8. Handle an order ID that
does not exist without crashing.

**Extension:** Create a function `calculate_order_total(order)` that
accepts one order dictionary and returns its total.

## Question 20 --- API response inspection

**Objective:** Navigate realistic nested API-style JSON data and handle
optional fields.

``` python
api_response = {
    "status": "success",
    "data": {
        "location": {
            "city": "Pune",
            "country": "India"
        },
        "current": {
            "temperature": 29.5,
            "humidity": 62,
            "wind": {"speed": 12, "direction": "NW"}
        },
        "forecast": [
            {"day": "Monday", "max_temp": 31, "min_temp": 22},
            {"day": "Tuesday", "max_temp": 30, "min_temp": 21}
        ]
    }
}
```

**Tasks** 1. Print the city and country. 2. Print the current
temperature. 3. Print wind speed and direction. 4. Print the maximum
temperature for Tuesday. 5. Calculate the average maximum temperature
across the forecast. 6. Safely retrieve an optional `"air_quality"`
section that is not present. 7. Add an `"air_quality"` section
containing an AQI value. 8. Write a function that accepts an API
response and returns a short summary containing city, temperature, and
humidity. 9. Make your function handle an unsuccessful response or
missing `"data"` key.

**Think about:** A nested dictionary can contain a list, and each list
element can itself be a dictionary.

## Question 21 --- Feature engineering from device records

**Objective:** Transform operational records into useful summaries.

``` python
devices = {
    "UPS101": {
        "site": "Pune",
        "status": "ON",
        "load_pct": 72,
        "battery": {"voltage": 220, "health": 96}
    },
    "UPS102": {
        "site": "Delhi",
        "status": "OFF",
        "load_pct": 0,
        "battery": {"voltage": 0, "health": 80}
    },
    "UPS103": {
        "site": "Pune",
        "status": "ON",
        "load_pct": 85,
        "battery": {"voltage": 218, "health": 91}
    },
    "UPS104": {
        "site": "Delhi",
        "status": "ON",
        "load_pct": 45,
        "battery": {"voltage": 221, "health": 98}
    }
}
```

**Tasks** 1. Count the number of devices that are ON and OFF. 2. Create
a dictionary containing only devices that are ON. 3. Calculate average
load percentage for ON devices only. 4. Group device IDs by site. 5.
Find devices whose battery health is below 90. 6. Add a
`"load_category"` key to each device: `"High"` for load above 80,
`"Medium"` for load above 50 and up to 80, otherwise `"Low"`. 7. Create
a site-wise summary containing total devices and number of active
devices.

**Think about:** The summary dictionary should be built from the
original records, not manually filled with known site names.

## Question 22 --- Log event counter

**Objective:** Count and classify repeated events using dictionaries.

``` python
events = [
    {"device": "UPS101", "event": "power_failure"},
    {"device": "UPS102", "event": "battery_warning"},
    {"device": "UPS101", "event": "power_failure"},
    {"device": "UPS103", "event": "communication_lost"},
    {"device": "UPS102", "event": "battery_warning"},
    {"device": "UPS101", "event": "battery_warning"}
]
```

**Tasks** 1. Count the number of occurrences of each event type. 2.
Count the number of events generated by each device. 3. Create a nested
dictionary with device IDs as keys and event counts as inner values. 4.
Find the most frequently occurring event. 5. Find the device that
generated the most events. 6. Add a new event and update all relevant
counts.

**Extension:** Write a function that accepts a list of event
dictionaries and returns the nested summary.

------------------------------------------------------------------------

# Level 6 --- Challenge problems

These questions combine several dictionary skills. They are
intentionally less guided.

## Question 23 --- Build a mini student database

**Objective:** Design and manipulate a nested data structure using
multiple operations.

Start with an empty dictionary called `student_db`.

Each student record should use a unique student ID as the key. Store: -
Name - Age - A nested dictionary of subject marks - A list of enrolled
courses - A status such as `"active"` or `"inactive"`

**Tasks** 1. Add at least four students. 2. Add a new subject mark for
an existing student. 3. Update an existing subject mark. 4. Enrol a
student in a new course without adding the same course twice. 5. Find a
student by ID. 6. Find all students enrolled in a particular course. 7.
Calculate the average marks for each student. 8. Find the student with
the highest average. 9. Mark a student inactive. 10. Remove a student
only after checking their status. 11. Write separate functions for
adding, updating, retrieving, and deleting student records.

**Constraint:** Do not write one giant block of code. Break the work
into functions with clear responsibilities.

## Question 24 --- Compare two snapshots

**Objective:** Compare nested dictionaries and identify additions,
removals, and changes.

``` python
snapshot_old = {
    "UPS101": {"status": "ON", "load": 70, "site": "Pune"},
    "UPS102": {"status": "OFF", "load": 0, "site": "Delhi"},
    "UPS103": {"status": "ON", "load": 55, "site": "Pune"}
}

snapshot_new = {
    "UPS101": {"status": "ON", "load": 82, "site": "Pune"},
    "UPS102": {"status": "ON", "load": 40, "site": "Delhi"},
    "UPS104": {"status": "OFF", "load": 0, "site": "Mumbai"}
}
```

**Tasks** 1. Find devices present in the new snapshot but absent from
the old snapshot. 2. Find devices removed from the new snapshot. 3. Find
devices present in both snapshots whose status changed. 4. Find devices
whose load changed. 5. Build a report dictionary with three keys:
`"added"`, `"removed"`, and `"changed"`. 6. Under `"changed"`, store the
device ID and the fields whose values changed, including old and new
values. 7. Ensure your solution still works if more devices or fields
are added.

**Think about:** Compare keys at the outer level first. Only compare
inner values for records that exist in both snapshots.

## Question 25 --- Process a batch of incoming updates

**Objective:** Apply partial updates to nested records without
destroying existing information.

``` python
devices = {
    "UPS101": {
        "status": "ON",
        "load": 70,
        "battery": {"health": 96, "voltage": 220},
        "site": "Pune"
    },
    "UPS102": {
        "status": "OFF",
        "load": 0,
        "battery": {"health": 80, "voltage": 0},
        "site": "Delhi"
    }
}

updates = [
    {"device_id": "UPS101", "status": "OFF"},
    {"device_id": "UPS101", "load": 0},
    {"device_id": "UPS102", "battery": {"health": 82}},
    {"device_id": "UPS103", "status": "ON", "load": 50}
]
```

**Tasks** 1. Process each update in order. 2. Update existing devices.
3. Create a new device when its ID does not exist. Decide what minimum
information your program requires. 4. Ensure a partial nested update to
`"battery"` does not accidentally delete the existing `"voltage"` field.
5. Track how many records were updated and how many were newly created.
6. Produce a final report of the updated devices. 7. Explain the
difference between a shallow update and a recursive/deep update.

**Important:** The nested update for UPS102 is deliberately designed to
test whether you understand that a normal dictionary `.update()`
replaces the value associated with a key rather than recursively merging
nested dictionaries.

------------------------------------------------------------------------

# Practice checklist

Use this checklist to track your progress. Mark a question complete only
after you can explain your approach and test it with at least one
additional case.

## Level 1

-   [ ] Q1 --- Employee information lookup
-   [ ] Q2 --- Product catalogue lookup
-   [ ] Q3 --- Safe access to optional information
-   [ ] Q4 --- Student marks inspection

## Level 2

-   [ ] Q5 --- Update an employee record
-   [ ] Q6 --- Inventory correction
-   [ ] Q7 --- Remove discontinued products
-   [ ] Q8 --- Maintain a shopping cart

## Level 3

-   [ ] Q9 --- Department employee directory
-   [ ] Q10 --- Monthly sales by city
-   [ ] Q11 --- Nested configuration reader
-   [ ] Q12 --- Student performance report

## Level 4

-   [ ] Q13 --- Convert a list of records into a dictionary
-   [ ] Q14 --- Group transactions by customer
-   [ ] Q15 --- Reverse a mapping
-   [ ] Q16 --- Merge customer records carefully
-   [ ] Q17 --- Find duplicate values

## Level 5

-   [ ] Q18 --- Inventory management system
-   [ ] Q19 --- Restaurant order management
-   [ ] Q20 --- API response inspection
-   [ ] Q21 --- Feature engineering from device records
-   [ ] Q22 --- Log event counter

## Level 6

-   [ ] Q23 --- Build a mini student database
-   [ ] Q24 --- Compare two snapshots
-   [ ] Q25 --- Process a batch of incoming updates

------------------------------------------------------------------------

# Self-assessment: Am I becoming confident?

After every five questions, rate yourself from 1 to 5.

  Skill                                                              Rating (1--5)
  ---------------------------------------------------------------- ---------------
  I can identify the structure of a dictionary quickly.            
  I can access values at multiple nesting levels.                  
  I know when to use `[]` and when to use `.get()`.                
  I can update nested values without replacing unrelated data.     
  I can loop through dictionaries using keys, values, and items.   
  I can build a new dictionary from existing data.                 
  I can handle missing keys and unexpected input.                  
  I can break a larger dictionary problem into smaller steps.      

**A useful sign of progress:** You no longer feel the need to memorise a
solution. When you see a dictionary, you can identify its structure,
trace the path to the required value, and decide what operation should
happen next.

## Final practice rule

Do not aim to finish all 25 questions quickly. Aim to become comfortable
explaining:

-   What does the outer dictionary represent?
-   What does each key identify?
-   What type of value is stored under each key?
-   How many levels deep is the value I need?
-   Am I reading, inserting, updating, deleting, or transforming?
-   What should happen if the key or value is missing?

If you can answer these questions before writing code, your dictionary
logic is developing in the right direction.
