# What is Log Isa and for what this servs
The Log Isa is an attemp to make the logging more simple, with a pre basic configuration and a function to clean logs

# How to use (all functions of the isa log)
To use, primally, install the most recently stable version of python [Python 3.15.2](https://www.python.org/downloads/release/python-3152/) because of the use of the `lazy import`. After this, install this library and logging and put the isalog in folder LIB of the python, that is in 'C:\%USER%\graci\AppData\Local\Programs\Python\Python315\Lib'

## 1. Necessary imports:
Necessits the import of `logging` and this import:

```python
import logging # Necessary import, logging   
import logisa # log isa import
```

## 2. All functions:
Exist 2 functions in logisa + test (not explained):

### 1 isalog, the main function
It is used to edit logs, with levels

The levels and your usages is:
- DEBUG: to aditional infos of debug.
- INFO: to infos, not to serious, just a info of a depraced package or the directory used in a certain action for example.
- WARN: to warnings alerts, more serious, but no brake your project, for example, an empty camp that don't need to be filed out to destroy your project.
- ERROR: to errors not to serious, but this, on the other hand, can brake your project, but a simple error don't brake your project, then because this the critical exists. For example a simple syntax error.
- CRITICAL: to critical errors and much serious, is the most serious of the list, that brake you projet and isn't a simple error, then is for this the critical is used. For example the lack of a parenthesis in the end of print. 

To use the isalog function, use the isalog(filename, logging.LEVEL).
EXAMPLE CODE:
```python
import logging                                 # Necessary librarys
import logisa
file = r"C:\Archive\Directory\mylog.log" # Recommended to define an variable before put in isalog function

logisa.isalog(file, logging.INFO) # Function to define the file and level of the log regist (IS MANDATORY PUT "logisa." BEFORE THE FUNCTION)
logging.info("My info :)") # To edit file, that will stay like this: "DATE TIME & CODE - INFO - My info :)"

```
### 2. IsaLimp
This is the log cleaner, that clean automatically when you use the function isalimp(archivename)
EXAMPLE CODE:
```python
import logging                  # Necessary librarys
import logisa
file = "C:\Archive\Directory\mylog.log"

logisa.isalimp(file) # Function that clean all text of the log

```

# And is that!!!!!!!!
Now, try to use the logisa first time in your code :)





