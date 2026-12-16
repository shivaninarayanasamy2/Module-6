# 🐍 Python OOP: Operator Overloading (Less Than `<`)

## 🎯 AIM

To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

---

## 🧠 ALGORITHM

1. **Create Class `A`**:
   - Define the `__init__()` method to initialize the object with a value `a`.

2. **Overload the `<` Operator**:
   - Define the `__lt__()` method with logic:
     - If `self.a < o.a`, return `"ob1 is less than ob2"`
     - Else, return `"ob2 is less than ob1"`

3. **Create Objects**:
   - Instantiate two objects `ob1` and `ob2` with values.

4. **Use `<` Operator**:
   - Use `print(ob1 < ob2)` to trigger the overloaded behavior.

---

## 💻 Program

```python
class A:
    def __init__(self, a):
        self.a = a

    def __lt__(self, o):
        if self.a < o.a:
            return 'ob1 is less than ob2'
        elif self.a > o.a:
            return 'ob2 is less than ob1'
        return 'Both objects are equal'

ob1 = A(3)
ob2 = A(7)
print(ob1 < ob2)
```

**Explanation:** The less-than operator calls __lt__. This demonstration returns messages as requested, with an extra equality case; conventional comparison methods return Boolean values.

## Output

Expected sample output:
```text
ob1 is less than ob2
```

## Result

The program demonstrates the specified Python concept.
