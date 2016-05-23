# Style sheet

##1. Introduction:

This document aims to standardize the encoding of "SisRES". 
The development language is Java.

##2. Language:

* The language used is English.

##3. File Name:

The entire project file content must be named in English and the name of the Java files must have the same class name. In addition, Java itself establishes an order that must be used in the file:

* Package;
* Imports;
* Class and it's methods.

```java
package sisRes.Persistence.StudentDAO;

import model.Student;

import java.sql.*;
import java.util.Vector;

import exception.ClientException;

public class StudentDAO {

		private StudentDAO() {
		}
```

##4. Package:

The package name has the struct:

nameOfApplication.Layer.ClassName

It is important remind that it can never start the name of a package with special characters ( @ , #, $ , % , & , * , _ ) or number.

```java
package sisRes.Model.Reserve;
```

##5. Import:

* Packages are declared after any initial comment in a source file;
* Packages of the type "java." are listed first, followed by the Java class extensions (packet type "Javax."), the packets of specified classes, other system APIs used and,  finally, project packages.

```java
import java.sql.SQLException;
import java.util.Vector;
import Persistence.ClassDAO;
import Exception.PatrimonyException;
import Model.Class;
```

##6. Class:

The classes name must begin with capital letter in the singular and never be abbreviated. In case of multiple words each word must begin with capital letter and it is not allowed to use any special characters, only the alphabet letters.

The functional order of the components of the class are:

* Constants
* Attributes of the class
* Attributes of the instance
* Constructors
* Main methods
* Helper methods

```java
public class Client {
    /* Class code. */
}
```

##7. Methods:

* The methods should open keys always in the same line of the method signature;
* Every comma within the parameter should have a space before and after;
* Main methods
 * The main methods are accessor methods;
 * Access qualifiers should be "private";
 * To compound words, the first letter of each word should be capitalized, with the exception of the first.
* Helper methods
 * To compound words, the first letter of each word should be capitalized, with the exception of the first;
 * Access qualifiers must be "public" or "protected".

```java
public client(String nameClient , String cpfClient , String registrationClient ,
                String phoneClient , String emailClient) {
    /* Methods code. */
}
```

##8. Attributes:

* The attributes must have qualifiers access "private";
* Attribute names must be representative (no abbreviation);
* They can't have special characters.
* For constant names with two names, they need to be separated with the underscore and be written all with capital letters.

```java
private String nameClient;
private String cpfClient;
private String phoneClient;
private String emailClient;
protected String registrationClient;
```

####8.1 Constant
It should be created without abbreviation and the name should represent the meaning of the variale, as said above, but constants should be created with capital letters and in case of constant names with two names, 
they need to be separated with the underscore.

```java
private final String INVALID_NAME = "Invalid Name.";
```

##9. Keys & Indent:

####9.1 General Rules

All keys must be in the same line of command. The value of a tab must be equivalent to 4 spaces.

```java
for(int i = 0; i < 3; i++) {
    if(i == 0) {
    }
    else {
    }
}
```

####9.2 Blank Lines

The variable declarations and methods must be separated each by a blank line. Between the sentences package & import, must have a blank line.

```java
package sisRes.Control.KeppClass;

import java.sql.SQLException;
import java.util.Vector;
```

####9.3 Blank Spaces

Each attribution, with the operator '=' must be followed with an unitary space before & after. In the use of a comma, there must be an empty space after. There must be space between the closing of parenthesis and method keys. In logical & arithmetic operations, there must be a blank space between the operators and operands.

```java
for(int i = 0; i < 3; i++) {
    if(i == 0) {
        defaultDate += now[i].substring(0, 
               now[i].length() - pieces[i].length()) + pieces[i];
    }
    else {
        defaultDate +=  "/" + now[i].substring(0, 
               now[i].length() - pieces[i].length()) + pieces[i];
     }	
}
```

####9.4 Line Breakers

Instructions that break the line must be aligned with the operator '+' in the next line.

```java
private String select_id_professor(Professor p){
    return "SELECT id_professor FROM professor WHERE " +
	"professor.name = \"" + p.getName() + "\" and " +
	"professor.cpf = \"" + p.getCpf() + "\" and " +
	"professor.phone = \"" + p.getPhone() + "\" and " +
	"professor.email = \"" + p.getEmail() + "\" and " +
	"professor.registration = \"" + p.getRegistration() + "\"";
}
```

In parameters, the line breaker (if necessary) must be after a comma.

```java
public Client(String name, String cpf, String registration,
		String phone, String email){
     /* Methods code. */
}
```

##10. Comments:

The comments must be initialized first with capital letter. At their end, it must be add a "." to indicate its end. To document a method or a class, you must use the type "/** and */". In case of more than 2 lines, each line, instead of the first and the last, must begin with " * ".

```java
/**
* The vector obtained by this method must be converted
* to vector type that might be used, if necessary.
* /
```

For comments of a variable, simple technical annotations or to elucidate a certain part of the code must use " // " for short comments and for a long comment write block commentary " /** " and " */ " and each line, instead of the first and the last, must begin with " * ".

```java

```
##11. Try-Catch

A try-catch statement should have the following format:

```java
public class ChangeClassroom extends PatrimonyRegistration {

	private int index2 = 0;

	public ChangeClassroom(java.awt.Frame parent, boolean modal, int index) {
		super(parent, modal);
		this.setTitle("Alterar");
		this.setName("AlterarSala");
		this.btnRegistration.setText("Alterar");
		this.btnRegistration.setName("Alterar");
		index2 = index;

		try {

			this.codeTxtField.setText(ManterSala.getInstance().getSalas_vet().get(index).getCode());
			this.capacityTxtField.setText(ManterSala.getInstance().getSalas_vet().get(index).getCapacity());
			this.discriptionTextArea.setText(ManterSala.getInstance().getSalas_vet().get(index).getDescription());
			this.index2 = index;

		} catch (PatrimonyException ex) {
			JOptionPane.showMessageDialog(this, ex.getMessage(), "Erro", JOptionPane.ERROR_MESSAGE, null);
		} catch (SQLException ex) {
			JOptionPane.showMessageDialog(this, ex.getMessage(), "Erro", JOptionPane.ERROR_MESSAGE, null);
		} catch (NullPointerException ex) {
			JOptionPane.showMessageDialog(this, ex.getMessage(), "Erro", JOptionPane.ERROR_MESSAGE, null);
		}

	}
```

##12. Exception:

##13. Assert:
The statement should be used when the system encounters a problem that can cause failure of the activities. The statement must follow the following default:

```java
** Method to provider database connection
* @return Connection - Current connection
*/
public Connection getConnection() throws SQLException {
                      .
                      .
                      .
         //Verify connect is successful
         assert connection != null;
                      .
                      .
                      .
}
```

##14.Test: