# Heritage with hibernate
To use heritage with hibernate we have to add an annotation in the super class to informe hibernate that we will extends some classes from this class and to do that we use anntation : **@Inheritance** before the class.

This annotation has some attribut thas we use to define the type of heritage that we want to generite in the database.

we use **Join** to create one table to every class
*    @Inheritance(strategy = InheritanceType.JOINED)

we use use **Tabble_Per_Class** to create one table to every class
*    @Inheritance(strategy = InheritanceType.TABLE_PER_CLASS)

we use **Single_Table** to create one table belong to the super class and a new column will be adding with DataType 
*    @Inheritance(strategy = InheritanceType.SINGLE_TABLE)

### Here we use Heritage with Personne and Employe
 
[Class Personne : Super Class](https://github.com/salaheddinechehbi/Java-Hibernate-Tutoriel/blob/master/src/ch/salah/classes/Personne.java)

[Employe Class : sous-classe](https://github.com/salaheddinechehbi/Java-Hibernate-Tutoriel/blob/master/src/ch/salah/classes/Employe.java)

