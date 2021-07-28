# csv-utils
Welcome to the csv-utils wiki!

**WARNING: this wiki is for version 2 the latest version is 3.**

Csv utils is a small module that allows you to read and write csv files. Here are the functions that its latest version has:
## write_row
write_row(filename,*row_values, a=False)

This opens a csv file. The "filename" parameter is a string containing the name of the file you want to open. The "row values" parameter is what you want to write in the row. And the "a" parameter is short for appending, if you set it to True it will **append** the row to the file.
## read
read(filename)

This function reads the file you put as the "filename" parameter and return a list of lists. The "main" list contains each row of the file as a list.
