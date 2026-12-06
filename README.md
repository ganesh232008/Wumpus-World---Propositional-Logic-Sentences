# Wumpus World Propositional Logic & Model Validation

# Name: L Ganesh Kanna

# Register No: 212225230072

## Aim
To develop four propositional logic sentences representing the rules of a \(4 \times 4\) Wumpus World using at least four logical operators (\(\neg, \land, \lor, \iff, \implies\)), and to validate these sentences against the given Wumpus World model both manually and programmatically.

---

## Procedure
1. **Define Propositional Symbols:** Map the grid coordinates \((x, y)\) where \(x, y \in \{1, 2, 3, 4\}\) to the given symbols:
   * \(P_{x,y}\): Pit at \((x, y)\)
   * \(B_{x,y}\): Breeze at \((x, y)\)
   * \(W_{x,y}\): Wumpus at \((x, y)\)
   * \(S_{x,y}\): Stench at \((x, y)\)
   * \(G_{x,y}\): Glitter/Gold at \((x, y)\)
   * \(OK_{x,y}\): Safe square at \((x, y)\)
2. **Formulate Logic Sentences:** Construct four distinct propositional logic rules governing the environment using four different logical operators:
   * Negation (\(\neg\))
   * Conjunction (\(\land\))
   * Disjunction (\(\lor\))
   * Biconditional (\(\iff\)) / Implication (\(\implies\))
3. **Analyze the Target Model:** Extract the exact facts (positions of Pits, Wumpus, Breeze, Stench, Gold, and Safe squares) from the second \(4 \times 4\) grid.
4. **Validate Sentences:** Substitute the truth values from the model into each propositional sentence to verify that every sentence evaluates to **True**.
5. **Implement & Execute Code:** Write a Python script to encode the model and evaluate the propositional formulas automatically.

---

## 3. Answer: Propositional Logic Sentences & Manual Validation

### Ground Truth from the Given Model
* **Pits (\(P\)):** \((3,1), (3,3), (4,4)\)
* **Breeze (\(B\)):** \((2,1), (4,1), (3,2), (2,3), (4,3), (3,4)\)
* **Wumpus (\(W\)):** \((1,3)\)
* **Stench (\(S\)):** \((1,2), (2,3), (1,4)\)
* **Gold (\(G\)):** \((2,3)\)
* **Safe Squares (\(OK\)):** Any square without a Pit and without a Wumpus (e.g., \((1,1), (2,1), (1,2), (2,2)\)).

---

### Sentence 1: Initial Safe State (Uses \(\neg\) and \(\land\))
* **Rule:** The starting square \((1,1)\) contains neither a Pit nor the Wumpus.
* **Logic Sentence:**
  \[R_1: \neg P_{1,1} \land \neg W_{1,1}\]
* **Validation:**
  * In the model, \((1,1)\) has no Pit (\(P_{1,1} = \text{False}\)) and no Wumpus (\(W_{1,1} = \text{False}\)).
  * \(\neg(\text{False}) \land \neg(\text{False}) \equiv \text{True} \land \text{True} = \mathbf{\text{True}}\) ✅

---

### Sentence 2: Breeze and Adjacent Pits (Uses \(\iff\) and \(\lor\))
* **Rule:** A square has a Breeze if and only if at least one adjacent square contains a Pit. Evaluating at \((2,1)\):
* **Logic Sentence:**
  \[R_2: B_{2,1} \iff (P_{1,1} \lor P_{2,2} \lor P_{3,1})\]
* **Validation:**
  * In the model, \((2,1)\) has a Breeze (\(B_{2,1} = \text{True}\)).
  * Adjacent squares: \(P_{1,1} = \text{False}\), \(P_{2,2} = \text{False}\), and \(P_{3,1} = \text{True}\).
  * \(\text{True} \iff (\text{False} \lor \text{False} \lor \text{True}) \equiv \text{True} \iff \text{True} = \mathbf{\text{True}}\) ✅

---

### Sentence 3: Stench and Adjacent Wumpus (Uses \(\iff\) and \(\lor\))
* **Rule:** A square has a Stench if and only if at least one adjacent square contains the Wumpus. Evaluating at \((1,2)\):
* **Logic Sentence:**
  \[R_3: S_{1,2} \iff (W_{1,1} \lor W_{2,2} \lor W_{1,3})\]
* **Validation:**
  * In the model, \((1,2)\) has a Stench (\(S_{1,2} = \text{True}\)).
  * Adjacent squares: \(W_{1,1} = \text{False}\), \(W_{2,2} = \text{False}\), and \(W_{1,3} = \text{True}\).
  * \(\text{True} \iff (\text{False} \lor \text{False} \lor \text{True}) \equiv \text{True} \iff \text{True} = \mathbf{\text{True}}\) ✅

---

### Sentence 4: Safe Square Condition (Uses \(\implies\), \(\neg\), and \(\land\))
* **Rule:** If a square has neither a Pit nor a Wumpus, then it is a Safe (\(OK\)) square. Evaluating at \((2,2)\):
* **Logic Sentence:**
  \[R_4: (\neg P_{2,2} \land \neg W_{2,2}) \implies OK_{2,2}\]
* **Validation:**
  * In the model, \((2,2)\) has no Pit (\(P_{2,2} = \text{False}\)), no Wumpus (\(W_{2,2} = \text{False}\)), and is safe (\(OK_{2,2} = \text{True}\)).
  * \((\neg\text{False} \land \neg\text{False}) \implies \text{True} \equiv \text{True} \implies \text{True} = \mathbf{\text{True}}\) ✅

---

## Coding (Python Implementation)

```python
# Wumpus World 4x4 Model Representation
# Coordinates are (x, y) where x is column (1-4) and y is row (1-4)

pits = {(3, 1), (3, 3), (4, 4)}
breezes = {(2, 1), (4, 1), (3, 2), (2, 3), (4, 3), (3, 4)}
wumpus = {(1, 3)}
stenches = {(1, 2), (2, 3), (1, 4)}
gold = {(2, 3)}


# Helper predicates
def P(x, y):
    return (x, y) in pits


def B(x, y):
    return (x, y) in breezes


def W(x, y):
    return (x, y) in wumpus


def S(x, y):
    return (x, y) in stenches


def OK(x, y):
    return not P(x, y) and not W(x, y)


# Logical Operators
def iff(a, b):
    return a == b


def implies(a, b):
    return (not a) or b


# Four Propositional Logic Sentences
r1 = (not P(1, 1)) and (not W(1, 1))
r2 = iff(B(2, 1), (P(1, 1) or P(2, 2) or P(3, 1)))
r3 = iff(S(1, 2), (W(1, 1) or W(2, 2) or W(1, 3)))
r4 = implies((not P(2, 2)) and (not W(2, 2)), OK(2, 2))

# Display Validation Results
rules = [
    ("R1: ~P(1,1) ^ ~W(1,1)", r1),
    ("R2: B(2,1) <=> (P(1,1) v P(2,2) v P(3,1))", r2),
    ("R3: S(1,2) <=> (W(1,1) v W(2,2) v W(1,3))", r3),
    ("R4: (~P(2,2) ^ ~W(2,2)) => OK(2,2)", r4),
]

print("--- Wumpus World Propositional Logic Validation ---")
for rule_str, result in rules:
    print(f"{rule_str:<45} | Valid: {result}")
```

---

## Output

<img width="1561" height="101" alt="image" src="https://github.com/user-attachments/assets/4f26d55f-102b-4f36-b016-28953bef5cef" />

## Result
Thus, four propositional logic sentences representing the rules of the \(4 \times 4\) Wumpus World were successfully formulated using four logical operators (\(\neg, \land, \lor, \iff, \implies\)) and validated against the given Wumpus World model both manually and programmatically, with all sentences evaluating to **True**.
