# A. Watermelon

## 📌 Problem

Pete and Billy bought a watermelon that weighs `w` kilograms.
They want to divide it into **two parts** such that:

- Each part has an **even weight**
- The parts are **positive (> 0)**
- The parts do **not need to be equal**

Your task is to determine whether such a division is possible.

---

## 📥 Input

A single integer `w` (1 ≤ w ≤ 100)

---

## 📤 Output

- Print `"YES"` if the watermelon can be divided into two even parts
- Print `"NO"` otherwise

---

## 💡 Insight

To split `w` into two positive even numbers:

- `w` must be **even**
- and **greater than 2**

Examples:

- `w = 8` → 2 + 6 ✅
- `w = 2` → not possible ❌

---

## 🧠 Solution

Check:

```cpp
w % 2 == 0 && w > 2
```

---

## 💻 Code (C++)

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int w;
    cin >> w;

    if (w % 2 == 0 && w > 2) {
        cout << "YES\n";
    } else {
        cout << "NO\n";
    }

    return 0;
}
```

---

## ⏱ Complexity

- Time: O(1)
- Memory: O(1)

---

## 🚀 Notes

This problem helps you practice:

- Conditional statements (if-else)
- Modulo operation (%)
- Basic problem understanding
