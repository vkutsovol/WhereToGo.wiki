# Welcome to WhereToGo!
How to set up environment you could ask? 

1. Install any MySQL Server (Recommended to install with MySQL Workbench to easy maintain your Database)
https://dev.mysql.com/downloads/workbench/ 
While configuration set for the default login **root** password **root**
Create Database with name "**wheretogo**"
2. Pull the webapp from repository (**redesign **branch). I will add you as collaborator. Or you could just download zip
https://github.com/JoeyZy/WhereToGo/archive/redesign.zip   
Go to com\luxoft\wheretogo\configuration\HibernateConfiguration.java
and uncomment two commented lines in method **hibernateProperties()**  
`//properties.put("h1. ibernate.hbm2ddl.auto", environment.getRequiredProperty("hibernate.hbm2ddl.auto"));
//properties.put("hibernate.hbm2ddl.import_files", environment.getRequiredProperty("hibernate.hbm2ddl.import_files"));`  
It will map hibernate beans to ddl - it will create tables in your database.
3. Run **mvn install**
4. Deploy war. As a webserver you could use any you want. Currently **Tomcat 7** is used 
 