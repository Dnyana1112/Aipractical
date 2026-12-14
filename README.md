# Aipractical
Slip 1
Q.1) Python program that demonstrates the hill climbing algorithm to find the maximum of a mathematical function. (For example f(x)=-x^2+4x)
def f(x):
    return -x**2 + 4*x
def hill_climbing(start_x, step_size=0.1, max_iterations=100):
    current_x = start_x
    current_val = f(current_x)
    for i in range(max_iterations):
        next_right = current_x + step_size
        next_left = current_x - step_size
        val_right = f(next_right)
        val_left = f(next_left)
        if val_right > current_val and val_right >= val_left:
            current_x = next_right
            current_val = val_right
        elif val_left > current_val and val_left > val_right:
            current_x = next_left
            current_val = val_left
        else:
            break
    return current_x, current_val
if __name__ == "__main__":
    start = float(input("Enter starting value of x: "))
    best_x, max_val = hill_climbing(start)
    print("Maximum value found at x =", round(best_x, 2))
    print("Maximum value f(x) =", round(max_val, 2))
















Q.2) Write a Python program to implement Depth First Search algorithm. Refer the following graph as an Input for the program. [Initial node = 1, Goal node = 8]
(Taken directly from Notebook Page 11-12, Slip 1)
graph = {
    1: [3, 2],
    2: [1, 4, 5],
    3: [7, 6, 1],
    4: [2, 8],
    5: [2, 8],
    6: [3, 8],
    7: [8, 3],
    8: [4, 5, 6, 7]
}

visited = set()

def dfs(visited, graph, node, goal):
    if node not in visited:
        print(node)
        visited.add(node)
        if node == goal:
            return True
        for neighbour in graph[node]:
            if dfs(visited, graph, neighbour, goal):
                return True
    return False

print("Path found by DFS:")
dfs(visited, graph, 1, 8)
















Slip 2
Q.1) Write a python program to generate Calendar for the given month and year?
(Taken directly from Notebook Page 3, Slip 2, 12)
import calendar
year = int(input("Enter year: "))
month = int(input("Enter month: "))
print(calendar.month(year, month))

Q.2) Write a Python program to implement Depth First Search algorithm. Refer the following graph as an Input for the program. [Initial node = 1, Goal node = 7]
(Taken directly from Notebook Page 12-13, Slip 2)
graph = {
    1: [2, 3],
    2: [4],
    3: [2],
    4: [5, 6],
    5: [3, 7],
    6: [],
    7: [6]
}

visited = set()

def dfs(visited, graph, node, goal):
    if node not in visited:
        print(node)
        visited.add(node)
        if node == goal:
            return True
        for neighbour in graph[node]:
            if dfs(visited, graph, neighbour, goal):
                return True
    return False

print("Path found by DFS:")
dfs(visited, graph, 1, 7)








Slip 3
Q.1) Write a python program to remove punctuations from the given string?
(Taken directly from Notebook Page 4, Slip 3, 21)
punctuations = '''!()-[]{};:'"\,<>./?@#$%^&*_~'''

my_str = input("Enter a string: ")

no_punct = ""
for char in my_str:
    if char not in punctuations:
        no_punct = no_punct + char

print(no_punct)

Q.2) Write a Python program to implement Depth First Search algorithm. Refer the following graph as an Input for the program. [Initial node = 2, Goal node = 7]
(Taken directly from Notebook Page 10-11, Slip 3)
graph = {
    1: [2, 3, 4],
    2: [1, 4, 5],
    3: [1, 4],
    4: [1, 2, 3, 7],
    5: [2, 6, 7],
    6: [5, 7],
    7: [4, 5, 6]
}

visited = set()

def dfs(visited, graph, node, goal):
    if node not in visited:
        print(node)
        visited.add(node)
        if node == goal:
            return True
        for neighbour in graph[node]:
            if dfs(visited, graph, neighbour, goal):
                return True
    return False

print("Path found by DFS:")
dfs(visited, graph, 2, 7)

Slip 4
Q.1) Write a program to implement Hangman game using python.
(Taken directly from Notebook Page 28)
import random

words = ["python", "computer", "science", "programming", "hangman", "artificial", "intelligence"]
word = random.choice(words)
guessed = ["_"] * len(word)
attempts = 6

while attempts > 0 and "_" in guessed:
    print(" ".join(guessed))
    guess = input("Enter a letter: ").lower()
    if guess in word:
        for i, ch in enumerate(word):
            if ch == guess:
                guessed[i] = guess
    else:
        attempts -= 1
        print("Wrong! Attempts left:", attempts)

if "_" not in guessed:
    print("You win! The word was:", word)
else:
    print("You lose! The word was:", word)






















Q.2) Write a Python program to implement Breadth First Search algorithm. Refer the following graph as an Input for the program. [Initial node = 1, Goal node = 8]
(Taken directly from Notebook Page 14-15, Slip 4)
graph = {
    1: [2, 3],
    2: [1, 4, 5],
    3: [1, 6, 7],
    4: [2, 8],
    5: [2, 8],
    6: [3, 8],
    7: [3, 8],
    8: [4, 5, 6, 7]
}

visited = []

def bfs(visited, graph, node, goal):
    queue = []
    queue.append(node)
    while queue:
        s = queue.pop(0)
        if s not in visited:
            visited.append(s)
            print(s)
            if s == goal:
                return True
            for neighbour in graph[s]:
                queue.append(neighbour)
    return False

print("Path found by BFS:")
bfs(visited, graph, 1, 8)














Slip 5
Q.1) Write a python program to implement Lemmatization using NLTK
import nltk
from nltk.stem import WordNetLemmatizer
from nltk.tokenize import word_tokenize
nltk.download("punkt")
nltk.download("wordnet")
text = "The children are playing with the toys and the cats are running fast"
lemmatizer = WordNetLemmatizer()
words = word_tokenize(text)
lemmatized = [lemmatizer.lemmatize(w) for w in words]
print("Original:", text)
print("Lemmatized:", " ".join(lemmatized))
Q.2) Write a Python program to implement Breadth First Search algorithm. Refer the following graph as an Input for the program. [Initial node = 1, Goal node = 8]
graph = {
    1: [2, 4],
    2: [3],
    3: [4, 5, 6],
    4: [2],
    5: [7, 8],
    6: [8],
    7: [8],
    8: []
}
visited = []
def bfs(visited, graph, node, goal):
    queue = []
    queue.append(node)
    while queue:
        s = queue.pop(0)
        if s not in visited:
            visited.append(s)
            print(s)
            if s == goal:
                return True
            for neighbour in graph[s]:
                queue.append(neighbour)
    return False
print("Path found by BFS:")
bfs(visited, graph, 1, 8)

Slip 6
Q.1) Write a python program to remove stop words for a given passage from a text file using NLTK?
(Taken directly from Notebook Page 27)
import nltk
from nltk.corpus import stopwords
from nltk.tokenize import word_tokenize
nltk.download("punkt")
nltk.download("stopwords")
text = open("input.txt", "r", encoding="utf-8").read()
words = word_tokenize(text)
filtered = [w for w in words if w.lower() not in stopwords.words("english")]
print("Original:", text)
print("Without stopwords:", " ".join(filtered))
Q.2) Write a Python program to implement Breadth First Search algorithm. Refer the following graph as an Input for the program. [Initial node = 1, Goal node = 8]
(Note: In the Slip 6 diagram, the nodes are numbered 1 to 7 with Goal node = 7, matching Notebook Page 13-14. Here is the exact code from your notebook for that graph)
graph = {
    1: [2, 3, 4],
    2: [1, 4, 5],
    3: [1, 4],
    4: [1, 2, 3, 7],
    5: [2, 6, 7],
    6: [5, 7],
    7: [4, 5, 6]
}
visited = []
def bfs(visited, graph, node, goal):
    queue = []
    queue.append(node)
    while queue:
        s = queue.pop(0)
        if s not in visited:
            visited.append(s)
            print(s)
            if s == goal:
                return True
            for neighbour in graph[s]:
                queue.append(neighbour)
    return False
print("Path found by BFS:")
bfs(visited, graph, 1, 7)

Slip 7
Q.1) Write a python program implement tic-tac-toe using alpha beta pruning
(Written using the notebook's board and is_victory structure combined with Alpha-Beta pruning)
import math
board = [' ' for n in range(9)]
def print_board():
    row1 = "| {} | {} | {} |".format(board[0], board[1], board[2])
    row2 = "| {} | {} | {} |".format(board[3], board[4], board[5])
    row3 = "| {} | {} | {} |".format(board[6], board[7], board[8])
    print()
    print(row1)
    print(row2)
    print(row3)
    print()
def is_victory(icon):
    if (board[0] == icon and board[1] == icon and board[2] == icon) or \
       (board[3] == icon and board[4] == icon and board[5] == icon) or \
       (board[6] == icon and board[7] == icon and board[8] == icon) or \
       (board[0] == icon and board[3] == icon and board[6] == icon) or \
       (board[1] == icon and board[4] == icon and board[7] == icon) or \
       (board[2] == icon and board[5] == icon and board[8] == icon) or \
       (board[0] == icon and board[4] == icon and board[8] == icon) or \
       (board[2] == icon and board[4] == icon and board[6] == icon):
        return True
    else:
        return False
def is_draw():
    if ' ' not in board:
        return True
    else:
        return False
def minimax(depth, maximizingPlayer, alpha, beta):
    if is_victory("O"):
        return 1
    if is_victory("X"):
        return -1
    if is_draw():
        return 0
    if maximizingPlayer:
        best = -math.inf
        for i in range(9):
            if board[i] == ' ':
                board[i] = "O"
                val = minimax(depth + 1, False, alpha, beta)
                board[i] = ' '
                best = max(best, val)
                alpha = max(alpha, best)
                if beta <= alpha:
                    break
        return best
    else:
        best = math.inf
        for i in range(9):
            if board[i] == ' ':
                board[i] = "X"
                val = minimax(depth + 1, True, alpha, beta)
                board[i] = ' '
                best = min(best, val)
                beta = min(beta, best)
                if beta <= alpha:
                    break
        return best
def ai_move():
    best_val = -math.inf
    best_move = -1
    for i in range(9):
        if board[i] == ' ':
            board[i] = "O"
            move_val = minimax(0, False, -math.inf, math.inf)
            board[i] = ' '
            if move_val > best_val:
                best_move = i
                best_val = move_val
    board[best_move] = "O"
while True:
    print_board()
    choice = int(input("Enter your move from 1-9: ").strip())
    if board[choice - 1] == ' ':
        board[choice - 1] = "X"
    else:
        print("That space is taken!")
        continue
    if is_victory("X"):
        print_board()
        print("X Wins! Congratulations!")
        break
    elif is_draw():
        print_board()
        print("It's a draw!")
        break
    ai_move()
    if is_victory("O"):
        print_board()
        print("O Wins! Congratulations!")
        break
    elif is_draw():
        print_board()
        print("It's a draw!")
        break
Slip 7
Q.2) Write a Python program to implement Simple Chatbot.
(Taken directly from Notebook Page 6-7, Slip 7, 10, 22)
import random
def simple_chatbot():
    print("Hello! I am a simple chatbot. Type 'exit' to end the chatbot")
    while True:
        user_input = input("You: ")
        if user_input.lower() == 'exit':
            print("Goodbye!")
            break
        if "hello" in user_input.lower():
            print("Chatbot: Hi there!")
        elif "how are you" in user_input.lower():
            print("Chatbot: I am just a program, but I am doing well. Thanks for asking!")
        elif "what is your name" in user_input.lower():
            print("Chatbot: My name is Chatbot. Nice to meet you!")
        else:
            responses = ["I don't understand your language",
                         "Tell me more",
                         "How can I explain?"]
            random_response = random.choice(responses)
            print(f"Chatbot: {random_response}")

if __name__ == "__main__":
    simple_chatbot()















































Slip 8
Q.1) Write a Python program to accept a string. Find and print the number of upper case alphabets and lower case alphabets.
s = input("Enter String: ")
upper = 0
lower = 0

for char in s:
    if char.isupper():
        upper += 1
    elif char.islower():
        lower += 1

print("Upper case:", upper)
print("Lower case:", lower)
Q.2) Write a Python program to solve tic-tac-toe problem.
board = [' ' for n in range(9)]

def print_board():
    row1 = "| {} | {} | {} |".format(board[0], board[1], board[2])
    row2 = "| {} | {} | {} |".format(board[3], board[4], board[5])
    row3 = "| {} | {} | {} |".format(board[6], board[7], board[8])

    print()
    print(row1)
    print(row2)
    print(row3)
    print()

def player_move(icon):
    if icon == "X":
        number = 1
    elif icon == "O":
        number = 2
    print("Your turn player {}".format(number))
    choice = int(input("Enter your move from 1-9: ").strip())
    if board[choice - 1] == ' ':
        board[choice - 1] = icon
    else:
        print()
        print("That space is taken!")

def is_victory(icon):
    if (board[0] == icon and board[1] == icon and board[2] == icon) or \
       (board[3] == icon and board[4] == icon and board[5] == icon) or \
       (board[6] == icon and board[7] == icon and board[8] == icon) or \
       (board[0] == icon and board[3] == icon and board[6] == icon) or \
       (board[1] == icon and board[4] == icon and board[7] == icon) or \
       (board[2] == icon and board[5] == icon and board[8] == icon) or \
       (board[0] == icon and board[4] == icon and board[8] == icon) or \
       (board[2] == icon and board[4] == icon and board[6] == icon):
        return True
    else:
        return False

def is_draw():
    if " " not in board:
        return True
    else:
        return False

while True:
    print_board()
    player_move("X")
    print_board()
    if is_victory("X"):
        print("X Wins! Congratulations!")
        break
    elif is_draw():
        print("It's a draw!")
        break
    player_move("O")
    if is_victory("O"):
        print_board()
        print("O Wins! Congratulations!")
        break









Slip 9
Q.1) Write python program to solve 8 puzzle problem using A algorithm*
import heapq
goal = [[1, 2, 3], [4, 5, 6], [7, 8, 0]]
def manhattan(state):
    dist = 0
    for i in range(3):
        for j in range(3):
            val = state[i][j]
            if val != 0:
                gx, gy = divmod(val - 1, 3)
                dist += abs(gx - i) + abs(gy - j)
    return dist
def find_blank(state):
    for i in range(3):
        for j in range(3):
            if state[i][j] == 0:
                return i, j
def solve(start):
    pq = [(manhattan(start), 0, start, [])]
    seen = set()
    while pq:
        f, g, state, path = heapq.heappop(pq)
        if state == goal:
            return path + [state]
        t = tuple(tuple(r) for r in state)
        if t in seen:
            continue
        seen.add(t)
        x, y = find_blank(state)
        for dx, dy in [(-1, 0), (1, 0), (0, -1), (0, 1)]:
            nx, ny = x + dx, y + dy
            if 0 <= nx < 3 and 0 <= ny < 3:
                new = [r[:] for r in state]
                new[x][y], new[nx][ny] = new[nx][ny], new[x][y]
                heapq.heappush(pq, (g + 1 + manhattan(new), g + 1, new, path + [state]))
def show(s):
    for r in s:
        print(r)
    print()
start = [[1, 2, 3], [4, 0, 6], [7, 5, 8]]
sol = solve(start)
if sol:
    print("Solved in", len(sol) - 1, "moves")
    for i, s in enumerate(sol):
        print("Step", i)
        show(s)
else:
    print("No solution")
Q.2) Write a Python program to solve water jug problem. 2 jugs with capacity 5 gallon and 7 gallon are given with unlimited water supply respectively. The target to achieve is 4 gallon of water in second jug.
from collections import deque
def water_jug_path(cap1, cap2, target):
    start = (0, 0)
    queue = deque([start])
    visited = set([start])
    parent = {start: None}
    action = {start: "Start"}
    while queue:
        x, y = queue.popleft()
        if y == target:
            path = []
            node = (x, y)
            while node is not None:
                path.append((node, action[node]))
                node = parent[node]
            path.reverse()
            print("\nStep-by-step solution:")
            for step, (state, act) in enumerate(path):
                print(f"Step {step}: {act} -> {state}")
            return True
        next_moves = [
            ((cap1, y), "Fill Jug1"),
            ((x, cap2), "Fill Jug2"),
            ((0, y), "Empty Jug1"),
            ((x, 0), "Empty Jug2"),
            ((x - min(x, cap2 - y), y + min(x, cap2 - y)), "Pour Jug1 -> Jug2"),
            ((x + min(y, cap1 - x), y - min(y, cap1 - x)), "Pour Jug2 -> Jug1")
        ]
        for state, act in next_moves:
            if state not in visited:
                visited.add(state)
                parent[state] = (x, y)
                action[state] = act
                queue.append(state)
    print("No solution possible")
    return False
cap1, cap2, target = 5, 7, 4
water_jug_path(cap1, cap2, target)

Slip 10
Q.1) Write Python program to implement crypt arithmetic problem: TWO + TWO = FOUR
from itertools import permutations
def solve_cryptarithmetic(equation):
    unique_letters = set("".join(equation))
    if len(unique_letters) > 10:
        return "Invalid equation: More than 10 unique letters."
    for perm in permutations(range(10), len(unique_letters)):
        mapping = dict(zip(unique_letters, perm))
        if sum(mapping[letter] * 10**i for i, letter in enumerate(equation[0][::-1])) + \
           sum(mapping[letter] * 10**i for i, letter in enumerate(equation[1][::-1])) == \
           sum(mapping[letter] * 10**i for i, letter in enumerate(equation[2][::-1])):
            return {letter: mapping[letter] for letter in unique_letters}
    return "No solution found."
if __name__ == "__main__":
    equation = ["TWO", "TWO", "FOUR"]
    solution = solve_cryptarithmetic(equation)
    if isinstance(solution, dict):
        print("Solution found:")
        for letter, value in solution.items():
            print(f"{letter} : {value}")
    else:
        print(solution)



















Q.2) Write a Python program to implement Simple Chatbot.
import random
def simple_chatbot():
    print("Hello! I am a simple chatbot. Type 'exit' to end the chatbot")
    while True:
        user_input = input("You: ")
        if user_input.lower() == 'exit':
            print("Goodbye!")
            break
        if "hello" in user_input.lower():
            print("Chatbot: Hi there!")
        elif "how are you" in user_input.lower():
            print("Chatbot: I am just a program, but I am doing well. Thanks for asking!")
        elif "what is your name" in user_input.lower():
            print("Chatbot: My name is Chatbot. Nice to meet you!")
        else:
            responses = ["I don't understand your language",
                         "Tell me more",
                         "How can I explain?"]
            random_response = random.choice(responses)
            print(f"Chatbot: {random_response}")

if __name__ == "__main__":
    simple_chatbot()


















Slip 11
Q.1) Write a python program using mean end analysis algorithm problem of transforming a string of lowercase letters into another string.
def means_end_analysis(start, goal):
    current = list(start)
    target = list(goal)
    steps = 0

    print("Initial String:", "".join(current))

    i = 0
    while i < len(current) and i < len(target):
        if current[i] != target[i]:
            old_char = current[i]
            current[i] = target[i]
            steps += 1
            print(f"Step {steps}: Replace '{old_char}' with '{target[i]}' -> {''.join(current)}")
        i += 1

    while len(current) < len(target):
        char_to_add = target[len(current)]
        current.append(char_to_add)
        steps += 1
        print(f"Step {steps}: Insert '{char_to_add}' -> {''.join(current)}")

    while len(current) > len(target):
        removed_char = current.pop()
        steps += 1
        print(f"Step {steps}: Delete '{removed_char}' -> {''.join(current)}")

    print("Goal String Reached in", steps, "steps.")

if __name__ == "__main__":
    start_str = input("Enter initial string (lowercase): ").lower()
    goal_str = input("Enter target string (lowercase): ").lower()
    means_end_analysis(start_str, goal_str)





Q.2) Write a Python program to solve water jug problem. Two jugs with capacity 4 gallon and 3 gallon are given with unlimited water supply respectively. The target is to achieve 2 gallon of water in second jug.
from collections import deque

def water_jug_path(cap1, cap2, target):
    start = (0, 0)
    queue = deque([start])
    visited = set([start])
    parent = {start: None}
    action = {start: "Start"}
    while queue:
        x, y = queue.popleft()
        if y == target:
            path = []
            node = (x, y)
            while node is not None:
                path.append((node, action[node]))
                node = parent[node]
            path.reverse()
            print("\nStep-by-step solution:")
            for step, (state, act) in enumerate(path):
                print(f"Step {step}: {act} -> {state}")
            return True
        next_moves = [
            ((cap1, y), "Fill Jug1"),
            ((x, cap2), "Fill Jug2"),
            ((0, y), "Empty Jug1"),
            ((x, 0), "Empty Jug2"),
            ((x - min(x, cap2 - y), y + min(x, cap2 - y)), "Pour Jug1 -> Jug2"),
            ((x + min(y, cap1 - x), y - min(y, cap1 - x)), "Pour Jug2 -> Jug1")
        ]

        for state, act in next_moves:
            if state not in visited:
                visited.add(state)
                parent[state] = (x, y)
                action[state] = act
                queue.append(state)

    print("No solution possible")
    return False
cap1, cap2, target = 4, 3, 2
water_jug_path(cap1, cap2, target)

Slip 12
Q.1) Write a python program to generate Calendar for the given month and year?
import calendar
year = int(input("Enter year: "))
month = int(input("Enter month: "))
print(calendar.month(year, month))

Q.2) Write a Python program to simulate 4-Queens problem.
def print_board(board, n):
    for i in range(n):
        for j in range(n):
            print(board[i][j], end=" ")
        print()
    print()
def is_safe(board, row, col, n):
    for i in range(col):
        if board[row][i] == 'Q':
            return False

    for i, j in zip(range(row, -1, -1), range(col, -1, -1)):
        if board[i][j] == 'Q':
            return False

    for i, j in zip(range(row, n, 1), range(col, -1, -1)):
        if board[i][j] == 'Q':
            return False

    return True

def solve_queens(board, col, n):
    if col >= n:
        return True

    for i in range(n):
        if is_safe(board, i, col, n):
            board[i][col] = 'Q'
            if solve_queens(board, col + 1, n):
                return True
            board[i][col] = '.'

    return False

if __name__ == "__main__":
    n = 4
    board = [['.' for i in range(n)] for j in range(n)]
    if solve_queens(board, 0, n):
        print("Solution for 4-Queens:")
        print_board(board, n)
    else:
        print("No solution exists")













































Slip 13
Q.1) Write a Python program to implement Mini-Max Algorithm.
import math

def minimax(depth, nodeIndex, maximizingPlayer, values, targetDepth):
    if depth == targetDepth:
        return values[nodeIndex]

    if maximizingPlayer:
        best = -math.inf
        for i in range(2):
            val = minimax(depth + 1, nodeIndex * 2 + i, False, values, targetDepth)
            best = max(best, val)
        return best
    else:
        best = math.inf
        for i in range(2):
            val = minimax(depth + 1, nodeIndex * 2 + i, True, values, targetDepth)
            best = min(best, val)
        return best

if __name__ == "__main__":
    values = [10, 9, 14, 18, 5, 4, 50, 3]
    print("The optimal value is:", minimax(0, 0, True, values, 3))

Q.2) Write a Python program to simulate 8-Queens problem.
def print_board(board, n):
    for i in range(n):
        for j in range(n):
            print(board[i][j], end=" ")
        print()
    print()

def is_safe(board, row, col, n):
    for i in range(col):
        if board[row][i] == 'Q':
            return False

    for i, j in zip(range(row, -1, -1), range(col, -1, -1)):
        if board[i][j] == 'Q':
            return False

    for i, j in zip(range(row, n, 1), range(col, -1, -1)):
        if board[i][j] == 'Q':
            return False

    return True

def solve_queens(board, col, n):
    if col >= n:
        return True

    for i in range(n):
        if is_safe(board, i, col, n):
            board[i][col] = 'Q'
            if solve_queens(board, col + 1, n):
                return True
            board[i][col] = '.'

    return False

if __name__ == "__main__":
    n = 8
    board = [['.' for i in range(n)] for j in range(n)]
    if solve_queens(board, 0, n):
        print("Solution for 8-Queens:")
        print_board(board, n)
    else:
        print("No solution exists")






















Slip 14
Q.1) Write a python program to sort the sentence in alphabetical order?
sentence = input("Enter the sentence: ")
words = sentence.split()
words.sort()
print(words)
print("The sentence after sorting the word is:")
print(" ".join(words))

Q.2) Write a Python program to simulate n-Queens problem.
def print_board(board, n):
    for i in range(n):
        for j in range(n):
            print(board[i][j], end=" ")
        print()
    print()

def is_safe(board, row, col, n):
    for i in range(col):
        if board[row][i] == 'Q':
            return False

    for i, j in zip(range(row, -1, -1), range(col, -1, -1)):
        if board[i][j] == 'Q':
            return False

    for i, j in zip(range(row, n, 1), range(col, -1, -1)):
        if board[i][j] == 'Q':
            return False

    return True

def solve_queens(board, col, n):
    if col >= n:
        return True

    for i in range(n):
        if is_safe(board, i, col, n):
            board[i][col] = 'Q'
            if solve_queens(board, col + 1, n):
                return True
            board[i][col] = '.'

    return False

if __name__ == "__main__":
    n = int(input("Enter number of queens (N): "))
    board = [['.' for i in range(n)] for j in range(n)]
    if solve_queens(board, 0, n):
        print(f"Solution for {n}-Queens:")
        print_board(board, n)
    else:
        print("No solution exists")








































Slip 15
Q.1) Write a Program to Implement Monkey Banana Problem using Python
def monkey_banana():
    steps = [
        "Monkey moves to Box",
        "Monkey pushes Box to center",
        "Monkey climbs on Box",
        "Monkey takes the Banana"
    ]
    for i, step in enumerate(steps, 1):
        print(f"Step {i}: {step}")
    print("\nFinal state: Monkey on Box at center, banana taken")

monkey_banana()

Q.2) Write a program to implement Iterative Deepening DFS algorithm. [Goal Node = G]
graph = {
    'A': ['B', 'C'],
    'B': ['D', 'E'],
    'C': ['F', 'G'],
    'D': ['H', 'I'],
    'E': [],
    'F': ['K'],
    'G': [],
    'H': [],
    'I': [],
    'K': []
}

def dls(node, goal, depth):
    print(node, end=" ")
    if node == goal:
        return True
    if depth <= 0:
        return False
    for neighbour in graph[node]:
        if dls(neighbour, goal, depth - 1):
            return True
    return False

def iddfs(start, goal, max_depth):
    for depth in range(max_depth + 1):
        print(f"\nDepth Limit {depth}: ", end="")
        if dls(start, goal, depth):
            print(f"\nGoal node '{goal}' found at depth {depth}")
            return True
    print(f"\nGoal node '{goal}' not found within max depth")
    return False

if __name__ == "__main__":
    iddfs('A', 'G', 3)











































Slip 16
Q.1) Write a Program to Implement Tower of Hanoi using Python
def toh(n, source, destination, auxiliary):
    if n == 1:
        print("Move disk 1 from source", source, "to destination", destination)
        return
    toh(n - 1, source, auxiliary, destination)
    print("Move disk", n, "from source", source, "to destination", destination)
    toh(n - 1, auxiliary, destination, source)

n = 3
toh(n, 'A', 'B', 'C')

Q.2) Write a Python program to solve tic-tac-toe problem.
board = [' ' for n in range(9)]

def print_board():
    row1 = "| {} | {} | {} |".format(board[0], board[1], board[2])
    row2 = "| {} | {} | {} |".format(board[3], board[4], board[5])
    row3 = "| {} | {} | {} |".format(board[6], board[7], board[8])

    print()
    print(row1)
    print(row2)
    print(row3)
    print()

def player_move(icon):
    if icon == "X":
        number = 1
    elif icon == "O":
        number = 2
    print("Your turn player {}".format(number))
    choice = int(input("Enter your move from 1-9: ").strip())
    if board[choice - 1] == ' ':
        board[choice - 1] = icon
    else:
        print()
        print("That space is taken!")

def is_victory(icon):
    if (board[0] == icon and board[1] == icon and board[2] == icon) or \
       (board[3] == icon and board[4] == icon and board[5] == icon) or \
       (board[6] == icon and board[7] == icon and board[8] == icon) or \
       (board[0] == icon and board[3] == icon and board[6] == icon) or \
       (board[1] == icon and board[4] == icon and board[7] == icon) or \
       (board[2] == icon and board[5] == icon and board[8] == icon) or \
       (board[0] == icon and board[4] == icon and board[8] == icon) or \
       (board[2] == icon and board[4] == icon and board[6] == icon):
        return True
    else:
        return False

def is_draw():
    if " " not in board:
        return True
    else:
        return False

while True:
    print_board()
    player_move("X")
    print_board()
    if is_victory("X"):
        print("X Wins! Congratulations!")
        break
    elif is_draw():
        print("It's a draw!")
        break
    player_move("O")
    if is_victory("O"):
        print_board()
        print("O Wins! Congratulations!")
        break









Slip 17
Q.1) Python program that demonstrates the hill climbing algorithm to find the maximum of a mathematical function.
def f(x):
    return -x**2 + 4*x

def hill_climbing(start_x, step_size=0.1, max_iterations=100):
    current_x = start_x
    current_val = f(current_x)

    for i in range(max_iterations):
        next_right = current_x + step_size
        next_left = current_x - step_size

        val_right = f(next_right)
        val_left = f(next_left)

        if val_right > current_val and val_right >= val_left:
            current_x = next_right
            current_val = val_right
        elif val_left > current_val and val_left > val_right:
            current_x = next_left
            current_val = val_left
        else:
            break

    return current_x, current_val

if __name__ == "__main__":
    start = float(input("Enter starting value of x: "))
    best_x, max_val = hill_climbing(start)
    print("Maximum value found at x =", round(best_x, 2))
    print("Maximum value f(x) =", round(max_val, 2))

Q.2) Write a Python program to implement A algorithm. Refer the following graph as an Input for the program. [Start vertex is A and Goal Vertex is G]*
(Using the exact astar program structure from Notebook Page 32, updated with the graph and edge costs from Slip 17)
import heapq

graph = {
    'A': [('B', 4), ('C', 3)],
    'B': [('F', 5), ('E', 12)],
    'C': [('E', 10), ('D', 7)],
    'D': [('E', 2)],
    'E': [('G', 5)],
    'F': [('G', 16)],
    'G': []
}

h = {
    'A': 14,
    'B': 11,
    'C': 12,
    'D': 18,
    'E': 9,
    'F': 14,
    'G': 0
}

def astar(start, goal):
    pq = [(h[start], 0, start, [start])]
    while pq:
        f, g, node, path = heapq.heappop(pq)
        if node == goal:
            return path, g
        for neigh, cost in graph[node]:
            g2 = g + cost
            f2 = g2 + h[neigh]
            heapq.heappush(pq, (f2, g2, neigh, path + [neigh]))

path, cost = astar('A', 'G')
print("Path:", path, "Cost:", cost)
















Slip 18
Q.1) Write a python program to remove stop words for a given passage from a text file using NLTK?
import nltk
from nltk.corpus import stopwords
from nltk.tokenize import word_tokenize
nltk.download("punkt")
nltk.download("stopwords")
text = open("input.txt", "r", encoding="utf-8").read()
words = word_tokenize(text)
filtered = [w for w in words if w.lower() not in stopwords.words("english")]
print("Original:", text)
print("Without stopwords:", " ".join(filtered))

Q.2) Implement a system that performs arrangement of some set of objects in a room. Assume that you have only 5 rectangular, 4 square-shaped objects. Use A approach for the placement of the objects in room for efficient space utilisation. Assume suitable heuristic, and dimensions of objects and rooms. (Informed Search)*
import heapq
room_w = 10
room_h = 10
objects = [
    ("Rect1", 4, 2),
    ("Rect2", 4, 2),
    ("Rect3", 3, 2),
    ("Rect4", 3, 2),
    ("Rect5", 5, 2),
    ("Sq1", 2, 2),
    ("Sq2", 2, 2),
    ("Sq3", 2, 2),
    ("Sq4", 2, 2)
]
def can_place(grid, x, y, w, h):
    if x + w > room_w or y + h > room_h:
        return False
    for i in range(y, y + h):
        for j in range(x, x + w):
            if grid[i][j] != '.':
                return False
    return True
def place(grid, x, y, w, h, label):
    new_grid = [row[:] for row in grid]
    for i in range(y, y + h):
        for j in range(x, x + w):
            new_grid[i][j] = label[0]
    return new_grid
def heuristic(index):
    remaining_area = sum(objects[i][1] * objects[i][2] for i in range(index, len(objects)))
    return remaining_area
def astar_arrange():
    start_grid = [['.' for _ in range(room_w)] for _ in range(room_h)]
    pq = [(heuristic(0), 0, 0, start_grid, [])]
    while pq:
        f, g, idx, grid, placements = heapq.heappop(pq)
        if idx == len(objects):
            return grid, placements

        name, w, h = objects[idx]
        placed = False
        for y in range(room_h):
            for x in range(room_w):
                if can_place(grid, x, y, w, h):
                    new_grid = place(grid, x, y, w, h, name)
                    new_g = g + (w * h)
                    new_f = new_g + heuristic(idx + 1)
                    heapq.heappush(pq, (new_f, new_g, idx + 1, new_grid, placements + [(name, x, y, w, h)]))
                    placed = True
                    break
            if placed:
                break
    return None, None
final_grid, result = astar_arrange()
if result:
    print("Object Placements (Name, X, Y, Width, Height):")
    for item in result:
        print(item)
    print("\nRoom Layout:")
    for row in final_grid:
        print(" ".join(row))
else:
    print("Could not fit all objects in the room.")


Slip 19
Q.1) Write a program to implement Hangman game using python.
import random
words = ["python", "computer", "science", "programming", "hangman", "artificial", "intelligence"]
word = random.choice(words)
guessed = ["_"] * len(word)
attempts = 6
while attempts > 0 and "_" in guessed:
    print(" ".join(guessed))
    guess = input("Enter a letter: ").lower()
    if guess in word:
        for i, ch in enumerate(word):
            if ch == guess:
                guessed[i] = guess
    else:
        attempts -= 1
        print("Wrong! Attempts left:", attempts)

if "_" not in guessed:
    print("You win! The word was:", word)
else:
    print("You lose! The word was:", word)

Q.2) Write a Python program to implement A algorithm. Refer the following graph as an Input for the program.*
import heapq
graph = {
    'A': [('B', 2), ('E', 3)],
    'B': [('C', 1), ('F', 9)],
    'C': [],
    'D': [('F', 1)],
    'E': [('D', 6)],
    'F': []
}

h = {
    'A': 11,
    'B': 6,
    'C': 99,
    'D': 1,
    'E': 7,
    'F': 0
}

def astar(start, goal):
    pq = [(h[start], 0, start, [start])]
    while pq:
        f, g, node, path = heapq.heappop(pq)
        if node == goal:
            return path, g
        for neigh, cost in graph[node]:
            g2 = g + cost
            f2 = g2 + h[neigh]
            heapq.heappush(pq, (f2, g2, neigh, path + [neigh]))

path, cost = astar('A', 'F')
print("Path:", path, "Cost:", cost)





































Slip 20
Q.1) Build a bot which provides all the information related to you in college
import random

def simple_chatbot():
    print("Hello! I am a simple chatbot. Type 'exit' to end chat.")
    while True:
        user_input = input("You: ")
        if user_input.lower() == "exit":
            print("Goodbye!")
            break
        if "hii" in user_input.lower():
            print("Chatbot: Hello! How can I help you?")
        elif "how are you" in user_input.lower():
            print("Chatbot: I'm fine, thank you for asking")
        elif "tell me about kkw college" in user_input.lower():
            print("Chatbot: It's a good and reputed college in Nashik!")
        elif "location of kkw" in user_input.lower():
            print("Chatbot: Saraswati Nagar, Nashik!")
        elif "courses in college" in user_input.lower():
            print("Chatbot: You can do BCS, MCS, BCA!")
        elif "what about library" in user_input.lower():
            print("Chatbot: The library provides great facilities to students!")
        elif "admission process" in user_input.lower():
            print("Chatbot: It depends on the course.")
        elif "college timing" in user_input.lower():
            print("Chatbot: It depends on the lecture schedule.")
        elif "thank you so much for info" in user_input.lower():
            print("Chatbot: It's my pleasure!")
        else:
            responses = ["I don't understand your language",
                         "Tell me more",
                         "How can I explain?"]
            random_response = random.choice(responses)
            print(f"Chatbot: {random_response}")

if __name__ == "__main__":
    simple_chatbot()

Q.2) Write a Python program to implement Mini-Max Algorithm.
import math

def minimax(depth, nodeIndex, maximizingPlayer, values, targetDepth):
    if depth == targetDepth:
        return values[nodeIndex]

    if maximizingPlayer:
        best = -math.inf
        for i in range(2):
            val = minimax(depth + 1, nodeIndex * 2 + i, False, values, targetDepth)
            best = max(best, val)
        return best
    else:
        best = math.inf
        for i in range(2):
            val = minimax(depth + 1, nodeIndex * 2 + i, True, values, targetDepth)
            best = min(best, val)
        return best

if __name__ == "__main__":
    values = [10, 9, 14, 18, 5, 4, 50, 3]
    print("The optimal value is:", minimax(0, 0, True, values, 3))















Slip 21
Q.1) Write a python program to remove punctuations from the given string?
punctuations = '''!()-[]{};:'"\,<>./?@#$%^&*_~'''

my_str = input("Enter a string: ")

no_punct = ""
for char in my_str:
    if char not in punctuations:
        no_punct = no_punct + char

print(no_punct)

Q.2) Write a Python program for the following Cryptarithmetic problems: GO + TO = OUT
from itertools import permutations

def solve_cryptarithmetic(equation):
    unique_letters = set("".join(equation))
    if len(unique_letters) > 10:
        return "Invalid equation: More than 10 unique letters."
    for perm in permutations(range(10), len(unique_letters)):
        mapping = dict(zip(unique_letters, perm))
        if sum(mapping[letter] * 10**i for i, letter in enumerate(equation[0][::-1])) + \
           sum(mapping[letter] * 10**i for i, letter in enumerate(equation[1][::-1])) == \
           sum(mapping[letter] * 10**i for i, letter in enumerate(equation[2][::-1])):
            return {letter: mapping[letter] for letter in unique_letters}
    return "No solution found."

if __name__ == "__main__":
    equation = ["GO", "TO", "OUT"]
    solution = solve_cryptarithmetic(equation)
    if isinstance(solution, dict):
        print("Solution found:")
        for letter, value in solution.items():
            print(f"{letter} : {value}")
    else:
        print(solution)




















































Slip 22
Q.1) Write a Program to Implement Alpha-Beta Pruning using Python
import math
def minimax(depth, nodeIndex, maximizingPlayer, values, alpha, beta):
    if depth == 3:
        return values[nodeIndex]
    if maximizingPlayer:
        bestVal = -math.inf
        for i in range(0, 2):
            val = minimax(depth + 1, nodeIndex * 2 + i, False, values, alpha, beta)
            bestVal = max(bestVal, val)
            alpha = max(alpha, bestVal)
            if beta <= alpha:
                break
        return bestVal
    else:
        bestVal = math.inf
        for i in range(0, 2):
            val = minimax(depth + 1, nodeIndex * 2 + i, True, values, alpha, beta)
            bestVal = min(bestVal, val)
            beta = min(beta, bestVal)
            if beta <= alpha:
                break
        return bestVal
if __name__ == "__main__":
    values = [-1, 4, 2, 6, -3, -5, 0, 7]
    print("The optimal value is:", minimax(0, 0, True, values, -math.inf, math.inf))
Q.2) Write a Python program to implement Simple Chatbot
7, 10, 22)
import random
def simple_chatbot():
    print("Hello! I am a simple chatbot. Type 'exit' to end the chatbot")
    while True:
        user_input = input("You: ")
        if user_input.lower() == 'exit':
            print("Goodbye!")
            break
        if "hello" in user_input.lower():
            print("Chatbot: Hi there!")
        elif "how are you" in user_input.lower():
            print("Chatbot: I am just a program, but I am doing well. Thanks for asking!")
        elif "what is your name" in user_input.lower():
            print("Chatbot: My name is Chatbot. Nice to meet you!")
        else:
            responses = ["I don't understand your language",
                         "Tell me more",
                         "How can I explain?"]
            random_response = random.choice(responses)
            print(f"Chatbot: {random_response}")

if __name__ == "__main__":
    simple_chatbot()




































Slip 23
Q.1) Write a Program to Implement Tower of Hanoi using Python.
def toh(n, source, destination, auxiliary):
    if n == 1:
        print("Move disk 1 from source", source, "to destination", destination)
        return
    toh(n - 1, source, auxiliary, destination)
    print("Move disk", n, "from source", source, "to destination", destination)
    toh(n - 1, auxiliary, destination, source)

n = 3
toh(n, 'A', 'B', 'C')

Q.2) Write a Python program for the following Cryptarithmetic problems: SEND + MORE = MONEY
from itertools import permutations

def solve_cryptarithmetic(equation):
    unique_letters = set("".join(equation))
    if len(unique_letters) > 10:
        return "Invalid equation: More than 10 unique letters."
    for perm in permutations(range(10), len(unique_letters)):
        mapping = dict(zip(unique_letters, perm))
        if sum(mapping[letter] * 10**i for i, letter in enumerate(equation[0][::-1])) + \
           sum(mapping[letter] * 10**i for i, letter in enumerate(equation[1][::-1])) == \
           sum(mapping[letter] * 10**i for i, letter in enumerate(equation[2][::-1])):
            return {letter: mapping[letter] for letter in unique_letters}
    return "No solution found."

if __name__ == "__main__":
    equation = ["SEND", "MORE", "MONEY"]
    solution = solve_cryptarithmetic(equation)
    if isinstance(solution, dict):
        print("Solution found!")
        for letter, value in solution.items():
            print(f"{letter} : {value}")
    else:
        print(solution)



















































Slip 24
Q.1) Write a python program to sort the sentence in alphabetical order?
sentence = input("Enter the sentence: ")
words = sentence.split()
words.sort()
print(words)
print("The sentence after sorting the word is:")
print(" ".join(words))

Q.2) Write a Python program for the following Cryptarithmetic problems: CROSS + ROADS = DANGER
from itertools import permutations

def solve_cryptarithmetic(equation):
    unique_letters = set("".join(equation))
    if len(unique_letters) > 10:
        return "Invalid equation: More than 10 unique letters."
    for perm in permutations(range(10), len(unique_letters)):
        mapping = dict(zip(unique_letters, perm))
        if sum(mapping[letter] * 10**i for i, letter in enumerate(equation[0][::-1])) + \
           sum(mapping[letter] * 10**i for i, letter in enumerate(equation[1][::-1])) == \
           sum(mapping[letter] * 10**i for i, letter in enumerate(equation[2][::-1])):
            return {letter: mapping[letter] for letter in unique_letters}
    return "No solution found."

if __name__ == "__main__":
    equation = ["CROSS", "ROADS", "DANGER"]
    solution = solve_cryptarithmetic(equation)
    if isinstance(solution, dict):
        print("Solution found:")
        for letter, value in solution.items():
            print(f"{letter} : {value}")
    else:
        print(solution)
























































Slip 25  Q.1)  import random
def simple_chatbot():
    print("Hello! I am a simple chatbot. Type 'exit' to end chat.")
    while True:
        user_input = input("You: ")
        if user_input.lower() == "exit":
            print("Goodbye!")
            break
        if "hii" in user_input.lower():
            print("Chatbot: Hello! How can I help you?")
        elif "how are you" in user_input.lower():
            print("Chatbot: I'm fine, thank you for asking")
        elif "tell me about kkw college" in user_input.lower():
            print("Chatbot: It's a good and reputed college in Nashik!")
        elif "location of kkw" in user_input.lower():
            print("Chatbot: Saraswati Nagar, Nashik!")
        elif "courses in college" in user_input.lower():
            print("Chatbot: You can do BCS, MCS, BCA!")
        elif "what about library" in user_input.lower():
            print("Chatbot: The library provides great facilities to students!")
        elif "admission process" in user_input.lower():
            print("Chatbot: It depends on the course.")
        elif "college timing" in user_input.lower():
            print("Chatbot: It depends on the lecture schedule.")
        elif "thank you so much for info" in user_input.lower():
            print("Chatbot: It's my pleasure!")
        else:
            responses = ["I don't understand your language",
                         "Tell me more",
                         "How can I explain?"]
            random_response = random.choice(responses)
            print(f"Chatbot: {random_response}")
if __name__ == "__main__":
    simple_chatbot()  Q.2)  import heapq
goal = [[1, 2, 3], [4, 5, 6], [7, 8, 0]]

def manhattan(state):
    dist = 0
    for i in range(3):
        for j in range(3):
            val = state[i][j]
            if val != 0:
                gx, gy = divmod(val - 1, 3)
                dist += abs(gx - i) + abs(gy - j)
    return dist
def find_blank(state):
    for i in range(3):
        for j in range(3):
            if state[i][j] == 0:
                return i, j
def solve(start):
    pq = [(manhattan(start), 0, start, [])]
    seen = set()
    while pq:
        f, g, state, path = heapq.heappop(pq)
        if state == goal:
            return path + [state]
        t = tuple(tuple(r) for r in state)
        if t in seen:
            continue
        seen.add(t)
        x, y = find_blank(state)
        for dx, dy in [(-1, 0), (1, 0), (0, -1), (0, 1)]:
            nx, ny = x + dx, y + dy
            if 0 <= nx < 3 and 0 <= ny < 3:
                new = [r[:] for r in state]
                new[x][y], new[nx][ny] = new[nx][ny], new[x][y]
                heapq.heappush(pq, (g + 1 + manhattan(new), g + 1, new, path + [state]))
def show(s):
    for r in s:
        print(r)
    print()
start = [[1, 2, 3], [4, 0, 6], [7, 5, 8]]
sol = solve(start)
if sol:
    print("Solved in", len(sol) - 1, "moves")
    for i, s in enumerate(sol):
        print("Step", i)
        show(s)
else:
    print("No solution")
