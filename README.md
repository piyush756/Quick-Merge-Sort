# Quick and Merge Sort Implementations

This repository contains clean, efficient implementations of two of the most popular divide-and-conquer sorting algorithms: **Quick Sort** and **Merge Sort**. It serves as a practical reference for understanding their inner workings, performance trade-offs, and structural differences.

## 🚀 Algorithms Included

### 1. Quick Sort
An in-place sorting algorithm that picks an element as a pivot and partitions the given array around it. 
* **Time Complexity:** $O(n \log n)$ average, $O(n^2)$ worst-case
* **Space Complexity:** $O(\log n)$ auxiliary (due to recursive call stack)
* **Type:** Internal, In-place, Unstable

### 2. Merge Sort
A stable, external sorting algorithm that divides the input array into two halves, calls itself for the two halves, and then merges the two sorted halves.
* **Time Complexity:** $O(n \log n)$ in all cases (best, average, worst)
* **Space Complexity:** $O(n)$ auxiliary (requires extra memory for merging)
* **Type:** External, Stable

---

## 📊 Comparison At A Glance

| Feature | Quick Sort | Merge Sort |
| :--- | :--- | :--- |
| **Average Time** | $O(n \log n)$ | $O(n \log n)$ |
| **Worst Time** | $O(n^2)$ | $O(n \log n)$ |
| **Space Complexity** | $O(\log n)$ (In-place) | $O(n)$ (Requires extra space) |
| **Stability** | Unstable | Stable |
| **Preferred For** | Arrays / RAM-constrained systems | Linked Lists / Large datasets |

---

## 🛠️ Getting Started

### Prerequisites
Ensure you have a compiler or runtime environment installed (e.g., GCC for C++, Python, or JDK for Java, depending on the language you choose to implement this in).

### How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/piyush756/Quick-Merge-Sort.git](https://github.com/piyush756/Quick-Merge-Sort.git)
