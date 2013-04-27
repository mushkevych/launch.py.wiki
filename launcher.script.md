For script:

Step 1: Drop your script to workers/ folder. Make sure its main(*args) function will start your application  

Step 2: Register your application in system.process_context.ProcessContext:

    'your_script_app_name': _create_context_entry(  
        process_name='your_script_app_name',    # name of the application
        classname='workers.YOUR_SCRIPT.main',   # full module name + 'main' function name
        token='your_token',                     # this is used for logging  
        time_qualifier=QUALIFIER_REAL_TIME,     # just use this for now  
        exchange=EXCHANGE_UTILS),               # just use this for now  

Step 3. Start your application as specified in README **usage** section