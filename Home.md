# How to use floatbeat

Supply a program in Diminished Forth on standard input.

# Diminished Forth (d4)

This is the tiny language floatbeat uses to define sounds, designed for fun and live coding.
It's like Forth but even simpler.

## Principles

### A word is a contiguous sequence of (DIGIT or .) or (LETTER or _) or (OTHER NON-WHITESPACE)

Whitespace is only needed in order to separate adjacent sequences of the same type.

    2DUP --> [2] [DUP]
    2* --> [2] [*]
    t!=5 --> [t] [!=] [5]

### There is only one data type, number (float64)

### Words are case sensitive.

There are no built-in words beginning with a lowercase letter.

### Values on the stack at EOF are summed and output to the sound hardware as PCM data.

The entire program is run continuously.

## Built-in words

### TRUE

=== 1

### FALSE

=== 0

### T

A value that increases constantly with time.

### Hz

Convert the top of the stack to a frequency suitable for passing to an oscillator

### Sin

Sine wave oscillator

_example_
    440 Hz Sin


### Saw

Sawtooth oscillator

### Sq

Square wave oscillator
