The keyboard is split into two halves - each half has four rows of six keys. Note that in later revisions of the hardware, the 
Ctrl key is in the bottom row, and Shift in the row above, swapped from the positions shown in this drawing.
 
![keyboard_design](https://user-images.githubusercontent.com/5371724/222570119-c1fa1a20-a411-4cc4-b1cc-7f714251edec.jpg)

There are therefore eight rows in total:

| Row | Port   | Keys (Bit 0 -> Bit 6) |
|-----|--------|------|
|  0  | 0FE00h | `v c x z CTRL` (row 0 has the last key missing)|
|  1  | 0FD00h | `g f d s a SHIFT` |
|  2  | 0FB00h | `t r e w q DOWN` |
|  3  | 0F700h | `5 4 3 2 1 UP` |
|  4  | 0EF00h | `6 7 8 9 0 DELETE` |
|  5  | 0DF00h | `y u i o p ;` |
|  6  | 0BF00h | `h j k l . ENTER` |
|  7  | 07F00h | `b n m SPACE LEFT RIGHT` |

Keyboard is at port `0rr00h`

Set **one** of A8 - A15 low to read a row into bits D0 - D5 (low = pressed)

```
e.g.         LD  BC,0hFD00      ; A9 is low -> Read Row 1
             IN  A, (C)         ; A contains keys G, F, D, S, A, CTRL
```