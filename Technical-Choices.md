# Analyse how to integrate user code
To execute the player code we have multiple solutions,
- create a file with required a specific class
- create a file and eval in the code
  
During the game we want to click on button to execute the code of the beginner devellopper.  
We want to learn to use `def`, `if`, `while`, `for` and variables.  
  
The best way to not restrain user is to use eval(), because he can create class, use custom  
methods and use external variables while not needing to require() other scripts from the file.

# Application crash after exit on Windows before the 05.11.2020
Currently, the project use Ruby 2.6.5 and when we use a file dialog to ask  
to save or open maps, the librairy tk open a thread to create different file  
dialog.  
When we close the file dialog, tk doesn't close the thread, it's a bug of the librairy.  
  
The bug is due the incompatibility with gosu, we have make some tests and without gosu  
the crashes are non-existent.  

## temporary Fix crash tk 05.11.20
During development, we finaly choice to create a replacement of tk to prevent crash and the  
latence time before each start wich was about ~20 sec, we must now to wait less than 2 sec.  
Now the user has to drop the map file on the application to load it.  

## tk replaced by FxRuby
thanks to the help of the gosu community, we've found a new lib to replace tk...  
with the new lib we've most informations on view and the latence time before to  
start our program is less than 1 sec !  

