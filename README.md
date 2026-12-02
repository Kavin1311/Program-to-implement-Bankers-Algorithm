# Program-to-implement-Bankers-Algorithm
# Aim 
To write and execute a C program to implement the Banker's Algorithm for deadlock 
avoidance and determine whether the system is in a safe state by finding a safe sequence of 
process execution. 

# Algorithm 
1. Start.  
2. Read the number of processes (n) and the number of resource types (m).  
3. Input the following:  
o Allocation Matrix  
o Maximum Need Matrix  
o Available Resources Vector  
4. Calculate the Need Matrix using:  
o Need = Maximum − Allocation  
5. Initialize:  
o Work = Available  
o Finish[i] = False for all processes.  
6. Search for a process Pi such that:  
o Finish[i] == False  
o Need[i] <= Work  
7. If such a process is found:  
o Add the process to the Safe Sequence.  
o Update:  
 Work = Work + Allocation[i]  
 Finish[i] = True  
8. Repeat Steps 6 and 7 until all processes are marked as finished or no suitable process 
is found.  
9. If all processes are finished:  
o Display the Safe Sequence.  
o Print "System is in a Safe State."  
10. Otherwise:  
o Print "System is in an Unsafe State."  
11. Stop.  

# Procedure for Executing the C Program 
1. Open a C programming environment (GCC, Turbo C, Code::Blocks, or Dev-C++).  
2. Create a new C source file.  
3. Type or paste the Banker's Algorithm program into the editor.  
4. Save the file with the extension .c (e.g., bankers.c).  
5. Compile the program and ensure there are no syntax errors.  
6. Run the program.  
7. Enter the number of processes and resource types.  
8. Input the Allocation Matrix, Maximum Matrix, and Available Resource Vector.  
9. Observe the Need Matrix, Safe Sequence, and the system state (Safe or Unsafe) 
displayed on the screen.

# Program:
```

n = int(input("Enter number of processes: "))
m = int(input("Enter number of resources: "))

print("\nEnter Available resources:")
available = list(map(int, input().split()))

if len(available) != m:
    print("Error: Invalid available resources")
    exit()

print("\nEnter Max matrix:")
max_matrix = []

for i in range(n):
    row = list(map(int, input(f"P{i}: ").split()))
    if len(row) != m:
        print("Error: Invalid Max matrix")
        exit()
    max_matrix.append(row)

print("\nEnter Allocation matrix:")
allocation = []

for i in range(n):
    row = list(map(int, input(f"P{i}: ").split()))
    if len(row) != m:
        print("Error: Invalid Allocation matrix")
        exit()
    allocation.append(row)

need = []

for i in range(n):
    row = []
    for j in range(m):
        if allocation[i][j] > max_matrix[i][j]:
            print("Error: Allocation exceeds Max")
            exit()
        row.append(max_matrix[i][j] - allocation[i][j])
    need.append(row)

print("\nNeed Matrix:")
for row in need:
    print(row)

work = available.copy()
finish = [False] * n
safe_sequence = []

while len(safe_sequence) < n:
    found = False

    for i in range(n):
        if not finish[i]:
            if all(need[i][j] <= work[j] for j in range(m)):
                for j in range(m):
                    work[j] += allocation[i][j]

                finish[i] = True
                safe_sequence.append(i)
                found = True

    if not found:
        break

if len(safe_sequence) == n:
    print("\nSystem is in a SAFE state.")
    print("Safe Sequence:", end=" ")

    for i in safe_sequence:
        print(f"P{i}", end=" ")

    print()
else:
    print("\nSystem is in an UNSAFE state.")
```

# Output:
<img width="562" height="443" alt="image" src="https://github.com/user-attachments/assets/123e551a-d14f-465d-a652-22ea76d65e90" />
<img width="562" height="443" alt="image" src="https://github.com/user-attachments/assets/aaf62d76-b5d2-4e95-bd2a-7e22f79940ab" />
<img width="415" height="237" alt="image" src="https://github.com/user-attachments/assets/c1c1ac1c-6453-44df-880c-b5effad05e69" />
<img width="415" height="237" alt="image" src="https://github.com/user-attachments/assets/027184fc-5243-47f7-bee1-bab28fb6fd2f" />

# Result:
Thus, the C program to implement the Banker's Algorithm was executed successfully, and the 
system state was determined. If a safe sequence existed, the system was found to be in a Safe 
State; otherwise, it was identified as being in an Unsafe State.
