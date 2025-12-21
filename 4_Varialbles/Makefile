# files := file1 file2  # Define a variable 'files' with two file names
# some_file: $(files)     # 'some_file' depends on the files listed in the variable (file1 and file2)
# 	echo "Look at this variable: " $(files)
# 	touch some_file

# file1: 		
# 	touch file1 
# file2:
# 	touch file2

# .PHONY: clean
# clean:
# 	rm -f file1 file2 some_file\


define COMMENTS	
	The problem .PHONY solves
	Normally, make decides whether to run a target by checking files and timestamps.
	Example:
	clean:
		rm -f *.o
	If a file named clean exists in the directory, then:
	make clean
	👉 make will think:
	“clean is already up to date”
	and will NOT run the command.
	That’s bad — you always want clean to run.
endef

a := one two      # a is set to the string "one two"
b := 'one two000' # Not recommended. b is set to the string "'one two'"
all:
	printf '$a'