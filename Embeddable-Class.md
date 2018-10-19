**@Embeddable** is an annotation that we replace **@Entity** with it in case if we don't want to create a table in database.

For our example we use **@Embeddable** annotation with the **Contact** class and **Adresse** class that we implement in the User class ( for Adresse class its a colletion we will see how to insert a collection in habernite in the next example, for now we will take only Contact class for our example ).

In the ****User**** class we create a propertie Contact `private Contact contact;`

Contact class has 3 properties `private String email;
    private String mobile_number;
    private String home_number;`

To create a User follow this code !

`Users u = new Users();

Adresse a = new Adresse();

Adresse aa = new Adresse();

Contact c = new Contact();

a.setCity("Taza");a.setStreet("Jabha");a.setPincode(40030);

aa.setCity("Tanger");aa.setStreet("Medina");aa.setPincode(40020);

c.setEmail("rami@gmail.com");c.setHome_number("0524431221");c.setMobile_number("0632548987");

u.setContact(c);u.setDate_embauche(new Date());

u.setNom("Rami");u.setPrenom("imane");

u.getListOfAdresse().add(a);u.getListOfAdresse().add(aa);

u.setService(services.get(1)); 
        
        Session session = HibernateUtil.getSessionFactory().openSession();
        session.beginTransaction();
        session.save(u);
        session.getTransaction().commit();
        session.beginTransaction();
        List<Users> users = session.createQuery("From Users").list();
        session.getTransaction().commit();
        session.close();
        for(Users uu : users){System.out.println(""+uu.getNom());} `

**After saving the user thie how user table locks in the database. **

![](https://github.com/salaheddinechehbi/Java-Hibernate-Tutoriel/blob/master/src/images/ctt.PNG)

[Contact Class ](https://github.com/salaheddinechehbi/Java-Hibernate-Tutoriel/blob/master/src/ch/salah/classes/Contact.java)

[User Class](https://github.com/salaheddinechehbi/Java-Hibernate-Tutoriel/blob/master/src/ch/salah/classes/Users.java)