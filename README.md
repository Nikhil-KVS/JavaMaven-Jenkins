# JavaMaven-Jenkins

#Prerequisites
Install Java JDK (java -version)
Install Maven (mvn -version) make sure to add path in system variables & in path with/bin
Install Docker and make sure to run

#Install Jenkins
Run Jenkins via Docker
docker run -p 8080:8080 jenkins/jenkins:lts
http://localhost:8080 (access jenkins)

#javamaven project in github repo
pom.xml file
src/main/java/helloworld.java file

#Configure Jenkins for Maven Build
jenkins dashboard → settings → tools → maven installations → add maven → enter name & version (enable automatic install) → save

#Create Jenkins Job to Build Maven
Jenkins dashboard → New Item → Enter name → Freestyle project → OK
job configuration → Build steps → Add build step → Select Invoke top-level Maven targets → enter maven version and goals (clean package) → save

#Build the Job and Check Output
click build now and check the status ([INFO] BUILD SUCCESS)
