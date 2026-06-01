# MODULE-3

---

# EXP NO:1 PYTHON PROGRAM TO COUNT VOWELS IN A STRING

## AIM:
To write a Python program that counts and displays the occurrences of each vowel in a given string.

## Algorithm:
1. Start.
2. Read a string from the user and store it in the variable `text_string`.
3. Initialize separate counter variables (`count_a`, `count_e`, `count_i`, `count_o`, `count_u`) to 0 for each vowel.
4. Iterate through each character in `text_string` using a for loop.
5. Inside the loop, check if the character matches 'a', 'e', 'i', 'o', or 'u' and increment the corresponding counter.
6. After the loop completes, check each counter and print the count if it is not equal to zero.
7. If all vowel counters are exactly zero, print that there are no vowels in the given string.
8. Stop.

## PROGRAM:

```python
text_string = input()
count_a, count_e, count_i, count_o, count_u = 0, 0, 0, 0, 0
for char in text_string:
    if char == "a":
        count_a += 1
    elif char == "e":
        count_e += 1
    elif char == "i":
        count_i += 1
    elif char == "o":
        count_o += 1
    elif char == "u":
        count_u += 1
        
if (count_a != 0): print("Vowel:  a", count_a) 
if (count_e != 0): print("Vowel:  e", count_e) 
if (count_i != 0): print("Vowel:  i", count_i) 
if (count_o != 0): print("Vowel:  o", count_o) 
if (count_u != 0): print("Vowel:  u", count_u) 

if count_a == 0 and count_e == 0 and count_i == 0 and count_o == 0 and count_u == 0:
    print("There are no vowels in", text_string)
```

## Output:

<img width="938" height="306" alt="image" src="https://github.com/user-attachments/assets/8d844087-d5bc-495d-bbbf-f3512cfabfed" />


## RESULT:
Thus, the Python program to count and display the occurrences of vowels in a string was executed and verified successfully.

---


---

# EXP NO:2 PYTHON PROGRAM TO FIND COMMON CHARACTERS IN TWO STRINGS

## AIM:
To write a Python program that takes two strings as input and identifies the unique common characters between them.

## Algorithm:
1. Start.
2. Read the first string from the user and store it in the variable `string_one`.
3. Read the second string from the user and store it in the variable `string_two`.
4. Initialize a variable `count` to 0, an empty list `common_chars` to store matching characters, and a boolean variable `has_common` to `False`.
5. Use nested loops to compare each character of `string_one` with each character of `string_two`.
6. If a match is found, set `has_common` to `True`. Check if the character is not already in the `common_chars` list; if true, append it.
7. After the loops complete, check if `has_common` is `True`. If it is, print each character in `common_chars` on a new line, followed by the text "are the common characters".
8. If `has_common` is `False`, print "There are no common characters".
9. Stop.

## PROGRAM:

```python
string_one = input()
string_two = input()
count = 0
common_chars = []
has_common = False
for char1 in string_one:
    for char2 in string_two:
        if char1 == char2:
            has_common = True
            if(char1 not in common_chars): common_chars.append(char1)
if has_common:
    for char1 in common_chars:
        print(char1)
    print("are the common characters")
else:
    print("There are no common characters")
```

## Output:

<img width="629" height="341" alt="image" src="https://github.com/user-attachments/assets/42b8efcb-88a0-4743-a7fd-7bafed47bc95" />


## RESULT:
Thus, the Python program to find common characters in two strings was executed and verified successfully.

---

---

# EXP NO:3 PYTHON PROGRAM TO MATCH A REGULAR EXPRESSION PATTERN

## AIM:
To write a Python program that uses regular expressions to find sequences of lowercase letters joined by an underscore in a given string.

## Algorithm:
1. Start.
2. Import the `re` module to enable regular expression matching.
3. Define a function named `text_match` that takes a string `text` as its argument.
4. Define a regular expression pattern `r'[a-z]+_+[a-z]'` that looks for one or more lowercase letters, followed by one or more underscores, followed by at least one lowercase letter.
5. Use the `re.search()` function to check if this pattern exists anywhere within the `text`.
6. If a match is found, return the message "Found a match!".
7. If no match is found, return the message "Not matched!".
8. Read a string from the user and store it in the variable `input_string`.
9. Call the `text_match` function with `input_string` as the argument and print the returned result.
10. Stop.

## PROGRAM:

```python
import re

def text_match(text):
    patterns = r'[a-z]+_+[a-z]'
    if re.search(patterns, text):
        return("Found a match!") 
    else:
        return("Not matched!") 

input_string = input()
print(text_match(input_string))
```

## Output:

<img width="526" height="188" alt="image" src="https://github.com/user-attachments/assets/0efe5873-06fa-4bc0-b4d1-da82d4cc1636" />


## RESULT:
Thus, the Python program to match a specific regular expression pattern in a string was executed and verified successfully.

---


---

# EXP NO:4 PYTHON PROGRAM TO MODIFY A LIST BASED ON INDEX

## AIM:
To write a Python program that takes a list of numbers and multiplies elements at even indices by 10 and elements at odd indices by 5.

## Algorithm:
1. Start.
2. Define a function `modify_list` that takes a list `input_list` as its argument.
3. Use a for loop to iterate through the indices of `input_list` using `range(len(input_list))`.
4. Inside the loop, use a conditional expression to determine the multiplier: if the current index `i` is even (`i % 2 == 0`), set the multiplier `m` to 10. Otherwise, set `m` to 5.
5. Multiply the element at the current index by the determined multiplier `m` and update the element in the list.
6. After the loop completes, print the modified list.
7. Stop.

## PROGRAM:

```python
def modify_list(input_list):
    for index in range(len(input_list)):
        multiplier = 10 if index % 2 == 0 else 5
        input_list[index] = input_list[index] * multiplier
    print(input_list)
```

## Output:

<img width="928" height="190" alt="image" src="https://github.com/user-attachments/assets/53b9844e-9f5d-4420-bf97-89b64fd63d3d" />


## RESULT:
Thus, the Python program to modify list elements based on their index was executed and verified successfully.

---


---

# EXP NO:5 PYTHON PROGRAM TO JOIN TUPLES WITH MATCHING FIRST ELEMENTS

## AIM:
To write a Python program that takes a tuple of tuples as input and joins adjacent tuples if their first elements are identical.

## Algorithm:
1. Start.
2. Read a tuple from the user and store it in the variable `input_tuple`.
3. Print the initial tuple.
4. Initialize an empty list `joined_list` to store the grouped elements.
5. Iterate through the indices of `input_tuple` up to the second-to-last element using a for loop.
6. Inside the loop, check if the first element of the current tuple matches the first element of the next tuple.
7. If they match, combine their elements into a new tuple and append it to `joined_list`.
8. If they do not match, check if the current tuple's first element matched the previous tuple's first element (to avoid appending duplicates). If not, append the current tuple to `joined_list`.
9. After the loop completes, convert `joined_list` into a tuple and print the joined tuple.
10. Stop.

## PROGRAM:

```python
input_tuple = eval(input())
print("Initially the tuple is :", input_tuple)
joined_list = []
for index in range(len(input_tuple)-1):
    if input_tuple[index][0] == input_tuple[index+1][0]:
        joined_list.append((input_tuple[index][0], input_tuple[index][1], input_tuple[index+1][1]))
        
    else:
        if input_tuple[index][0] == input_tuple[index-1][0] : continue
        joined_list.append((input_tuple[index][0], input_tuple[index][1]))
print("Joined tuple :", tuple(joined_list))
```

## Output:
<img width="1026" height="124" alt="image" src="https://github.com/user-attachments/assets/8b77deba-08d9-47db-9076-b38cb83ad5b1" />



## RESULT:
Thus, the Python program to join adjacent tuples with identical first elements was executed and verified successfully.

---
