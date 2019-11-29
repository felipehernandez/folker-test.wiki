The tool will read all files named /folker_test_.*.yaml/ and /folker_template_.*.yaml/ and load the definitions for tests and templates respectively.

# Test

A test  is defined on a yaml file as follows:
```
name: <TEST_NAME>
description: <TEST_DESCRIPTION>
parallel: True

stages:
  - name: <STAGE_NAME>
    type: <STAGE_TYPE>
    action:
      <ACTION_DEFINITION>
    log:
      <LOG_DEFINITION>
    save:
      <SAVE_DEFINITION>
    assert:
      <ASSERTION_DEFINITION>
```

We identify a test by a **name** and an (optional) **description**. 

The field **parallel** will determine if this test can be executed in parallel with other ones or if it should be run in isolation. This is mainly to avoid race condition or data corruption when running multiple tests.

Each test will have a list of **stages** that will be executed sequentially.

In order to pass information across the test, 2 **contexts** are defined. One is a global context that is shared across the whole test execution and one stage or local context that will only be available for the specific stage. This last one is used mainly to get useful values provided by the stage internals (these values will vary based on the stage executed). There is always the option to save information on the global context to be used later on This is described on the _save_ section.

## Stage
Each stage is identified my a **name** od **id** in case we are referencing one defined on a _template_.
**Type** defines the type of stage we are going to execute. Each type has its own behavior and definition specifics. These attributes are defined under the _action_ section and are described on each stage document.

#### Log
The log section lists console outputs that will be printed when the action is executed. 
```
name: example

stages:
  - name: log example
    type: VOID
    log:
      - Hello world
      - ${variable_in_either_context}
```
# Template
