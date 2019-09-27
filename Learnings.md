*  DICOM VIEWER
The Digital Imaging and Communications in Medicine (DICOM) standard was created by the National Electrical Manufacturers Association (NEMA) to aid the distribution and viewing of medical images, such as CT scans, MRIs, and ultrasound.A single DICOM file contains both a header (which stores information about the patient's name, the type of scan, image dimensions, etc), as well as all of the image data (which can contain information in three dimensions). This is different from the popular Analyze format, which stores the image data in one file (*.img) and the header data in another file (*.hdr). Another difference between DICOM and Analyze is that the DICOM image data can be compressed (encapsulated) to reduce the image size. 
* Explored Sante dicom viewer, dicom library.
* DataBase design and JDBC Connectivity Code
Import the packages: import java.sql.* 
Register the JDBC driver:  class.forName()
Open a connection: DriverManager.getConnection() 
Execute a query:Requires using an object of type Statement for building and submitting an SQL statement to the database.
Extract data from result set: Requires that you use the appropriate ResultSet.getXXX().
* ResultSet executeQuery(String sql) throws SQLException :
This method is used for SQL statements which retrieve some data from the database. For example is SELECT statement. 
* int executeUpdate(String sql) throws SQLException :
This method is used for SQL statements which update the database in some way. For example INSERT, UPDATE and DELETE statements.
