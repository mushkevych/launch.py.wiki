#### This page illustrates how to setup `launch.py` project under Jenkins and configure both Pylint analyzer and xUnit test result reader

### Jenkins environment assumptions:  
a. `sudo apt-get install python-dev python-setuptools`  
b. log folder for the log files exist (for instance: `mkdir -p /mnt/log/launchpy`)  

### xUnit Integration

- Install XUnit plugin into Jenkins:  
https://wiki.jenkins-ci.org/display/JENKINS/xUnit+Plugin  

- Place following commands in **Execute shell** -> **Command area**:  
    
    python launch.py install  
    python launch.py test -x -o ./xunit_results  

- **Add post-build action** -> **Publish xUnit test result report**  

- In **Publish xUnit test result report** select "JUnit" and enter following string into the **JUnit Pattern":

    **/xunit_results/*.xml  


### Pylint integration 

- Install Violations plugin into Jenkins:  
https://wiki.jenkins-ci.org/display/JENKINS/Violations  

- In **Execute shell** area _add_ following command:  
    
    python launch.py test -p -o ./violations.log

- **Add post-build action** -> **Report Violations**  
a. put `**/violations.log` against **pylint**  
b. put `**/` against **Source Path Pattern**  
