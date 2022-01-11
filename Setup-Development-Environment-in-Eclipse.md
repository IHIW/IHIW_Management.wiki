## Setup your development environment using Eclipse

It's possible and desirable to run the application in eclipse, since IntelliJ has limited support for Spring in the Community Edition. This worked with Eclipse 4.14.0 and Ubuntu 18.04. Steps 1-9 are necessary, Steps 10-13 will be important for some tasks. These instructions are a bit complicated, ask ben.matern@gmail.com if you would like any help, or to suggest improvements to this guide.

Note: It would be good to update all the packages (Jhipster,JDK,Node etc). at some point, be


In addition to the instructions on Readme.md:

### 1) Install JDK 8. 

We have seen that JDK version 13+ may cause issues, apparently JDK 8-12 are OK. 

```
    sudo apt-get install openjdk-8-jre-headless
```

### 2) [Install Eclipse](https://www.eclipse.org/downloads/) (Newest version, i used 4.14.0)

### 3) [Install Spring Tools Suite](https://www.eclipse.org/community/eclipse_newsletter/2018/february/springboot.php) inside of Eclipse. Newest version, I used version 4.5.1

### 4) Clone Repository Locally, and import it into eclipse. I followed [A JHipster tutorial](https://www.jhipster.tech/configuring-ide-eclipse/) to import the project as a Maven project. I skipped the "Exclude ‘app’ from src/main/webapp" step, it didnt seem necessary. 

### 5) [Install MySQL Server](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-18-04) This should end up that you have a root user which is able to create a new users and databases.

```
    sudo apt-get update
    sudo apt-get install mysql-server
```

Note: It is also possible to use a local MariaDB database. It is still necessary to use ihiwManagement database name

### 6) Login as Root, Create a database, and a MySQL user with permissions to access the database. Make up your own password and/or username.
```
    mysql -u root -p

    CREATE DATABASE ihiwManagement;
    CREATE USER 'workshop'@'localhost' IDENTIFIED BY 'somepassword';
    GRANT ALL PRIVILEGES ON ihiwManagement.* TO 'workshop'@'localhost';
    FLUSH PRIVILEGES;
```
### 7) Create Local yml Config for database access. This is a local configuration file. I saved it locally in my user directory (/home/bmatern/BenLocalSpringConfig/ben-application.yml) and the text looks like this:
```
    spring:
        datasource:
            username: workshop
            password: somepassword
```

### 8) Configure the Spring App to use local config to access database. 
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

### 9) Apply and Run. Look for errors in the output, possibly "access denied" for Mysql / JDBC. You should find the app is running at http://localhost:8080/

## Optional Additional Steps

### 10) Load some sample data into your database

If you like, [here is a database dump](https://github.com/IHIW/IHIW_Management/blob/sampledata/sql/IHIW_Sample_datadump.sql) which creates a single project and a few users configured. Run this script on your mysql server.

Here are a few users you can login as (password = username):

```
admin
dannydirector
pennyprojectleader
larrylabmember
```

### 11) Setup access to AWS S3 storage for file uploads.

You need to generate a key pair, and use aws commandline to apply it to the system you're developing on. This allows your computer to access the S3 storage without constantly using usernames and passwords. -More info here=(https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html)

Configure the website to see the correct S3 bucket. In your spring configuration file add this:
```
aws:
  s3:
    region: eu-central-1
    timeout: 30000
    bucket: bucket-name
```

### 12) Configure your email server to send registration emails. 

[General instructions can be found here.](https://www.jhipster.tech/tips/011_tip_configuring_email_in_jhipster.html)  I recommend creating a fresh gmail account, and to add this mail configuration in your local spring configuration file, instead of application-dev.yml.

Furthermore, emails for activating new labs are sent to a specific address (usually the workshop coordinators). You can configure the send-to address by adding this line to your config (note, this is outside of the "spring:" branch in your config, mail: is the root.
```
spring:
  datasource:
    username: workshopdbuser
    password: password
  profiles:
    active: dev
  mail:
    host: smtp.gmail.com
    port: 587
    username: SenderEmailAccount@gmail.com
    password: senderpassword
    protocol: smtp
    tls: true
    properties.mail.smtp:
      auth: true
      starttls.enable: true
      ssl.trust: smtp.gmail.com
mail:
  activation-email: adminemailaddress@gmail.com
```

### 13) Use "npm start" to automatically watch for file changes. Node package manager can be run in a terminal window to watch your files and rebuild when they change. This is necessary to see changes to webpages in real time, without rebuilding the whole site.

Potential Problem using Ubuntu:
When running npm start, look for fatal errors related to "ENOSPC: System limit for number of file watchers reached" This indicates that your system does not have enough file watchers available. It can be fixed [as described here.](https://github.com/guard/listen/wiki/Increasing-the-amount-of-inotify-watchers#the-technical-details)
