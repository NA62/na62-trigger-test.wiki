# Input File Format
The input to the trigger test framework are two files per subdetector:
<dl>
  <dt>Header File</dt>
  <dd>This file stores the information needed to access the data in the raw data file</dd>
  <dt>Raw data file</dt>
  <dd>A binary file which stores all the simulated raw data (timestamps) of the subdetector</dd>
</dl>

The header file is a colon- and line break separated file. The first two lines store general information on the binary file. The following lines store relative pointers to the binary files to separate events and read out boards (ROBs), one event per line.

```
$dataFileName
$sourceID:$numberOfReadOutBoards:$numberOfEvents
$eventLength1,$timeStamp1,$eventFineTime1:$listOfROBDataLengths1
$eventLength2,$timeStamp1,$eventFineTime2:$listOfROBDataLengths2
...
$eventLengthN,$timeStampN,$eventFineTimeN:$listOfROBDataLengthsN
```
## General information
The first two lines of the header file:
<dl>
  <dt>dataFileName</dt>
  <dd>The name of the binary file this header file stores information on</dd>
  <dt>sourceID</dt>
  <dd>The detector sourceID of the data</dd>
  <dt>numberOfReadOutBoards</dt>
  <dd>The number of simulated readout boards (ROB) in the data</dd>
  <dt>numberOfEvents</dt>
  <dd>The number of simulated events in the data</dd>
</dl>

## Event based information
The following lines store information on the events within the binary file:
<dl>
  <dt>eventLength</dt>
  <dd>Number of long words (32 bit) used to store the current event</dd>
  <dt>timestamp (since version 0.10.0)</dt>
  <dd>The timestamp of the event</dd>
  <dt>listOfROBDataLengths</dt>
  <dd>A comma separated list of data lengths. The n'th length defines the number of 32-bit words storing raw data for the n'th ROB. Therefore the sum of all length must be equal to eventLength</dd>
</dl>
