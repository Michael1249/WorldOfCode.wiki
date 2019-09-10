# Discription
The goal of remote terminal is define universal user interface for all project
and provide controll for remote logic, using simple "command line syntax".
# Features
## Services
### General
1. Service consists of set of commands.
1. Service can be added to a terminal when starting the application or dynamicly.
1. Service can be removed.
1. Service can be connected to a terminal, placed on other computer .
1. Commands, ownered by service must be removed with it.

### Global Service
1. Terminal have only one global service localy during runtime.
1. Global service can not be removed.
1. Global service can be expanded by custom commands.
1. Global service provide next standard commands:
   * help
   * sync
   * exit
1. Standard commands can not be removed.
## Commands
1. command can be added or removed from service dynamicly during service life
1. command can be called by user using command syntax
## Command Syntax
1. for call command used next template: [service name] [command name] [argument1] [argument2] ... .
1. Service/Command name:
   * is a single word without spaces
   * consists of characters : 'a-z' and '_'
   * in lowercase 
   * with a maximum length of 12 characters
1. Commad can have n-th amount of arguments
1. todo
   

