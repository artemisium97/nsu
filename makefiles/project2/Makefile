CC = gcc
CFLAGS = -Wall -Wextra -O2 -Iinclude
DEPFLAGS = -MMD -MP

TARGET = build/prog

SRCS = $(shell find src -name '*.c')
OBJS = $(SRCS:src/%.c=build/%.o)
DEPS = $(OBJS:.o=.d)
DIRS = $(sort $(dir $(TARGET) $(OBJS)))

.PHONY: all clean test

all: $(TARGET)

$(TARGET): $(OBJS) | $(DIRS)
	$(CC) $(CFLAGS) $^ -o $@

build/%.o: src/%.c | $(DIRS)
	$(CC) $(CFLAGS) $(DEPFLAGS) -c $< -o $@

$(DIRS):
	mkdir -p $@

clean:
	rm -rf build

test: all
	./tests/test.sh

-include $(DEPS)
