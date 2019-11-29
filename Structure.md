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

# Template