# OPC · Computer Organization and Programming

Coursework for *Organización y Programación de Computadoras*. The exercises use Microsoft Macro Assembler (MASM) for 32-bit x86 on Windows. Many use Irvine32 routines to read input, print values, and inspect registers or memory.

## Build and run OpArrArg from a clean clone

[OpArrArg.asm](asmFilesa/OpArrArg.asm) passes an input array, its length, and a destination address to a procedure through the stack. The procedure subtracts `30h` (48 decimal) from each element, writes the results to the destination array, and returns their sum through the stack.

### Using the Visual Studio developer command prompt

Install Git for Windows and Visual Studio or Visual Studio Build Tools with **Desktop development with C++**, the MSVC x86 tools, and a Windows SDK. Open the **x86 Native Tools Command Prompt for VS 2022**. The following commands were verified on a clean checkout with the v143 toolset. They build into a new directory and use the Irvine headers and library supplied in the repository.

```bat
git clone https://github.com/DiegoHuesos/x86-assembly-masm-coursework.git
cd x86-assembly-masm-coursework
mkdir build
tar -xf Irvine.zip -C build Irvine/Irvine32.inc Irvine/Irvine32.lib Irvine/SmallWin.inc Irvine/VirtualKeys.inc
ml /nologo /c /coff /Ibuild\Irvine /Fobuild\OpArrArg.obj asmFilesa\OpArrArg.asm
link /nologo /subsystem:console /machine:x86 /safeseh:no /out:build\OpArrArg.exe build\OpArrArg.obj build\Irvine\Irvine32.lib kernel32.lib user32.lib
build\OpArrArg.exe
```

Run the executable in the console to see Irvine's output. The expected array dumps and sum are:

```text
00000040  00000020  00000030  00000050  00000015
00000010  FFFFFFF0  00000000  00000020  FFFFFFE5
Suma de elementos de arrayr = +5
```

The second row represents the signed values 16, −16, 0, 32, and −27.

### Using the original Visual Studio solution

Open [Project.sln](PrjTtVS19rmt/Project.sln) and select **Debug | Win32**. The project already points to `asmFilesa\OpArrArg.asm`. It targets Visual Studio 2019's v142 toolset and expects `Irvine32.inc` and `Irvine32.lib` in `C:\Irvine`. If you used the extraction command above, point **Microsoft Macro Assembler → General → Include Paths** and **Linker → General → Additional Library Directories** to `$(SolutionDir)..\build\Irvine`. With Visual Studio 2022, select v143 under **Configuration Properties → General → Platform Toolset** if v142 is unavailable.

Choose **Build → Rebuild Solution**, then use **Ctrl+F5** to run. Rebuilding matters because the repository includes an older executable in `PrjTtVS19rmt\Debug`. The developer-prompt commands above also work independently of the IDE project settings.

## Exercise inventory

The repository contains 55 tracked assembly sources. In the x86 MASM check, **50 assembled into object files**, **4 reported assembly errors**, and **1 was an include file** assembled through its parent. *Assembled* records the object-file check only. *Ran* marks the end-to-end build and execution of `OpArrArg.asm`.

### Basics, console I/O, and memory

| Source | What it does | Check |
| --- | --- | --- |
| [uno.asm](asmFilesa/uno.asm) | Loads constants into registers, adds 3 to ECX, and displays register state. | Assembled |
| [dos.asm](asmFilesa/dos.asm) | Dumps three DWORDs using Irvine's DumpMem routine. | Assembled |
| [tres.asm](asmFilesa/tres.asm) | Prints integers in signed decimal and hexadecimal to compare representations. | Assembled |
| [cuatro.asm](asmFilesa/cuatro.asm) | Reads an integer, adds two, and prints the result. | Assembled |
| [cinco.asm](asmFilesa/cinco.asm) | Reads a string, records its length, and increments its second character. | Assembled |
| [once.asm](asmFilesa/once.asm) | Dumps contiguous BYTE, WORD, and DWORD data, then sums the values using different register widths. | Assembled |
| [AddSub1a.asm](asmFilesa/AddSub1a.asm) | Adds and subtracts constants in EAX, dumping registers between operations. | Assembled |
| [AddSub2a.asm](asmFilesa/AddSub2a.asm) | Performs the same arithmetic on DWORD variables and stores the result in finalVal. | Assembled |
| [ejerBB02a.asm](asmFilesa/ejerBB02a.asm) | Loads signed and unsigned words into registers using sign extension and zero extension. | Assembled |
| [ejerBB03a.asm](asmFilesa/ejerBB03a.asm) | Uses LENGTHOF and TYPE to dump the three elements of rever1. | Assembled |
| [label.asm](asmFilesa/label.asm) | Uses LABEL to access the same address at different widths and compare memory dumps. | Assembled |
| [ptr.asm](asmFilesa/ptr.asm) | Swaps two four-byte blocks in a string using DWORD PTR and XCHG. | Assembled |

### Control flow and integer arithmetic

| Source | What it does | Check |
| --- | --- | --- |
| [1tradejemIF-Then.asm](asmFilesa/1tradejemIF-Then.asm) | Implements an unsigned IF with CMP and JBE. | Assembled |
| [2tradejemIF-Then-Else.asm](asmFilesa/2tradejemIF-Then-Else.asm) | Uses a signed comparison and two branches to update one of two variables. | Assembled |
| [3tradejemWhile.asm](asmFilesa/3tradejemWhile.asm) | Tests a condition before each iteration, computes a value, and increments a counter. | Assembled |
| [4tradejemDoWhile.asm](asmFilesa/4tradejemDoWhile.asm) | Executes the loop body before testing whether to repeat it. | Assembled |
| [bGar.asm](asmFilesa/bGar.asm) | Reads two integers and branches on an unsigned comparison. | Assembled |
| [ejerCiclo.asm](asmFilesa/ejerCiclo.asm) | Reads four integers and classifies each as negative or nonnegative. | Assembled |
| [EjerBG.asm](asmFilesa/EjerBG.asm) | Prints and sums N terms of the sequence 1, 4, 7, … | Assembled |
| [EjerBG_3.asm](asmFilesa/EjerBG_3.asm) | Incomplete variant of the step-three sequence. Several variables and output labels are undefined. | Error |
| [EjerBK3.asm](asmFilesa/EjerBK3.asm) | Reads a character, maps D to E and G to F, and echoes other characters. | Assembled |
| [EjerBKa.asm](asmFilesa/EjerBKa.asm) | Uses conditional directives and repeated multiplication to calculate a factorial. | Assembled |
| [EjerBLa.asm](asmFilesa/EjerBLa.asm) | Template for reversing four input values. The implemented body prints the farewell. | Assembled |
| [TareaBK_1.asm](asmFilesa/TareaBK_1.asm) | Generates triangular numbers with alternating signs and accumulates the sum. | Assembled |
| [TareaEj3.asm](asmFilesa/TareaEj3.asm) | Checks the signs of two integers and computes their product by repeated addition. | Assembled |
| [cdq.asm](asmFilesa/cdq.asm) | Sign-extends −48 with CDQ and divides by five with IDIV to obtain quotient and remainder. | Assembled |
| [slide19.asm](asmFilesa/slide19.asm) | Examines the status flags after negating 1, 0, and the minimum signed byte. | Assembled |
| [slide20.asm](asmFilesa/slide20.asm) | Examines flags after negation, addition, and subtraction at signed and unsigned boundaries. | Assembled |
| [slides4y5.asm](asmFilesa/slides4y5.asm) | Uses MUL with 8-, 16-, and 32-bit unsigned operands. | Assembled |
| [slides6y7.asm](asmFilesa/slides6y7.asm) | Traces the high and low halves of unsigned multiplication results. | Assembled |
| [slides12y13.asm](asmFilesa/slides12y13.asm) | Demonstrates signed multiplication with IMUL at different operand widths. | Assembled |

### Arrays, strings, and bit operations

| Source | What it does | Check |
| --- | --- | --- |
| [BMp01a.asm](asmFilesa/BMp01a.asm) | Walks a DWORD array by pointer, adds 10h to each element, and accumulates the total. | Assembled |
| [Direccionamiento_Indirecto_1.asm](asmFilesa/Direccionamiento_Indirecto_1.asm) | Updates and sums five values by dereferencing ESI and advancing the pointer by the element size. | Assembled |
| [Operandos_Indexados.asm](asmFilesa/Operandos_Indexados.asm) | Updates and sums the array using an index measured in bytes. | Assembled |
| [Scale_Factor.asm](asmFilesa/Scale_Factor.asm) | Performs the same traversal with an element index scaled by TYPE. | Assembled |
| [Sg1Exg176262DHD.asm](asmFilesa/Sg1Exg176262DHD.asm) | Walks twelve fixed-width text records, inserts null terminators, and prints each numbered string. | Assembled |
| [TareaEjerBM01a.asm](asmFilesa/TareaEjerBM01a.asm) | Reads one to ten temperatures, finds the minimum and its position, and lists readings in reverse with their parity. | Assembled |
| [InvStr1a.asm](asmFilesa/InvStr1a.asm) | Reverses a string using the stack and a moving character pointer. | Assembled |
| [InvStr1p.asm](asmFilesa/InvStr1p.asm) | Reverses the same string using indexed access and 32-bit pushes and pops. | Assembled |
| [WriteBin.asm](asmFilesa/WriteBin.asm) | Converts a DWORD to binary text and separates groups of four bits. | Assembled |
| [MultiShfProc1.asm](asmFilesa/MultiShfProc1.asm) | Shifts three DWORDs right through the carry flag and displays the before-and-after values in hex and binary. | Assembled |
| [Tests.asm](Tests.asm) | Defines output macros and chains SHR and RCR across three DWORDs. The farewell symbol adios is undefined. | Error |
| [AdiExtena.asm](asmFilesa/AdiExtena.asm) | Unfinished 96-bit addition exercise. Its loop directive is incomplete and the result array is never populated. | Error |

### Stack and procedures

| Source | What it does | Check |
| --- | --- | --- |
| [stack01a.asm](asmFilesa/stack01a.asm) | Pushes one DWORD and pops two 16-bit values to examine the order of its halves. | Assembled |
| [matCAa.asm](asmFilesa/matCAa.asm) | Passes 20, 10, and 30 in registers to Sum3 and prints their sum. | Assembled |
| [matCAb.asm](asmFilesa/matCAb.asm) | Passes 2002h on the stack to nomPro, which adds 15h and returns the result on the stack. | Assembled |
| [matCAb_2_main.asm](asmFilesa/matCAb_2_main.asm) | Runs the same stack-based example with the procedure body in a separate include file. | Assembled |
| [matCAb_2_proc.asm](asmFilesa/matCAb_2_proc.asm) | Implements nomPro for inclusion by matCAb_2_main.asm. | Include |
| [OpArrArg.asm](asmFilesa/OpArrArg.asm) | Passes array arguments through the stack, subtracts 30h per element, and returns the sum. | Ran |
| [TareaEjerCB_1.asm](asmFilesa/TareaEjerCB_1.asm) | Reads and sums salaries using stack arguments, nested procedures, and console cursor positioning. | Assembled |
| [TareaEjerCB_2.asm](asmFilesa/TareaEjerCB_2.asm) | Classifies characters as uppercase, lowercase, or other, then swaps letter case in the input string. | Assembled |

### Floating point

| Source | What it does | Check |
| --- | --- | --- |
| [fpu00a.asm](asmFilesa/fpu00a.asm) | Reads a real number, loads a constant, subtracts another, and displays the x87 stack. | Assembled |
| [EjerCEg1.asm](asmFilesa/EjerCEg1.asm) | Demonstrates x87 initialization, floating-point input, subtraction, and stack inspection. | Assembled |
| [fpu02a.asm](asmFilesa/fpu02a.asm) | Fills the eight x87 stack slots and attempts a ninth load. | Assembled |
| [EjerCEg2.asm](asmFilesa/EjerCEg2.asm) | Unfinished real-number list exercise. It attempts to read values for scaling and printing, but the latter procedures are stubs. | Error |
