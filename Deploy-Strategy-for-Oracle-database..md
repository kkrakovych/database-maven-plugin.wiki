# Deploy Strategy for Oracle database.
Deploy script performs next steps to deploy an Oracle database by specified configuration:
1. Start up.
  1.1. Mandatory attributes.
  1.2. Set up `SQL*Plus` options.
  1.3. Check connections.
2. Start spooling into log file.
3. Show deploy information.
4. Deploy database source code and scripts.
  4.1. Connect to schema.
  4.2. Set up `SQL*Plus` options.
  4.3. Check deploy tables.
  4.4. Start deploying.
  4.5. Deploy all scripts defined with `BEFORE` condition.
  4.6. Drop all source code.
  4.7. Deploy all source code.
  4.8. Compile schema.
  4.9. Check schema objects.
  4.10. Deploy all scripts defined with `AFTER` condition.
  4.11. Finish deploying.
5. Finish spooling into log file.
6. Exit.

Please note! The deploy script uses fail-fast design. In case of any error deploy execution will be terminated rapidly.

## 1. Start Up.
There two available options for deploy execution begin:
* Auto execution with `install_auto.sql` script. The script expects mandatory attributes as script parameters.
* Manual execution with `install_manual.sql` script. The script will request mandatory attributes in interactive mode.

Both options lead to execution of the same steps in the same order.
Discrepancy affects mandatory attributes input style only.

#### 1.1. Mandatory Attributes.
* Database TNS name.
* Database schema name.
* Database schema password.

If configuration has more than one schema defined for deploy, the script will request schema name and password for each.

###### Auto Execution Example.
```bash
Unix
> sqlplus /nolog \
  @install_auto.sql [database-tns-name] \
  [schema-1-name] [schema-1-password] \
  [schema-2-name] [schema-1-password] \
  ...
  [schema-N-name] [schema-N-password]
```

###### Manual Execution Example.
```bash
Unix
> sqlplus /nolog @install_manual.sql
```

After the command execution the script requests mandatory attributes in specified order:
* Database TNS name;
* Database schema name #1. Any valid Oracle schema name can be entered as schema name. By default, if schema name left empty original schema name from configuration will be used;
* Database schema password #1. By default, if schema password left empty the password will be set as equal to schema name;
* Repeat previous two steps for every database schema specified in configuration.

Please note! Once all mandatory attributes are received the script will start deploying without any additional prompt.

#### 1.2. Set Up `SQL*Plus` Options.
The script sets up `SQL*Plus` options by executing `sqlplus_setup.sql` script in service directory.

#### 1.3. Check Connections.
The script checks it can successfully establish connection to every schema from configuration before proceeding with actual database deploy.

## 2. Start Spooling into Log File.
The script starts spooling into log file with the following name `install_[auto/manual]_[database-name]_[build-version]_[deploy-timestamp].log`.
Where:
* [auto/manual] represents deploy script type.
* [database-name] represents database name from configuration.
* [build-version] represents build version from configuration.
* [deploy-timestamp] represents target database timestamp when the deploy script started the execution.

Thus, multiply executions of the script generate new log file each time and keep previous logs untouchable.

## 3. Show Deploy Information.
The scripts outputs information about upcoming deploying:
* Database name.
* Build version.
* Build timestamp.
* Database TNS name.
* List of database schemes with specified actual names ([schema-name] -> [actual-schema-name]).

## 4. Deploy Database Source Code and Scripts.
The script performs all deploy actions schema by schema in order specified in configuration.

#### 4.1. Connect to Schema
The script connects to schema.

#### 4.2. Set up `SQL*Plus` options.
The script sets up `SQL*Plus` options by executing `sqlplus_setup.sql` script in service directory.

#### 4.3. Check deploy tables.
The script checks mandatory deploy tables:
* Table `deploy$version` contains summary information about all deploy executions.
* Table `deploy$scripts` contains information about deployed scripts.

#### 4.4. Start deploy.
The script updates information about previous latest deploy by setting `is_current` attribute as `N`.
Than the script inserts information about current deploy in `deploy$version` table.

#### 4.5. Deploy all scripts defined with `BEFORE` condition.
The script deploys all scripts defined with `BEFORE` condition in order specified in configuration.
The `BEFORE` condition means before source code drop.

Scripts with `REUSABLE` type run each deploy without limitation, meantime scripts with `ONE_TIME` type run only once in corresponding schema for certain database.

#### 4.6. Drop all source code.
The script drops all schema's object with next types: `FUNCTION`, `PACKAGE`, `PACKAGE BODY`, `PROCEDURE`, `TRIGGER`, `TYPE`, `TYPE BODY`, `VIEW`.

#### 4.7. Deploy all source code.
The script deploys all schema's objects defined in configuration.

#### 4.8. Compile schema.
The script compiles all invalid objects in affected schema with `dbms_utility.compile_schema` procedure.

#### 4.9. Check schema objects.
The script checks schema objects for invalid objects.
The check is successful if no invalid objects in affected schema.
The check fails if at least one invalid object exists in affected schema.

#### 4.10. Deploy all scripts defined with `AFTER` condition.
The script deploys all scripts defined with `AFTER` condition in order specified in configuration.
The `AFTER` condition means after source code deploy and compilation. 

Scripts with `REUSABLE` type run each deploy without limitation, meantime scripts with `ONE_TIME` type run only once in corresponding schema for certain database.

#### 4.11. Finish deploy.
The script updates information about current deploy in `deploy$version` table.
Sets current timestamp to `deploy_finish_timestamp` attribute and marks `deploy_status` attribute as `COMPLETED`.

## 5. Finish Spooling into Log File.
The script estimates total runtime, shows the information and stops spooling into log file.

## 6. Exit
The script exists `SQL*Plus`.