<div class='markdown-body' style="font-size:14px; font-family:Cambria;">
# <font color='#75540F'>Recording Data</font>

## <font color='#2FBF70'>CSV Files</font>

Once a run has begun, new csv files for each of the main functions will be created and appended through each loop in a comma separated value format.  These files are stored in the "data" folder located inside the "everything" folder.  They can be opened in Microsoft Excel after the VI is stopped.  Each file has headers, and the data appended are timestamped.

## <font color='#2FBF70'>Create CSV File Sub-VI:</font>

Creates a new file using a relative file path input, where the current working directory is the absolute path of the "everything" folder. If the file name already exists, it will create the file name appended with the lowest available suffix.

For example, if the "everything" folder's file path was "C:\everything", then an input of "test.txt" to the sub-VI would create a file with absolute path "C:\everything\test.txt".  If that file already exists, it creates the file with path "C:\everything\test (1).txt".

![](images/createCsvFile.png)

## <font color='#2FBF70'>Append CSV File Sub-VI:</font>

Appends CSV formatted string to the filename input.

![](images/appendCsvFile.png)

## <font color='#2FBF70'>Format Motors To String Sub-VI:</font>

Formats the valves' % open positions to CSV to be appended to file. Located in the "motor Function With Readout" sub-VI.

![](images/formatMotorsToString.png)

## <font color='#2FBF70'>Format CFM To String Sub-VI:</font>

Formats the Average CFM indicated values to CSV to be appended to file.

![](images/formatCfmToString.png)

## <font color='#2FBF70'>Other Formatting:</font>

The CO2 and temperature sensors have already been formatted to send data from Arduino to LabVIEW packaged as a CSV.

The plenum fan data is easily formatted by using a "Format Into String Function" available in the String Functions Palette.
