# Welcome to WhereToGo!
How to set up environment you could ask? 

1. Install any MySQL Server (Recommended to install with MySQL Workbench to easy maintain your Database)
https://dev.mysql.com/downloads/workbench/ 
While configuration set for the default login **root** password **root**
Create Database with name "**wheretogo**"
2. Pull the webapp from repository (**master**branch). I will add you as collaborator.
Go to com\luxoft\wheretogo\configuration\HibernateConfiguration.java
and uncomment commented lines in method **hibernateProperties()**  
  `  properties.put("hibernate.hbm2ddl.auto", environment.getRequiredProperty("hibernate.hbm2ddl.auto"));`
    `properties.put("hibernate.hbm2ddl.import_files", environment.getRequiredProperty("hibernate.hbm2ddl.import_files"));`
    `properties.put("hibernate.hbm2ddl.import_files_sql_extractor",     environment.getRequiredProperty("hibernate.hbm2ddl.import_files_sql_extractor"));`
It will create tables in your database by hibernate beans.
3. Run **mvn install**
4. Deploy war. As a webserver you could use any you want. Currently **Tomcat 7** is used.
 