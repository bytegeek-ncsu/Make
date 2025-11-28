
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
ENABLE_WARNINGS = 1
WARNINGS_AS_ERRORS = 0;



SOURCE_FILES=src
INCLUDE_DIR = include
BUILD_DIR = build

CC_STANDARD = -std=c11

CC = gcc 
CXX = g++
CFLAGS =  $(CC_WARNINGS) $(CC_STANDARD)
CPPFLAGS = -I $(INCLUDE_DIR)
LDFLAGS = -lmath

ifeq ($(DEBUG), 1)
CFLAGS += -g -O0
EXECUTABLE_NAME = mainDebug
else
CFLAGS += -O3
EXECUTABLE_NAME = mainRelease
endif

ifeq($(ENABLE_WARNINGS), 1)
CC_WARNINGS = -Wall -Wextra -Wpedantic
else
CC_WARNINGS = 
endif

ifeq($(WARNINGS_AS_ERRORS),1)
CC_WARNINGS += -Werror
endif


# $(variable) will replace the value of the string it represents

COMPILER_CALL = $(CC) $(CFLAGS) $(CPPFLAGS)

CC_SOURCES = $(wildcard $(SOURCE_FILES)/*.c)
OBJECT_FILES = $(patsubst $(SOURCE_FILES)/%.c, $(BUILD_DIR)/%.o, $(CC_SOURCES))
#OBJECT_FILES = main.o mylib.o

create:
	@mkdir build

build: create $(OBJECT_FILES)
	$(COMPILER_CALL) $(OBJECT_FILES) -o $(BUILD_DIR)/$(EXECUTABLE_NAME)
	
	
execute:
	./$(BUILD_DIR)/$(EXECUTABLE_NAME)

# clean is often used as a target that removes the output of other targets
clean:
	rmdir  build /S /Q
##############
## PATTERNS ##
##############
# $@: the file name of the target
# $<: the name of the first ependency
# $^: the names of all prerequisites

$(BUILD_DIR)/%.o: $(SOURCE_FILES)/%.c
	$(COMPILER_CALL) -c $< -o $@

#######
##PHONNY
#PHONY target are the target which are not default to file or depend on filename
##########

.PHONY create build execute clean

