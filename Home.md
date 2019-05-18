# ECE 289 Computer Organization
This is what I got so far in this class. In the wiki, the file is going to be attached down below.
The picture can help me explain the concept.
## Badge 1
1.for loop: [For_loop.asm](https://github.com/GHaoM/ECE289/blob/master/For_loop.asm)
***

2.while loop: [While_loop.asm](https://github.com/GHaoM/ECE289/blob/master/While_loop.asm)
***

3.if/else if/else:[if_else_structure.asm](https://github.com/GHaoM/ECE289/blob/master/if_else_structure.asm)
***

4.integer array initialization - dynamic memory allocation (syscall 9 in MIPS, malloc in C)
5.string initialization - dynamic memory allocation (syscall 9 in MIPS, malloc in C)
:[sbrk_int_string](https://github.com/GHaoM/ECE289/blob/master/sbrk_int_string)
The source code covers 2 questions. The essential point is to know how many bytes an int, a character could use. And Make enough room for the content. After address changing, store it into the stack in case lose it and use it again.
***

6.recursive function call:[Recursive_function](https://github.com/GHaoM/ECE289/blob/master/Recursive_func.asm)
[recursive function](https://github.com/GHaoM/ECE289/blob/master/Recursive_func2)
***

7.finds the length of a string:[length_string](https://github.com/GHaoM/ECE289/blob/master/length_string)
***
## Badge2
1.Add/Subtract:
Every number 32-bit integer was stored in the register when add or subtract happens. The result is a destination address. If multiple additions and subtract appears and you need the result during the calculation, you probably need to jump out and save it into memory separately.
***

2.Load/Store from memory
3.Load/Store from registers

![Logic concept](https://github.com/GHaoM/ECE289/blob/master/Badge2.png)

![](https://github.com/GHaoM/ECE289/blob/master/Badge2_ex2.png)
The picture shows the calculation within the data of the register. The computer needs registers to help it load/store from memory. So, load/store from registers is faster than load/store from memory theoretically. If the computer needs to do the calculation about the data in memory, for example, the computer needs to move the data to register and finish the calculation.
***

4.Branch

![](https://github.com/GHaoM/ECE289/blob/master/Badge2_ex1.png)
We can see that the operation of the computer is to jump to a new address and start a new operation. Actually, the branch is changing of address. Other than that, each of the operations requires a certain time to finish the job. 
***

## Badge3 miss

## IntermediaAssembly
6 corresponding MIPS file:
[gcd](https://github.com/GHaoM/ECE289/blob/master/gcd.asm)
[int_to_string](https://github.com/GHaoM/ECE289/blob/master/int_to_string.asm)
[matrix_multiply](https://github.com/GHaoM/ECE289/blob/master/matrix_multiply.asm)
[matrix_scalar_multiply](https://github.com/GHaoM/ECE289/blob/master/matrix_scalar_multiply.asm)
[pop_count](https://github.com/GHaoM/ECE289/blob/master/pop_count.asm)
[testrig](https://github.com/GHaoM/ECE289/blob/master/testrig.asm)
These are some records or undestand of some function. many of them are simply cannot work.
***
2 optimized file:
[optimized_int_to_string](https://github.com/GHaoM/ECE289/blob/master/optimized_int_to_string.asm)
[optimized_pop_count](https://github.com/GHaoM/ECE289/blob/master/optimized_pop_count.asm)
***

## Intermedia-
Login using an ssh tool to: "ceclnx01.cec.miamioh.edu"
Use the commands: ls, cd, mkdir, rm, mv, top, who, pwd
![Linux_Command](https://github.com/GHaoM/ECE289/blob/master/linux_command.png)
***