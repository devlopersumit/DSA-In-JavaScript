# 📘 Big-O Notation in JavaScript (Time & Space Complexity)

Great start 🚀 — before solving DSA problems, you **must** understand **Big-O notation**, because every algorithm is judged on **time** and **space efficiency**.

This guide will help you step by step 👇

---

## 1️⃣ What is Time Complexity?

Time complexity tells us **how fast an algorithm grows** as the input size (`n`) increases.  
We don’t care about the **exact time in seconds**, but the **rate of growth**.

👉 Example:

```js
function printNumbers(n) {
  for (let i = 1; i <= n; i++) {
    console.log(i);
  }
}
````

* If `n = 10`, loop runs 10 times.
* If `n = 1000`, loop runs 1000 times.

So, execution time depends on **n**.
We write it as **O(n)**.

---

## 2️⃣ What is Space Complexity?

Space complexity tells us **how much extra memory (RAM)** an algorithm needs (apart from input).

👉 Example:

```js
function createArray(n) {
  let arr = [];
  for (let i = 0; i < n; i++) {
    arr.push(i);
  }
  return arr;
}
```

* It uses an array of size `n`.
* Extra space = **O(n)**.

If a function just uses a few variables:

```js
function sum(a, b) {
  return a + b;
}
```

* No extra memory except 2 variables → **O(1)** space.

---

## 3️⃣ Common Big-O Complexities

| Big-O          | Name         | Example                 | Performance |
| -------------- | ------------ | ----------------------- | ----------- |
| **O(1)**       | Constant     | Accessing array element | ✅ Best      |
| **O(log n)**   | Logarithmic  | Binary search           | ✅ Very good |
| **O(n)**       | Linear       | Traversing an array     | ⚡ Okay      |
| **O(n log n)** | Linearithmic | Merge sort              | ⚡ Efficient |
| **O(n²)**      | Quadratic    | Nested loops            | ❌ Slow      |
| **O(2ⁿ)**      | Exponential  | Recursive Fibonacci     | ❌ Very slow |
| **O(n!)**      | Factorial    | Travelling salesman     | ❌❌ Worst    |

---

## 4️⃣ Visualizing Growth Rates

Imagine input size `n = 1000`:

* **O(1):** 1 step
* **O(log n):** \~10 steps
* **O(n):** 1000 steps
* **O(n log n):** \~10,000 steps
* **O(n²):** 1,000,000 steps
* **O(2ⁿ):** \~1 billion steps 😱
* **O(n!):** practically impossible for large `n`

---

## 5️⃣ Example Comparisons

### ✅ Constant Time – **O(1)**

```js
function getFirstElement(arr) {
  return arr[0]; // one operation
}
```

No matter how big the array is, it’s always **1 step**.

---

### ✅ Linear Time – **O(n)**

```js
function sumArray(arr) {
  let sum = 0;
  for (let num of arr) {
    sum += num;
  }
  return sum;
}
```

Needs to visit every element once → **n steps**.

---

### ✅ Quadratic Time – **O(n²)**

```js
function printPairs(arr) {
  for (let i = 0; i < arr.length; i++) {
    for (let j = 0; j < arr.length; j++) {
      console.log(arr[i], arr[j]);
    }
  }
}
```

Two nested loops → `n * n` steps → **O(n²)**.

---

### ✅ Logarithmic Time – **O(log n)** (Binary Search)

```js
function binarySearch(arr, target) {
  let left = 0, right = arr.length - 1;
  while (left <= right) {
    let mid = Math.floor((left + right) / 2);
    if (arr[mid] === target) return mid;
    else if (arr[mid] < target) left = mid + 1;
    else right = mid - 1;
  }
  return -1;
}
```

Each step halves the search space → **log n steps**.

---

## 6️⃣ Rules of Big-O Simplification

1. **Ignore constants**

   * O(2n) → O(n)
   * O(50) → O(1)

2. **Take the dominant term**

   * O(n² + n + 10) → O(n²)

3. **Nested loops multiply**

   * Outer loop O(n), inner loop O(n) → O(n²)

4. **Sequential code adds**

   * First O(n), then O(log n) → O(n + log n) ≈ O(n)

---

## 🎯 Quick Recall

👉 **Time = how fast it runs**
👉 **Space = how much memory it eats**
👉 **Big-O = growth trend, not exact time**

---

⚡ Next Step:
Do a **practice set of 10 problems** where you analyze only **time & space complexity** before coding.

---

```

---

Do you also want me to **add a “Practice Section” with 10 problems** at the end of this README so you can directly use it as a self-study workbook on GitHub?
```
