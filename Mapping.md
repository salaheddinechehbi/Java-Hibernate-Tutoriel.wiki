# Mapping

In hibernate we make relation between Entities with Annotations.

there is 3 annotations : 

* @OneToOne

Check Mapping between [User](https://github.com/salaheddinechehbi/Java-Hibernate-Tutoriel/blob/master/src/ch/salah/classes/Users.java) And [Voiture](https://github.com/salaheddinechehbi/Java-Hibernate-Tutoriel/blob/master/src/ch/salah/classes/Voiture.java)

This is mean tha one car belong to one personne and one has only one car.

* @ManyToOne

Check Mapping between [User](https://github.com/salaheddinechehbi/Java-Hibernate-Tutoriel/blob/master/src/ch/salah/classes/Users.java) And [Service](https://github.com/salaheddinechehbi/Java-Hibernate-Tutoriel/blob/master/src/ch/salah/classes/Service.java)

This is mean that a service contain many users and in this case a user belong to one service.

* @OneToMany

Check Mapping between [Projet](https://github.com/salaheddinechehbi/Java-Hibernate-Tutoriel/blob/master/src/ch/salah/classes/Projet.java) And [Phase](https://github.com/salaheddinechehbi/Java-Hibernate-Tutoriel/blob/master/src/ch/salah/classes/Phase.java)

This is mean that a Project contain many users and in this case a Phase belong to one service.

//@OneToMany(mappedBy = "projet",fetch = FetchType.EAGER,cascade = CascadeType.PERSIST)

    @OneToMany(mappedBy = "projet",fetch = FetchType.EAGER) we use it to have a list of phases in the project entity.
 