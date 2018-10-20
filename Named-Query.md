# @NamedQuerie

@Entity

@Table(name="Employe_Details")

@NamedQueries({

        @NamedQuery(name = "getAll", query = "From Employe"),

        @NamedQuery(name = "findByDateNaissance", query = "From Employe where date_naissance = :dateN"),

        @NamedQuery(name = "findBetweenDate", query = "From Employe where date_naissance between :fromDateN and :toDateN"),

})

Check [Employe Class](https://github.com/salaheddinechehbi/Java-Hibernate-Tutoriel/blob/master/src/ch/salah/classes/Employe.java)

### To call those Named Queries 

//@NamedQueries getAll + By Date + Between Date

        SimpleDateFormat format = new SimpleDateFormat("yyyy-MM-dd");

        Date fromDate= format.parse("1991-10-18");

        Date toDate= format.parse("1995-10-18");

        session.beginTransaction();

        List<Employe> employes0 = session.getNamedQuery("getAll").list();

        List<Employe> employes1 = session.getNamedQuery("findByDateNaissance").setParameter("dateN",fromDate).list();

        List<Employe> employes = 
session.getNamedQuery("findBetweenDate").setParameter("fromDateN",fromDate).setParameter("toDateN", toDate).list();

        session.getTransaction().commit();

        session.close();

        for(Employe e : employes){System.out.println(""+e.getNom()+" "+e.getPrenom());}
