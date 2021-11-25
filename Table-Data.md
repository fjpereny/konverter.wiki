## Table Data
### Data Format
All data is stored in [CSV (comma-separated value)](https://en.wikipedia.org/wiki/Comma-separated_values) format.  

Tables are stored in the following format:

**Data should only be modified for cells in `[brackets]`.**

|          |      Col 1     |                           Col 2                          |    Col 3    |
|:--------:|:--------------:|:--------------------------------------------------------:|:-----------:|
|   Row 1  |    Unit Type   | [Name of Unit Type or Category] (Should match file name) |     N/A     |
|   Row 2  |   Master Unit  |                   [Name of Master Unit]                  |     N/A     |
|   Row 3  |    Unit Name   |                    [Conversion Value]                    |    Notes    |
|   Row 4  | [Name of Unit] |       [Conversion Value] (Relative to Master Unit)       | [Note Text] |
| ...      | ...            | ...                                                      | ...         |
| Last Row | [Name of Unit] |       [Conversion Value] (Relative to Master Unit)       | [Note Text] |

Example:

![Table Format Example (Acceleration.dat)](https://github.com/fjpereny/konverter/blob/main/images/table-example.png)

### Default Data
Konverter contains many tables of engineering and scientific conversions.  Default (built-in) data is stored as CSV (comma-separated values) in the `/data/default` folder.  Default files have the `.dat` extension to avoid confusion with user-created CSV data.  The files can be viewed and edited with any spreadsheet or text-editor application that supports CSV files.

***Note:*** Default data cannot be modified in the GUI application.  If you wish to make changes, it can be modified in an external text editor is spreadsheet application.  It is best practice to not modify these files except to fix incorrect conversions.  If you wish to add additional conversions consider cloning the default table to a custom table.

***[If you find an incorrect conversion please report it.](https://github.com/fjpereny/konverter/issues)***

## Custom Data
User-created tables are created as CSV (comma-separated values) files and stored in the ``/data`` folder.  User created files have the `.csv` extension to help avoid confusion with default tables.  The files can be viewed and edited with any spreadsheet or text-editor application that supports CSV files.

## Cutom Data
### Custom Unit

### Custom Unit Master

### Custom Unit Data