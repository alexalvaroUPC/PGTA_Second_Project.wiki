# DETAILED DAILY REPORT OF TASKS
CHECK COMMITS AND MILESTONES TO SEE COLABORATORS FOR EACH TASK 
COMMITS REFER TO ISSUES, WHICH IN TURN REFER TO MILESTONES
(every member has collaborated on almost every task in the project)
EVERY THURSDAY FROM 15:00 TO 20:00 THE TEAM MEETS IN PERSON

## Week 1 (23/09 - 29/09)

### Basic project commits done
- Added .gitattributes and .gitignore
- Added program files to the repository
- Added first button to forms

## Week 2 (30/09 - 6/10)

### Understanding the tasks necessary for project completion
- Milestones and tasks set in place
1. Initial Phase: separating messages from binary ASTERIX file and decoding first data items
2. Initial Simulator: capable of plotting planes and showing their movement
3. Finish decoding: All data items must be correctly read and stored (checked out against decoding example)
4. Apply data filtering: Asterix decoder must be able to correctly detect the user's desired data filters (CSV, datagridview, simulator)
5. CSV exportation: Application must be able to export all the data within the Asterix file into a CSV
6. Advanced Simulator: Add new features, add robustness and overall smoothness to the simulator (better computational efficiency) 

## Week 3 (7/10 - 13/11)

### Initial phase:

10/10
* Created AsterixFile.cs for separating the 048 messages in binary ASTERIX file
* Created message048.cs for decoding the dataitems in each message

13/10
* Data items decoded up to SIC and SAC

14/10
* Added Time of Day decoding and computation
* Fixed the management of octets
* Time finder decoding optimized
* Created hex2dec method

17/10
* Created bin2dec method
* Added RHO and THETA decoding function
* Mode 3A data item bugfixed
* Target Report decodification added
* Added Flight Level in binary representation function and topography error fixed
* Purity boolean bugfixed

## Week 4 (14/10 - 20/10)

### Initial Phase:

19/10
* Added the following methods for decoding: radarplot(), aircraftaddress(), aircraftID(), trackNumber(), calculateCartesianPosition(), calculatedVelocityPolar(), trackStatus()

20/10
* Added the following methods for decoding: heightMeas3DRadar() and commsACASCapabilityandFlightStatus()

21/10
* Initialize decoded strings as "N/A"
* Mode S decoding merged and corrected
* Dataitem count issues fixed

### Initial simulator

21/10
* Added Math and Geo utils for simulator calculations

### CSV exportation

21/10
* Created CSV exportation file

## Week 5 (21/10 - 27/10)

### Initial Phase:

21/10
* Initialize decoded strings as "N/A"
* Mode S decoding merged and corrected
* Dataitem count issues fixed

24/10
* Time in seconds added to decoding class

25/10
* Created BDS functions

Initial Phase milestone finished

### Initial Simulator

21/10
* Added Math and Geo utils for simulator calculations

24/10
* Solved dependencies issues with Gmap
* Initial simulator area selected
* Created our own geographic transformations (geoStuff)

25/10
* Created all necessary conversions for LAT, LON and Height
* Conversions checked out vs. provided program example
* Finished geographic transformations

Initial Simulator milestone finished

### CSV exportation

21/10
* Created CSV exportation file

### Finish decoding

26/10
* BDS 4, 5, and 6 messages decoders added (not currently working)

## Week 6 (28/10 - 3/11)

Exams Week

## Week 7 (4/11 - 10/11)

### Apply data filtering

6/11
* Added filtering for data
* Filtering happens thanks to booleans in code (Fixed, Grounded, Purity, ...)

### Advanced Simulator

6/11
* Added aircraft movement

7/11
* Added aircraft info when cursor hovers marker

## Week 8 (11/11 - 17/11)

### Decoding finished

12/11
* BDS message decoding corrected

Decoding finished milestone completed

### CSV exportation

14/11
* Added BDS message for exportating
* Finished CSV exportation file

CSV exportation milestone completed

### Advanced Simulator

14/10
* Corrected altitude is now calculated (ModeC corrected function)

16/10
* FL cutoff added to simulator
* Restart and undo WIP

17/10
* Fixed typos for time of day
* Optimized data processing for simulator smoothness
* Added try/catch exceptions for improved robustness

### Apply data filtering
17/10
* Datagridview displays a/c data according to filters
* PDF exportation added: displays according to filtering
* Filtering now works for simulator

Finished data filtering milestone

## Week 9 (18/11 - 22/11)

### Advanced Simulator

18/10
* Optimized simulator compilation
* Tracking logs a/c squawks
* Callsings work for simulator
* Markers display important information for a/c
* Added incursion zones feature

21/10
* Improved visual aspects to overall app and simulator

Advanced simulator milestone finished

### Final changes
* README file created
* Executable file created
* Repository wiki created
* Final bugfixing

### GANTT REPRESENTATION

```mermaid
gantt
    title Project Gantt Chart
    dateFormat  YYYY-MM-DD
    section Basic Project Commits
    First Commits Added          :done, 2023-09-23, 7d
    section Understanding Tasks
    Task Definition          :done, 2023-09-30, 7d
    section Initial Phase
    Data item Decoding          :active, 2023-10-07, 21d
    section Initial Simulator
    Simulator Basics       :active, 2023-10-14, 14d
    section CSV Exportation
    CSV file exportation Development        :active, 2023-10-14, 35d
    section Finish Decoding
    Finalize Data item correct decoding     :active, 2023-10-14, 35d
    section Apply Data Filtering
    Filtering Implemented  :active, 2023-11-04, 14d
    section Advanced Simulator
    Simulator Optimized    :active, 2023-11-04, 21d
    section Final Changes
    Final Adjustments      :done, 2023-11-18, 7d



