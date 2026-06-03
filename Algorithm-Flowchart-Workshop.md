![Lexicon Logo](https://lexicongruppen.se/media/wi5hphtd/lexicon-logo.svg)

# Workshop: Algorithm and Flowchart

For each question in this workshop, you must complete **two** things:

1.  **Write the pseudocode**
2.  **Draw the flowchart** using either
    - **Option 1:** Draw.io (recommended) → export image → upload to
      your repository → link it in this file
    - **Option 2 (optional):** Write a Mermaid flowchart directly in
      Markdown
    - **Option 3 (optional):** Any other valid method

👉 **IMPORTANT:** At the **bottom of each question**, add the
following sections:

### ✔ Pseudocode

### ✔ Flowchart

---

## 1. Check Even or Odd Number

Design an algorithm and flowchart that take a number as input and
determine whether it is even or odd.

### ✔ Pseudocode

```text
START
    INPUT number
    IF number % 2 == 0 THEN
        PRINT Even
    ELSE
        PRINT Odd
    ENDIF
END
```

### ✔ Flowchart

```mermaid
flowchart TD
    A([Start]) --> I[/Get input N/]
    I --> B{N % 2 = 0 ?}
    B -->|Yes| C[/Print Even/]
    B -->|No| D[/Print Odd/]
    C --> E([End])
    D --> E([End])
```

---

## 2. Calculate Total and Average Marks

Write the algorithm and draw the flowchart for a program that inputs
marks for 3 subjects, calculates the total and average, and displays
both.

### ✔ Pseudocode

```text
START
    INPUT grade1, grade2, grade3
    CALCULATE total = grade1 + grade2 + grade3
    CALCULATE average = total / 3
    DISPLAY total
    DISPLAY average
END
```

### ✔ Flowchart

```mermaid
flowchart TD
    A([Start]) --> I[/Get input grade1, grade2, grade3/]
    I --> B[total = grade1 + grade2 + grade3]
    B --> C[average = total / 3]
    C --> D[/Display total/]
    D --> E[/Display average/]
    E --> F([End])
```

---

## 3. Display Multiplication Table

Create an algorithm and flowchart that input a number and display its
multiplication table from 1 to 10 using a loop.

### ✔ Pseudocode

```text
START
    INPUT n
    FOR i FROM 1 TO 10
        DISPLAY n * i
        NEXT i
    END FOR
END
```

### ✔ Flowchart

```mermaid
flowchart TD
    A([Start]) --> I[/Get input n/]
    I --> B[i  = 1]
    B --> C{i  <= 10}
    C -->|Yes| D[/Display n * i/]
    D --> E[i++]
    E --> C
    C ---->|No| F([End])

```

---

## 4. Positive, Negative, or Zero Check

Write the algorithm and flowchart to input a number and display whether
it is positive, negative, or zero.

### ✔ Pseudocode

```text
START
    INPUT n
    IF number < 0
        DISPLAY n is negative
    ELIF number > 0
        DISPLAY n is positive
    ELSE
        DISPLAY n is zero
    END IF
END
```

### ✔ Flowchart

```mermaid
flowchart TD
    A([Start]) --> I[/Get input n/]
    I --> B{n < 0?}
    B -->|Yes| C[/Display n is negative/]
    B -->|No| D{n > 0?}
    D -->|Yes| E[/Display n is positive/]
    D -->|No| F[/Display n is zero/]
    C & E & F --> G([End])
```

---

## 5. Simple Interest Calculator

Create an algorithm and flowchart for a program that calculates simple
interest using the formula:

**SI = (P × R × T) / 100**

- **P = Principal** → original amount of money
- **R = Rate of Interest** → percentage per year
- **T = Time** → number of years

### ✔ Pseudocode

```text
START
    INPUT p, r, t
    CALCULATE i = (p * r * t) / 100
    DISPLAY i
END
```

### ✔ Flowchart

```mermaid
flowchart TD
    A([Start]) --> I[/Get input p, r, t/]
    I --> B["i = (p * r * t) / 100"]
    B --> C[/Display i/]
    C --> D([End])
```

---

## 6. Average Temperature Calculation

Write the algorithm and draw the flowchart for a program that takes the
temperature of 7 days, finds the average temperature, and displays it.

### ✔ Pseudocode

```text
START
    INPUT t1, t2, t3, t4, t5, t6, t7
    CALCULATE average = (t1 + t2 + t3 + t4 + t5 + t6 + t7) / 7
    DISPLAY average
END
```

### ✔ Flowchart

```mermaid
flowchart TD
    A([Start]) --> I[/Get inputs t1 - t7/]
    I --> B["average = (t1 + t2 + t3 + t4 + t5 + t6 + t7) / 7"]
    B --> C[/Display average/]
    C --> D([End])
```

---

## 7. Calculate Area of a Rectangle

Create an algorithm and flowchart to input length and width, calculate
the area (**Area = Length × Width**), and display the result.

### ✔ Pseudocode

```text
START
    INPUT width, height
    CALCULATE area = width * height
    DISPLAY area
END
```

### ✔ Flowchart

```mermaid
flowchart TD
    A([Start]) --> I[/Get inputs width, height/]
    I --> B[area = width * height]
    B --> C[/Display area/]
    C --> D([End])
```

---

## 8. Determine Pass or Fail

Write the algorithm and draw the flowchart for a program that takes a
student's average marks and displays **"Pass"** if average ≥ 50,
otherwise **"Fail"**.

### ✔ Pseudocode

```text
START
    INPUT grade
    IF grade >= 50
        DISPLAY pass
    ELSE
        DISPLAY fail
END
```

### ✔ Flowchart

```mermaid
flowchart TD
    A([Start]) --> I[/Get input grade/]
    I --> B{grade >= 50?}
    B -->|Yes| C[/Display pass/]
    B -->|No| D[/Display fail/]
    C & D --> E([End])
```

---

## 9. Calculate Factorial of a Number

Write the algorithm and draw the flowchart that input a number and
calculate its factorial using a loop.

### ✔ Pseudocode

```text
START
    INPUT n
    factorial = 1
    FOR i FROM 1 TO n
        factorial = factorial * i 
        NEXT i
    END FOR
    DISPLAY factorial
END
```

### ✔ Flowchart

```mermaid
flowchart TD
    A([Start]) --> I[/Get input n/]
    I --> B[factorial = i = 1]
    B --> C{i <= n}
    C -->|Yes| D[factorial = factorial * i]
    D --> E[i++]
    E --> C
    C ---->|No| F([End])
```

---

## 10. Calculate Discount on Purchase

Write the algorithm and draw the flowchart for a program that inputs the
purchase amount and gives a **10% discount** if the amount is greater
than 1000.

### ✔ Pseudocode

```text
START
    INPUT price
    IF price > 1000
        price = price * 0.9
    END IF        
    DISPLAY price
END
```

### ✔ Flowchart

```mermaid
flowchart TD
    A([Start]) --> I[/Get input price/]
    I --> B{price > 1000?}
    B -->|Yes| C[price = price * 0.9]
    B -->|No| D[/Display price/]
    C --> D
    D --> E([End])
```

---


## Optional Exercises (11–16)

## 11. Online Shopping Delivery Eligibility

Write the algorithm and draw the flowchart for a program that inputs a
customer's purchase amount and displays **"Free Delivery"** if the
amount is 500 SEK or more; otherwise display **"Delivery Charge
Applies"**.

### ✔ Pseudocode


### ✔ Flowchart

---

## 12. Employee Salary and Bonus Calculator

Write the algorithm and draw the flowchart for a program that inputs an
employee's monthly salary and years of service, calculates a bonus of
**10%** for employees with 5 or more years of service and **5%** for
others, then displays the bonus and total salary.

### ✔ Pseudocode


### ✔ Flowchart

---

## 13. Mobile Data Usage Monitor

Write the algorithm and draw the flowchart for a program that inputs a
user's monthly data limit and data usage, then displays whether the user
has exceeded the limit or how much data remains.

### ✔ Pseudocode


### ✔ Flowchart

---

## 14. Login System (Maximum 3 Attempts)

Create an algorithm and flowchart for a login system that allows a user
up to 3 attempts to enter the correct password. Display **"Access
Granted"** if the password is correct; otherwise display **"Account
Locked"** after 3 failed attempts.

### ✔ Pseudocode


### ✔ Flowchart

---

## 15. Store Checkout with Multiple Items

Write the algorithm and draw the flowchart for a program that inputs the
number of items purchased, calculates the total purchase amount using a
loop, and applies a **15% discount** if the total exceeds 5000 SEK.

### ✔ Pseudocode


### ✔ Flowchart

---

## 16. Electricity Bill Calculator

Write the algorithm and draw the flowchart for a program that inputs the
number of electricity units consumed and calculates the total bill using
the following rates: first 100 units at 1.5 SEK per unit, next 200
units at 2.0 SEK per unit, and all remaining units at 3.0 SEK per unit.

### ✔ Pseudocode


### ✔ Flowchart

---
