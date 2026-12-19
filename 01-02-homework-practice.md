# Lessons 1-2 Homework Practice

**Subject:** Cambridge IGCSE 0478  
**Name:** ____________________

Complete all 10 tasks. Show your working. Do not use a calculator.

## 1. Trace a loop

```text
Total <- 10
FOR Count <- 1 TO 3
    Total <- Total - Count
NEXT Count
OUTPUT Total
```

Complete the trace table.

| Loop iteration | Count | Total before | Calculation | Total after |
|---|---:|---:|---|---:|
| 1 | 1 | 10 | 10 - 1 | 9 |
| 2 | 2 | 9 | 9 - 2 | 7 |
| 3 | 3 | 7 | 7 - 3 | 4 |

**Final output:** ____________________

**Working and explanation:**  
____________________________________________________________  
____________________________________________________________

## 2. Trace a loop with a selection

```text
Total <- 0
FOR Count <- 1 TO 4
    IF Count MOD 2 = 0 THEN
        Total <- Total + Count
    ENDIF
NEXT Count
OUTPUT Total
```

What values of `Count` enter the `IF` statement?

____________________________________________________________

What is the final value of `Total`?

____________________________________________________________

## 3. AND gate

Complete the table.

| Input A | Input B | AND output |
|---|---|---|
| 1 | 1 | |
| 1 | 0 | |
| 0 | 1 | |
| 0 | 0 | |

In one sentence, explain how an AND gate works.

____________________________________________________________

## 4. OR gate

Complete the table.

| Input A | Input B | OR output |
|---|---|---|
| 1 | 1 | |
| 1 | 0 | |
| 0 | 1 | |
| 0 | 0 | |

In one sentence, explain the difference between AND and OR.

____________________________________________________________

## 5. Binary to denary

Convert `10110110` to denary. Show each place value that contributes.

________________________________________________________________

**Answer:** ____________________

## 6. Denary to 8-bit binary

Convert denary 75 to 8-bit binary. Show your selected powers of 2.

Selected powers: _____________________________________________

**8-bit binary:** ____________________

## 7. 7-bit binary to hexadecimal

Convert `1110011` to hexadecimal.

1. Pad the number to 8 bits:
2. Split it into two nibbles:
3. Convert each nibble:
4. Hexadecimal answer:

____________________________________________________________

## 8. Hexadecimal to denary

Convert `B6` to denary.

Show the place-value calculation.

________________________________________________________________

**Answer:** ____________________

## 9. Image size

A bitmap image has:

- Width: 256 pixels
- Height: 128 pixels
- Colour depth: 8 bits per pixel
- No metadata

Calculate the uncompressed size in bits and then in KiB.

**Formula:** _________________________________________________

**Size in bits:** _____________________________________________

**Size in bytes:** ____________________________________________

**Size in KiB:** ______________________________________________

## 10. Sound size and compression choice

An uncompressed stereo recording has:

- Sample rate: 4,096 Hz
- Sample resolution: 16 bits per sample
- Duration: 2 seconds
- 2 channels

**a)** Calculate the uncompressed size in bits.

________________________________________________________________

**Answer in KiB:** ______________________________________________

**b)** Encode this sequence using run-length encoding:

`W W W B B W W W W`

________________________________________________________________

**c)** State whether lossless or lossy compression should be used for executable program code and explain why.

________________________________________________________________

---

## Answer key

Use this only after attempting all tasks.

1. `1 -> 9`, `2 -> 7`, `3 -> 4`; final output is **4**.
2. Counts 2 and 4 enter the selection. `0 + 2 + 4 = 6`; final Total is **6**.
3. AND outputs: `1, 0, 0, 0`. AND output is 1 only when both inputs are 1.
4. OR outputs: `1, 1, 1, 0`. OR output is 1 when at least one input is 1.
5. `10110110` = 128 + 32 + 16 + 4 + 2 = **182**.
6. 75 = 64 + 8 + 2 + 1 = **01001011**.
7. Pad to `01110011`; split to `0111 0011`; 0111 = 7 and 0011 = 3; answer **73**.
8. B = 11; `11 × 16 + 6 = 182`.
9. `256 × 128 × 8 = 262,144 bits = 32,768 bytes = 32 KiB`.
10. `4,096 × 16 × 2 × 2 = 262,144 bits = 32 KiB`. RLE = `(3,W) (2,B) (4,W)`. Use **lossless** compression for executable code because every byte must be reconstructed exactly.
