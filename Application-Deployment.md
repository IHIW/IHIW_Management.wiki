## Build application using Maven
  - DEV (local only):  https://www.jhipster.tech/development/
  - STAGING/PROD (aws instances): https://www.jhipster.tech/production/
  - ./mvnw -Pprod clean package [verify]

## Put build artifact on aws s3
* setup aws cli locally (first time only)
  - install aws cli (https://aws.amazon.com/cli/?nc1=h_ls)
* run aws configure (user api keyand password must be known)
* copy file to aws s3 bucket
  - aws s3 cp ihiw-management-1.0.2.jar s3://ihiw.management.build.artifacts/


## Run application on aws instance
* access bastion instance via ssh
  - ssh -i [keyFile] ec2-user@aws.ihiws.org
* access ihiw app server instance [STAGING 10.0.1.60; PROD 10.0.2.73]
  - ssh -A ec2-user@[server-IP]
* fetch build artifact from S3
  - sudo -s
  - cd /usr/local/ihiw
  - aws s3 cp s3://ihiw.management.build.artifacts/ihiw-management-1.0.2.jar .
* start/stop ihiw app
  - run stop.sh
  - adjust softlink to new build artifact (ln -sf ihiw-management-1.0.2.jar ihiw-management-app)
  - run start.sh
  - [java -jar ihiw-management-app --spring.config.location=classpath:/config/application.yml,file:/home/ec2-user/application-prod.yml --spring.profiles.active=prod &