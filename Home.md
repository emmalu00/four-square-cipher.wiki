## About
This program uses object-oriented programming to implement a four-square cipher algorithm. 
1. The user is prompted to enter both keys.
2. Then, the user is asked whether they want to encrypt or decrypt. 
3. If the user wants to encrypt, the user is asked for a message and then the encrypted result is displayed. If the user wants to decrypt, the user is asked for the original message and then the decrypted result is displayed. 

_The user may enter messages with even or odd number of characters. The user may enter messages with spaces, or uppercase or lowercase letters. All spaces are removed from all input strings before encryption or decryption._

<img width="373" alt="Screen Shot 2023-08-14 at 1 11 58 PM" src="https://github.com/emmalu00/four-square-cipher/assets/106994328/40ee75f0-ef6c-4c20-9bc9-1c9aa716b298">
<img width="375" alt="Screen Shot 2023-08-14 at 1 13 22 PM" src="https://github.com/emmalu00/four-square-cipher/assets/106994328/c249c31b-94bf-4fed-b265-4116d20a69cd">

To understand how encryption and decryption work, see the [Background](https://github.com/emmalu00/four-square-cipher/wiki) page.

### Running the Program
_It is recommended to clone this repository to your local machine through VS Code._

The program must be compiled through the command line with the following statement:

`javac CipherMain.java`

The program must then be run through the command line with the following statement:

`java CipherMain`

## Software Architecture

![Blank diagram-2](https://github.com/emmalu00/four-square-cipher/assets/106994328/a2e3e7c4-78c8-4c2f-824b-dd29661ef45a)
* _**Square Class**_ - Represents one 5x6 matrix object.
* _**Cipher Class**_ - Implements encryption and decryption.
* _**IO Class**_ - Handles all input and output of the program.
* _**CipherMain**_ - Handles all of the main logic.
