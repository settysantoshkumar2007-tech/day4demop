C:\Users\Ethnotech\Downloads\day4_demo>python -m pydoc adder
Help on module adder:

NAME
    adder

FUNCTIONS
    sumer(a, b)

FILE
    c:\users\ethnotech\downloads\day4_demo\adder.py

###########################################################

C:\Users\Ethnotech\Downloads\day4_demo>python -m pydoc -w adder
wrote adder.html

C:\Users\Ethnotech\Downloads\day4_demo>python -m pydoc -w calculator
No Python documentation found for 'calculator'.
Use help() to get the interactive help utility.
Use help(str) for help on the str class.

C:\Users\Ethnotech\Downloads\day4_demo>python -m pydoc -p 1234
Server ready at http://localhost:1234/
Server commands: [b]rowser, [q]uit
server> python -m pydoc -w day1

def calculate_area(l, b):
...     """
...     Calculate and print the area of a rectangle given length (l) and breadth (b).
...     """
...     print(l * b)
...
...
... calculate_area(2, 4)
...
8
