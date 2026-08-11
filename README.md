````markdown
# Deterministic vs Randomized QuickSort

## 📌 Project Overview

This project compares two versions of the **QuickSort algorithm**:

- Deterministic QuickSort
- Randomized QuickSort

The performance of both algorithms is evaluated using different types of input arrays by measuring:

- Number of comparisons
- Execution time

The project demonstrates how pivot selection can affect the performance of QuickSort.

## 🎯 Objective

The main objective is to compare the performance of Deterministic QuickSort and Randomized QuickSort for different input arrangements.

The following input types are tested:

- Random
- Sorted
- Reverse Sorted
- Nearly Sorted

## 🧠 Algorithms

### Deterministic QuickSort

Deterministic QuickSort always selects the **last element as the pivot**.

The partition process divides the array into two parts:

- Elements smaller than or equal to the pivot
- Elements greater than the pivot

The process is then recursively applied to both parts.

### Randomized QuickSort

Randomized QuickSort selects a **random element as the pivot** before partitioning.

The selected pivot is swapped with the last element and the normal partition process is performed.

Random pivot selection helps reduce the possibility of consistently getting poor partitions for particular input arrangements.

## 🔄 Partition Process

The partition algorithm:

1. Selects the pivot.
2. Compares each element with the pivot.
3. Places smaller elements before the pivot.
4. Places larger elements after the pivot.
5. Returns the final position of the pivot.

## 🧪 Test Cases

| Input Type | Description |
|---|---|
| Random | Randomly generated values |
| Sorted | Values arranged in ascending order |
| Reverse | Values arranged in descending order |
| Nearly Sorted | Sorted values with a small number of swaps |

The default test uses **5000 elements**.

## 📊 Performance Measurement

The application measures two important metrics:

### Comparisons

The number of element comparisons performed during the partition process.

### Execution Time

The time required by the algorithm to sort the input array, measured in milliseconds.

## 📈 Expected Behavior

For random inputs, both algorithms generally provide good performance.

For already sorted or reverse-sorted inputs, Deterministic QuickSort can perform poorly because selecting the last element as the pivot may produce highly unbalanced partitions.

Randomized QuickSort reduces this risk by selecting the pivot randomly.

## ⏱️ Complexity

### Deterministic QuickSort

| Case | Complexity |
|---|---|
| Best Case | O(n log n) |
| Average Case | O(n log n) |
| Worst Case | O(n²) |

### Randomized QuickSort

| Case | Complexity |
|---|---|
| Expected Case | O(n log n) |
| Worst Case | O(n²) |

The randomized version has an expected time complexity of **O(n log n)** because random pivot selection makes consistently poor partitions less likely.

## 💻 Technologies Used

- HTML5
- CSS3
- JavaScript
- QuickSort Algorithm
- Randomized Algorithms

## 📁 Project Structure

```text
Deterministic-vs-Randomized-QuickSort/
│
├── index.html
└── README.md
````

The complete interactive application is contained in a single `index.html` file.

## 🌐 Application Features

The web application provides:

* Input size selection
* Automatic test data generation
* Deterministic QuickSort execution
* Randomized QuickSort execution
* Comparison counting
* Execution time measurement
* Performance comparison table
* Four different input types
* Responsive user interface

## 🔍 Comparison

| Feature                | Deterministic QuickSort | Randomized QuickSort |
| ---------------------- | ----------------------- | -------------------- |
| Pivot Selection        | Fixed                   | Random               |
| Best Case              | O(n log n)              | O(n log n) expected  |
| Average Case           | O(n log n)              | O(n log n) expected  |
| Worst Case             | O(n²)                   | O(n²)                |
| Predictability         | High                    | Lower                |
| Poor Input Sensitivity | Higher                  | Lower                |

## ⭐ Conclusion

This project demonstrates the importance of **pivot selection in QuickSort**.

Deterministic QuickSort is simple and predictable but can suffer from poor performance when the input is already sorted or arranged in an unfavorable order.

Randomized QuickSort improves robustness by randomly selecting the pivot, making consistently bad partitions less likely.

The performance table helps visualize the difference between the two approaches in terms of comparisons and execution time.

```
```
