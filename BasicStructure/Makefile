
###############
## TARGETS   ##
###############
# target: prerequisites
#	commands

# The commands are a series of steps typically to make the target,
# 	need to start with a tab character, not space
# The prerequisites are file names, separated by spaces.
# 	These files need to exist before the commands for the target are run.
build: main.o mylib.o
	gcc main.o mylib.o -o main
	
main.o: main.c
	gcc main.c -c 

mylib.o: mylib.c
	gcc mylib.c -c
	
execute:
	./main

# clean is often used as a target that removes the output of other targets
clean:
	del  *.o
	del  main.exe
