What is the process followed when decoding the asterix binary file?
1. The user is queried for the asterix file they want to decode. A Windows file dialog is used (it filters by extension "*.ast")
2. A new instance of the AsterixFile class is created
- This class contains a List of message048 objects where all cat048 messages are to be stored
3. The byteOperations method is created, the input is the picked .ast file

a. A list of bytes is created using File.ReadAllBytes()
b. The code loops through the full list of bytes
 i. Datalength is extracted from the first two octets

 ii. By checking if the following octets are even or odd, the octets belonging to FSPEC are determined and added to a List of bytes

 iii. Starting from the byte following the FSPEC octets, the following bytes are added to a List of bytes until the dataLength is reached

c. At the end of each iteration, a new message048 is added to the AsterixFile cat048 list.

***

The creation of each message048 is done through the methods of the message048 class. All the fields are created as public attributes so they can later be accessed easily when creating the CSV.
1. All fields are initially set to "N/A" values
2. By converting the FSPEC octets to binary arrays, the program checks each position of these arrays in order to see which data items are present in the message
3. Each data item has an associated method that fills up the related fields using the necessary octets
4. After each data item, the code adds up the used octets in order to keep count of where it should decode next