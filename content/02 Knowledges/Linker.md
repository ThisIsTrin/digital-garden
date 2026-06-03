#computer 

Linker combine object files into one executables

boot.o + kernel.o -> kernel.bin

Linker:
1. Combine object files
2. Resolves symbols/functions
3. Lay out memories
4. Create Exec file

# Symbol Resolution
Linker find where the function is in memories then patch to machine code
# Memory Layout
- Where code goes  
- Where data goes  
- Where stack goes  
- Entry point
