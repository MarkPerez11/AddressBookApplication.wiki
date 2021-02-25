Welcome to the AddressBookApplication wiki!

# Description:
## State of System:
The state of this system is completed. All methods are working without problems, and have been shown to do their intended operations. This can be seen further below under the "working screenshots" header.

## List of Classes:
* AddressBookApplication - This class holds the main function which makes a call to the Menu class to print the Menu and start the application.

* Menu - This class is what holds the actual menu with the switch cases for each operation. It makes calls to the find method which holds the List interface to compare the last names and return only the contacts that have the last name. The find method is also called when trying to remove a contact. Addition calls to the add method which adds the entries to an ArrayList which are then sorted with the sort method which makes use of the comparator interface. The menu class also makes a call to the list method which just iterates through the ArrayList and returns all the entries. The last call that the menu class can make is to the readFromFile method which simply does what the name suggests and reads address book entries from a file.

* AddressEntry - This class is what specifies what an entry is. It has a toString method to format the output of a contact and, a constructor that holds the information for what a contact is supposed to be.

* AddressBook - This class is what contains the data structure that is storing the contacts, an ArrayList. It also has methods to address book entries  read from a file, sort the entries, and print the entries. The design choice behind choosing an ArrayList comes down to the efficiency of adding new objects. When adding objects from an ArrayList the time complexity is O(1). However, when trying to find or remove an item then the time complexity becomes O(n) which is still not bad considering we were using a small data set. Once more objects get added into the ArrayList then it will start to become inefficient which is why a tree would've been a better data structure to implement since its time complexity is O(logn).

# JavaDoc URL:
file:///C:/Users/perez/Documents/package-summary.html

# UML/Design:
![](https://github.com/MarkPerez11/AddressBookApplication/blob/master/wiki_images/UML%20class_%20Lucidchart%20-%20Google%20Chrome%202_24_2021%2011_03_06%20PM%20(2).png)
# Working Screenshots:
![](https://github.com/MarkPerez11/AddressBookApplication/blob/master/wiki_images/Run%20-%20AddressBookApplication%202_24_2021%205_08_22%20PM.png)
![](https://github.com/MarkPerez11/AddressBookApplication/blob/master/wiki_images/Run%20-%20AddressBookApplication%202_24_2021%205_08_35%20PM.png)

# Commit History:
![](https://github.com/MarkPerez11/AddressBookApplication/blob/master/wiki_images/Commits%20%C2%B7%20MarkPerez11_AddressBookApplication%20-%20Google%20Chrome%202_24_2021%2011_27_42%20PM.png)
![](https://github.com/MarkPerez11/AddressBookApplication/blob/master/wiki_images/Commits%20%C2%B7%20MarkPerez11_AddressBookApplication%20-%20Google%20Chrome%202_24_2021%2011_34_05%20PM%20(2).png)

# Demonstrate Project:
https://youtu.be/l6ZQovxrE2I