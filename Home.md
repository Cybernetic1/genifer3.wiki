# Architecture:

![](https://raw.githubusercontent.com/Cybernetic1/genifer3/master/docs/Genifer3-architecture.png)

# Genifer3 Action Language:

A sample program that scans a string of Chinese text and transliterates some words into Cantonese.

The program consists of several steps:

0. Initially, the input string is stored on the In-Tape
1. Scan the string of Chinese characters
2. Recognize the word under focus (sometimes a word can have 2+ characters)
3. Increment the focus position
4. Look up the word's transliteration
5. Output the translated word to Out-Tape
6. Test: end of tape？
7. If not, repeat step #1

Of special note is that at the tape position under focus, the positions before and after the focus is also given some weights < 1.  The focused items will be "manifested" into Working Memory with varying intensities.

For pattern recognition, we have rules such as
     "char-A char-B --> word-C"
so that multiple-character words can be recognized.  When a word is recognized, it will **inhibit** the same word being recognized again when the focus shifts.

Such mechanisms allow the program to be made up of very short instructions.

## The final program is:

0. Focus
1. CantoneseWord
2. Extract Word
3. EndOfTape -> Exit
4. Goto 0

The entire program consists of only 8 Atoms.

Line 0: The tape position is under focus;  The item under focus and the neighboring items got manifested into Working Memory;  This automatically triggers inference with Rules in the KB, leading to a new winner-takes-all result;  The focal position is incremented to prepare for the next iteration.

In other words, this program works _along_ with inference in the KB.

Line 1: A single predicate means that this predicate will be applied to the last "winner" result in Working Memory.  By the way, the Working Memory forgets things quickly towards the tail.  This allows the latest result to be picked up via "cues" without the ambiguity caused by multiple results.

Line 2: To extract means to take the latest result in Working Memory and put it onto the Out-Tape.  The argument of this command is the "cue", ie, a superclass of the desired result.  The strongest candidate in Working Memory that matches the superclass will be extracted.

Line 3: This is a conditional logic formula, with the obvious meaning.

Line 4: Just reset the program counter to position 0 of the tape.