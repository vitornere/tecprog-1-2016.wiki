# Style sheet

##1. Introduction:

This document aims to standardize the encoding of "Drugstore System". 
The development language is Java.

##2. Language:

* The language used is English.

##3. File Name:

The entire project file content must be named in English and the name of the Java files must have the same class name. In addition, Java itself establishes an order that must be used in the file:

* Package;
* Imports;
* Class and it's methods.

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

```java
package drugstoreSystem.Swing.Box;
```

##5. Import:

* Packages are declared after any initial comment in a source file;
* Packages of the type "java." are listed first, followed by the Java class extensions (packet type "Javax."), the packets of specified classes, other system APIs used and,  finally, project packages.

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

```java
public clerk(String identityPerson , String cpfPerson , int digitCpfPerson , 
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

```java
//nothing found
```

##9. Keys & Indent:

####9.1 General Rules

All keys must be in the same line of command. The value of a tab must be equivalent to 4 spaces.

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

```java
package drugstoreSystem.Entities.Person;

import java.util.ArrayList;
import java.util.Scanner;

import Entities.Box;
import Entities.Medicament;
```

####9.3 Blank Spaces

Each attribution, with the operator '=' must be followed with an unitary space before & after. In the use of a comma, there must be an empty space after. There must be space between the closing of parenthesis and method keys. In logical & arithmetic operations, there must be a blank space between the operators and operands.

```java
    Medicine[] medicine = {};
    Scanner scanner = new Scanner(System.in);
    private int codeExclusion = 0;
    private int medicineExclusionConfirmation = 0;
```
####9.4 Line Breakers

Instructions that break the line must be aligned with the operator '+' in the next line.

```java
public void medicamentList() {
    System.out.println("The Registry Medicament" + 
                        this.idMedicament + 
                        " é:" + 
                        medicament.nameMedicament);
	}
```

In parameters, the line breaker (if necessary) must be after a comma.

```java
public void registerPerson(String identityPerson, String cpfPerson, int digitCpfperson, String namePerson,
                           String lastNamePerson, String addressPerson, String phonePerson) {
}
```

##10. Comments:

The comments must be initialized first with capital letter. At their end, it must be add a "." to indicate its end. To document a method or a class, you must use the type "/** and */". In case of more than 2 lines, each line, instead of the first and the last, must begin with " * ".

```java

```

For comments of a variable, simple technical annotations or to elucidate a certain part of the code must use " // " for short comments and for a long comment write block commentary " /** " and " */ " and each line, instead of the first and the last, must begin with " * ".

```java
protected String type; // Tablets, liquid etc.
```

##11. Try-Catch

A try-catch statement should have the following format:

```java
public static void main(String[] args) {
		EventQueue.invokeLater(new Runnable() {
			public void run() {
				try {
					Caixa frame = new Caixa();
					frame.setVisible(true);
				} catch (Exception e) {
					e.printStackTrace();
				}
			}
		});
	}
```

##12. Exception:

##13. Assert:
The statement should be used when the system encounters a problem that can cause failure of the activities. The statement must follow the following default:

```java
public double paymentConfirmation() {
 		assert (paymentConfirmation() == PAYMENT_ACCEPTED || paymentConfirmation() == PAYMENT_NOT_ACCEPTED):"Confirmação "
 				+ "de Pagamento não condiz com o esperado.";
  		if (this.getPaymentConfirmation() == PAYMENT_ACCEPTED) {
  			return PAYMENT_ACCEPTED; 
  		}
```
##14.Test: