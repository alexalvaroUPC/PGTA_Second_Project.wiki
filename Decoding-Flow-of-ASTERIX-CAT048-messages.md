# What is the process followed when decoding the asterix binary file?

## Two main instances in the code:
- Separating each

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

```mermaid
graph TD
    A[Start] --> B[Initialize variables]
    B --> C[Parse FSPEC1]
    C --> D{FSPEC1 bit 0 set?}
    D -->|Yes| E[Process Data Source Identifier]
    E --> ZA[SIC]
    E --> ZB[SAC]
    D -->|No| F{FSPEC1 bit 1 set?}
    E --> F
    F -->|Yes| G[Process Time of Day]
    G --> ZC[Time in seconds]
    G --> ZD[time in HH:MM:SS]
    F -->|No| H{FSPEC1 bit 2 set?}
    G --> H
    H -->|Yes| I[Process Target Report Properties]
    I --> ZE[First octet: TYP, SIM, RDP, SPI, RAB, FX]
    ZE --> |FX = 1| ZF[Second octet: TST, ERR, XPP, ME, MI, FOE/FRI]
    H -->|No| J{FSPEC1 bit 3 set?}
    I --> J
    J -->|Yes| K[Process Measured Position]
    J -->|No| L{FSPEC1 bit 4 set?}
    K --> L
    L -->|Yes| M[Process Mode-3/A Code]
    L -->|No| N{FSPEC1 bit 5 set?}
    M --> N
    N -->|Yes| O[Process Flight Level]
    N -->|No| P{FSPEC1 bit 6 set?}
    O --> P
    P -->|Yes| Q[Process Radar Plot Characteristics]
    P -->|No| R{FSPEC1 bit 7 set?}
    Q --> R
    R -->|Yes| S[Parse FSPEC2]
    R -->|No| T[Calculate Coordinates]
    S --> U{FSPEC2 bit 0 set?}
    U -->|Yes| V[Process Aircraft Address]
    U -->|No| W{FSPEC2 bit 1 set?}
    V --> W
    W -->|Yes| X[Process Aircraft ID]
    W -->|No| Y{FSPEC2 bit 2 set?}
    X --> Y
    Y -->|Yes| Z[Process Mode S MB Data]
    Y -->|No| AA{FSPEC2 bit 3 set?}
    Z --> AA
    AA -->|Yes| AB[Process Track Number]
    AA -->|No| AC{FSPEC2 bit 4 set?}
    AB --> AC
    AC -->|Yes| AD[Process Calculated Position]
    AC -->|No| AE{FSPEC2 bit 5 set?}
    AD --> AE
    AE -->|Yes| AF[Process Calculated Track Velocity]
    AE -->|No| AG{FSPEC2 bit 6 set?}
    AF --> AG
    AG -->|Yes| AH[Process Track Status]
    AG -->|No| AI{FSPEC2 bit 7 set?}
    AH --> AI
    AI -->|Yes| AJ[Parse FSPEC3]
    AI -->|No| T
    AJ --> AK{FSPEC3 bit 0 set?}
    AK -->|Yes| AL[Process Track Quality]
    AK -->|No| AM{FSPEC3 bit 1 set?}
    AL --> AM
    AM -->|Yes| AN[Process Warning/Error Conditions]
    AM -->|No| AO{FSPEC3 bit 2 set?}
    AN --> AO
    AO -->|Yes| AP[Process Mode-3/A Code Confidence Indicator]
    AO -->|No| AQ{FSPEC3 bit 3 set?}
    AP --> AQ
    AQ -->|Yes| AR[Process Mode-C Code and Confidence Indicator]
    AQ -->|No| AS{FSPEC3 bit 4 set?}
    AR --> AS
    AS -->|Yes| AT[Process Height Measured by 3D Radar]
    AS -->|No| AU{FSPEC3 bit 5 set?}
    AT --> AU
    AU -->|Yes| AV[Process Radial Doppler Speed]
    AU -->|No| AW{FSPEC3 bit 6 set?}
    AV --> AW
    AW -->|Yes| AX[Process Communications/ACAS Capability and Flight Status]
    AW -->|No| AY{FSPEC3 bit 7 set?}
    AX --> AY
    AY -->|Yes| AZ[FSPEC4 not used in this implementation]
    AY -->|No| T
    AZ --> T
    T --> BA[Process Corrected Mode C]
    BA --> BB[End]
```
