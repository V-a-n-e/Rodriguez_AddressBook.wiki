Give a detailed description of how your system works including:

## A.1)State of System: 
a description of what parts are or are not working ---give details. If your system is NOT working and you do not show screenshots of how it is failing and show you have through screen shots tried to insert breakpoints and done debugging you will have points taken off.

Classes that are working:
* Menu
* AddressBookApplication
* AddressEntry
* AddressBook

I know these classes are working because I ran their tests and they passed:
* MenuTest
* AddressBookApplicationTest
* AddressEntryTest
* AddressBookTest

## A.2)List of Classes:
with brief desciption of purpose, discuss any data structures/algorithms used their efficiency in relation to the main operations of our menu - loading, addition, removal, find, listing, saving. Use O(n) terminonlogy where n is the number of entries.

# Menu
Menu is a class used to display menu options to the user and various prompt methods.

Includes:

displayMenu - O(1)
* displays menu options

loading - O(n)
* efficiency depends on number of entries in the file

addition - O(1)
* appends entry to list

removal - O(n)
* efficiency depends on how many entries are to be removed (if only one entry then O(1))

find - O(n)
* iterates over the entries

listing - O(n log n)
* entries are listed in alphabetical order by last name

quitting - O(1)
* constant because just quits

prompt methods for: name, last name, street, city, state, zip, phone, and email - O(1)
* reads user input

## AddressBookApplication

AddressBookApplication is a class that uses Menu classes and AddressBook.

Includes:

main - O(1)
* Creates instance of AddressBook and calls displayMenu from Menu class.

## AddressEntry

AddressEntry is a class to represent a contact in the AddressBook. It contains contact information, i.e., first name, last name, street, city, state, zip code, phone number, and email for the related person.

Includes:

AddressEntry (default contructor) - O(1)
* initializes default values to empty

AddressEntry (parameterized constructor) - O(1)
* initializes attributes for: name, last name, street, city, state, zip, phone, and email

toString - O(1)
* returns formatted string

getters and setters for: name, last name, street, city, state, zip, phone, and email - O(1)
* directly access / update the attribute values

## AddressBook

AddressBook is a class that represents and contains every possible growing and/or shrinking "list" of AddressEntries. It contains operations such as search/find, addition, and removal of AddressEntries.

Includes:

list - O(n log n)
* entries are listed in alphabetical order by last name

remove - O(n)
* efficiency depends on how many entries are to be removed (if only one entry then O(1))

add - O(1)
* appends entry to list

readFromFile - O(n)
* reading the entries line by line

find - O(n)
* iterates over the entries