# Merge Sorted Arrays (TypeScript)

This project implements a highly efficient function to merge three integer arrays into a single sorted array (ascending). It achieves this **without using any built-in sort functions**.

## 📌 Features
* **Input:**
    * `collection_1`: Sorted Ascending (min -> max)
    * `collection_2`: Sorted Ascending (min -> max)
    * `collection_3`: Sorted Descending (max -> min)
* **Output:** A single array sorted in Ascending order.
* **Performance:** Uses a **Three-Pointer approach** to achieve **O(n)** time complexity (Linear Time).

## 📂 Project Structure
```text
.
├── src/
│   └── merge.ts         # The merge logic implementation
├── tests/
│   └── merge.test.ts    # Unit tests
├── package.json         # Project dependencies
├── jest.config.js       # Testing configuration
└── tsconfig.json        # TypeScript configuration (optional)