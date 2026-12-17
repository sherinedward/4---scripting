# 4-scripting

This project contains two simple greeting scripts: one written in Bash and one in Python. Both accept a name as a command-line argument and display a greeting along with the current date, time, and timezone.

## 1. Bash Script (hello.sh)

### Execution Type
Bash is an **interpreted** language. The script is read and executed line by line by the Bash interpreter; it is not compiled into a separate binary.

### How to Run
Make sure the script has execute permission, then run it with the name as an argument:

    chmod +x hello.sh
    ./hello.sh <name>

Example:

    ./hello.sh edward

If you run it without a name, it will show usage instructions:

    ./hello.sh

## 2. Python Script (hello.py)

### Execution Type
Python is an **interpreted** language. The script is read and executed by the Python interpreter; it is not compiled into a standalone executable before running.

### How to Run
Make sure the script has execute permission, then provide the name as an argument:

    chmod +x hello.py
    ./hello.py <name>

Example:

    ./hello.py edward

Alternatively:

    python3 hello.py edward

If you run it without a name, it will show usage instructions:

    ./hello.py

## 3. Example Output

    Hello edward, right now the time is 2026-12-17 08:40:55 EST -0500

Both scripts produce the same output format. The actual date, time, and timezone depend on the system configuration where the script is executed.
