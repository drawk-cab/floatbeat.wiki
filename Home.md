# How to use floatbeat

Supply a program in Diminished Forth on standard input.

# Diminished Forth

This is the tiny language floatbeat uses to define sounds, designed for fun and live coding of music.
It's like Forth but even simpler. 
(It may actually _be_ a Forth, depending on your definition of Forth.)

## Principles

### Words

A word is a contiguous sequence of (unicode.IsDigit or .) or (unicode.IsLetter or _) or a single other non-whitespace rune.

Whitespace is only needed in order to separate adjacent sequences of digits or letters.

    2DUP --> [2] [DUP]
    2* --> [2] [*]
    t!=5 --> [t] [!] [=] [5]

Words are case sensitive.

There are no built-in words beginning with a lowercase letter.

### There is only one data type, number (float64)

### Code is run in an endless loop, with a new empty stack each time.

Values still on the stack at EOF are summed and output to the sound hardware as PCM data.

### Constants are saved and can be accessed in later iterations.

TODO

## Standard Forth words

* `TRUE` === `1`
* `FALSE` === `0`
* `+` `-` `*` `/`
* `=` `>` `<` `NOT` `OR` `AND`
* `:` `;` define a word
* `IF` `THEN` `ELSE` : can't be nested, define words if you want to do this
* `DROP` ( x -- )
* `DUP` ( x -- x x )
* `DDUP` ( x y -- x y x y ) : standard Forth `2DUP`
* `OVER` ( x y -- x y x )
* `NIP` ( x y -- y )
* `TUCK` ( x y -- y x y )
* `SWAP` ( x y -- y x )
* `ROT` ( x y z -- y z x )
* `CONSTANT name` *TODO* 
* `VARIABLE name` *TODO* 

## Built-in units

* `HZ`
* `S`
* `BPM`

## Built-in musical words

* `DELAY name` *TODO* ( time -- value ) : return the value the `CONSTANT` `name` had the specified number of runs ago.

* `T` : time since start, in internal units (use `S`, `BPM`, `HZ` to compare)

* `SIN` ( freq -- pcm ) : Sine wave oscillator

    _example_ `440 HZ SIN`

* `SAW` ( freq -- pcm ) : Sawtooth oscillator

* `SQ` ( freq -- pcm ) : Square wave oscillator

* `ON` ( schedule_t, duration, base_t -- 0 or age, 1 ) : Is the note of length `duration` scheduled for `schedule_t` currently in progress at time `base_t`, and if so, how old is it?

    _example_ `1S 0.5S T ON IF 440HZ SIN THEN` plays an A for 0.5 sec, 1 sec after the start.


