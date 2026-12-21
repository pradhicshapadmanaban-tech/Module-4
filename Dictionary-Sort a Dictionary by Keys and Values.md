# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
Add Code here
```
my_dict = {'b': 'Mango', 'a': 'Apple', 'c': 'Banana'}

# Sort keys alphabetically
sorted_keys = dict(sorted(my_dict.items()))

# Sort values alphabetically
sorted_values = dict(sorted(my_dict.items(), key=lambda x: x[1]))

print("Dictionary sorted by keys:", sorted_keys)
print("Dictionary sorted by values:", sorted_values)
```

## Sample Output
```
Dictionary sorted by keys: {'a': 'Apple', 'b': 'Mango', 'c': 'Banana'}
Dictionary sorted by values: {'a': 'Apple', 'c': 'Banana', 'b': 'Mango'}
```

## Result

Thus, the Python program successfully sorts a dictionary's keys and values in alphabetical order.
