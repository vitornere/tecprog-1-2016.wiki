# Style sheet

##1. Introduction:

This document aims to standardize the encoding of "SisResr" and "Sistema OO de Drogaria". 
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
package SisRes.Persistence.StudentDAO;

import model.Student;

import java.sql.*;
import java.util.Vector;

import exception.ClientException;

public class StudentDAO {

		private StudentDAO() {
		}
```

System Drugstore:

```java
package entities;

import java.util.ArrayList;
import java.util.Scanner;

import entities.Box;
import entities.Medicament;

public class Clerk extends Person {
[...]
}
```

##4. Package:

The package name has the struct:

_nameOfApplication.Layer.ClassName_

The use should be avoided *.

SisResr:
```java
package SisRes.Model.Reserve;
```

System Drugstore:
```java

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

System Drugstore:
```java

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

System Drugstore:
```java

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
	public Cliente(String name, String cpf, String registration,
			String phone, String email){
	 /* Methods code. */
	}
```

System Drugstore:
```java

```

##8. Attributes:

* The attributes must have qualifiers access "private";
* Attribute names must be representative (no abbreviation);
* They can't have special characters.
* For constant names with two names, they need to be separated with the underscore and be written all with capital letters.

SisResr:
```java
        private String name;
        private String cpf;
        private String phone;
        private String email;
        protected String registration;
```

System Drugstore:
```java

```

####8.1 Constant
It should be created without abbreviation and the name should represent the meaning of the variale, as said above, but constants should be created with capital letters and in case of constant names with two names, 
they need to be separated with the underscore.

SisResr:
```java
	private final String INVALID_NAME = "Nome Invalido.";
```

System Drugstore:
```java

```

##9. Keys & Indent:

####9.1 General Rules

All keys must be in the same line of command. The value of a tab must be equivalent to 4 spaces.

SisResr:
```java
for(int i = 0; i < 3; i++){
	if(i == 0){
	}
	else {
	}	
}
```

System Drugstore:
```java

```

####9.2 Blank Lines

The variable declarations and methods must be separated each by a blank line. Between the sentences package & import, must have a blank line.

SisResr:
```java
package SisRes.Control.KeppClass;

import java.sql.SQLException;
import java.util.Vector;
```

System Drugstore:
```java

```

####9.3 Blank Spaces

Each attribution, with the operator '=' must be followed with an unitary space before & after. In the use of a comma, there must be an empty space after. There must be space between the closing of parenthesis and method keys. In logical & arithmetic operations, there must be a blank space between the operators and operands.

SisResr:
```java
for(int i = 0; i < 3; i++){
	if(i == 0){
		defaultDate += now[i].substring(0, 
		        now[i].length() - pieces[i].length()) + pieces[i];
        }
	else {
		defaultDate +=  "/" + now[i].substring(0, 
			now[i].length() - pieces[i].length()) + pieces[i];
	}	
}
```

System Drugstore:
```java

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

System Drugstore:
```java

```

In parameters, the line breaker (if necessary) must be after a comma.

SisResr:
```java
	public Client(String name, String cpf, String registration,
			String phone, String email){
	 /* Methods code. */
	}
```

System Drugstore:
```java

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

System Drugstore:
```java

```

For comments of a variable, simple technical annotations or to elucidate a certain part of the code must use " // " for short comments and for a long comment write block commentary " /** " and " */ " and each line, instead of the first and the last, must begin with " * ".