`module_config = {'module_name': name, 'hot_key', hot_key, 'enabled' : true, more_params}`



**install module**

route - "/install_module"

method - POST

input - {'module_name': name}


**edit module**

route - "/edit_module"

method - POST

input - module_config

**set module state**

route - "/set_module_state"

method - POST

input - {'module_name': name, 'enabled': true}


**get config**

route - "/get_config"

method - POST

input - {'module_name': name}
