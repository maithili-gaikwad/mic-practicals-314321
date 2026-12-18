# Microprocessor Programming Practicals (314321)

MSBTE Semester 4 (K Scheme) — **Microprocessor Programming (Course Code: 314321)** practicals implemented in **8086 Assembly Language (TASM / MASM / EMU8086)**.

## List of Practicals

| Sr. No. | LLO | Practical Title | Files |
| :---: | :---: | :--- | :--- |
| 1 | LLO 1.1–1.2 | Identification of Various Blocks in 8086 Microprocessor Architecture | [8086_architecture.md](practical-01-8086-architecture/8086_architecture.md) |
| 2 | LLO 2.1–2.2 | Use Assembly Language Programming (ALP) Tools and Directives | [alp_tools_and_directives.md](practical-02-alp-tools-directives/alp_tools_and_directives.md), [practical_02.asm](practical-02-alp-tools-directives/practical_02.asm) |
| 3 | LLO 3.1–3.2 | ALP for Addition and Subtraction using Different Addressing Modes | [practical_03.asm](practical-03-addition-subtraction/practical_03.asm) |
| 4 | LLO 4.1–4.2 | ALP for Multiplication of 16-bit Unsigned and Signed Numbers | [practical_04.asm](practical-04-multiplication/practical_04.asm) |
| 5 | LLO 5.1–5.2 | ALP for Division of Unsigned and Signed Numbers | [practical_05.asm](practical-05-division/practical_05.asm) |
| 6 | LLO 6.1–6.2 | ALP to Add, Subtract, Multiply, and Divide BCD Numbers | [practical_06.asm](practical-06-bcd-arithmetic/practical_06.asm) |
| 7 | LLO 7.1–7.4 | ALP for Block Transfer (Without and With String Instructions) | [practical_07.asm](practical-07-block-transfer/practical_07.asm) |
| 8 | LLO 8.1–8.3 | ALP to Find Sum of Series (Hexadecimal and BCD Numbers) | [practical_08.asm](practical-08-sum-of-series/practical_08.asm) |
| 9 | LLO 9.1–9.4 | ALP to Find Smallest and Largest Number from an Array | [practical_09.asm](practical-09-smallest-largest/practical_09.asm) |
| 10 | LLO 10.1–10.3 | ALP to Sort Array Numbers in Ascending and Descending Order | [practical_10.asm](practical-10-sorting-array/practical_10.asm) |
| 11 | LLO 11.1–11.2 | ALP to Find Length of String and Concatenate Two Strings | [practical_11.asm](practical-11-string-length-concat/practical_11.asm) |
| 12 | LLO 12.1–12.2 | ALP for String Copy and String Reverse | [practical_12.asm](practical-12-string-copy-reverse/practical_12.asm) |
| 13 | LLO 13.1–13.2 | ALP to Compare Two Strings (Without and With String Instructions) | [practical_13.asm](practical-13-string-compare/practical_13.asm) |
| 14 | LLO 14.1–14.2 | ALP to Check Odd/Even and Count Odd & Even Numbers in Array | [practical_14.asm](practical-14-odd-even/practical_14.asm) |
| 15 | LLO 15.1–15.2 | ALP to Check Positive/Negative and Count in Array | [practical_15.asm](practical-15-positive-negative/practical_15.asm) |
| 16 | LLO 16.1–16.2 | ALP to Count Number of '0's and '1's in a 16-bit Number | [practical_16.asm](practical-16-count-zeros-ones/practical_16.asm) |
| 17 | LLO 17.1–17.4 | ALP for Arithmetic Operations & `Z = (A + B) * (C + D)` using Procedures | [practical_17.asm](practical-17-procedures/practical_17.asm) |
| 18 | LLO 18.1–18.3 | ALP for Arithmetic Operations & `Z = (A + B) * (C + D)` using Macros | [practical_18.asm](practical-18-macros/practical_18.asm) |

## Assembling & Debugging (TASM / MASM)

```bat
tasm practical_03.asm
tlink practical_03.obj
td practical_03.exe
```
