#problem1
# Sum of Distinct Elements Algorithm

## Description
This program calculates the sum of all elements that are **not common** between two arrays (`set1` and `set2`).  
It adds only the elements that appear in one array but not in the other.

---

## Input
- `n`: size of both arrays
- `set1`: first array of size `n`
- `set2`: second array of size `n`

---

## Output
- The sum of all elements that are **distinct (non-common)** between the two arrays.

---

## Algorithm

1. Initialize `sum = 0`
2. Read `n`
3. Read elements of `set1`
4. Read elements of `set2`

### Step 1: Check elements of set1
5. For each element in `set1`:
   - Check if it exists in `set2`
   - If it does NOT exist, add it to `sum`

### Step 2: Check elements of set2
6. For each element in `set2`:
   - Check if it exists in `set1`
   - If it does NOT exist, add it to `sum`

7. Print `sum`

---

## Complexity
- Time Complexity: O(n²)
- Space Complexity: O(1) (excluding input arrays)

---

## Example

### Input
set1 = [1, 2, 3]  
set2 = [3, 4, 5]

### Process
Distinct elements = 1, 2, 4, 5

### Output
sum = 12

---

## Notes
- This is equivalent to finding the **symmetric difference** between two sets and summing it.

  #problem2
  # Dot Product & Orthogonality Check

## Description

This program calculates the **dot product** of two vectors and determines whether they are **orthogonal**.

Two vectors are orthogonal if their dot product is equal to **0**.

---

## Input

* `n` → number of vector pairs
* For each pair:

  * `m` → size of the vectors
  * `v1` → first vector of size `m`
  * `v2` → second vector of size `m`

---

## Output

For each vector pair:

* `"Orthogonal"` if the dot product equals `0`
* `"Not Orthogonal"` otherwise

---

## Formula

### Dot Product Formula

```text
v1 · v2 = Σ (v1[i] × v2[i])   for i = 0 → m-1
```

Which means:

```text
v1[0] × v2[0] + v1[1] × v2[1] + ... + v1[m-1] × v2[m-1]
```

### Orthogonality Condition

```text
v1 · v2 = 0
```

If the dot product equals `0`, the vectors are orthogonal.

---

## Algorithm

### Procedure: `dot_product`

1. Initialize `ps = 0`
2. For each index `i` from `0` to `m-1`:

   * Multiply `v1[i] * v2[i]`
   * Add the result to `ps`
3. Return `ps`

---

## Main Algorithm

1. Read `n` (number of vector pairs)

2. Repeat for each pair:

   * Read `m` (vector size)
   * Input vector `v1`
   * Input vector `v2`
   * Call `dot_product(v1, v2, m, ps)`
   * If `ps == 0`

     * Print `"Orthogonal"`
   * Else

     * Print `"Not Orthogonal"`

---

## Example

### Input

```txt
2
3
1 2 3
4 -5 6
2
1 2
2 -1
```

### Output

```txt
Not Orthogonal
Orthogonal
```
