Singleton design pattern for database connection

Singleton class need to have static member of class, private constructor and static factory method.

o	Static member: It gets memory only once because of static, it contains the instance of the Singleton class.
o	Private constructor: It will prevent to instantiate the Singleton class from outside the class.
o	Static factory method: This provides the global point of access to the Singleton object and returns the instance to 
        the caller.

JDBC Singleton class contains its constructor as private and a private static instance jdbc of itself.
