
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

#EXECUTABLE_NAME = main
DEBUG = 1

CC_STANDARD = -std=c11
CC_WARNINGS = -Wall -Wextra -Wpedantic
CC = gcc 
CXX = g++
CFLAGS =  $(CC_WARNINGS) $(CC_STANDARD)
LDFLAGS = -lmath

ifeq ($(DEBUG), 1)
CFLAGS += -g -O0
EXECUTABLE_NAME = mainDebug
else
CFLAGS += -O3
EXECUTABLE_NAME = mainRelease
endif


# $(variable) will replace the value of the string it represents

COMPILER_CALL = $(CC) $(CFLAGS)

CC_SOURCES = $(wildcard *.c)
OBJECT_FILES = $(patsubst %.c, %.o, $(CC_SOURCES))
#OBJECT_FILES = main.o mylib.o


build: main.o mylib.o
	$(COMPILER_CALL) $(OBJECT_FILES) -o $(EXECUTABLE_NAME)
	
	
execute:
	./$(EXECUTABLE_NAME)

# clean is often used as a target that removes the output of other targets
clean:
	del  *.o
	del  $(EXECUTABLE_NAME)
##############
## PATTERNS ##
##############
# $@: the file name of the target
# $<: the name of the first ependency
# $^: the names of all prerequisites

%.o: %.cc
	$(COMPILER_CALL) -c $< -o $@
