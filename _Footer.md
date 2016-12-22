# csv
# Class CsvReader

    java.lang.Object
        csv.CsvReader 


    public class CsvReader
    extends java.lang.Object

    This class opens and reads the CSV file line by line, and add these lines in the internal field
## Field Summary
        Fields Modifier and Type 	Field and Description
        private java.util.List<java.lang.String> 	entries 
        private java.lang.String 	filePath 
## Constructor Summary
        Constructors Constructor and Description
        CsvReader(java.lang.String filePath) 
## Method Summary
        All MethodsInstance MethodsConcrete Methods Modifier and Type 	Method and Description
        java.util.List<java.lang.String> 	getEntries()
        Returns array of strings from CSV file
        java.lang.String 	getFilePath()
        This method return path to file
        private void 	readAllEntries()
        Open file and reading all strings from CSV file and add to entries
            Methods inherited from class java.lang.Object
            clone, equals, finalize, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait

###  Field Detail
            filePath

            private java.lang.String filePath

            entries

            private java.util.List<java.lang.String> entries

### Constructor Detail
            CsvReader

            public CsvReader(java.lang.String filePath)

###  Method Detail
            getFilePath

            public java.lang.String getFilePath()

            This method return path to file

            Returns:
                filePath

            getEntries

            public java.util.List<java.lang.String> getEntries()

            Returns array of strings from CSV file

            Returns:
                entries

            readAllEntries

            private void readAllEntries()

            Open file and reading all strings from CSV file and add to entries

# Class EntityToUserConverter

    java.lang.Object
        csv.EntityToUserConverter 


    public class EntityToUserConverter
    extends java.lang.Object

    Entity to user converter

## Constructor Summary
        Constructors Constructor and Description
        EntityToUserConverter() 
## Method Summary
        All MethodsStatic MethodsConcrete Methods Modifier and Type 	Method and Description
        static User 	getUser(java.lang.String entity)
        Split a string and returns a new user
            Methods inherited from class java.lang.Object
            clone, equals, finalize, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait

### Constructor Detail
            EntityToUserConverter

            public EntityToUserConverter()

### Method Detail
            getUser

            public static User getUser(java.lang.String entity)

            Split a string and returns a new user

            Parameters:
                entity - to entity
            Returns:
                user

# Class User


    java.lang.Object
        csv.User 


    public class User
    extends java.lang.Object

    This class returns information to create an account

## Field Summary
        Fields Modifier and Type 	Field and Description
        private java.lang.String 	department 
        private java.lang.String 	email 
        private java.lang.String 	firstName 
        private java.lang.String 	lastName 
        private java.lang.String 	mobilePhone 
        private java.lang.String 	password 
        private java.lang.String 	secondaryEmail 
## Constructor Summary
        Constructors Constructor and Description
        User(java.lang.String firstName, java.lang.String lastName, java.lang.String email, java.lang.String password, java.lang.String secondaryEmail, java.lang.String mobilePhone, java.lang.String department) 
## Method Summary
        All MethodsInstance MethodsConcrete Methods Modifier and Type 	Method and Description
        java.lang.String 	getDepartment() 
        java.lang.String 	getEmail() 
        java.lang.String 	getFirstName() 
        java.lang.String 	getLastName() 
        java.lang.String 	getMobilePhone() 
        java.lang.String 	getPassword() 
        java.lang.String 	getSecondaryEmail() 
            Methods inherited from class java.lang.Object
            clone, equals, finalize, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait

### Field Detail
            firstName

            private java.lang.String firstName

            lastName

            private java.lang.String lastName

            email

            private java.lang.String email

            password

            private java.lang.String password

            secondaryEmail

            private java.lang.String secondaryEmail

            mobilePhone

            private java.lang.String mobilePhone

            department

            private java.lang.String department

### Constructor Detail
            User

            public User(java.lang.String firstName,
                        java.lang.String lastName,
                        java.lang.String email,
                        java.lang.String password,
                        java.lang.String secondaryEmail,
                        java.lang.String mobilePhone,
                        java.lang.String department)

###  Method Detail
            getFirstName

            public java.lang.String getFirstName()

            getLastName

            public java.lang.String getLastName()

            getEmail

            public java.lang.String getEmail()

            getPassword

            public java.lang.String getPassword()

            getSecondaryEmail

            public java.lang.String getSecondaryEmail()

            getMobilePhone

            public java.lang.String getMobilePhone()

            getDepartment

            public java.lang.String getDepartment()

# Class UserStorage


    java.lang.Object
        csv.UserStorage 


    public class UserStorage
    extends java.lang.Object

    This class is responsible for keeping the list of users

## Field Summary
        Fields Modifier and Type 	Field and Description
        private CsvReader 	csvReader 
        private java.util.List<User> 	users 
        Constructor Summary
        Constructors Constructor and Description
        UserStorage(CsvReader csvReader) 
## Method Summary
        All MethodsInstance MethodsConcrete Methods Modifier and Type 	Method and Description
        private void 	convertAllEntities()
        Converts all of the entities in user and adds in users
        CsvReader 	getCsvReader() 
        java.util.List<User> 	getUsers() 
            Methods inherited from class java.lang.Object
            clone, equals, finalize, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait

### Field Detail
            users

            private java.util.List<User> users

            csvReader

            private CsvReader csvReader

### Constructor Detail
            UserStorage

            public UserStorage(CsvReader csvReader)

### Method Detail
            convertAllEntities

            private void convertAllEntities()

            Converts all of the entities in user and adds in users
            getUsers

            public java.util.List<User> getUsers()

            getCsvReader

            public CsvReader getCsvReader()


