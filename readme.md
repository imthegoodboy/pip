Sure. The images contain the practical AI lab programs. Below is the code organized neatly **Question-wise**.

# Question 1

## Implement and Demonstrate Depth First Search Algorithm on Water Jug Problem

```python
from collections import defaultdict

# jug1 and jug2 contain the capacities
jug1, jug2, aim = 4, 3, 2

# Initialize dictionary with default value False
visited = defaultdict(lambda: False)

def waterJugSolver(amt1, amt2):

    if (amt1 == aim and amt2 == 0) or (amt2 == aim and amt1 == 0):
        print(amt1, amt2)
        return True

    if visited[(amt1, amt2)] == False:
        print(amt1, amt2)
        visited[(amt1, amt2)] = True

        return (
            waterJugSolver(0, amt2) or
            waterJugSolver(amt1, 0) or
            waterJugSolver(jug1, amt2) or
            waterJugSolver(amt1, jug2) or
            waterJugSolver(
                amt1 + min(amt2, (jug1 - amt1)),
                amt2 - min(amt2, (jug1 - amt1))
            ) or
            waterJugSolver(
                amt1 - min(amt1, (jug2 - amt2)),
                amt2 + min(amt1, (jug2 - amt2))
            )
        )

    else:
        return False

print("Steps:")
waterJugSolver(0, 0)
```

---

# Question 2

## Implement and Demonstrate Best First Search Algorithm on Missionaries-Cannibals Problem Using Python

```python
print("\n")
print("Game Start!\nNow the task is to move all of them to right side of the river")

print("""
Rules:
1. The boat can carry at most two people
2. If cannibals outnumber missionaries on either side, missionaries will be eaten
3. The boat cannot cross the river empty
""")

# Initial values
LM = 3   # Left Missionaries
LC = 3   # Left Cannibals
RM = 0   # Right Missionaries
RC = 0   # Right Cannibals
k = 0    # Attempt Counter

def display():
    print("\n")

    print("Left Side: ", end="")
    for i in range(LM):
        print("M ", end="")
    for i in range(LC):
        print("C ", end="")

    print("| Boat |", end=" ")

    print("Right Side: ", end="")
    for i in range(RM):
        print("M ", end="")
    for i in range(RC):
        print("C ", end="")

    print("\n")

def is_invalid():
    if (LM > 0 and LC > LM) or (RM > 0 and RC > RM):
        return True
    return False

print("Initial State:")
display()

try:
    while True:

        # LEFT TO RIGHT
        while True:
            print("Left -> Right travel")
            uM = int(input("Enter number of Missionaries: "))
            uC = int(input("Enter number of Cannibals: "))

            if uM == 0 and uC == 0:
                print("Empty travel not allowed. Re-enter.")
            elif (uM + uC) <= 2 and (LM - uM) >= 0 and (LC - uC) >= 0:
                break
            else:
                print("Invalid move. Re-enter.")

        LM -= uM
        LC -= uC
        RM += uM
        RC += uC
        k += 1

        display()

        if is_invalid():
            print("Cannibals eat missionaries! You Lost!")
            break

        if RM == 3 and RC == 3:
            print("🎉 You won the Game!")
            print("Total Attempts:", k)
            break

        # RIGHT TO LEFT
        while True:
            print("Right -> Left travel")
            uM = int(input("Enter number of Missionaries: "))
            uC = int(input("Enter number of Cannibals: "))

            if uM == 0 and uC == 0:
                print("Empty travel not allowed. Re-enter.")
            elif (uM + uC) <= 2 and (RM - uM) >= 0 and (RC - uC) >= 0:
                break
            else:
                print("Invalid move. Re-enter.")

        LM += uM
        LC += uC
        RM -= uM
        RC -= uC
        k += 1

        display()

        if is_invalid():
            print("Cannibals eat missionaries! You Lost!")
            break

except ValueError:
    print("Invalid input! Please enter numbers only.")
```

---

# Question 3

## Contact Management Application Using A* Search and AO* Search Algorithms

### A* Search

```python
def aStarAlgo(start_node, stop_node):

    open_set = set(start_node)
    closed_set = set()

    g = {}
    parents = {}

    g[start_node] = 0
    parents[start_node] = start_node

    while len(open_set) > 0:
        n = None

        for v in open_set:
            if n is None or g[v] + heuristic(v) < g[n] + heuristic(n):
                n = v

        if n == stop_node or graph_nodes[n] is None:
            pass
        else:
            for (m, weight) in get_neighbors(n):
                if m not in open_set and m not in closed_set:
                    open_set.add(m)
                    parents[m] = n
                    g[m] = g[n] + weight
                else:
                    if g[m] > g[n] + weight:
                        g[m] = g[n] + weight
                        parents[m] = n

                        if m in closed_set:
                            closed_set.remove(m)
                            open_set.add(m)

        if n is None:
            print("Path does not exist!")
            return None

        if n == stop_node:
            path = []

            while parents[n] != n:
                path.append(n)
                n = parents[n]

            path.append(start_node)
            path.reverse()

            print("Path found: {}".format(path))
            return path

        open_set.remove(n)
        closed_set.add(n)

    print("Path does not exist!")
    return None
```

### AO* Search

```python
class Graph:

    def __init__(self, graph_dict=None, heuristic=None):
        self.graph = graph_dict or {}
        self.heuristic = heuristic or {}

    def get_neighbors(self, node):
        return self.graph.get(node, [])

    def get_heuristic(self, node):
        return self.heuristic.get(node, float('inf'))


def ao_star(graph, start):

    open_list = set([start])
    closed_list = set()
    solution_graph = {}

    def recur_ao_star(node):

        if node in closed_list:
            return solution_graph[node]

        neighbors = graph.get_neighbors(node)

        if not neighbors:
            solution_graph[node] = (0, None)
            closed_list.add(node)
            return solution_graph[node]

        min_cost = float('inf')
        best_path = None

        for path, cost in neighbors:

            total_cost = cost
            sub_path = []

            for sub_node in path:
                sub_cost, _ = recur_ao_star(sub_node)
                total_cost += sub_cost
                sub_path.append(sub_node)

            if total_cost < min_cost:
                min_cost = total_cost
                best_path = sub_path

        solution_graph[node] = (min_cost, best_path)
        closed_list.add(node)

        return solution_graph[node]

    recur_ao_star(start)
    return solution_graph


if __name__ == "__main__":

    graph = {
        'A': [(['B', 'C'], 1), (['D'], 5)],
        'B': [(['E'], 3)],
        'C': [(['E'], 1)],
        'D': [(['G'], 2)],
        'E': [(['G'], 5)],
        'G': []
    }

    heuristic = {
        'A': 6,
        'B': 2,
        'C': 2,
        'D': 4,
        'E': 0,
        'G': 0
    }

    g = Graph(graph, heuristic)
    solution = ao_star(g, 'A')

    print("Solution Graph:")
    for node, (cost, path) in solution.items():
        print(f"Node: {node}, Cost: {cost}, Path: {path}")
```

---

# Question 4

## Solve 8-Queens Problem with Suitable Assumptions

```python
N = 8
board = [[0] * N for _ in range(N)]

def print_solution(board):
    for row in board:
        print(' '.join('Q' if x else '.' for x in row))

def is_safe(board, row, col):

    for i in range(col):
        if board[row][i] == 1:
            return False

    for i, j in zip(range(row, -1, -1), range(col, -1, -1)):
        if board[i][j] == 1:
            return False

    for i, j in zip(range(row, N, 1), range(col, -1, -1)):
        if board[i][j] == 1:
            return False

    return True

def solve_nq_util(board, col):

    if col >= N:
        return True

    for i in range(N):

        if is_safe(board, i, col):
            board[i][col] = 1

            if solve_nq_util(board, col + 1):
                return True

            board[i][col] = 0

    return False

def solve_nq():

    if not solve_nq_util(board, 0):
        print("Solution does not exist")
        return False

    print_solution(board)
    return True

solve_nq()
```

---

# Question 5

## Implementation of TSP Using Heuristic Approach

```python
from sys import maxsize
from itertools import permutations

V = 4

def travellingSalesmanProblem(graph, s):

    vertex = []

    for i in range(V):
        if i != s:
            vertex.append(i)

    min_path = maxsize

    next_permutation = permutations(vertex)

    for i in next_permutation:

        current_pathweight = 0

        k = s
        for j in i:
            current_pathweight += graph[k][j]
            k = j

        current_pathweight += graph[k][s]

        min_path = min(min_path, current_pathweight)

    return min_path

if __name__ == "__main__":

    graph = [
        [0, 10, 15, 20],
        [10, 0, 35, 25],
        [15, 35, 0, 30],
        [20, 25, 30, 0]
    ]

    s = 0

    print(travellingSalesmanProblem(graph, s))
```

---

# Question 6

## Implementation of Problem Solving Strategy Using Forward Chaining

```python
class ForwardChaining:

    def __init__(self, rules, facts):
        self.rules = rules
        self.facts = set(facts)

    def apply_rules(self):

        while True:
            new_facts = set()

            for antecedent, consequent in self.rules:
                if antecedent.issubset(self.facts):
                    new_facts.add(consequent)

            if not new_facts.difference(self.facts):
                break

            self.facts.update(new_facts)

    def get_facts(self):
        return self.facts


rules = [
    ({"has_fur(tiger)"}, "mammal(tiger)"),
    ({"has_feathers(penguin)", "lays_eggs(penguin)"}, "bird(penguin)"),
    ({"lays_eggs(sparrow)", "has_feathers(sparrow)"}, "bird(sparrow)"),
    ({"has_fur(cat)"}, "mammal(cat)")
]

initial_facts = {
    "has_fur(tiger)",
    "has_feathers(penguin)",
    "lays_eggs(penguin)",
    "lays_eggs(sparrow)",
    "has_fur(cat)"
}

fc = ForwardChaining(rules, initial_facts)
fc.apply_rules()

print("Derived Facts:", fc.get_facts())
```

---

# Question 6 (Alternative)

## Implementation Using Backward Chaining

```python
class BackwardChaining:

    def __init__(self, rules, facts):
        self.rules = rules
        self.facts = set(facts)

    def is_fact(self, fact):

        if fact in self.facts:
            return True

        for antecedent, consequent in self.rules:

            if consequent == fact:
                if all(self.is_fact(ant) for ant in antecedent):
                    self.facts.add(fact)
                    return True

        return False


rules = [
    ({"has_fur(tiger)"}, "mammal(tiger)"),
    ({"has_feathers(penguin)", "lays_eggs(penguin)"}, "bird(penguin)"),
    ({"lays_eggs(sparrow)", "has_feathers(sparrow)"}, "bird(sparrow)"),
    ({"has_fur(cat)"}, "mammal(cat)")
]

initial_facts = {
    "has_fur(tiger)",
    "has_feathers(penguin)",
    "lays_eggs(penguin)",
    "lays_eggs(sparrow)",
    "has_fur(cat)"
}

goals = [
    "mammal(tiger)",
    "bird(penguin)",
    "bird(sparrow)",
    "mammal(cat)"
]

bc = BackwardChaining(rules, initial_facts)

for goal in goals:
    if bc.is_fact(goal):
        print(f"Goal {goal} can be derived from the facts.")
    else:
        print(f"Goal {goal} cannot be derived from the facts.")
```

---

# Question 7

## Implement Resolution Principle on FOPL Related Problems

```python
def negation(literal):
    """Returns the negation of a literal."""
    if literal.startswith("~"):
        return literal[1:]
    else:
        return "~" + literal


def resolve(clause1, clause2):
    """Performs resolution on two clauses."""
    resolvents = []

    for literal1 in clause1:
        for literal2 in clause2:
            if literal1 == negation(literal2):

                resolvent = [
                    lit for lit in (clause1 + clause2)
                    if lit != literal1 and lit != literal2
                ]

                resolvents.append(resolvent)

    return resolvents


def resolve_all(clauses):
    """Performs resolution on all possible pairs of clauses."""

    new_clauses = set()

    for i, clause1 in enumerate(clauses):
        for clause2 in clauses[i + 1:]:
            new_clauses.update(resolve(clause1, clause2))

    return new_clauses


def resolution(kb):
    """Determines satisfiability of the knowledge base."""

    clauses = [clause.split("||") for clause in kb]

    while True:

        new_clauses = resolve_all(clauses)

        if not new_clauses:
            return "Satisfiable"

        if any([] in clause for clause in new_clauses):
            return "Unsatisfiable"

        clauses.extend(new_clauses)


knowledge_base = [
    "P || Q || ~R",
    "~P || R",
    "~Q || R",
    "~R || ~P || Q"
]

result = resolution(knowledge_base)
print(result)
```

---

# Question 8

## Implement Any Game and Demonstrate Game Playing Strategies

You can use **Tic-Tac-Toe with Minimax Algorithm** (commonly accepted in AI Lab practicals). If you want, I can also provide the complete Python code for Question 8 in the same record format.
