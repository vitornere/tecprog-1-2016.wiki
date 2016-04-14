# Style sheet

##1. Introduction:

This document aims to standardize the encoding of "SisResr" and "Drugstore System". 
The development language is Java.

##2. Language:

* The language used is English.

##3. File Name:

The entire project file content must be named in English and the name of the Java files must have the same class name. In addition, Java itself establishes an order that must be used in the file:

* Package;
* Imports;
* Class and it's methods.

SisResr:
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

Drugstore System:

```java
package drugstoreSystem.Entities.Person;

import java.util.ArrayList;
import java.util.Scanner;

import Entities.Box;
import Entities.Medicament;

public class Clerk extends Person {
/* Class code. */
}
```

##4. Package:

The package name has the struct:

nameOfApplication.Layer.ClassName

It is important remind that it can never start the name of a package with special characters ( @ , #, $ , % , & , * , _ ) or number.

SisResr:
```java
package sisRes.Model.Reserve;
```

Drugstore System:
```java
package drugstoreSystem.Swing.Box;
```

##5. Import:

* Packages are declared after any initial comment in a source file;
* Packages of the type "java." are listed first, followed by the Java class extensions (packet type "Javax."), the packets of specified classes, other system APIs used and,  finally, project packages.

SisResr:
```java
import java.sql.SQLException;
import java.util.Vector;
import Persistence.ClassDAO;
import Exception.PatrimonyException;
import Model.Class;
```

Drugstore System:
```java
import java.util.ArrayList;
import java.util.Scanner;

import Entities.Box;
import Entities.Medicine;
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
 
SisResr:
```java
public class Client {
    /* Class code. */
}
```

Drugstore System:
```java
public class Box extends JFrame {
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

SisResr:
```java
public Client(String nameClient , String cpfClient , String registrationClient ,
                String phoneClient , String emailClient) {
    /* Methods code. */
}
```

Drugstore System:
```java
public Clerk (String identityPerson , String cpfPerson , int digitCpfPerson , 
                String namePerson , String lastNamePerson , String addressPerson , 
                String phonePerson , int passwordClerk , int drugstorePasswordClerk , 
                int registrationClerk , int commissionFactorClerk , int workedHours) {
    /* Methods code. */
}
```

##8. Attributes:

* The attributes must have qualifiers access "private";
* Attribute names must be representative (no abbreviation);
* They can't have special characters.
* For constant names with two names, they need to be separated with the underscore and be written all with capital letters.

SisResr:
```java
private String nameClient;
private String cpfClient;
private String phoneClient;
private String emailClient;
protected String registrationClient;
```

Drugstore System:
```java
private String identityPerson;
private String cpfPerson;
private int digitCpfPerson;
private String namePerson;
private String lastNamePerson;
private String addressPerson;
private String phonePerson;
private static double paymentConfirmationForPerson; 
private double salary; 
```

####8.1 Constant
It should be created without abbreviation and the name should represent the meaning of the variale, as said above, but constants should be created with capital letters and in case of constant names with two names, 
they need to be separated with the underscore.

SisResr:
```java
private final String INVALID_NAME = "Invalid Name.";
```

Drugstore System:
```java
//nothing found
```

##9. Keys & Indent:

####9.1 General Rules

All keys must be in the same line of command. The value of a tab must be equivalent to 4 spaces.

SisResr:
```java
for(int i = 0; i < 3; i++) {
    if(i == 0) {
    }
    else {
    }
}
```

Drugstore System:
```java
Public class Medicine extends Product {

    protected String type; // Tablets, liquid etc.
    protected String dosage;
    protected Registro registration;

    Medicine[] medicine = {};
    Scanner scanner = new Scanner(System.in);
    private int codeExclusion = 0;
    private int medicineExclusionConfirmation = 0;
}
```

####9.2 Blank Lines

The variable declarations and methods must be separated each by a blank line. Between the sentences package & import, must have a blank line.

SisResr:
```java
package sisRes.Control.KeppClass;

import java.sql.SQLException;
import java.util.Vector;
```
Drugstore System:
```java
package drugstoreSystem.Entities.Person;

import java.util.ArrayList;
import java.util.Scanner;

import entities.Box;
import entities.Medicament;
```

####9.3 Blank Spaces

Each attribution, with the operator '=' must be followed with an unitary space before & after. In the use of a comma, there must be an empty space after. There must be space between the closing of parenthesis and method keys. In logical & arithmetic operations, there must be a blank space between the operators and operands.

SisResr:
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

Drugstore System:
```java
    Medicine[] medicine = {};
    Scanner scanner = new Scanner(System.in);
    private int codeExclusion = 0;
    private int medicineExclusionConfirmation = 0;
```
####9.4 Line Breakers

Instructions that break the line must be aligned with the operator '+' in the next line.

SisResr:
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

Drugstore System:
```java
public void medicamentList() {
    System.out.println("The Registry Medicament" + 
                this.idMedicament + 
                " é:" + 
                medicament.nameMedicament);
	}
```

In parameters, the line breaker (if necessary) must be after a comma.

SisResr:
```java
public Client(String name, String cpf, String registration,
		String phone, String email){
     /* Methods code. */
}
```
Drugstore System:
```java
public void registeringPerson(String identityPerson, String cpfPerson, int digitCpfperson, String namePerson,
                                String lastNamePerson, String addressPerson, String phonePerson) {
}
```

##10. Comments:

The comments must be initialized first with capital letter. At their end, it must be add a "." to indicate its end. To document a method or a class, you must use the type "/** and */". In case of more than 2 lines, each line, instead of the first and the last, must begin with " * ".

SisResr:
```java
/**
* The vector obtained by this method must be converted
* to vector type that might be used, if necessary.
* /
```

For comments of a variable, simple technical annotations or to elucidate a certain part of the code must use " // " for short comments and for a long comment write block commentary " /** " and " */ " and each line, instead of the first and the last, must begin with " * ".

Drugstore System:
```java
protected String type; // Tablets, liquid etc.
```