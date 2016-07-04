# Create your own command

You can create your own command in pulsion/config_pulsion file and run it with pulsion.

### Overview

A Pulsion command looks like that :

```shell
function command_hello {

	function help {

		echo -e "Example of pulsion command"

	}

	function process {

		if has_param --name "$@"; then
			myname="$(get_param_value --name "$@")"
			verbose 1 "Hello $myname !"
		else
			verbose 1 "Hello world !"
		fi

	}

}
```

As you can see, Pulsion command is a function. The name of this function start with ```command_```.
A command contain two functions : ```help``` and ```process```.
For example, the command ```command_hello``` can be use with ```pulsion hello``` command in terminal.

### Help function

The help function is used when you call a pulsion command with -h parameter.
For example ```pulsion hello -h```

You can describe inside the help function the doc of your command.

### Process function

Here you can write your bash script. Using helpers you can develop you bash script faster than ever.

### Import other pulsion project

You can import pulsion projects in another.

Imagine you have a pulsion project for backend, frontend and deployment. But you need a unique place to manage all your project. So, you can just create a new pulsion project and import the three others.

[Know more about Import](https://github.com/jeremieca/pulsion/wiki/Projects-hierarchy)

### Helpers

Helpers are functions that help you to develop your bash scripts faster.

[All helpers](https://github.com/jeremieca/pulsion/wiki/Helpers)