## Starting Regent
[Starting Regent]: #starting-regent

There are two default methods for launching Regent: as a background service in 
a terminal, or as a process in a terminal.

To start the system as a background service, run ```node rego system start``` 
from a root folder. Regent will continue running while the terminal window is 
open, but you will maintain control of the window and all output will be routed 
to the log files. When you are done, run ```node rego system stop``` to 
terminate the Regent service.

To start the system as a foreground process, run ```node ./bootstrap/app.js```
from the root folder. Regent will run in the terminal and output all of the log
information into that terminal window. Since this will run as a foreground
process, you are able to terminate the process as you would normally terminate
any other process: Ctrl + C.
