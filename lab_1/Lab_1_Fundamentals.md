# Lab 1: Python Fundamentals
## Variables, Input/Output & Conditional Statements

---

## 📋 Quick Syntax Reference

### 1. **Variables & Data Types**
Variables store data. Python automatically detects the type:

```python
# Syntax: variable_name = value
name = "Alice"          # String (text)
age = 25                # Integer (whole number)
height = 5.9            # Float (decimal number)
is_active = True        # Boolean (True/False)

# Type conversion
num_text = "42"
num = int(num_text)     # Convert string to integer
text = str(100)         # Convert number to string
decimal = float("3.14") # Convert to decimal
```

**Common Errors:**
- `NameError`: Using a variable before defining it
- Forgetting quotes for strings: `"hello"` not `hello`

---

### 2. **Input & Output**
Taking input and displaying output:

```python
# Syntax: input(prompt_message)
name = input("What is your name? ")  # Always returns a STRING

# Syntax: print(value1, value2, ...)
print("Hello, " + name)              # Concatenation with +
print(f"Hello, {name}!")             # f-string (modern, cleaner)
print("Age:", age)                   # Multiple values with comma
```

**Key Points:**
- `input()` ALWAYS returns a string, even for numbers
- Use `int(input(...))` to get a whole number
- Use `float(input(...))` to get a decimal number
- f-strings are the modern way: `f"Value is {x}"`

---

### 3. **Conditional Statements (if, elif, else)**
Make decisions based on conditions:

```python
# Syntax:
if condition1:
    # code runs if condition1 is True
elif condition2:
    # code runs if condition1 is False AND condition2 is True
else:
    # code runs if all above conditions are False

# Examples:
if age >= 18:
    print("Adult")
elif age >= 13:
    print("Teen")
else:
    print("Child")
```

**Comparison Operators:**
- `==` equal to
- `!=` not equal to
- `>` greater than
- `<` less than
- `>=` greater than or equal
- `<=` less than or equal

**Logical Operators:**
- `and` both must be True
- `or` at least one must be True
- `not` reverses the condition

**Important:** Once one condition is True, the rest are skipped!

---

## 🎯 Practice Problems

### **Q1: Print a Greeting**

Write a program that asks for a user's name and prints a personalized greeting.

**Topics:** Variables, Input/Output, String Concatenation

```python
name = input("Enter your name: ")
print("Hello, " + name + "! Welcome to Python.")
```

**How it works:** 
- `input()` pauses the program to wait for the user to type something and press Enter
- It always captures the data as a string (text)
- `print()` displays the output to the screen
- `+` joins (concatenates) strings together

**Test it:**
- Input: "Alice" → Output: "Hello, Alice! Welcome to Python."
- Input: "Bob" → Output: "Hello, Bob! Welcome to Python."

---

### **Q2: Add Two Numbers**

Write a program that takes two numbers from the user and prints their sum.

**Topics:** Variables, Input/Output, Type Conversion, Arithmetic

```python
num1 = int(input("Enter first number: "))
num2 = int(input("Enter second number: "))
sum_result = num1 + num2
print("The sum is:", sum_result)
```

**How it works:** 
- `input()` returns a string
- We must wrap it in `int()` to convert to an integer
- Without `int()`, adding "5" and "3" would give "53" (text concatenation)
- The `+` operator then performs mathematical addition

**Test it:**
- Input: 5, 3 → Output: "The sum is: 8"
- Input: 100, 200 → Output: "The sum is: 300"

**💡 Beginner Tip:** Always convert input to the right type!

---

### **Q3: Calculate the Area of a Rectangle**

Write a program to calculate the area of a rectangle given its length and width.

**Topics:** Variables, Arithmetic Operations, Floats

```python
length = 5.5
width = 3.0
area = length * width
print("Area of the rectangle:", area)
```

**How it works:**
- Variables can store decimals, known as `float` (floating-point numbers)
- The `*` operator multiplies the two values
- Python automatically handles decimal math

**Expected Output:** "Area of the rectangle: 16.5"

**Try modifying it:**
- Ask the user for length and width using `input()`
- Calculate area for different shapes (triangle: `area = 0.5 * base * height`)

---

### **Q4: Swap Two Variables**

Write a program that swaps the values of two variables without using a temporary third variable.

**Topics:** Variables, Tuple Unpacking

```python
a = 10
b = 20
a, b = b, a  # Swap!
print("a is now:", a)
print("b is now:", b)
```

**How it works:**
- Python evaluates the right side first: `(b, a)` becomes `(20, 10)` as a tuple
- Then assigns them to the left side: `a = 20`, `b = 10`
- This happens all in one step!

**Expected Output:**
```
a is now: 20
b is now: 10
```

**Traditional way (using a temp variable):**
```python
a = 10
b = 20
temp = a
a = b
b = temp
```

---

### **Q5: Check Positive, Negative, or Zero**

Write a program to check if a number is positive, negative, or zero.

**Topics:** Conditional Statements, Comparison Operators

```python
num = int(input("Enter a number: "))

if num > 0:
    print("Positive")
elif num < 0:
    print("Negative")
else:
    print("Zero")
```

**How it works:**
- Python evaluates conditions from top to bottom
- **As soon as one condition is True, its code block runs and Python skips the rest**
- If `num > 0` is true, the `elif` and `else` are never checked

**Test cases:**
- Input: 5 → "Positive"
- Input: -3 → "Negative"
- Input: 0 → "Zero"

---

### **Q6: Even or Odd**

Write a program to check if a given number is even or odd.

**Topics:** Conditional Statements, Modulo Operator

```python
number = 15

if number % 2 == 0:
    print("Even number")
else:
    print("Odd number")
```

**How it works:**
- The modulo operator (`%`) returns the **remainder** after division
- If a number divided by 2 leaves a remainder of 0, it's even
- Otherwise, it's odd

**Examples:**
- 10 % 2 = 0 (even)
- 7 % 2 = 1 (odd)
- 100 % 2 = 0 (even)

**Bonus:** Use this to find multiples: `if num % 5 == 0: print("Multiple of 5")`

---

### **Q7: Find the Largest of Three Numbers**

Write a program to find the largest among three numbers.

**Topics:** Conditional Statements, Logical Operators (and)

```python
a = 10
b = 25
c = 15

if a >= b and a >= c:
    print(a, "is the largest")
elif b >= a and b >= c:
    print(b, "is the largest")
else:
    print(c, "is the largest")
```

**How it works:**
- The `and` operator requires **both conditions to be True**
- We check if `a` is >= both `b` AND `c`
- If not, we check `b`
- If neither works, `c` must be largest

**Test cases:**
- a=10, b=25, c=15 → "25 is the largest"
- a=50, b=25, c=15 → "50 is the largest"

**Simpler way (one-liner):**
```python
print(max(a, b, c), "is the largest")
```

---

### **Q8: Simple Grade Calculator**

Assign a letter grade based on a numeric score.

**Topics:** Conditional Statements, Chained if-elif

```python
score = 85

if score >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
else:
    print("Grade: F")
```

**How it works:**
- Order matters! Test highest score first
- Because execution stops at the first True statement
- A score of 85: `85 >= 90` is False, but `85 >= 80` is True → Grade B
- The `score >= 70` check is skipped

**Test cases:**
- 95 → "Grade: A"
- 85 → "Grade: B"
- 75 → "Grade: C"
- 60 → "Grade: F"

**💡 Beginner Tip:** Put the highest/strictest condition first!

---

### **Q9: Temperature Checker**

Check if temperature is cold, cool, warm, or hot.

**Topics:** Conditional Statements, Multiple Comparisons

```python
temp = int(input("Enter temperature in Celsius: "))

if temp < 0:
    print("❄️ Freezing!")
elif temp < 15:
    print("🧊 Cold")
elif temp < 25:
    print("😊 Nice and cool")
else:
    print("☀️ Hot!")
```

**How it works:**
- Each condition is checked in order
- Non-overlapping ranges ensure clear categories

**Test cases:**
- -5 → "❄️ Freezing!"
- 10 → "🧊 Cold"
- 20 → "😊 Nice and cool"
- 30 → "☀️ Hot!"

---

### **Q10: Password Strength Checker**

Check if a password is strong enough.

**Topics:** Conditional Statements, String Operations, Logical Operators

```python
password = input("Enter a password: ")

if len(password) >= 8:
    print("✅ Strong password")
elif len(password) >= 6:
    print("⚠️ Medium password")
else:
    print("❌ Weak password (too short)")
```

**How it works:**
- `len()` returns the number of characters in a string
- We use simple length checks to classify strength

**Test cases:**
- "hello" → "❌ Weak password (too short)"
- "python123" → "✅ Strong password"
- "pass" → "❌ Weak password (too short)"

**Advanced version:**
```python
password = input("Enter a password: ")

has_uppercase = any(c.isupper() for c in password)
has_lowercase = any(c.islower() for c in password)
has_digit = any(c.isdigit() for c in password)

if len(password) >= 8 and has_uppercase and has_lowercase and has_digit:
    print("✅ Very Strong!")
elif len(password) >= 6:
    print("⚠️ Medium")
else:
    print("❌ Weak")
```

---

## 💡 Tips for Success

1. **Type Conversion is Key:** Always convert `input()` to the correct type
2. **Indentation Matters:** Python uses spaces (4 per level) to define code blocks
3. **Test Multiple Cases:** Don't just test the "happy path"
4. **Read Error Messages:** They tell you exactly what went wrong
5. **Use Print Statements:** Add `print()` calls to debug and understand your code
6. **Naming Variables:** Use clear names like `user_age` not `a`

## 🚨 Common Mistakes to Avoid

| ❌ Wrong | ✅ Correct | Issue |
|---------|-----------|-------|
| `name = input()` then `print(name + 5)` | `age = int(input()); print(age + 5)` | Can't add string + number |
| `if score >= 90: print("A")` (no colon) | `if score >= 90:` | Missing colon causes error |
| `if x = 5:` | `if x == 5:` | Use `==` for comparison, `=` for assignment |
| `if 5 < x < 10` (usually) | `if x > 5 and x < 10:` | Some shortcuts work but be explicit |

---

## 📚 Extra Practice

Try creating:
1. A program that asks for 3 test scores and prints the average
2. A simple BMI calculator (weight in kg / height² in meters)
3. A discount calculator (if purchase > $50, apply 10% discount)
4. A login validator (check username and password)

Good luck! 🚀
