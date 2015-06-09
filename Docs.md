* nio new project_name      create a new project directory
  * positional arguments:
    * project_name          directory name of new project
  * optional arguments:
    * -h, --help            show this help message and exit
    * --https               use https instead of ssh to get project template from GitHub
* nio add [repos [repos ...]]
  * add a new block type to your project
  * positional arguments:
    * repos                 nio-blocks repository name (ex. 'util')
  * optional arguments:
    * -h, --help            show this help message and exit
    * -f INIT, --init INIT  UNDOCUMENTED
    * -u, --update          UNDOCUMENTED
    * --https               use https instead of ssh to get project template from GitHub
* nio update [repos [repos ...]]
  * update a nio block in your project
  * positional arguments:
    * repos                 nio-blocks repository name (ex. 'util')
  * optional arguments:
    * -h, --help            show this help message and exit
* nio server [-e EXEC] [-bg]
  * start n.io
  * optional arguments:
    * -h, --help            show this help message and exit
    * -e EXEC, --exec EXEC  n.io executable (defaults to 'run_nio')
    * -bg, --background     run nio server in the background