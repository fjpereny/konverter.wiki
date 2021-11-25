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

![Table Format Example (Acceleration.dat)](https://github.com/fjpereny/konverter/blob/main/images/Table%20Example.png)

### Default Data
Konverter contains many tables of engineering and scientific conversions.  Default (built-in) data is stored as CSV (comma-separated values) in the `/data/default` folder.  Default files have the `.dat` extension to avoid confusion with user-created CSV data.  The files can be viewed and edited with any spreadsheet or text-editor application that supports CSV.

***Note:*** Default data should not be modified except to fix incorrect default conversions.

***[If you find an incorrect conversion please report it.](https://github.com/fjpereny/konverter/issues)***

## Custom Data
### Location
User-created data is created and stored in the ``/data`` folder.

## Cutom Data
### Custom Unit

### Custom Unit Master

### Custom Unit Data