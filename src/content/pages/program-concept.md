---
layout: page
title: "Programming Basics"
description: "Core programming ideas in one short Python script about buying coffee."
permalink: /program-concept
---

Most scripts are built from the same few ideas. Here they are in one short program that works out how much coffee you can afford. ☕

```python
import logging

logging.basicConfig(level=logging.INFO, format="%(levelname)s: %(message)s")

COFFEE_PRICE = 2.50


def cups_i_can_buy(budget, price):
    """Return how many cups the budget covers."""
    cups = 0
    while budget >= price:
        budget -= price
        cups += 1
        logging.debug("Bought cup %d, %.2f left", cups, budget)
    return cups


try:
    budget = float(input("Coffee budget: "))
except ValueError:
    logging.error("Please enter a number, like 10 or 7.50")
else:
    cups = cups_i_can_buy(budget, COFFEE_PRICE)
    if cups >= 3 and COFFEE_PRICE < 3:
        print(f"{cups} cups. Time for a coffee break!")
    elif cups > 0:
        print(f"{cups} cup(s) coming up.")
    else:
        print("Not today. Water it is.")
```

## What each part does

| Idea | In the script |
| :--- | :--- |
| **Import** | `import logging` loads code from another module |
| **Variable** | `COFFEE_PRICE = 2.50` gives a value a name |
| **Function** | `cups_i_can_buy()` is a reusable block with inputs and a result |
| **Loop** | `while` repeats until the money runs out |
| **Condition** | `if`, `elif`, and `else` choose a path |
| **Compound condition** | `and` needs both sides to be true |
| **Error handling** | `try` and `except` deal with bad input without crashing |
| **Logging** | `logging.debug()` shows what happened inside |

## Try it

1. Save it as `coffee.py` and run `python3 coffee.py`.
2. Enter a word instead of a number and see which line runs.
3. Change `logging.INFO` to `logging.DEBUG` to watch the loop work.
