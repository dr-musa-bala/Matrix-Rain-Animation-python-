# Matrix Rain Animation (Python)

A simple terminal-based animation inspired by the iconic “Matrix rain” effect.
This project demonstrates how to combine basic Python concepts—loops, lists, randomness, and timing—into a small visual simulation.

---

## 📌 Overview

This program prints a continuously updating stream of random `0` and `1` characters in the terminal. Each column behaves independently, randomly starting and stopping short “streams” of binary digits.

It’s a great beginner project for understanding:

* State management using lists
* Infinite loops and animation
* Random events
* Time delays
* Printing formatted output in Python

---

## 🎥 What It Looks Like

When you run the script, you’ll see something like this in your terminal:

```
  1   01     1   0   10    1
   01  1  0   10    01   0
  1   0  1     1   0   1
   10    01  1   01   1
```

Each column randomly starts a stream of binary digits that lasts a few frames before stopping.

---

## 🛠️ Requirements

* Python 3.x
* A terminal or command prompt

No external libraries are required. Only built-in Python modules are used:

* `random`
* `time`
* `sys`

---

## 🚀 How to Run

1. Clone this repository:

```bash
git clone https://github.com/your-username/matrix-rain-python.git
cd matrix-rain-python
```

2. Run the script:

```bash
python matrix_rain.py
```

3. Stop the program at any time with:

```text
Ctrl + C
```

---

## 📂 Project Structure

```
matrix-rain-python/
│
├── matrix_rain.py   # Main Python script
└── README.md        # Project documentation
```

---

## 🧠 How It Works

### 1) Screen Width

```python
WIDTH = 70
```

This controls how many columns the animation has.
Each column prints either a space or a `0`/`1`.

---

### 2) State Representation

```python
columns = [0] * WIDTH
```

This creates a list of counters—one per column.

Each value means:

* `0` → this column is inactive (prints a space)
* `> 0` → this column is active
  (prints a binary digit and counts down each frame)

Example:

```python
columns = [0, 0, 6, 0, 2, 0, 0, 9]
```

Here:

* Column 2 will print for 6 more frames
* Column 4 will print for 2 more frames
* Column 7 will print for 9 more frames

---

### 3) Infinite Animation Loop

```python
while True:
```

The program runs forever until interrupted.

Each loop iteration prints **one row** of the animation.

---

### 4) Randomly Starting Streams

```python
if random.random() < 0.02:
    columns[i] = random.randint(4, 14)
```

* Each column has a 2% chance per frame to start a new stream.
* When a stream starts, it lasts between 4 and 14 frames.

---

### 5) Printing Each Column

```python
if columns[i] == 0:
    print(' ', end='')
else:
    print(random.choice([0, 1]), end='')
    columns[i] -= 1
```

* If the column is inactive → print a space
* If active → print `0` or `1` and decrement the counter

---

### 6) Frame Delay

```python
time.sleep(0.1)
```

Pauses 0.1 seconds between rows to make the animation visible.

---

### 7) Graceful Exit

```python
except KeyboardInterrupt:
    sys.exit()
```

Allows the program to exit cleanly when `Ctrl + C` is pressed.

---

## 📌 Full Source Code

```python
import random, sys, time

WIDTH = 70  # The number of columns

try:
    # For each column, when the counter is 0, no stream is shown.
    # Otherwise, it acts as a counter for how many times a 1 or 0
    # should be displayed in that column.
    columns = [0] * WIDTH

    while True:
        # Loop over each column:
        for i in range(WIDTH):
            if random.random() < 0.02:
                # Restart a stream counter on this column.
                # The stream length is between 4 and 14 characters long.
                columns[i] = random.randint(4, 14)

            # Print a character in this column:
            if columns[i] == 0:
                # Change this ' ' to '.' to see the empty spaces:
                print(' ', end='')
            else:
                # Print a 0 or 1:
                print(random.choice([0, 1]), end='')
                columns[i] -= 1  # Decrement the counter for this column.

        print()  # Print a newline at the end of the row of columns.
        time.sleep(0.1)  # Each row pauses for one tenth of a second.

except KeyboardInterrupt:
    sys.exit()  # When Ctrl-C is pressed, end the program.
```

---

## 🧪 Customization Ideas

You can easily tweak the behavior:

### Change Screen Width

```python
WIDTH = 100
```

---

### Make Streams Longer or Shorter

```python
columns[i] = random.randint(8, 20)
```

---

### Make Streams More or Less Frequent

```python
if random.random() < 0.05:
```

---

### Use Letters Instead of 0 and 1

```python
import string
print(random.choice(string.ascii_uppercase), end='')
```

---

### Slow Down or Speed Up the Animation

```python
time.sleep(0.2)  # slower
time.sleep(0.05) # faster
```

---

## 🎯 Learning Goals

This project helps reinforce:

* Using lists as state containers
* Modeling a system as **state + update rules**
* Creating terminal animations
* Working with randomness and time delays
* Thinking in terms of frames and simulation loops

---

## 📜 License

This project is open source and free to use, modify, and distribute.

---

## 🙌 Acknowledgments

Inspired by classic terminal “Matrix rain” effects and beginner-friendly Python animation exercises.

---
I built  this to further consolidate my knowledge on python fundamentals.
Dr. musa


