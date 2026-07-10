# Employee Management System

A C++ console-based Employee Management System that manages employee records and models relationships between employees using graph algorithms.

## Features

- Add new employees
- Remove existing employees
- Display all employee details
- Connect employees with weighted relationships
- Disconnect employees
- Find the shortest path between two employees (Dijkstra's Algorithm)
- Perform Breadth First Search (BFS)
- Perform Depth First Search (DFS)
- Generate Minimum Spanning Tree (Prim's Algorithm)
- Count total number of employees
- Read employee data from a CSV file

---

## Technologies Used

- C++
- Object-Oriented Programming (OOP)
- STL (Vector, Queue, Deque)
- File Handling
- Graph Data Structure
- Adjacency Matrix

---

## Data Structure Used

- Array of Employee pointers
- Adjacency Matrix for employee connections
- Queue (BFS)
- Stack (implemented using Deque for DFS)

---

## Algorithms Implemented

- Dijkstra's Algorithm
- Breadth First Search (BFS)
- Depth First Search (DFS)
- Prim's Minimum Spanning Tree (MST)

---

## Project Structure

```
EmployeeManagementSystem/
│
├── include/
│   ├── Employee.hpp
│   ├── EmployeeManagementSystem.hpp
│   └── utils.hpp
│
├── src/
│   ├── main.cpp
│   ├── EmployeeManagementSystem.cpp
│   └── utils.cpp
│
├── data.csv
└── README.md
```

---

## CSV Format

The employee data should be stored in `data.csv` in the following format:

```
RegistrationNumber,Age,Gender,EducationLevel,JobTitle,YearsOfExperience,Salary
```

Example:

```
EMP001,25,Male,B.Tech,Developer,2,45000
EMP002,30,Female,M.Tech,Manager,6,75000
```

---

## Main Menu

```
1. Print Employees
2. Add Employee
3. Remove Employee
4. Connect Employees
5. Disconnect Employees
6. Shortest Distance Between Employees
7. Perform BFS Traversal
8. Perform DFS Traversal
9. Find Minimum Spanning Tree using Prim's Algorithm
10. Total Number of Employees
11. Exit
```

---

## How to Compile

Using g++:

```bash
g++ main.cpp EmployeeManagementSystem.cpp utils.cpp -o EmployeeManagementSystem
```

Run:

```bash
./EmployeeManagementSystem
```

Windows:

```bash
EmployeeManagementSystem.exe
```

---

## Concepts Demonstrated

- Object-Oriented Programming
- Classes and Objects
- Dynamic Memory Allocation
- File Handling
- Graph Representation
- Graph Traversal
- Shortest Path Algorithms
- Minimum Spanning Tree
- Menu Driven Application

---

## Future Improvements

- Replace adjacency matrix with adjacency list for better scalability.
- Add employee update functionality.
- Store changes permanently in the CSV file.
- Improve input validation.
- Add employee search by name or designation.
- Develop a GUI version using Qt or C++ GUI frameworks.

---

## Author

**Abhi Ram**

```
B.Tech Student
Department of Petroleum Engineering
```

---

## License

This project is intended for educational purposes.
