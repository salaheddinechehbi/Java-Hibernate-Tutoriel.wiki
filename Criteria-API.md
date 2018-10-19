Criteria API is another methode to fetch data from database without writing sql query

`//HibernateUtil.getSessionFactory().openSession();

        Session session = HibernateUtil.getSessionFactory().openSession();
        session.beginTransaction();
        
        //How To Use Criteria API For Fetching Data From Hibernate Class And Mysql

        Criteria criteria = session.createCriteria(Employe.class); 
    
        //here we work with && condition
        criteria.add(Restrictions.eq("nom","kami"));//eq is ==, gt is >, lt is <.
        criteria.add(Restrictions.eq("nom","salah")).add(Restrictions.gt("age",20));
        criteria.add(Restrictions.like("nom","%salah")).add(Restrictions.between("age",20,30));//like(%sal%) contain sal in field
        
        //here we work with || condition

        criteria.add(Restrictions.or(Restrictions.eq("nom","salah"), Restrictions.gt("age",20)));
        
        //in case we want towork with Projections

        criteria.setProjection(Projections.property("nom"));//this return us only username 
        criteria.setProjection(Projections.count("id"));//return us the count, we can use .max .min ...
        criteria.addOrder(Order.desc("id"));//if we want to order our list
        
        //Query By Example with Criteria

        Employe e = new Employe();//first we create an object that we make it like examlpe
        e.setNom("salah");//then we give the properties the value that we locking for it in our list
        e.setPrenom("said");//we can add as manu as we want and usually we use query by example in case we have to make test with a lot of properties
        Example example = Example.create(e);//then we create example 
        Example example1 = Example.create(e).excludeProperty("date");//here we can exclude the prperties that we dont want to add it to the test
        e.setTel("0524%");//here if we want to find tel that start with 0524 and we have to enable like in Example
        Example example2 = Example.create(e).enableLike();//enabling Like methode
        Criteria criteria2 = session.createCriteria(Employe.class).add(example2);
              
        List<Employe> employes = criteria.list();
        session.getTransaction().commit();
        session.close();
        for(Employe p : employes){System.out.println("    "+p.getPrenom());}`

Query By Example is one of the best methode in case we have to fetch data from database with making a test to more than 3 properies

[Check Main Class ](https://github.com/salaheddinechehbi/Java-Hibernate-Tutoriel/blob/master/src/hibernategeneral/HibernateGeneral.java)