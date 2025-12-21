blah: blah.o
	cc blah.o -o blah # Runs third

blah.o: blah.c
	cc -c blah.c -o blah.o # Runs second
blah.c:
	echo "int main() { return 0; }" > blah.c # Runs first
clean:
	rm -f blah blah.o blah.c # Cleans up all generated files

.PHONY: clean

#If you delete blah.c, all three targets will be rerun. 
#If you edit it (and thus change the timestamp to newer than blah.o), 
#the first two targets will run. If you run touch blah.o (and thus change 
#the timestamp to newer than blah), 
#then only the first target will run. If you change nothing,
# none of the targets will run. Try it out!