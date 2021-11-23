# Variables

## DataTableWindow.cpp
### data_file_list
Type: QStringList*
Contains the names of all files in the "/data/" and "/data/default" folders.

## main.cpp
### folder_sep
Type: QString*

File path separator for the detected operating system. "/" for Unix systems and "\\" for Windows systems.



# Functions
## DataTableWindow.cpp
### read_file_names()

Reads all files names located in the "/data/" and "/data/default/" folders and stores their names in DataTableWindow::data_file_list.
