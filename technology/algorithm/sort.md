---
title: Common Sorting Algorithms, Summarized
description: Notes on chapter 9 of the Chinese textbook 《大话数据结构》, with the author's own JavaScript version of each algorithm; for reference until the notes are rewritten as a summary.
published: true
date: 2026-09-30T13:35:19.000Z
tags: algorithm, sort
editor: markdown
dateCreated: 2026-09-30T13:35:19.000Z
---

**English** · [中文](/zh/technology/algorithm/sort.md)

*The Chinese page is mostly notes on chapter 9 of the textbook 《大话数据结构》 (Data Structures, Plainly Told). This English page only sums up the key points in our own words and keeps the author's JavaScript implementations; for the book-based notes and the C listings, see the [Chinese page](/zh/technology/algorithm/sort.md).*

# 9.2 Basic concepts and classification of sorting

Sorting rearranges records so that their keys are in order (non-decreasing or non-increasing).

The JavaScript examples sort dense arrays of finite numbers in ascending order by changing the input array. Read the examples to see what each algorithm assumes about equal keys, existing order and extra memory. The section numbers follow the original chapter, which makes it possible to compare each example with the corresponding notes.

## Stability of sorting
In a stable sort, records with equal keys keep their original relative order.
An unstable sort may swap them.

For example, mark two records with key `2` as `2a` and `2b`. Selection sort applied to `[2a, 2b, 1]` can swap `1` with `2a` and leave `[1, 2b, 2a]`. That reversal of equal-key records is a counterexample to stability. Bubble sort only swaps adjacent records in strict reverse order, so equal keys never pass one another.

## 9.2.2 Internal and external sorting

<u>If all the records fit in memory</u> it's __internal sorting__; otherwise it's external.

(1) Time performance
  The cost comes from **comparisons** and **moves**; a good internal sort keeps <u>both low</u>.

(2) Auxiliary space
  Extra memory beyond the data itself.

(3) Algorithm complexity
  *How complicated the algorithm is*, not how long it runs.

Internal sorts fall into **insertion**, **exchange**, **selection** and **merge** sorts.

## 9.2.3 Structures and functions used for sorting

Define this helper before running the bubble, selection, heap or quick sort examples. JavaScript starts at index `0`, while the book's C `SqList` starts its data at index `1` and reserves `r[0]` for a temporary value. The child-index formulas depend on that choice.

```js
function swap(arr, i, j) {
    const saved = arr[i];
    arr[i] = arr[j];
    arr[j] = saved;
}
```


# 9.3 Bubble sort

## 9.3.1 The simplest version
The book first shows an exchange sort that compares one position with every later position. Its swaps can cross multiple records. The bubble sort that follows compares neighbors, moving the smallest remaining key to the front of the unsorted part on each right-to-left pass.

## 9.3.2 The bubble sort algorithm

![bubblesort.jpg](/technology/algorithm/sort/bubblesort.jpg)
Small values float up like bubbles, hence the name.

## 9.3.3 Optimizing bubble sort

A flag stops the loop as soon as a pass makes no swaps.

```js
/* My bubble sort in JS */
const bubbleSort = (arr) => {
    if (arr == null || arr.length < 2) {
        return;
    }
    let i, j;
    let flag = true;
    for (i = 0; i < arr.length - 1 && flag; i++) {
        flag = false;
        for (j = arr.length - 2; j >= i; j--) {
            if (arr[j] > arr[j + 1]) {
                swap(arr, j, j + 1);
                flag = true;
            }
        }
    }
}
```

## 9.3.4 Complexity of bubble sort
Best case (already sorted): n-1 comparisons, O(n).
Worst case (reversed): n(n-1)/2 comparisons and about as many moves.
Overall: O(n^2).


# 9.4 Simple selection sort

Each pass picks the smallest remaining key and puts it in the next position.

## 9.4.1 The simple selection sort algorithm
A pass over `k` remaining records uses `k - 1` comparisons to find the minimum, then makes at most one swap.

```js
/* My selection sort in JS */
const selectSort =  (arr) => {
    if (arr == null || arr.length < 2) {
        return;
    }
    let i, j, min;
    for (i = 0; i < arr.length - 1; i++) {
        min = i;
        for (j = i + 1; j < arr.length; j++) {
            if (arr[min] > arr[j]) {
                min = j;
            }
        }
        if (min !== i) {
            swap(arr, i, min);
        }
    }
}
```
## 9.4.2 Complexity of simple selection sort
Always n(n-1)/2 comparisons, but at most n - 1 swaps.
The time remains O(n²). Fewer record moves can help when writes are expensive, while the optimized bubble sort can finish after one pass through an already sorted array.


# 9.5 Straight insertion sort

## 9.5.1 The straight insertion sort algorithm
Insert each record into the already sorted part in front of it. An optional `[start, end)` range confines the insertion to a subarray. Quick sort uses this form on small partitions.

```js
/* My insertion sort in JS */
const insertSort = (arr, start = 0, end = arr?.length ?? 0) => {
    for (let i = start + 1; i < end; i++) {
        const value = arr[i];
        let j = i - 1;
        while (j >= start && arr[j] > value) {
            arr[j + 1] = arr[j];
            j--;
        }
        arr[j + 1] = value;
    }
};
```

## 9.5.2 Complexity of straight insertion sort

It needs extra space for one record only; the running time depends on how ordered the input already is.
![insertsorto(n).jpg](/technology/algorithm/sort/insertsorto(n).jpg)


# 9.6 Shell sort

Insertion sort on subsequences of elements an increment apart, with the increment shrinking down to 1.

The long jumps move elements close to their places early, so the final pass has little left to do.

## 9.6.2 The shell sort algorithm
```js
// My shell sort
const shellSort = (arr) => {
    let gap = arr.length;
    while (gap > 1) {
        gap = Math.floor(gap / 3) + 1;
        for (let i = gap; i < arr.length; i++) {
            const value = arr[i];
            let j = i - gap;
            while (j >= 0 && arr[j] > value) {
                arr[j + gap] = arr[j];
                j -= gap;
            }
            arr[j + gap] = value;
        }
    }
};
```

## 9.6.3 Complexity of shell sort

Performance depends on the increment sequence. The JavaScript example repeatedly chooses `Math.floor(gap / 3) + 1`, giving `7, 3, 2, 1` for 20 elements. The gap-1 pass is ordinary insertion sort over the whole array and finishes the ordering.

Hibbard's sequence uses the increments `1, 3, 7, 15, …` (`2^k - 1` for positive integers `k`). For an array of `n` elements, use every increment smaller than `n`, from largest to smallest. For 20 elements, the passes use `15, 7, 3, 1`. With Hibbard's increments, the worst-case running time is `Θ(n^(3/2))`, compared with `Θ(n^2)` for ordinary insertion sort. [Robert Sedgewick, *A New Upper Bound for Shellsort* (1986), Theorems 1 and 2](https://sedgewick.io/wp-content/themes/sedgewick/papers/1986Shellsort.pdf#page=4)

The long moves of earlier passes can change the relative order of equal keys.


# 9.7 Heap sort

An improvement on selection sort, built on a **complete binary tree**:
- max-heap: every node is at least as large as its children;
- min-heap: every node is at most as large as its children.

## 9.7.1 The heap sort algorithm
Two questions: how to build a heap, and how to restore it after taking the top off.

Two loops:
- build a max-heap from the array;
- repeatedly swap the root to the end and re-heapify the rest.

![heapsort.jpg](/technology/algorithm/sort/heapsort.jpg)

Heapifying starts at the last parent and works back to the root. Node `i` in this zero-based array has potential children at `2 * i + 1` and `2 * i + 2`. Each extraction moves the largest value to the end of the current heap, then excludes that index from later repairs.

```js
// My heap sort in JS
const heapSort = (arr) => {
    for (let root = Math.floor(arr.length / 2) - 1; root >= 0; root--) {
        heapAdjust(arr, root, arr.length - 1);
    }
    for (let end = arr.length - 1; end > 0; end--) {
        swap(arr, 0, end);
        heapAdjust(arr, 0, end - 1);
    }
};

const heapAdjust = (arr, root, end) => {
    const value = arr[root];
    for (let child = 2 * root + 1; child <= end; child = 2 * root + 1) {
        if (child < end && arr[child] < arr[child + 1]) {
            child++;
        }
        if (value >= arr[child]) {
            break;
        }
        arr[root] = arr[child];
        root = child;
    }
    arr[root] = value;
};
```

## 9.7.2 Complexity of heap sort

The time goes into:
- building the heap
- re-heapifying after each removal

Building is O(n), and each of the n-1 re-heapify steps costs O(log n).

Total: **O(nlogn)** in every case.

It needs only one temporary slot, but it's unstable, and building the heap costs enough comparisons that it isn't worth it for tiny inputs.


# 9.8 Merge sort

## 9.8.1 The merge sort algorithm

Split the input until each run contains at most one item. Then merge two adjacent runs at a time. `mergeRuns` advances the cursor of the run that supplied the next value, until `[start, end)` is filled. If the leading keys match, it takes from the left run first. That is what preserves the original order of equal keys across the split. [Sedgewick and Wayne's merge implementation](https://github.com/kevin-wayne/algs4/blob/master/src/main/java/edu/princeton/cs/algs4/Merge.java)
```js
// My merge sort in JS
const mergeSort = (arr) => {
    const buffer = new Array(arr.length);

    function sortRun(start, end) {
        if (end - start < 2) {
            return;
        }
        const middle = start + Math.floor((end - start) / 2);
        sortRun(start, middle);
        sortRun(middle, end);
        mergeRuns(arr, buffer, start, middle, end);
    }

    sortRun(0, arr.length);
};

const mergeRuns = (arr, buffer, start, middle, end) => {
    let left = start;
    let right = middle;
    for (let index = start; index < end; index++) {
        if (left < middle && (right === end || arr[left] <= arr[right])) {
            buffer[index] = arr[left++];
        } else {
            buffer[index] = arr[right++];
        }
    }
    for (let index = start; index < end; index++) {
        arr[index] = buffer[index];
    }
};
```

## 9.8.2 Complexity of merge sort

Each pass is O(n) and there are about log2n passes: **O(nlogn)** in every case.

This recursive example reuses one buffer of `n` slots across all calls and needs O(log n) stack space. Its total auxiliary space is O(n). It keeps equal keys in their original order by choosing the left run first at a tie.

## 9.8.3 Merge sort without recursion

The bottom-up version uses the same `mergeRuns` above. Each pass doubles the run width and advances the start by twice that width. With five items and width 2, it merges the first two pairs and leaves the lone fifth item for the next pass, which merges a width-4 run with that item.
```js
// My merge sort in JS [non-recursive]
const mergeSort2 = (arr) => {
    const buffer = new Array(arr.length);
    for (let width = 1; width < arr.length; width *= 2) {
        for (let start = 0; start + width < arr.length; start += 2 * width) {
            const middle = start + width;
            const end = Math.min(start + 2 * width, arr.length);
            mergeRuns(arr, buffer, start, middle, end);
        }
    }
};
```


# 9.9 Quick sort
An exchange sort like bubble sort, but it moves elements across long distances, which cuts down comparisons and swaps.

## 9.9.1 The quick sort algorithm
Partition the array so keys at most as large as the pivot lie to its left and keys at least as large lie to its right. The pivot is at its final index. Sort each remaining interval separately.

## 9.9.2 Complexity of quick sort
### In the best case:
Even splits give a recursion depth of about log2n, with O(n) work per level:

T(n) ≤ 2T(n / 2) + n, T(1) = 0 T(n) ≤ 2(2T(n / 4) + n / 2) + n = 4T(n / 4)+2n
T(n) ≤ 4(2T(n / 8) + n / 4) + 2n = 8T(n / 8)+3n
……
T(n) ≤ nT(1) + (log2n) × n = O(nlogn)

So the best case is **O(nlogn)**.

### In the worst case:
Picking the first element as pivot for ordered distinct keys can leave only one nonempty side on every pass. The comparisons add up to O(n²). The median-of-three example handles some of those inputs better, yet it can still make lopsided splits, for example on a long run of equal keys.

### On average:
With the pivot equally likely to land at any position k:

![quicksorto(n).jpg](/technology/algorithm/sort/quicksorto(n).jpg)

Induction gives **O(nlogn)**.

Long-distance swaps make it unstable.

## 9.9.3 Optimizing quick sort
### 1. A better pivot
Use the median of the first, middle and last elements.

### 2. Skipping unnecessary swaps
Keep the pivot aside and shift values into place instead of swapping, then drop the pivot into its slot at the end.

### 3. A better plan for small arrays

Below a small size threshold, run insertion sort on the current partition. The example uses seven items. The threshold is a performance choice that depends on the input and implementation.

### 4. Cutting down recursion

Badly unbalanced splits can push the recursion depth toward n.

Recurse only on the smaller side and continue the larger side in the loop. Each recursive call handles at most half the previous interval, so stack depth is O(log n), including when partitions are lopsided. The loop can still do O(n²) comparisons. This example also uses `swap` and `insertSort` above.

```js
// My quick sort in JS (with the optimizations)
const quickSort = (arr) => {
    const cutoff = 7;

    function sortRange(low, high) {
        while (high - low + 1 > cutoff) {
            const pivot = partition(arr, low, high);
            if (pivot - low < high - pivot) {
                sortRange(low, pivot - 1);
                low = pivot + 1;
            } else {
                sortRange(pivot + 1, high);
                high = pivot - 1;
            }
        }
        insertSort(arr, low, high + 1);
    }

    sortRange(0, arr.length - 1);
};

const partition = (arr, low, high) => {
    const middle = low + Math.floor((high - low) / 2);
    if (arr[low] > arr[high]) {
        swap(arr, low, high);
    }
    if (arr[middle] > arr[high]) {
        swap(arr, middle, high);
    }
    if (arr[middle] > arr[low]) {
        swap(arr, middle, low);
    }
    const pivot = arr[low];

    while (low < high) {
        while (low < high && arr[high] >= pivot) {
            high--;
        }
        arr[low] = arr[high];

        while (low < high && arr[low] <= pivot) {
            low++;
        }
        arr[high] = arr[low];
    }
    arr[low] = pivot;
    return low;
};
```


# 9.10 Summary

![sortsclassify.jpg](/technology/algorithm/sort/sortsclassify.jpg)
![sortssummary.jpg](/technology/algorithm/sort/sortssummary.jpg)
