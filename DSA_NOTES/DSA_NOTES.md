# Selection Sort

Selection Sort repeatedly finds the smallest element from the unsorted part of the array and swaps it into its correct position at the front.

## Code & Trace

```cpp
#include <iostream>
#include <vector>
using namespace std;

void selectionSort(vector<int>& arr) {
    int n = arr.size();                 // Example: arr = [29, 10, 14, 13], n = 4

    for (int i = 0; i < n - 1; i++) {   // Pass 1: i = 0 | Pass 2: i = 1 | Pass 3: i = 2
        int minIdx = i;                 // P1: minIdx=0 (29) | P2: minIdx=1 (29) | P3: minIdx=2 (14)

        for (int j = i + 1; j < n; j++) {
            if (arr[j] < arr[minIdx]) { // P1: 10<29 (minIdx=1), 14<10 (no), 13<10 (no)
                minIdx = j;             // P2: 14<29 (minIdx=2), 13<14 (minIdx=3)
            }                           // P3: 29<14 (no, stays minIdx=2)
        }

        swap(arr[i], arr[minIdx]);      // P1: swap(29,10) -> [10, 29, 14, 13]
    }                                   // P2: swap(29,13) -> [10, 13, 14, 29]
}                                       // P3: swap(14,14) -> [10, 13, 14, 29]
```
# Bubble Sort

Bubble Sort repeatedly steps through the array, compares adjacent elements, and swaps them if they are in the wrong order so larger elements "bubble" up to the end in each pass.

## Code & Trace

```cpp
#include <iostream>
#include <vector>
using namespace std;

void bubbleSort(vector<int>& arr) {
    int n = arr.size();                     // Example: arr = [29, 10, 14, 13], n = 4

    for (int i = 0; i < n - 1; i++) {       // Pass 1: i = 0 | Pass 2: i = 1 | Pass 3: i = 2
        bool swapped = false;               // P1: false     | P2: false     | P3: false

        for (int j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {      // P1: 29>10 (swap) -> [10,29,14,13]
                swap(arr[j], arr[j + 1]);   //     29>14 (swap) -> [10,14,29,13]
                swapped = true;             //     29>13 (swap) -> [10,14,13,29] (swapped=true)
            }                               // P2: 10>14 (no), 14>13 (swap) -> [10,13,14,29] (swapped=true)
        }                                   // P3: 10>13 (no), 13>14 (no) -> [10,13,14,29] (swapped=false)

        if (!swapped) break;                // P1: continue  | P2: continue  | P3: break early (sorted)
    }
}
```