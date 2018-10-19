# How To use HQL Hibernate Query Language

`//How To use HQL Hibernate Query Language

        session.beginTransaction();

        Query query = session.createQuery("From Employe");
        query.setMaxResults(3);
        query.setFirstResult(2);//Start from
        List<Employe> employe = query.list();
        
        Query query = session.createQuery("SELECT email From Employe");
        List<String> employe = query.list();
        
        Query query = session.createQuery("From Employe where id=:idd");
        query.setParameter("idd", 4);
        query.setParameter(0, value);//In case we have use ? instead of :id in parameter
        List<Employe> employe = query.list(); 
      
        session.getTransaction().commit();
        session.close();
        System.out.println(""+employe.size());`

[Check Main Class](https://github.com/salaheddinechehbi/Java-Hibernate-Tutoriel/blob/master/src/hibernategeneral/HibernateGeneral.java)