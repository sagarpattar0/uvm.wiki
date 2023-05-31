# resource vs config db  
  
  
link to article:[https://verificationacademy.com/forums/uvm/what-difference-between-uvmconfigdb-and-uvmresourcedb](https://verificationacademy.com/forums/uvm/what-difference-between-uvmconfigdb-and-uvmresourcedb)  
  
I would like to know What is the difference between uvm_config_db and uvm_resource_db ?
Please let me know the difference between the the two config_db's, when it can be used and how it is used with an example?
I went through so many articles but it is vague and unclear.can some one point me with the expamples and usage ?  
  
Don't worry about the differences, and just use uvm_config_db.
uvm_config_db is a convenience layer built on top of uvm_resource_db, but that convenience is very important. In particular, uvm_resource_db uses a "last write wins" approach. The uvm_config_db, on the other hand, looks at where things are in the hierarchy up through end_of_elaboration, so "parent wins." Once you start start_of_simulation, the config_db becomes "last write wins."    
  
The build-time behavior of uvm_config_db is explained in the [Advanced UVM](https://verificationacademy.com/sessions/understanding-factory-and-configuration) video course. If a test and an env both set a config_db value during build-time, the test's value will be used because it is higher in the component hierarchy. This is what you would expect.
However, using the uvm_resource_db, since build_phase() is called top-down, the env's build_phase is called after the test's, so the env value would overwrite the test value.
Once start_of_simulation_phase is reached, a write using either the config_db or the resource_db will overwrite whatever is currently in the database for that specific parameter. This is what we mean by "last write wins."
  
   
  
This is really helpful to my understading.And i can see the main difference betwee uvm_config_db and uvm_resource_db is "When you want to share object and access it from different location without using the hierarchy you can use uvm_resource_db." Can you comment on this?

uvm_config_db :: set function parameter

static function void set( uvm_component cntxt,
string inst_name,
string field_name,
T value )

uvm_resource_db :: set function parameter

static function void set( input string scope,
input string name,
T val,
input uvm_object accessor = null )

There is no instance name in resource_db.
  
  
Using the resource_db requires that the scope (arbitrary string) for the set and get match. For trivial environments this isn't difficult. However, for complex environments, including IP from different sources, it's more difficult to manage. That, along with some other non-intuitive behaviors of the resource_db is why you should always just use the config_db.
I have never written a testbench that required using the resource_db and I suggest you do the same.
Good luck,