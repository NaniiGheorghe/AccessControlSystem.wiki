
In order to install/update database next steps needs to be performed:
1. Create a database with name 'acs_db'.
2. Create a new role 'user_ac'.
3. Create new schema 'acs'.
4. Apply [migrations](https://github.com/NaniiGheorghe/AccessControlSystem/tree/master/project/src/main/resources/liquibase):
* Use the next command to apply migrations:  
 liquibase   
    --driver=org.postgresql.Driver  
    --classpath="path to postgresql jar"\postgresql-9.4.1212.jre7.jar  
    --changeLogFile="path to db changelog master file"\db.changelog-master.xml  
    --url="jdbc:postgresql://localhost:5432/acs_db"   
    --username=user_acs   
    --password=aozhnl   
    --defaultSchemaName=acs   
update  
5. Check table databasechangelog if there are unexecuted migrations.
 

