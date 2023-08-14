## About
This program uses object-oriented programming to implement a four-square cipher algorithm. 
1. The user is prompted to enter both keys.
2. Then, the user is asked whether they want to encrypt or decrypt. 
3. If the user wants to encrypt, the user is asked for a message and then the encrypted result is displayed. If the user wants to decrypt, the user is asked for the original message and then the decrypted result is displayed. 

#### Other specifications
* The user may enter messages with even or odd number of characters.
* The user may enter messages with spaces, or uppercase or lowercase letters.
* All spaces are removed from all input strings before encryption or decryption.

### Running the Program
The program must run through the command line with the format:

> `javac CipherMain.java`

followed by:

> `java CipherMain`

All spaces are removed from the input string for both keys and the message. The user may enter a message with an even or odd amount of characters. Additionally, the user may enter messages with spaces, and with upper and lowercase characters. This program contains four classes and implements MVC architecture. The Square and Cipher classes are both model classes. The IO class acts as the view, and the Project 8 class is the controller.

## Software Architecture
