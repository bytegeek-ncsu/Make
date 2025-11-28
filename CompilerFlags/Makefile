
###############
## VARIABLES ##
###############
# Note: Variables can only be strings
# Note: Single or double quotes for variable names or values have no meaning to Make

# CC: Program for compiling C programs; default cc
# CXX: Program for compiling C++ programs; default g++
# CFLAGS: Extra flags to give to the C compiler
# CXXFLAGS: Extra flags to give to the C++ compiler
# CPPFLAGS: Extra flags to give to the C preprocessor
# LDFLAGS: Extra flags to give to the linker

EXECUTABLE_NAME = main
DEBUG = 1

CC_STANDARD = -std=c11
CC_WARNINGS = -Wall -Wextra -Wpedantic
CC = gcc 
CXX = g++
CFLAGS =  $(CC_WARNINGS) $(CC_STANDARD)
LDFLAGS = -lmath

ifeq ($(DEBUG), 1)
CFLAGS += -g -O0
else
CFLAGS += -O3
endif


# $(variable) will replace the value of the string it represents

COMPILER_CALL = $(CC) $(CFLAGS)


build: main.o mylib.o
	$(COMPILER_CALL) main.o mylib.o -o $(EXECUTABLE_NAME)
	
main.o: main.c
	$(COMPILER_CALL) main.c -c 

mylib.o: mylib.c
	$(COMPILER_CALL) mylib.c -c
	
execute:
	./$(EXECUTABLE_NAME)

# clean is often used as a target that removes the output of other targets
clean:
	del  *.o
	del  main.exe
