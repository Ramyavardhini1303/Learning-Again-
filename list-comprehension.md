# Python List Comprehension

## 1. What is List Comprehension?

List comprehension is a short and simple way to create a new list from an existing iterable.

It helps us write cleaner and shorter Python code compared to normal for loops.

## 2. Creating a List Using a Normal For Loop

```python
numbers = [1, 2, 3, 4, 5]

squares = []

for n in numbers:
    squares.append(n ** 2)

print(squares)
```

**Output:**
```text
[1, 4, 9, 16, 25]
```

## 3. Creating a List Using List Comprehension

We can achieve the same result in just one line.

```python
numbers = [1, 2, 3, 4, 5]

squares = [n ** 2 for n in numbers]

print(squares)
```

**Output:**
```text
[1, 4, 9, 16, 25]
```

### Syntax

```python
new_list = [expression for item in iterable]
```

## 4. Filtering Even Numbers

We can use conditions inside list comprehension.

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8]

even_numbers = [n for n in numbers if n % 2 == 0]

print(even_numbers)
```

**Output:**
```text
[2, 4, 6, 8]
```

## 5. Squaring Numbers in a List

```python
numbers = [2, 3, 4, 5]

squares = [n ** 2 for n in numbers]

print(squares)
```

**Output:**
```text
[4, 9, 16, 25]
```

## 6. Important Concepts Learned

| Concept | Meaning |
|---|---|
| List | Collection of items |
| For loop | Repeats a block of code |
| append() | Adds an item to a list |
| List comprehension | Short way to create lists |
| if condition | Filters items based on conditions |
| % operator | Returns the remainder |
| ** operator | Performs exponentiation |

## 7. Key Takeaways

- List comprehension makes code shorter.
- It reduces the need for separate loops.
- We can apply conditions while creating lists.
- It is useful in data processing and data analysis.

## 8. Practice Questions

1. Create a list of squares from 1 to 10.
2. Extract odd numbers from a list.
3. Convert a list of names into uppercase.
4. Extract numbers greater than 50.
5. Create a list of cubes from 1 to 5.

---

**Learning Again – One concept at a time!**
