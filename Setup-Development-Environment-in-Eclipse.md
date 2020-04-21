It's possible and desirable to run the application in eclipse, since IntelliJ has limited support for Spring in the Community Edition. This worked with Eclipse 4.14.0 and Ubuntu 18.04. In addition to the instructions on Readme.md:

1) Install JDK 8. 

```
    sudo apt-get install openjdk-8-jre-headless
```

2) [Install Eclipse](https://www.eclipse.org/downloads/) (Newest version, i used 4.14.0)

3) [Install Spring Tools Suite](https://www.eclipse.org/community/eclipse_newsletter/2018/february/springboot.php) inside of Eclipse. Newest version, I used version 4.5.1

4) Clone Repository Locally, and import it into eclipse. I followed [A JHipster tutorial](https://www.jhipster.tech/configuring-ide-eclipse/) to import the project as a Maven project. I skipped the "Exclude ‘app’ from src/main/webapp" step, it didnt seem necessary. 

5) [Install MySQL Server](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-18-04) This should end up that you have a root user which is able to create a new users and databases.

```
    sudo apt-get update
    sudo apt-get install mysql-server
```

6) Login as Root, Create a database, and a MySQL user with permissions to access the database. Make up your own password and/or username.
```
    mysql -u root -p

    CREATE DATABASE ihiwManagement;
    CREATE USER 'workshop'@'localhost' IDENTIFIED BY 'somepassword';
    GRANT ALL PRIVILEGES ON ihiwManagement.* TO 'workshop'@'localhost';
    FLUSH PRIVILEGES;
```
6) Create Local yml Config for database access. This is a local configuration file. I saved it locally in my user directory (/home/bmatern/BenLocalSpringConfig/ben-application.yml) and the text looks like this:
```
    spring:
        datasource:
            username: workshop
            password: somepassword
```

7) Configure the Spring App to use local config to access database. 
* Select the IHIW_Management in package explorer. 
* Run -> Run Configurations
* Hopefully you can find "Spring Boot App" as an option in Run Configurations. 
* Create a new configuration
* In the "Spring Boot" tab, Assign IHIW_Management as the Project.
* In the "Arguments" tab, set some program arguments to instruct the project to use your local config. Local config will override the options in the application.yml. Put this text in my program arguments:

```
    --spring.config.location=classpath:/config/application.yml,classpath:/config/application-dev.yml,file:/home/bmatern/BenLocalSpringConfig/ben-application.yml

    --spring.profiles.active=dev
```

8) Apply and Run. Look for errors in the output, possibly "access denied" for Mysql / JDBC. You should find the app is running at http://localhost:8080/

9) Load some sample data into your database (Database dump pending)

9) Setup access to AWS S3 storage for file uploads (instructions pending)

10) link to email server to send registration emails (instructions pending)
