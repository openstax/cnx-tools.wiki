This guide will explain the makeup and intentions behind the content copy tool and will serve as the development documentation for future development and maintenance. This assumes that you have read the README, if you have not, you may be confused.

The content copy tool is written in python and meant to be run on Mac OS. Let's take a look inside:

#### What's in the Box
The tool is made up of a set of scripts:

* [content-copy.py](cct-content-copy.py)
* [setup.sh](cct-setup.sh)
* example-settings.json
* example-input.tsv
* \_\_init\_\_.py
* lib/
    * [bookmap.py](cct-bookmap.py)
    * [command_line_interface.py](cct-command_line_interface.py)
    * [http_util.py](cct-http_util.py)
    * [makemultipart.py](cct-makemultipart.py)
    * [operation_objects.py](cct-operation_objects.py)
    * [role_updates.py](cct-role_updates.py)
    * [util.py](cct-util.py)
    * \_\_init\_\_.py
