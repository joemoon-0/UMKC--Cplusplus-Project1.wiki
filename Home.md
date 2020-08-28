Welcome to the UMKC--Cplusplus-Project1 wiki!

The Program description for C++ Project 1 is as follows:<br/><br/>

CS 201R<br/>
Summer 2020<br/>
Program 4 – Dynamic memory in objects<br/>

Learning objectives:<br/>
•Manage dynamic memory inside class objects<br/>
•Use dynamic arrays within a program<br/>
•More practice with file I/O and use of member functions to move data in and out of programs<br/>

You’ve recently been hired as the IT consultant for a small high school. One of the pending projects is the checkout system at the school library, which was partially implemented before a round of budget cuts led to its being paused while only half-implemented.
Every copy of every book in the library has a small sticker with a bar code containing a unique alphanumeric (string) value. As it is now, the system is relying on three different files.<br/>
•First is a log file showing, for each student, the number of items they have checked out, and if that number is greater than 0, the bar codes for the items they have checked out.<br/>
•When a student checks an item in, a (student number, bar code) pair is put into a text file called checkins.txt.<br/>
•Likewise, when a student checks an item out, a (student number, bar code) pair is put into a text file called checkouts.txt.<br/><br/>
At the end of the day, an update program takes the log file and the two files with check ins and check outs, and produces an updated log file with the current state of the library.<br/><br/>
This is tedious and error prone. For example, if one student checks an item in, and another checks it out the same day, the check out is sometimes processed before the check in, so the system reports an error when there isn’t one. So maybe the check in should be processed first. But if the student checks an item out and then checks it back in the same day, that can also result in a spurious error message, since the check in might be seen before the check out.<br/><br/>
You have determined that the problem is that everything is being updated well after the fact. The system needs to be able to report the current status—who has a particular item checked out, what items a particular student has checked out—at any point in the process.<br/><br/>
You have already designed the classes you will need, and gathered some data for testing. You know that many students have nothing checked out at any given time; other students have several. So your LibraryUser class will use a dynamic array to store the information on the items each student has checked out.