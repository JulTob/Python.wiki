# Options
An option, or command-line switch, begins with a minus sign
followed by one or more letters. For example, if you want to obtain help about
Python, you type Python –h and press Enter. You see additional information
about how to work with Python at the command line. The options are
described later in this section.
```python 
-b: Add warnings to the output when your application uses certain Python
features that include: str(bytes_instance), str(bytearray_instance),
and comparing bytes or bytearray with str().
» -bb: Add errors to the output when your application uses certain Python
features that include: str(bytes_instance), str(bytearray_instance),
and comparing bytes or bytearray with str().
» -B: Don’t write .py or .pyco files when performing a module import.
» -c cmd: Use the information provided by cmd to start a program. This option
also tells Python to stop processing the rest of the information as options (it’s
treated as part of the command).
» -d: Start the debugger (used to locate errors in your application).
» -E: Ignore all the Python environment variables, such as PYTHONPATH, that
are used to configure Python for use.
» -h: Display help about the options and basic environment variables onscreen.
Python always exits after it performs this task without doing anything else so
that you can see the help information.
» -i: Force Python to let you inspect the code interactively after running a
script. It forces a prompt even if stdin (the standard input device) doesn’t
appear to be a terminal.
» -m mod: Run the library module specified by mod as a script. This option also
tells Python to stop processing the rest of the information as options (the rest
of the information is treated as part of the command).

```