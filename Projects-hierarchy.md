# Projects hierarchy

You can import pulsion projects in another.

Imagine you have a pulsion project for backend, frontend and deployment. But you need a unique place to manage all your project. So, you can just create a new pulsion project and import the three others.

Note that a pulsion project can import a pulsion project that import a pulsion project that import a pulsion project...

To import a project you must do :

```shell
import back "./back-server"
import front "./front"
import nameOfYouChoice "./path-to-pulsion-project"
```

Then, from you main pulsion project, you can access to all commands and run it :

```shell
Commands available ( Config : pulsion/config_pulsion )
    - auto-update
    - hello
    - list

    - back::auto-update
    - back::hello
    - back::list
    - back::deployment::auto-update
    - back::deployment::hello
    - back::deployment::list

    - front::auto-update
    - front::hello
    - front::list
```

```shell
# Run in deployment pulsion project the hello command
pulsion back::deployment::hello
```