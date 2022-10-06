**Number Systems — Decimal, Binary, Octal and Hexadecimal**

In mathematics, there are a multitude of different digits and digit combinations used to represent numbers in counting systems. Because CPUs generally have no sufficient hardware to perform calculations that involve subtraction, hardware that involves addition and multiplication are heavily utilized.

There are four common types of number systems that individuals might come across in using computers, each of which have unique symbols to represent its numbers.

* Base 10 (Decimal)
* Base 2 (Binary)
* Base 8 (Octal)
* Base 16 (Hexadecimal)

When every symbol is used up in a number system, these three rules are followed:

1. Add an additional digit to the left of the value and make the digit to the right “0”.
2. Increase the digit on the left by 1 once you go up to the last symbol on the right side.
3. Change the left and right digits to 0 and add a 1 to the left.

*Note: This step-by-step process will be repeated every time moving forward in the system.

For a decimal system, follow these steps:

1. Write out the numbers 0 through 9.
2. Change the rightmost digit to 0 and add a 1 to the left once you reach 9, which will result in a value of 10.
3. Go up on the numbers until you reach 19.
4. Change the right digit to 0 and add a 1 to the left, which will result in a value of 20. If you progress any higher, say to the number 99, change both of the digits to 0 and add a 1 to the left, which will result in a value of 100. Each position will ultimately be worth ten times the value of the preexisting position when ten different symbols are present.

When it comes to interpreting two-numbered values, the left and right digits of said values mean different things. Although the right digit will read exactly as it is read, the left digit will be read as if it is ten times what it actually represents.

* The number 24 is a two-numbered value that follows this philosophy. The number 4 in 24 is just defined as “4”, but the number 2 in 24 will be defined as 2 times 10, which equals 20. Thus the value altogether being identified as 24.

When it comes to interpreting three-numbered values, the right digit will mean the same as it does when it is a two-numbered value. However, the middle digit will be read as if it is ten times what it actually represents. Lastly, the left digit will be read as if it is ten times what the middle digit actually represents, or one hundred times greater than what it says.

* The number 546 is a three-numbered value that follows this philosophy. 6 is read as it is, but 4 would be multiplied by 10, and 5 would be multiplied by 100, thus resulting in 546.

In a binary system, which only uses the values of 0 and 1, each position is worth two times more than the previous position. In applying the aforementioned logic to binary systems, the right digit would have to be changed to 0 and a 1 would be added to the left, thus resulting in a value of 10. As you go up in the symbols, the next number will become 11, followed by 100, 101, 110, 111, 1000, and so on. Octal and hexadecimal systems will follow this logic just the same.


**Hexadecimal Notation**

One very common method to indicate values in computer systems is hexadecimal notation. In total, hexadecimal numbers contain 16 different values, and individual hexadecimal numbers are represented as four binary digits. Because of this correlation, hexadecimal numbers are often converted into binary numbers and vice versa. The table below shows what kind of conversions can be made.

Conversion from a hexadecimal number to a binary number is generally simplistic and easily doable by referencing the information in the table above.

For conversion from a binary number to a hexadecimal number, a helpful trick is to take the binary number—depending on how long it is—and splitting it up into groups of 4. If the number of bits is not a multiple of 4, then the leftmost group must be filled with 0s.


**Signed and Unsigned Numbers**

In computers, a word defines a unit of data with a particular bit length that is processable by a CPU in one go. Because there are several bit lengths that can be processed, many machines in today’s time have shifted from 32-bit word sizes to 64-bit word sizes to represent number systems in a more broad sense.

For instance, take the decimal number 59. The binary form of this number is 111011, which can be expressed as:

(1 x 2^5) + (1 x 2^4) + (1 x 2^3) + (1 x 2^2) + (1 x 2^1) + (1 x 2^0) = 59 with a base of 10

This is how the number 59 would be expressed in a 32-bit word sequence, but in a 64-bit word sequence it would be expressed as:

0000 0000 0000 0000 0000 0000 0011 1011

The leftmost values of the sequence are the most significant bits while the rightmost values are the least significant bits. This is explained by a process called Two’s Complement, which allows for the representation of negative numbers in such a sequence.

In this process, the most significant bit in a 32-bit word sequence has a negative weight and implies that every negative number in the sequence will have a value of 1 in the sign bit, or the most significant bit. When the sign bit is 1, the value of the sequence is negative. When the sign bit is 0, the value of the sequence is positive.

Using the binary number 1011, it can be calculated as follows using Two’s Complement encoding: (-1 x 2^3) + (0 x 2^2) + (1 x 2^1) + (1 x 2^0) = -8 + 0 + 2 + 1 = -5.

With unsigned encoding, however, every number between 0 and (2^w - 1) has a unique encoding where each number within the range maps to a unique bit pattern, the value “w” representing whether the bit size is 32 or 64.

If you are converting an unsigned positive number with w bits to a number with more than w bits, simply add 0s to the left of the sequence. But if you are converting a 16-bit unsigned number to a 32-bit unsigned number, fill the leading 16 bits in the sequence with 0s, a process known as zero extension.

Zero extension can be identified as follows:

16-bit version: 59 with a base of 10 = 0000 0000 0011 1011
32-bit version: 59 with a base of 10 = 0000 0000 0000 0000 0000 0000 0011 1011

If you are converting an unsigned negative number with w bits to a number with more than w bits, invert every 0 to 1 and every 1 to 0, then add 1 to the result. This process is called sign extension.
 
Sign extension can be identified as follows:

0000 0000 0000 0100 with a base of 2 —> 1111 1111 1111 1011 with a base of 2
-4 with a base of 10 —> 1111 1111 1111 1100 with a base of 2

To convert the 16-bit version of -4 to a 32-bit version, copy the sign bit 16 times on to the left side of the sequence like this:

-4 with a base of 10 = 1111 1111 1111 1111 1111 1111 1111 1100 with a base of 2


**Binary Numbers and Base Systems as Fast as Possible**

This video mostly reflected on the material that has been covered thus far. There are ten symbols that we use for all of our numbers, and any method that we apply to number systems with ten symbols will apply to number systems with two systems as well. There are many ways to write numbers other than decimal and binary such as with base 2, base 3, base 4, base 5, and so on. But we typically work with base 10 the most simply because we have 10 fingers, or 10 digits, hence the name. This video was brief, but it really helped to explain the material more efficiently and strengthen my understanding.