# What is the process followed when decoding the asterix binary file?

## Two main instances in the code:
- Separating each individual CAT 048 message from the ASTERIX binary file
- Identify and decode each data item from every message

### 1. The user is queried for the asterix file they want to decode. A Windows file dialog is used (it filters by extension "*.ast")

### 2. A new instance of the AsterixFile class is created
    - This class contains a List of message048 objects where all cat048 messages are to be stored

### 3. The byteOperations method is created, the input is the picked .ast file

     a. A list of bytes is created using File.ReadAllBytes()
     b. The code loops through the full list of bytes
         i. Datalength is extracted from the first two octets
         ii. By checking if the following octets are even or odd, the octets belonging to FSPEC are determined and added to a List of bytes
         iii. Starting from the byte following the FSPEC octets, the following bytes are added to a List of bytes until the dataLength is reached
     c. At the end of each iteration, a new message048 is added to the AsterixFile cat048 list.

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

The creation of each message048 is done through the methods of the message048 class. All the fields are created as public attributes so they can later be accessed easily when creating the CSV.

### 1. All fields are initially set to "N/A" values
     - This prevents field being "NULL" if they are not present in a message
### 2. By converting the FSPEC octets to binary arrays, the program checks each position of these arrays in order to see which data items are present in the message
     - The FSPEC is indeed a table of contents for its associated datafield
### 3. Each data item has an associated method that fills up the related fields using the necessary octets

### 4. After each data item, the code adds up the used octets in order to keep count of where it should decode next

### 5. Flowchart for separating individual messages in the ASTERIX file:

```mermaid
graph TD
    A[Start] --> B[Initialize variables]
    B --> C[Parse FSPEC1]
    C --> D{FSPEC1 bit 0 set?}
    D -->|Yes| E[Process Data Source Identifier: 2 octets]
    E --> ZA[SIC: 1 octet]
    E --> ZB[SAC: 1 octet]
    D -->|No| F{FSPEC1 bit 1 set?}
    ZA --> F
    ZB --> F
    F -->|Yes| G[Process Time of Day: 3 octets]
    G --> ZC[Time in seconds]
    G --> ZD[time in HH:MM:SS]
    F -->|No| H{FSPEC1 bit 2 set?}
    ZC --> H
    ZD --> H
    H -->|Yes| I[Process Target Report Properties: 1+ octets]
    I --> ZE[First octet: TYP, SIM, RDP, SPI, RAB, FX]
    ZE --> |FX = 1| ZF[Second octet: TST, ERR, XPP, ME, MI, FOE/FRI]
    H -->|No| J{FSPEC1 bit 3 set?}
    ZE --> |FX = 0| J
    ZF --> J
    J -->|Yes| K[Process Measured Position: 4 octets]
    K --> ZG[RHO coordinate: 2 octets]
    K --> ZH[THETA coordinate: 2 octets]
    J -->|No| L{FSPEC1 bit 4 set?}
    ZG --> L
    ZH --> L
    L -->|Yes| M[Process Mode-3/A Code: 2 octets]
    M --> ZI[Mode 3V, Mode 3G, Mode 3L and Mode 3Squawk]
    L -->|No| N{FSPEC1 bit 5 set?}
    ZI --> N
    N -->|Yes| O[Process Flight Level: 2 octets]
    O --> ZJ[Validated or not, Garbled or not, FL]
    N -->|No| P{FSPEC1 bit 6 set?}
    ZJ --> P
    P -->|Yes| Q[Process Radar Plot Characteristics: up to 8 consecutive messages, 1 octet each]
    Q --> ZK[SRL, SRR, SAM, PRL, PAM, RPD, APD]
    P -->|No| R{FSPEC1 bit 7 set?}
    ZK --> R
    R -->|Yes| S[Parse FSPEC2]
    R -->|No| T[Calculate Coordinates]
    S --> U{FSPEC2 bit 0 set?}
    U -->|Yes| V[Process Aircraft Address: 3 octets]
    V --> ZL[Aircraft Address]
    U -->|No| W{FSPEC2 bit 1 set?}
    ZL --> W
    W -->|Yes| X[Process Aircraft ID: 6 octets]
    X --> ZM[ASCII characters for target ID]
    W -->|No| Y{FSPEC2 bit 2 set?}
    ZM --> Y
    Y -->|Yes| Z[Process Mode S MB Data: 1 octet repetition factor, consecutive 8 octet BDS messages]
    Z --> ZN[BDS:x.x messages: 8 octets each]
    ZN --> |BDS 4.0| ZO[Decode BDS 4.0 message: MCP_FCU mode, status and altitude; FMS status and altitude; BP status and altitude; VNAV mode; AltHold mode; Approach Mode; Target Altitude status]
    ZN --> |BDS 5.0| ZP[Decode BDS 5.0 message: Roll Angle status and value, True Track Angle status and value, GS status and value, Track Angle Rate status and value, TAS status and value]
    ZN --> |BDS 6.0| ZQ[Decode BDS 6.0 message: Magnetic Heading status and value, IAS status and value, Mach number status and value, Barometric Altitude status and value, Inertial Vertical Velocity status and value]
    Y -->|No| AA{FSPEC2 bit 3 set?}
    ZN --> |BDS message != 4.0, 5.0 or 6.0| AA
    ZO --> AA
    ZP --> AA
    ZQ --> AA
    AA -->|Yes| AB[Process Track Number: 2 octets]
    AB --> ZR[Extract Track number]
    AA -->|No| AC{FSPEC2 bit 4 set?}
    ZR --> AC
    AC -->|Yes| AD[Process Calculated Position in Cartesian coordinates: 4 octets]
    AD --> ZS[X-component: 2 octets]
    AD --> ZT[Y-component: 2 octets]
    AC -->|No| AE{FSPEC2 bit 5 set?}
    ZS --> AE
    ZT --> AE
    AE -->|Yes| AF[Process Calculated Track Velocity in Polar coordinates: 4 octets]
    AF --> ZU[Calculated GS: 2 octets]
    AF --> ZV[Calculated Heading: 2 octets]
    AE -->|No| AG{FSPEC2 bit 6 set?}
    ZU --> AG
    ZV --> AG
    AG -->|Yes| AH[Process Track Status: 2 octet messages]
    AH --> ZW[CNF, RAD, DOU, MAH, CDM: 1 octet]
    AH --> ZX[TRE, GHO, SUP, TCC: 1 octet]
    AG -->|No| AI{FSPEC2 bit 7 set?}
    ZW --> AI
    ZX --> AI
    AI -->|Yes| AJ[Parse FSPEC3]
    AI -->|No| T
    AJ --> AK{FSPEC3 bit 0 set?}
    AK -->|Yes| AL[Track Quality not decoded: 4 octets]
    AK -->|No| AM{FSPEC3 bit 1 set?}
    AL --> AM
    AM -->|Yes| AN[Warning/Error Conditions not decoded: 1+ octets]
    AM -->|No| AO{FSPEC3 bit 2 set?}
    AN --> AO
    AO -->|Yes| AP[Mode-3/A Code Confidence Indicator not decoded: 2 octets]
    AO -->|No| AQ{FSPEC3 bit 3 set?}
    AP --> AQ
    AQ -->|Yes| AR[Mode-C Code and Confidence Indicator not decoded: 4 octets]
    AQ -->|No| AS{FSPEC3 bit 4 set?}
    AR --> AS
    AS -->|Yes| AT[Process Height Measured by 3D Radar: 2 octets]
    AT --> ZY[Height measured by 3D Radar]
    AS -->|No| AU{FSPEC3 bit 5 set?}
    ZY --> AU
    AU -->|Yes| AV[Radial Doppler Speed not decoded]
    AU -->|No| AW{FSPEC3 bit 6 set?}
    AV --> AW
    AW -->|Yes| AX[Process Communications/ACAS Capability and Flight Status: 2 octets]
    AX --> ZZ[COM, STAT, SI, MSSC, ARC, AIC, B1A, B1B]
    AW -->|No| AY{FSPEC3 bit 7 set?}
    ZZ --> AY
    AY -->|Yes| AZ[FSPEC4 not used in this implementation]
    AY -->|No| T
    AZ --> T
    T --> DA[Initialize geoStuff class: pass RHO, THETA and height values]
    DA --> DB[Calculate Radar Cartesian Coordinates X, Y and Z from Radar Spherical Coordinates]
    DA --> DC[Calculate Radar Geocentric Coordinates X, Y and Z]
    DB --> DD[Calculate Target Geocentric Coordinates X, Y and Z]
    DC --> DD
    DD --> DE[Calculate Target Geodesic Coordinates LAT, LON and Height]
    DE --> CA[LAT, LON and Geodesic Height]
    CA --> BA[Process Corrected Mode C from Flight Level and Barometric Pressure]
    BA --> CB[Utilize conversion for height is FL>=60 and BP<=1013.3]
    CB --> BB[End]
```

### Once everything has been decoded:
* A CSV file with every dataitem of every message is available to be exported
* A simulator can be accesed with functionalities detailed in the project's README
* A datagrid view can also be created detailing the information of every message