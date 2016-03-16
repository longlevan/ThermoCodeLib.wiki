# EES help index
Some helps for EES use cand be found in link below

<http://fchart.com/ees/eeshelp/ees_help_index.htm>

## For example:

**Purge Unused Variables**

When you have this error 

![Purge Unused Variables](https://w9muya.dm2301.livefilestore.com/y3pDCAbHU94h7vo8yNGXXcNr0ygmTloSjMK98uWg_mxJYBdkquO9ZbFHmNPu-ZRyj11zJPx6SMMtc8LffwEb4znJAP_56YOLvlkgfW4W2AjpnqOhKpMrZOvxEcL4GZuEWGa0c9cXMpsWJ22jvEf95N2w67mpj967e-ejwe1PQt-6ac/PurgeUnusedVariables.png?psid=1)

EES normally saves every variable defined during the work session regardless of whether or not it currently is in use when the Save or Save As command is issued.  For example, if you define a variable X with the equation X=6 and later decide that the equation should read X1=6, EES will still keep the variable X and all of its characteristics in memory, e.g., guess value, bounds, units, format, and key variables comment. The commercial version of EES can store up to 6,000 variables.  The Professional version allows 12,000 variables.  Consequently, a small number of unused variables normally are not a concern.  Where they can be a concern is when arrays are no longer being used, since an array can include a large number of individual variables.  For very large problems, particularly problems using array variables, EES could run out of variable space. 
 
The Purge Unused Variables command will examine the EES program and determine which variables are not in use.  In addition, this command will determine if there are any Subprograms that are not in use.  If either unused variables or Subprograms are detected they will be deleted (after a confirmation) and the memory that they required will be recovered.
 
The purging process is relatively complicated from a programming standpoint.  Before using this command, it is a good idea to save a backup copy of your file, just in case a problem occurs during the purging process.    