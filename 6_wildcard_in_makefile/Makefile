all: 1.c 2.c 3.c print

1.c:
	touch 1.c
2.c: 1.c
	touch 2.c
3.c: 2.c
	touch 3.c
	

print: $(wildcard *.c) # Print out file information about every .c file
	ls -la  $?


make clean:
	rm -f *.c