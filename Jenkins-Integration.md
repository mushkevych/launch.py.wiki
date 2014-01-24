### This page illustrates how to setup Python project under Jenkins and configure both Pylint analyzer and xUnit test result reader

## Jenkins environment assumptions:  
a. sudo apt-get install python-dev python-setuptools  
b. log folder for the log files exist (for instance /mnt/log/synergy-data)  

## xUnit Integration

- Install XUnit plugin into Jenkins:  
https://wiki.jenkins-ci.org/display/JENKINS/xUnit+Plugin  

- In **Execute shell** area following commands into the Command area:  
    
    python launch.py -i  
    python launch.py -x -o ./xunit_results  

- **Add post-build action** -> **Publish xUnit test result report**  

- In **Publish xUnit test result report** select "JUnit" and enter following string into the **JUnit Pattern":

    **/xunit_results/*.xml  


## Pylint integration 

- Install Violations plugin into Jenkins:  
https://wiki.jenkins-ci.org/display/JENKINS/Violations  

- In **Execute shell** area add following command:  
    
    python launch.py -z -o ./violations.log

- **Add post-build action** -> **Report Violations**  
a. put \*\*/violations.log against **pylint**  
b. put \*\*/\*.py against **Source Path Pattern**  
