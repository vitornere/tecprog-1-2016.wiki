# Style sheet

##1. Introduction:

This document aims to standardize the encoding of WebSite "Chamada Parlamentar". 
The development language is Java for Web, however the application of programming techniques will be limited to the Java code.

##2. Language:

* The language used is English.

##3. File Name:

The entire project file content must be named in English and the name of the Java files must have the same class name. In addition, Java itself establishes an order that must be used in the file:

* Package;
* Imports;
* Class and it's methods.

[AJUSTAR]

```java
package br.com.MDSGPP.ChamadaParlamentar.classesDeConexao;

import java.net.MalformedURLException;
import java.net.URL;
import java.net.UnknownHostException;
import java.rmi.RemoteException;
import java.util.ArrayList;

import javax.xml.rpc.ServiceException;

import org.apache.axis.message.MessageElement;
import org.w3c.dom.NodeList;

import br.com.MDSGPP.ChamadaParlamentar.model.Deputados;
import br.com.MDSGPP.ChamadaParlamentar.model.Partidos;
import br.gov.camara.www.SitCamaraWS.Deputados.DeputadosLocator;
import br.gov.camara.www.SitCamaraWS.Deputados.DeputadosSoapStub;
import br.gov.camara.www.SitCamaraWS.Deputados.ObterDeputadosResponseObterDeputadosResult;
import br.gov.camara.www.SitCamaraWS.Deputados.ObterPartidosCDResponseObterPartidosCDResult;

public class ConexaoComWsDeputados {

	public ConexaoComWsDeputados() {


	}
```

##4. Package:

The package name has the struct:

_nameOfApplication.Layer.ClassName_

The use should be avoided *.

[COLOCAR EXEMPLO]

##5. Import:

* Packages are declared after any initial comment in a source file;
* Packages of the type "java." are listed first, followed by the Java class extensions (packet type "Javax."), the packets of specified classes, other system APIs used and,  finally, project packages.

[COLOCAR EXEMPLO]

##6. Class:

The classes name must begin with capital letter in the singular and never be abbreviated. In case of multiple words each word must begin with capital letter and it is not allowed to use any special characters, only the alphabet letters. 

```java
public class Deputy {
	/* Class code. */
}
```
##7. Declaration of variables:

####7.1 Variables
Variables should be created without abbreviations and all the words with initial capital letter to distinguish from each other except the first.

[AJUSTAR]
```java
                int totalSessions = 0;
		int totalAssistedSessions = 0;
		for(int i = 0; i<partido.getEstatisticaDosDeputados().size(); i++) {
			totalSessions += Integer.parseInt(partido.getEstatisticaDosDeputados().get(i).getTotalSessions());
			totalAssistedSessions += Integer.parseInt(partido.getEstatisticaDosDeputados().get(i).getNumeroSessao());

```

####7.2 Constant
Constants should be created without abbreviations and with all your capital letters;
The name of the variable should represent the meaning of vairavel in question;
It should be created only by a constant line.

[AJUSTAR]

```java
	public static final double PASSARPORCENTAGEM = 100.0;
```

##8. Methods:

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
public Deputy (int parliamentary_code , int registration , int registerCode , 
              String civil_name , String treatment_name , String sex , 
              String federative_unit , String political_party , String office_number , 
              String attachment , String number , String email) {
	 /* Methods code. */
}
```
##9. Attributes:

* The attributes must have qualifiers access "private";
* Attribute names must be representative;
* To compound words, they should be separated by underscores.

```java
public class Deputy {
	
	/* Atributs to our class. */
	private int code;
	private int registration;
	private int registerCode;
	private String civil_name;
	private String treatment_name;
	private String sex;
	private String federative_unit;
	private String political_party;
	private String office_number;
	private String attachment;
	private String number;
	private String email;
}
```

##10. Keys & Indent:

####10.1 General Rules

All keys must be in the same line of command. The value of a tab must be equivalent to 4 spaces.

[COLOCAR EXEMPLO]

####10.2 Blank Lines

The variable declarations and methods must be separated each by a blank line. Between the sentences package & import, must have a blank line.

[COLOCAR EXEMPLO]

####10.3 Blank Spaces

Each attribution, with the operator '=' must be followed with an unitary space before & after. In the use of a comma, there must be an empty space after. There must be space between the closing of parenthesis and method keys. In logical & arithmetic operations, there must be a blank space between the operators and operands.

```java
 for(int i = 0; i < lista.size(); i++) {
		double percent = (((double)(i) / (double)lista.size()) * 100.0);

		System.out.println(i + "- " + percent + "%");
		Calendar hoje = new GregorianCalendar();

		SimpleDateFormat df = new SimpleDateFormat();
		df.applyPattern("dd/MM/yyyy");
}
```
####10.4 Line Breakers

Instructions that break the line must be aligned with the operator '+' in the next line.
 
[AJUSTAR]

```java
	public void adicionaDeputado(ArrayList<Deputados> deputados) throws SQLException {
		String sql = "insert into deputado(idParlamentar, matricula, ideCadastro, "
			+ "nomeCivil, nomeDeTratamento, sexo, uf, partido"
			+ ", numeroDoGabinete, anexo, telefone, email)" 
			+ "values (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)";
```
In parameters, the line breaker (if necessary) must be after a comma.

[AJUSTAR]

```java
    public static org.apache.axis.encoding.Serializer getSerializer(java.lang.String mechType, 
           java.lang.Class _javaType,  
           javax.xml.namespace.QName _xmlType) {
        return 
          new  org.apache.axis.encoding.ser.BeanSerializer(_javaType, 
               _xmlType, 
               typeDesc);
    }
```

##11. Comments:

The comments must be initialized first with capital letter. At their end, it must be add a "." to indicate its end. 

[AJUSTAR]

```java
/* Class model of "deputy".
 * Responsible for storing the attributes of a deputy, 
 * as well as their methods.
*/
public class Deputy {
    .
    .
    .
}
```

To document a method or a class, you must use the type "/** and */".

[AJUSTAR]

```java
    /** 
     * Get Custom Serializer. 
     */
    public static org.apache.axis.encoding.Serializer getSerializer(
           java.lang.String mechType, 
           java.lang.Class _javaType,  
           javax.xml.namespace.QName _xmlType) {
        return 
          new  org.apache.axis.encoding.ser.BeanSerializer(
            _javaType, _xmlType, typeDesc);
    }
```

in case of more than 2 lines, each line, instead of the first and the last, must begin with " * ". 

[AJUSTAR]

```java
    /**
     * For the given interface, get the stub implementation.
     * If this service has no port for the given interface,
     * then ServiceException is thrown.
     */
    public java.rmi.Remote getPort(Class serviceEndpointInterface) throws javax.xml.rpc.ServiceException {
        try {
            if (br.gov.camara.www.SitCamaraWS.Deputados.DeputadosSoap.class.isAssignableFrom(serviceEndpointInterface)) {
                br.gov.camara.www.SitCamaraWS.Deputados.DeputadosSoapStub _stub = new br.gov.camara.www.SitCamaraWS.Deputados.DeputadosSoapStub(new java.net.URL(DeputadosSoap_address), this);
                _stub.setPortName(getDeputadosSoapWSDDServiceName());
                return _stub;
            }
        }
        catch (java.lang.Throwable t) {
            throw new javax.xml.rpc.ServiceException(t);
        }
        throw new javax.xml.rpc.ServiceException("There is no stub implementation for the interface:  " + (serviceEndpointInterface == null ? "null" : serviceEndpointInterface.getName()));
    }
```


For comments of a variable, simple technical annotations or to elucidate a certain part of the code must use " // " for short comments and for a long comment write block commentary " /** " and " */ " and each line, instead of the first and the last, must begin with " * ".

[AJUSTAR]

```java
// Use to get a proxy class for DeputadosSoap
    private java.lang.String DeputadosSoap_address = "http://www.camara.gov.br/SitCamaraWS/Deputados.asmx";
```