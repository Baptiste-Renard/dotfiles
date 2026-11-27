# GDB Cheat Sheet

---

## Compiling for Debugging

With GCC
- `-g` enables debug symbols
- `-O0` disables optimizations

---

## Starting and Stopping Execution

```gdb
help / c            # Help GDB command
run / r             # Start program from beginning
run arg1 arg2       # Start program with arguments
continue / c        # Continue to next breakpoint
kill                # Kill the debugged process
quit / q            # Exit GDB
```

---

## Breakpoints

### Set Breakpoints

```gdb
break main                   # Break at function
break file.c:42              # Break at specific line
break 42                     # Break at line in current file
```

### Conditional Breakpoints

```gdb
break foo if x == 10
break file.c:42 if x == 10
```

### List Breakpoints

```gdb
info breakpoints
info break
```

### Enable / Disable Breakpoints

```gdb
disable 1
enable 1
```

### Delete (Clear) Breakpoints

```gdb
delete                 # Delete ALL breakpoints
delete 1               # Delete breakpoint number 1
delete 1 2 3           # Delete multiple breakpoints
clear                   # Clear breakpoint at current line
clear file.c:42         # Clear breakpoint at specific line
clear function_name     # Clear breakpoint at function
```

---

## Stepping Through Code

```gdb
next / n            # Step over function calls
step / s            # Step into function calls
finish              # Run until current function returns
continue            # Continue execution of the program, stop at a breakpoint
```

---

## Viewing Source and Location

```gdb
list / l            # Show source code
list 10             # Show source around line 10
frame               # Show current function and line
info line           # Info about current source line
where / bt          # Backtrace (call stack)
```

---

## Disassemble

```gdb
disassemble main # Show main's assembly code
```

---

## Variables and State Inspection

```gdb
p x             # Print variable x
print *ptr          # Dereference pointer
info locals         # Show local variables
info args           # Show function arguments
```

Auto-display variable every stop:
```gdb
display x
undisplay
```

---

## Stack and Frames

```gdb
bt                  # Backtrace
up                  # Move up stack frame
down                # Move down stack frame
frame 2             # Switch to frame #2
```

---

## Signals and Execution Control

```gdb
info signals
handle SIGSEGV stop print
```

---

## Enable TUI Mode

```gdb
tui enable
```
