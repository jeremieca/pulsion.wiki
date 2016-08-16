# Helpers

[Generic helpers](#generic-helpers)  
[Stream helpers](#stream-helpers)

## Generic helpers

Pulsion help you to develop your bash script faster. It provides a list of functions to make generic actions in your command process. This functions, available by default in Pulsion, are called helpers.

  - print : Echo or not depending on the verbose level (1=very high importance only, 5= very low importance)

```shell
print 3 "Echo only if level of verbose is <= 3"
p 3 "p is an alias of print. It works the same way"
```

```shell
pulsion hello -v 3 # Verbose level
```

  - has_param : Return true (0) if the param is present

```shell
if has_param --name "$@"; then
	...
```

  - get_param_value : Return the value of a parameter

```shell
myname="$(get_param_value --name "$@")"
```

  - is_command_exist : Return true (0) if the shell command exists

```shell
if is_command_exist echo; then
	echo "Echo is a valid shell command"
fi
```

  - is_function_exist : Return true (0) if the function exists

```shell
if is_function_exist echo; then
	...
```

  - is_root : Return true (0) if the user have root access

```shell
if is_root; then
	...
```

  - require_root : Exit if the user don't have root access

```shell
require_root
```

  - get_platform : Return current platform #{osx, linux} (windows not detected for the moment)

```shell
if [[ $(get_platform) != "osx" ]]; then
	...
```

  - get_index_in_array : Search a value in an array and return the index where value is found

```shell
index="$(get_index_in_array "$value" "${array[@]}")"
# Return -1 if nothing is found
```

## Stream helpers

#### Contributions to helpers

If you think that an helper can be added, create an issue and talk us about it or push a pull request.
