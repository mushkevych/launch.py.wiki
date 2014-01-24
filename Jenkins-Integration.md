Instructions:

- Assumptions:  
a. sudo apt-get install python-dev python-setuptools  
b. log folder for the log files exist (for instance /mnt/log/synergy-data)  

- Install XUnit plugin  
https://wiki.jenkins-ci.org/display/JENKINS/xUnit+Plugin  

- In Execute shell place following into the Command area:  
    
    python launch.py -i  
    python launch.py x -o ./xunit_results  

- Add post-build action **Publish xUnit test result report**  

- In **Publish xUnit test result report** select "JUnit" and enter following string into the **JUnit Pattern":

    **/xunit_results/*.xml
    