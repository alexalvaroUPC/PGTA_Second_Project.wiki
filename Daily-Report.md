

29/09/2024
- First form created.
- Project files added to the repo.
- .gitignore and .gitattributes.

10/10/24
- First class definitions: AsterixFile and Message048
- These classes will serve for decoding the full length of file provided (AsterixFile) and the data items contained inside each message (Message048)

13/10/2024
- Verifying the correct separation of individual messages inside AsterixFile
- Message048 updated to decode up to SIC/SAC

14/10/2024
- 

21/10/2024

On this day the status of the project is as follows:
- Decoding is complete except for Mode S MB data, and some coordinate conversions
- CSV exportation is ready to be developed (tests have been carried out for SAC, SIC, time items) once all data items are finished. The structure is ready and it is only a matter of concatenating the remaining data items to the comma-separated string.
- Work on the simulator has been kicked off. Using gmap.NET we are plotting the world map on a dedicated Form.

The next steps are finishing up on decoding and CSV exportation. Further ahead we plan on creating points on the world map and setting the foundations for the simulator.

28/10/2024