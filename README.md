📌 ABSTRACT

The Driver Management System is a simple C-based console application designed to maintain and manage the details of a single driver. This project performs basic operations such as adding a driver, displaying driver information, updating availability, assigning a route, and completing an assigned route. The entire program is written inside the main() function without using functions, arrays, or strings, making it suitable for beginners learning C programming fundamentals.

📝 FUNCTIONAL REQUIREMENTS
1. Add Driver

User enters a driver ID.

Availability is automatically set to "Available".

Route is cleared.

2. Display Driver

Shows:

Driver ID

Availability (0/1)

Current Route (0 if none)

If no driver exists, display a warning.

3. Update Availability

Allows user to set availability to:

1 → Available

0 → Unavailable

Works only if a driver is added.

4. Assign Route

Only possible if:

Driver exists

Driver is available

Driver is not already on a route

Driver becomes unavailable after assignment.

5. Complete Route

Finishes the current route.

Sets availability back to 1.

Clears the route ID.

6. Exit

Terminates the program cleanly.

⭐ FEATURES OF THE PROJECT

✔ Simple menu-driven console program

✔ Only uses integers

✔ No arrays, no structures, no functions

✔ Easy to understand for beginners

✔ Real-world concept (driver and route handling)

✔ Prevents errors like assigning route when driver is unavailable

✔ Works entirely inside main()

▶ HOW TO RUN THE PROJECT
Step 1: Save the Code

Save your C file as:

driver_management.c

Step 2: Compile the Program

Using GCC:

gcc driver_management.c -o dms

Step 3: Run the Program
./dms


OR in Windows (Turbo C / MinGW):

dms.exe
