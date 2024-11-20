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


The creation of each message048 is done through the methods of the message048 class. All the fields are created as public attributes so they can later be accessed easily when creating the CSV.

1. All fields are initially set to "N/A" values
     - This prevents field being "NULL" if they are not present in a message
2. By converting the FSPEC octets to binary arrays, the program checks each position of these arrays in order to see which data items are present in the message
     - The FSPEC is indeed a table of contents for its associated datafield
3. Each data item has an associated method that fills up the related fields using the necessary octets

4. After each data item, the code adds up the used octets in order to keep count of where it should decode next

5. Flowchart for separating individual messages in the ASTERIX file:

```mermaid
graph TD
    A[Start] --> B[Read all bytes from file]
    B --> C[Initialize variables]
    C --> D{i < astLength?}
    D -->|Yes| E[Initialize FSPEC and messageBytes lists]
    E --> F[Calculate dataLength]
    F --> G[Add first FSPEC byte]
    G --> H{Is FSPEC byte odd?}
    H -->|Yes| I[Add next FSPEC byte]
    I --> J{Is new FSPEC byte odd?}
    J -->|Yes| K[Add next FSPEC byte]
    K --> L{Is new FSPEC byte odd?}
    L -->|Yes| M[Add final FSPEC byte]
    M --> N[Extract message bytes]
    L -->|No| N
    J -->|No| N
    H -->|No| N
    N --> O[Create new message048 object]
    O --> P[Add message048 to itemList]
    P --> Q[Update i and k]
    Q --> D
    D -->|No| R[Return itemList]
    R --> S[End]
```
