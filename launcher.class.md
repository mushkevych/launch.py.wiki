Use-Case A: Daemonizing class instance:  

To enable starting and running your application from withing the launch.py follow these simple rules:  
Step 1: Drop your class to workers/ folder. Make sure it is:  

a. If this is a class, it should either:  
* be derived from **workers.abstract_worker.AbstractWorker** or **system.synergy_process.SynergyProcess**  
* or override **__init__(self, process_name)** method  
b. starter method should have signature **name_of_the_starter_method(self, \*args)**  

Step 2: Register your application in system.process_context.ProcessContext:  

    'your_worker_name': _create_context_entry(  
        process_name='your_worker_name',        # name of the application
        classname='workers.your_worker_module.your_worker_class_name.name_of_the_starter_method',   # fully specified class name
        token='your_token',                     # this is used for logging  
        time_qualifier=QUALIFIER_REAL_TIME,     # just use this for now  
        exchange=EXCHANGE_UTILS),               # just use this for now  

Step 3. Start your application as specified in README **usage** section