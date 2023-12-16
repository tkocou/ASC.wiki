Tip: When you attempt to import/update a VEC and your Internet connection (or the website) is down, 
ASC-DB will appear to hang. However, the Reports menu will work just fine. Check your Internet 
connection and/or try to import/update the other VEC.

Next Tip: If you have a GLAARG style database and the GLAARG Update appears to hang,
delete the **asc.db** file in the **ASC** directory, restart **ASC-DB** and perform the ARRL and GLAARG updates. 
Between version 0.97 and 0.97.3.1, a subtle change was made in the database table for GLAARG which can cause 
the update to fail. Rebuilding the database from scratch fixes the issue. Another problem which can hang the 
GLAARG update is if the download is interrupted causing database corruption when **ASC-DB** is restarted. Again,
delete the **asc.db** file in the **ASC** directory, restart **ASC-DB** and perform the ARRL and GLAARG updates.

Next Tip: While ASC-DB is busy doing an Import / Update, Windows may report that the program is _"Not Responding"_
when you click on it. When you start an import or update, simply use the **minimize** button at the top-right of
the window (or top left for MacOS) and shrink the program into the task bar until it is done.