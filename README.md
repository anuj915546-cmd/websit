# Python Lambda: Function, Variables & Return Value

## 1. Original Code

```python
a = lambda a, b, c: a + b - c

x = a(1, 2, 4)

print(x)
```

**Output:**
```text
-1
```

## 2. What Does Each Variable Do?

| Variable | Purpose |
|---|---|
| Outer `a` | Refers to the lambda function |
| Parameter `a` | Receives the first argument |
| Parameter `b` | Receives the second argument |
| Parameter `c` | Receives the third argument |
| `x` | Stores the returned result |

## 3. Step-by-Step Execution

1. Python creates the lambda function.
2. The function is called using `a(1, 2, 4)`.
3. Parameters receive values:
   - a = 1
   - b = 2
   - c = 4
4. Expression executes:

   `1 + 2 - 4 = -1`

5. Function returns `-1`.
6. Variable `x` stores the returned value.

## 4. Why Doesn't a Become -1?

Because calling a function does not automatically replace the function with its result.

```python
x = a(1, 2, 4)
```

Here, the returned value is stored in `x`, not `a`.

## 5. What If We Assign the Result Back to a?

```python
a = lambda a, b, c: a + b - c

a = a(1, 2, 4)

print(a)
```

**Output:**
```text
-1
```

Now `a` refers to the integer `-1`, not the original function.

## 6. Simple Mental Model

A function works like a machine:

- Input: Values given to the function.
- Processing: Mathematical operations.
- Output: Returned result.
- Assignment: Decides which variable stores the result.

```python
result = function(input_values)
```

## 7. Practice Example

```python
a = lambda x, y: x + y

b = a(10, 20)
c = b + 5

print(a)
print(b)
print(c)
```

**Expected values:**
- `a` = Function reference
- `b` = 30
- `c` = 35

## Key Takeaway

A function's returned value goes into the variable on the left side of the assignment. It does not automatically go back into the variable that refers to the function.
