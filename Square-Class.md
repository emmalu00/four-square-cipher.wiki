The **_Square_** class is a model class. The square class represents one of the 5x6 matrices. It will have a 5x6 array of characters as an instance variable. It will also have three constructors – two for creating _plain1_ and _plain2_ that fills the matrices with all the letters of the alphabet and one for creating _cipher1_ and _cipher2_ that takes in the key and initializes the matrix as discussed in the background section. 

### `getChar(int r, int c)`
takes a row and column and returns the character at that position in the matrix

### `getPos(char c)`
takes a character and returns an integer array that holds the row and column positions of that character in the matrix

### `strContains(String s, char c)`
takes a string and char and returns true if string contains the character

### `removeDups(String s)`
takes a string, removes all duplicate letters and returns the string w/o duplicates