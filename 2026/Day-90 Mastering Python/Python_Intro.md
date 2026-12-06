# Learn Programming by Building a Coffee Shop App

### A step-by-step course using Python on a Rocky Linux 9 VM

Based on the video *"I Wish Someone Explained Programming to Me Like This"* (Cloud X Berry).

## What We Are Building, and Why

**The app:** an ordering app for a coffee shop. A customer picks a latte, chooses two of them, and taps pay. The server works out the real total, charges for it, and saves the order.

**Why one app?** Most tutorials explain one term at a time (variables, functions, objects, compilers...) and rarely show how they connect. In this course, **every idea shows up at the moment the app needs it**. Each concept solves a problem that the previous one created.

**Why Python on Rocky Linux 9?** Python reads almost like English, so students can focus on the ideas. Rocky Linux 9 is a real server operating system, so students also learn what it takes to run an app on a server, which is exactly where "server-side" code lives.

**The ideas do not change between languages.** Python, Java, JavaScript, C# and Go write them differently, but the ideas are the same. When students pick up a new language later, they should ask: *"How does this language write a variable, a function, an object, a list?"*

### Course map

| Lesson | Problem the app has | Concept | Video chapters |
|---|---|---|---|
| 1 | We need a place to write and run code | Python, the interpreter, the VM | 3 |
| 2 | The app must store drink, price, quantity, paid | Data types | 4, 5 |
| 3 | The price is needed in many places; tax must never change | Variables, constants, static vs dynamic typing | 6, 7 |
| 4 | We must work out the bill | Operators | 8 |
| 5 | Every order needs the same math | Functions | 9 |
| 6 | Too many loose boxes | Objects | 10 |
| 7 | One order holds many items | Arrays (lists), nesting | 11 |
| 8 | The computer cannot read our code | Compilers, interpreters, JIT, transpilers, high vs low level | 12, 13 |
| 9 | Where does each piece of code run? | Client vs server, build the web app with Flask | 14 |
| 10 | Share the project | GitHub | 15 |

### Prerequisites

- A Rocky Linux 9 VM per student with a `sudo` user
- Network access from the VM (for `dnf` and `pip`)
- SSH or console access, and a browser on the host machine
- Basic comfort typing commands in a terminal

---

## Lesson 1: Set Up the VM and Install Python

> **What we are building:** nothing yet. We are preparing a workshop.
>
> **Why:** a computer only understands **machine code**, long patterns of 1s and 0s. Programming languages were made for *people*. A separate tool translates our readable instructions into machine code. For Python, that tool is the **interpreter**, so first we install it.

### Step 1: Update the system

```bash
sudo dnf update -y
```

### Step 2: Install Python and pip

Rocky Linux 9 ships Python 3.9.

```bash
sudo dnf install -y python3 python3-pip
python3 --version
```

> Optional: for a newer version run `sudo dnf install -y python3.11` and use `python3.11`.

### Step 3: Create the project folder and a virtual environment

A virtual environment keeps this project's packages separate from the rest of the system.

```bash
mkdir -p ~/coffee-app
cd ~/coffee-app
python3 -m venv venv
source venv/bin/activate
```

Your prompt now starts with `(venv)`. Run `source venv/bin/activate` again whenever you open a new terminal. `deactivate` leaves it.

### Step 4: Talk to the interpreter

```bash
python
```

```python
>>> 2 + 2
4
>>> print("Hello, Rocky Linux!")
Hello, Rocky Linux!
>>> exit()
```

The interpreter read each line, translated it, and ran it immediately.

### Step 5: Run a file

```bash
nano hello.py
```

```python
print("Hello, coffee shop!")
```

Save with `Ctrl+O`, Enter, then exit with `Ctrl+X`.

```bash
python hello.py
```

### Syntax

Every language has its own rules for how you write things: which words it understands, where parentheses go, how a line ends. These rules are called **syntax**, the grammar of the language. Try breaking it on purpose:

```python
print("Hello, coffee shop!"
```

Python reports a `SyntaxError`. Reading error messages is a core skill.

**Check for understanding:** Who is a programming language for, the human or the computer?

---

## Lesson 2: Data Types

> **What we are building:** the information for one coffee order.
>
> **Why:** the app has to deal with *data*: the drink is a latte, the price is $4.50, the quantity is 2, and the order is not paid yet. These are not all the same kind of value, and the computer cares about the difference.

Create `types_demo.py`:

```python
drink = "Latte"        # string: text
quantity = 2           # integer: whole number
price = 4.50           # float: number with a decimal point
paid = False           # boolean: only True or False

print(type(drink))
print(type(quantity))
print(type(price))
print(type(paid))
```

Run it with `python types_demo.py`.

| Type | Example | Used for |
|---|---|---|
| String | `"Latte"` | text |
| Integer | `2` | counts |
| Float | `4.50` | decimals |
| Boolean | `True` / `False` | yes-or-no questions. An order cannot be half paid |

### Mistake 1: a number in quotes is text

Add these lines and run again:

```python
print("2" + "2")      # joins text: 22
print("2" * 3)        # repeats text: 222
print("2" + 2)        # TypeError: Python refuses
```

Some languages give an error here, others give a strange result. The type changes **how the computer treats the value**.

### Mistake 2: floats are not exact

```python
print(0.1 + 0.2)      # 0.30000000000000004
```

Floats cannot store every decimal exactly. That is fine for a temperature, **not for money**. Real payment systems store prices as whole numbers of cents, so we will store `450`, not `4.50`.

```python
price_cents = 450
```

**Exercise:** Create a variable for each property of a muffin order, then print its `type()`.

---

## Lesson 3: Variables, Constants, and Typing

> **What we are building:** the price and tax settings for the app.
>
> **Why:** the app needs the price in many places (menu, total, receipt). We do not want to retype it everywhere, so we put it in a named box. Some values must never change while the app runs, such as sales tax.

Create `variables_demo.py`:

```python
price_cents = 450
print(price_cents)

price_cents = 475      # the shop raised the price: the value varies
print(price_cents)

TAX_PERCENT = 8        # a constant: we agree never to change this
```

- A **variable** is a named box whose value can vary.
- A **constant** is a named box you fill once and then only read.

> **Honest note:** many languages lock constants (Java `final`, JavaScript `const`). Python does not stop you, so Python programmers write constants in `UPPER_CASE` as a promise to each other. Python's `typing.Final` lets tools warn about changes, but Python itself will not.

### Static vs dynamic typing

Can a box hold any type of data, or only one?

```python
quantity = 2
quantity = "two"       # Python allows this
print(type(quantity))
```

| | Static typing | Dynamic typing |
|---|---|---|
| Languages | Java, C, Go | Python, JavaScript |
| Rule | You declare the type; the box only holds that type | The type belongs to the **value**, not the box |
| Strength | Mistakes are caught early, before the program runs | Quick to write, great for small programs |

Neither is better; it is a trade-off. Large teams often move toward static types as their code grows.

**Exercise:** Change `TAX_PERCENT` later in the file. Python lets you. Why might that be dangerous in a big app?

---

## Lesson 4: Operators

> **What we are building:** the first bill calculation.
>
> **Why:** data on its own does not do anything. We still have to work out the bill, and for that we use *operators*.

Create `operators_demo.py`:

```python
price_cents = 450
quantity = 2
TAX_PERCENT = 8

subtotal = price_cents * quantity       # 900
tax = subtotal * TAX_PERCENT // 100     # 72  (// divides and drops the remainder)
total = subtotal + tax                  # 972

print(subtotal, tax, total)
```

- `+ - * /` add, subtract, multiply, divide. `//` is whole-number division.
- A **single `=`** means "store this value in this box". The right side is worked out first.
- A **double `==`** asks "are these equal?". Mixing them up is one of the most common beginner bugs.

```python
print(total == 972)     # True
print(total > 2000)     # False: comparisons give back a boolean
print((1 + 2) * 3)      # 9
print(1 + 2 * 3)        # 7: parentheses change the answer
```

Take operators away and you could not add, compare, or store anything.

**Exercise:** What is the total for 3 mochas at 500 cents? Check it by hand first.

---

## Lesson 5: Functions

> **What we are building:** `calculate_total`, the one piece of billing code every order will use.
>
> **Why:** we can work out one bill, but every customer needs a bill. Copying the same math to 50 places means fixing 50 places when the tax changes. We write the steps once, name them, and reuse them.

Create `functions_demo.py`:

```python
TAX_PERCENT = 8


def calculate_total(price_cents, quantity):
    subtotal = price_cents * quantity
    tax = subtotal * TAX_PERCENT // 100
    return subtotal + tax


print(calculate_total(450, 2))    # 972
print(calculate_total(500, 1))    # 540
print(calculate_total(300, 3))    # 972
```

| Word | Meaning | In our code |
|---|---|---|
| Function | A named set of instructions, like a recipe card | `calculate_total` |
| Parameters | The empty slots | `price_cents`, `quantity` |
| Arguments | The real values you fill the slots with | `450` and `2` |
| Calling | Running the function | `calculate_total(450, 2)` |
| Return value | The one result handed back, like a receipt | `972` |

As soon as Python reaches `return`, the function stops. Not every function has to return something:

```python
def show_receipt(total_cents):
    print(f"Total: ${total_cents / 100:.2f}")


show_receipt(calculate_total(450, 2))
```

`show_receipt` does its job and finishes; it gives nothing back. Parameters only exist while the function is running, and each call starts fresh.

**Exercise:** Write `add_tip(total_cents, tip_percent)` that returns the total with a tip.

---

## Lesson 6: Objects

> **What we are building:** an `Order` that keeps everything about one order together.
>
> **Why:** drink, price, quantity and paid are all separate boxes, but they belong to one thing, the order. With 100 orders a day we would have 400 loose boxes and no idea which price goes with which drink.

An **object** groups related data and related actions into one unit. The data inside is called **properties**; the actions it can do are called **methods**. A property is a variable that lives inside an object, and a method is a function that lives inside an object.

### Step 1: A simple object (a Python dictionary)

Create `objects_demo.py`:

```python
order = {
    "drink": "Latte",
    "price_cents": 450,
    "quantity": 2,
    "paid": False,
}

print(order["drink"])
order["paid"] = True
```

### Step 2: Add methods with a class

A **class** is a blueprint for making objects.

```python
TAX_PERCENT = 8


class Order:
    def __init__(self, customer_name, drink, price_cents, quantity):
        self.customer_name = customer_name    # properties
        self.drink = drink
        self.price_cents = price_cents
        self.quantity = quantity
        self.paid = False

    def total(self):
        subtotal = self.price_cents * self.quantity
        return subtotal + subtotal * TAX_PERCENT // 100

    def pay(self):                            # a method
        self.paid = True

    def cancel(self):                         # another method
        self.quantity = 0


sam = Order("Sam", "Latte", 450, 2)
sarah = Order("Sarah", "Latte", 450, 2)

sam.pay()
print(sam.paid)      # True
print(sarah.paid)    # False: each object keeps its own data
```

Two orders can look exactly the same but still be different orders. Paying for Sam's does not pay for Sarah's.

> **Design question to teach:** "What things does my app need to keep track of?" Here: orders, customers, and menu items. Those usually become your objects.

**Exercise:** Add a `describe()` method that returns text such as `"Sam: 2 x Latte"`.

---

## Lesson 7: Arrays (Lists)

> **What we are building:** an order that can hold many items, with a receipt.
>
> **Why:** customers do not always order one thing. They may want a latte, a muffin, and a bottle of water. Properties called `item1`, `item2`, `item3` break the moment someone orders 7 or 12 things. We need a list.

An **array** keeps values in order. In Python it is called a **list**. Each value is an **element**. Going through the elements one by one is called **iterating**.

Create `order.py`:

```python
TAX_PERCENT = 8


def money(cents):
    return f"${cents / 100:.2f}"


class Order:
    def __init__(self, customer):
        self.customer = customer     # an object inside the object
        self.items = []              # an array inside the object
        self.paid = False

    def add_item(self, name, price_cents, quantity=1):
        self.items.append({
            "name": name,
            "price_cents": price_cents,
            "quantity": quantity,
        })

    def subtotal(self):
        total = 0
        for item in self.items:                    # iterating
            total = total + item["price_cents"] * item["quantity"]
        return total

    def total(self):
        sub = self.subtotal()
        return sub + sub * TAX_PERCENT // 100

    def print_receipt(self):
        print(f"Receipt for {self.customer['name']}")
        for item in self.items:
            line = item["price_cents"] * item["quantity"]
            print(f"  {item['quantity']} x {item['name']:<10} {money(line)}")
        print(f"  Total (incl. {TAX_PERCENT}% tax): {money(self.total())}")


order = Order({
    "name": "Sam",
    "email": "sam@example.com",
    "card": {"last4": "4242"},
})
order.add_item("Latte", 450, 2)
order.add_item("Muffin", 350)
order.add_item("Water", 200)
order.print_receipt()
```

Run `python order.py`.

### Objects inside objects inside objects

Look at the shape of the data:

- The **order** is an object
  - it holds an **array** of items, and each item is an object
  - it holds a **customer** object
    - which holds a **card** object

This is completely normal. A car has an engine, the engine has pistons, and each piston has its own parts. Programs copy that same shape: small, simple pieces grouped into bigger ones. A big program looks much less scary this way.

**Exercise:** Add a `remove_item(name)` method, or print the number of items in the order.

---

## Lesson 8: How Does the Computer Run Our Code?

> **What we are building:** nothing new. We look at what happens to the code we have written.
>
> **Why:** remember the problem from the start: the computer cannot read our code, only machine code. Something must translate. There are a few ways to do it.

| Translator | How it works | Examples | Trade-offs |
|---|---|---|---|
| **Compiler** | Translates the whole program to machine code *ahead of time* | C, C++, Go, Rust | Fast to run; catches many mistakes early; needs a separate build per processor and OS |
| **Interpreter** | Reads and runs code step by step | Python | Change a line and rerun at once; same code runs on any machine with the interpreter; usually slower; some mistakes only show when that line is reached |
| **JIT compiler** | Starts interpreted, then compiles the parts used again and again | JavaScript (V8 engine), Java | Fast code where it matters |
| **Transpiler** | Turns one human-readable language into another | TypeScript to JavaScript | Write in the better language; the platform runs the output |

Whether a language is "compiled" or "interpreted" is really about the **tool that runs it**, not the language. JavaScript was only interpreted in the 1990s; today it is JIT compiled.

### See it on your VM

Python first turns your code into **byte code**, a simpler form, and then runs that step by step. You can look at it:

```bash
python -c "import dis; dis.dis(compile('total = price * quantity', 'demo', 'exec'))"
```

Python also saves byte code for imported modules:

```bash
python -c "import order"
ls __pycache__
```

You will see a `.pyc` file: that is the byte code.

### High-level vs low-level

- **High-level** languages are close to how people think (Python, JavaScript, Java, C#). You write `total = price * quantity` and never think about the processor.
- **Low-level** languages are close to the hardware (assembly). Each line is roughly one instruction for one kind of processor.
- Our coffee app is high-level. Low-level code shows up in firmware or parts of an operating system. Low-level does not mean worse; it means closer to the machine.

**Check for understanding:** Why does a program compiled on a Windows Intel laptop not run on an Apple chip, while Python code usually does?

---

## Lesson 9: Client vs Server, the Coffee Shop Web App

> **What we are building:** the real app. A customer picks a drink and quantity in the browser and taps **Pay**. The server works out the real total and saves the order.
>
> **Why:** some code runs on the customer's phone or laptop (the **client**) and some runs on a machine we control (the **server**). Where code runs matters for security: anything sent to the client can be seen and changed. So **the client shows, the server decides**.

### What each part does

| Part | Runs where | Job |
|---|---|---|
| **HTML** | Browser | Describes structure: a heading, a list of drinks, a pay button. A *markup* language, not a programming language |
| **CSS** | Browser | Describes style: colors, fonts, layout. It cannot make decisions |
| **JavaScript** | Browser (client side) | The logic on the page: updates the total instantly when the quantity changes |
| **Python (Flask)** | Our VM (server side) | Looks up the real prices, calculates the total, saves the order |

### Step 1: Install Flask

With `(venv)` active:

```bash
cd ~/coffee-app
pip install flask
```

### Step 2: Create `app.py`

```python
from flask import Flask, jsonify, render_template_string, request

app = Flask(__name__)

TAX_PERCENT = 8

# The real prices live on the SERVER, in cents.
MENU = {
    "Latte": 450,
    "Mocha": 500,
    "Espresso": 300,
}

orders = []   # kept in memory; cleared when the server restarts


def calculate_total(price_cents, quantity):
    subtotal = price_cents * quantity
    tax = subtotal * TAX_PERCENT // 100
    return subtotal + tax


PAGE = """
<!doctype html>
<html>
<head>
  <title>Coffee Shop</title>
  <style>
    body { font-family: sans-serif; max-width: 420px; margin: 2rem auto; }
    select, input, button { font-size: 1rem; margin: 0.3rem 0; }
    #result { font-weight: bold; margin-top: 1rem; }
  </style>
</head>
<body>
  <h1>Coffee Shop</h1>

  <label>Drink:
    <select id="drink">
      {% for name, price in menu.items() %}
        <option value="{{ name }}">{{ name }} - ${{ "%.2f"|format(price / 100) }}</option>
      {% endfor %}
    </select>
  </label><br>
  <label>Quantity: <input id="qty" type="number" value="1" min="1" max="20"></label>

  <p>Total shown: <span id="total"></span></p>
  <button id="pay">Pay</button>
  <p id="result"></p>

  <script>
    // Client-side JavaScript: it only SHOWS a helpful total.
    const MENU = {{ menu|tojson }};
    const TAX_PERCENT = {{ tax_percent }};

    function dollars(cents) { return "$" + (cents / 100).toFixed(2); }

    function showTotal() {
      const price = MENU[document.getElementById("drink").value];
      const qty = parseInt(document.getElementById("qty").value) || 0;
      const subtotal = price * qty;
      const total = subtotal + Math.floor(subtotal * TAX_PERCENT / 100);
      document.getElementById("total").textContent = dollars(total);
    }

    document.getElementById("drink").addEventListener("change", showTotal);
    document.getElementById("qty").addEventListener("input", showTotal);
    showTotal();

    document.getElementById("pay").addEventListener("click", async () => {
      // We send ONLY the drink name and quantity, never the price.
      const response = await fetch("/pay", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          drink: document.getElementById("drink").value,
          quantity: parseInt(document.getElementById("qty").value),
        }),
      });
      const data = await response.json();
      document.getElementById("result").textContent = response.ok
        ? "Payment successful! Order #" + data.id + ": " + dollars(data.total_cents)
        : "Error: " + data.error;
    });
  </script>
</body>
</html>
"""


@app.route("/")
def home():
    return render_template_string(PAGE, menu=MENU, tax_percent=TAX_PERCENT)


@app.route("/pay", methods=["POST"])
def pay():
    data = request.get_json(silent=True) or {}
    drink = data.get("drink")
    try:
        quantity = int(data.get("quantity", 0))
    except (TypeError, ValueError):
        quantity = 0

    # Server-side checks: never trust what the browser sends.
    if drink not in MENU or not 1 <= quantity <= 20:
        return jsonify({"error": "Invalid order"}), 400

    # The SERVER looks up the real price and decides the total.
    total = calculate_total(MENU[drink], quantity)
    order = {
        "id": len(orders) + 1,
        "drink": drink,
        "quantity": quantity,
        "total_cents": total,
        "paid": True,
    }
    orders.append(order)
    return jsonify(order)


@app.route("/orders")
def list_orders():
    return jsonify(orders)


if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

Notice how many lesson ideas are in this file:

| Idea | Where |
|---|---|
| Data types | strings, integers, booleans in `order` |
| Constant | `TAX_PERCENT` |
| Operators | `*`, `//`, `+` in `calculate_total` |
| Function | `calculate_total`, `home`, `pay` |
| Object | `order`, and `MENU` as a lookup of name to price |
| Array | `orders`, a list of order objects |
| Interpreter | Python runs this file |
| Client side | the HTML, CSS and JavaScript in `PAGE` |
| Server side | the Python routes `/pay` and `/orders` |

### Step 3: Run it

```bash
python app.py
```

### Step 4: Open the firewall

Rocky Linux's firewall blocks port 5000 by default. In a second terminal:

```bash
sudo firewall-cmd --add-port=5000/tcp --permanent
sudo firewall-cmd --reload
```

### Step 5: Browse to the app

```bash
ip -4 addr show
```

On your host machine, open `http://<VM-IP>:5000`, pick a Latte with quantity 2, and click **Pay**. You should see a total of $9.72. Visit `/orders` to see the saved orders.

### Step 6: Try to cheat the app (why the server decides)

Customers can open the browser's developer tools and change the JavaScript. Try it:

1. Press `F12`, open the **Console**, and type `MENU["Latte"] = 1`.
2. Change the quantity. The *displayed* total drops to almost nothing.
3. Click **Pay**. The payment still charges $9.72 for 2 lattes, because the server ignores the browser's idea of the price.

You can also send a fake price straight to the server from the VM:

```bash
curl -X POST -H "Content-Type: application/json" \
  -d '{"drink": "Latte", "quantity": 2, "price": 1}' \
  http://localhost:5000/pay
```

The `price` field is ignored. The server looked up the real price itself.

**Rules to remember**

- **The client shows, the server decides.** The client can show a total to be helpful; the server decides what is charged.
- Anything sent to the client can be read and changed.
- Secrets (database passwords, payment keys, private business rules) belong on the server, never in code sent to the browser.

> `host="0.0.0.0"` makes the server reachable from other machines. Flask's built-in server is for learning, not production.

### Extension challenges

1. Add a drink to `MENU` and watch it appear in the browser.
2. Let the customer order several items at once (use a list of items, as in Lesson 7).
3. Add a `/orders` page that shows a nicely formatted table.
4. Add a size option that changes the price on the server.

---

## Lesson 10: Recap and Publish on GitHub

### Recap: each idea solved a problem

1. The computer only understands 1s and 0s, so we used a language made for people.
2. We had values, so we needed **data types**.
3. We needed those values in many places, so we used **variables and constants**.
4. We had to work out a bill, so we used **operators**.
5. We repeated the same steps, so we wrapped them in a **function**.
6. We had too many loose boxes, so we grouped them into **objects**.
7. One order held many items, so we used an **array**.
8. A **compiler, interpreter, or JIT** turned it all into machine code.
9. Part ran in the browser (**client**). The part that handled money stayed on the **server**.

The basics feel overwhelming only because they look like unrelated words. Each one solves a problem that the one before it created.

### Publish to GitHub

```bash
sudo dnf install -y git
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

cd ~/coffee-app
printf "venv/\n__pycache__/\n" > .gitignore
pip freeze > requirements.txt
git init
git add .
git commit -m "Coffee shop app"
```

Create an empty repository on GitHub, then:

```bash
git branch -M main
git remote add origin https://github.com/<your-username>/coffee-app.git
git push -u origin main
```

GitHub does not accept account passwords for `git push`. Use a personal access token or an SSH key.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `python: command not found` | Activate the venv, or use `python3` |
| `pip: command not found` | `sudo dnf install -y python3-pip` |
| `SyntaxError` | Check parentheses, quotes, and colons at the line mentioned (or the one before) |
| `IndentationError` | Python needs consistent indentation (4 spaces) inside functions and loops |
| Browser cannot reach the app | Check the firewall step and that the server is running on `0.0.0.0` |
| `Address already in use` | Another copy is running. Stop it with `Ctrl+C` |
| `ModuleNotFoundError: flask` | Activate the venv, then `pip install flask` |
| Changes do not appear | Stop and restart `python app.py` |

## Instructor Notes

- Start every lesson by reading the **What we are building** and **Why** box aloud, and connect it to the problem from the previous lesson.
- Have students type the code themselves rather than paste it.
- Pair students for Lesson 9 so one can drive while the other debugs.
- If VMs are on a private network, students may need bridged networking or port forwarding to reach port 5000 from the host.
- Two details from the video worth discussing: strict vs loose typing are used inconsistently by people, so prefer **static vs dynamic**; and "compiled vs interpreted" describes the *tool*, not the language.
