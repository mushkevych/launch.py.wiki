launch.py comes equipped with PyLint - a Python code analysis tool. Its configuration is defined in two places: **pylint.rc** file specifies analyser configuration, while **settings.py** defines modules that PyLint will review during its run. Modules are listed under section **testable_modules**, and developer should list his/her module in this section to make them visible to PyLint :

    testable_modules = [
        'system',
        'workers',
        ]

PyLint is called by `launch.py -z` command.  
You can specify an output file with *--outfile* parameter:

    launch.py -z --outfile result.xml 

