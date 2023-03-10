Welcome to the Model-Scripted-pipeline wiki!

pre-requisites:

1. Create an AWS linux server 64bit x86 processor -> having 4GB RAM memory or above 4GB -> sec grp : ALL TCP / port range : 0 - 65535/ source : 0.0.0.0/0  -> Key pair -> Login into the server via putty using .pem to .ppk sec key using puttygen
  ignore t2 micro (1gb) select t2 medium (4gb) or t2 large (8gb)
( cuz we going to install all devops necessary tools on the single server , it needs required memory to run the applications)

2. login as : ec2-user 
ec2-user > sudo su -

default package of linux and ubuntu?
yum ---- linux
apt-get / apt ---- ubuntu

3. Intsall git:
> yum install git -y

4. Install Jenkins:
damo cmd
> amazon-linux-extras install epel -y
> yum update -y
> wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins.io/redhat-stable/jenkins.repo
> rpm --import http://pkg.jenkins.io/redhat-stable/jenkins.io.key
> sudo amazon-linux-extras install java-openjdk11
                         ---> java version will be installed based on developer request, to which java version will support the developed application
> yum install jenkins -y
> systemctl start jenkins
> systemctl status jenkins
> ps -ef | grep jenkins

4.1 
Jenkins admin console:
Server public ip add:8080 <enter>
copy /var/lib/jenkins/secrets/initialAdminPassword

jenkins server:
> cat /var/lib/jenkins/secrets/initialAdminPassword
copy the password

Jenkins admin console:
paste the password
continue 
install suggested plugins

5. Install Docker:
> yum install docker -y
> service docker start
> service docker status

6. Install Maven:

> cd /opt
opt > wget http://mirrors.estointernet.in/apache/maven/maven-3/3.8.5/binaries/apache-maven-3.8.5-bin.tar.gz
opt > ls -lartha
opt > tar -xvzf apache-maven-3.8.5-bin.tar.gz
opt > 

4.2 Jenkins Admin Console:

username : admin
password : admin123
full name : M8
email add : xyz@abc
save and continue
start using jenkins

New item -> myproject : pipeline : ok -> scripted pipeline

node{
   stage('SCM Checkout'){
     git 'https://github.com/damodaranj/my-app.git'
   }

-> Build Now in Jenkins

o/p: 
> cd /var/lib/jenkins/workspace/      here <our project_name>
> ls -lartha
> cd myproject
> ls -lartha
> git project avail

6.1 Install maven integration plugin

Dashboard -> manage jenkins -> manage plugins -> available - search : maven -> Maven Integration : Install without restart

manage jenkins -> global tool configuration -> search for maven : Maven installations - Add Maven 
Name : maven3 
uncheck install automatically
MAVEN_HOME : /opt/apache-maven-3.8.5 -> save

go to myproject -> scripted pipeline

node{
   stage('SCM Checkout'){
     git 'https://github.com/damodaranj/my-app.git'
   }
   stage('maven-buildstage'){

      def mvnHome =  tool name: 'maven3', type: 'maven'   
      sh "${mvnHome}/bin/mvn clean package"
	  sh 'mv target/myweb*.war target/newapp.war'
   }


-> Build Now in Jenkins

o/p:
> cd /var/lib/jenkins/workspace/myproject/target/
> ls -lartha
> newapp.war file will be avail now on maven



