`launch.py` is using Django-like `settings.py` tool. It works like this:

* Define basic set of settings in `settings.py` file. For instance, let's define PID (process id) directory:  

**settings.py**  


    settings = dict(
    ...
        pid_directory='/mnt/log/synergy-data/',
    ...
    )

* Set/override environment specific variable in `setting_%ENVIRONMENT%.py` file, where `%ENVIRONMENT%` stands for environment such as **`dev`** or **`qa`** etc. For instance, let's assume that in QA Environment our pid directory should point to /var/log:  

**settings_qa.py**  


    settings = dict(
    ...
        pid_directory='/var/log/synergy-data/',
    ...
    )

* Define the environment during deployment. For instance by calling following command in your Jenkins script:

    `sed 's/%ENVIRONMENT%/qa/g' settings.py > settings.py`
