all: 1 2 3 print

1:
	touch 1.c
2:
	touch 2.c
3:
	touch 3.c
	

print: $(wildcard *.c) # Print out file information about every .c file
	ls -la  $?

make clean:
	rm -f *.c