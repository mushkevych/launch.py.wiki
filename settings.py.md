launch.py is using Django-like settings.py tool. It works like this:

* Define basic set of settings in settings.py file. For instance, let's define PID (process id) directory:  

**settings.py**  


    settings = dict(
    ...
        pid_directory='/mnt/log/synergy-data/',
    ...
    )

* Set/override environment specific variable in setting_%ENV%.py file, where %ENV% stands for environment. For instance, let's assume that in QA Environment our pid directory shall point to /var/log:  

**settings_qa.py**  


    settings = dict(
    ...
        pid_directory='/var/log/synergy-data/',
    ...
    )

* Define the environment on deployment time. For instance by calling command `sed 's/%ENVIRONMENT%/qa/g' settings.py > settings.py` in your Jenkins script:
