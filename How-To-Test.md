## Test
Testing is important, programs cannot be trust without the testing, and we also
know the testing cannot cover 100% for all the code/functionality. So in this situation,
we need to define a proper goal for the testing, like coverage 75%, core
methods/functionality must be tested.

Basically, testing includes some major levels:
* Unit Test
* Functional Test
* Integration Test
* E2E Test
* Performance Test

Here, we will focus on the first two levels.

### Unit Test
Currently only `Cpp` Module and Service have native unit test support, for `Python`
run _Funtional-Test_ instead.

#### Cpp Module
The testing source files are under `src/modules/$ModuleName/tests`, and let's see an
example of a `Cpp` unit test:
```cpp
#include <stdlib.h>

#include <skullcpp/unittest.h>
#include "skull_protos.h"

/**
 * Basic Unit Test Rules for skull module:
 * 1. Test the transcation share data
 * 2. Test the important algorithm
 * 3. DO NOT Test the log content, since it's inconstant and FT may covered it
 * 4. DO NOT Test metrics, since FT may covered it
 * 5. DO NOT strive for 100% test coverage, set a meaningful goal, like 80%
 */

static
void test_example()
{
    // 1. create a ut env
    skullcpp::UTModule env("test", "example", "tests/test_config.yaml");

    // 2. set the global txn share data before execution
    // notes: A module needs a serialized txn data, so after we call the api
    //  'skullut_module_data_reset', the 'example' structure will be useless
    skull::workflow::example example;
    example.set_data("hello");

    // 2.1 reset the ut env's share data
    env.setTxnSharedData(example);

    // 3. execute this env, and assert the expectation results
    // 3.1 assert the module return code is 0
    bool ret = env.run();
    SKULL_CUNIT_ASSERT(ret == 0);

    // 3.2 assert the txn share data is "hello"
    const auto& new_example =
        (const skull::workflow::example&)env.getTxnSharedData();
    SKULL_CUNIT_ASSERT(new_example.data() == "hello");
    SKULL_CUNIT_ASSERT(new_example.data() == example.data());
}

int main(int argc, char** argv)
{
    SKULL_CUNIT_RUN(test_example);
    return 0;
}
```

The above testing is mainly for the `TxnSharedData` since this one is the
input/output of a module. So the flow is clear:
  1. Set the fake data in `TxnSharedData`
  1. Run module by calling `env.run()`
  1. Expect the changes of `TxnSharedData`

To run the unit test, run `skull build check` and `skull build valgrind-check`
from your terminal.

#### Cpp Service
The testing source files are under `src/services/$ServiceName/tests`, and let's see an
example of a `Cpp` unit test:

```cpp
#include <stdlib.h>
#include <string.h>

#include <skullcpp/unittest.h>
#include "skull_protos.h"

/**
 * Basic Unit Test Rules for skull service:
 * 1. Given the api request and test the response data
 * 2. Test the important algorithm
 * 3. DO NOT Test the log content, since it's inconstant and FT may covered it
 * 4. DO NOT Test metrics, since FT may covered it
 * 5. DO NOT strive for 100% test coverage, set a meaningful goal, like 80%
 */

static
void test_example()
{
    // 1. create a ut service env
    skullcpp::UTService utSvc("s1", "tests/test_config.yaml");

    // 2. construct api request message
    skull::service::s1::get_resp apiResp;
    skull::service::s1::get_req apiReq;
    apiReq.set_name("hello api");

    // 3. Run service
    utSvc.run("get", apiReq, apiResp);

    // 4. validate api response data
    SKULL_CUNIT_ASSERT(apiResp.response() == "Hi new bie");
}

int main(int argc, char** argv)
{
    SKULL_CUNIT_RUN(test_example);
    return 0;
}
```

From above, this test case is to test one service API, the flow is listed below:
  1. Set a fake API request message
  1. Run service by `utSvc.run(...)`
  1. Expect the API response is correct

To run the unit test, run `skull build check` and `skull build valgrind-check`
from your terminal.

### Functional Test
Functional Testing is the next level compared with the unit test, it ignores the
detailed method functionality and focus on the overall program level Input/Output.

All the FT source files are at `tests/cases`, by default there is an example test
case in `tests/cases/example`, the file `skull_ft_case.yml` is the entry, there
are few **Tags** be used for the testing. OK, let's see an example:

```console
##
# This is an example FT case, feel free to modify/copy/add a new case based on it
#
# * Basic Tags
#  'description' - Write description for this case
#  'pre-run'     - Execute commands before 'run' tag. Generally for building project
#  'run'         - Run test case. Generally for start the program
#  'verify'      - Verify the results are all as our expected
#  'post-verify' - Execute commands after 'verify'. Generally cleanup the environment
#
# * Basic Macros (Use these macros instead of write the absolute path)
#  {COMMON} - This stands for the '$project/tests/common' folder
#  {RUN}    - This stands for the '$project/tests/run/$caseName/' folder
#  {CASE}   - This stands for the '$project/tests/cases/$caseName' folder
#
# * Start Location
#  When users run `skull build ft-check`, it will invoke the tests/Makefile to
#   execute the FT cases, and for each case, the framework will goto the
#   '$project/tests/run/$caseName' folder first, then run the case
#
# * Existing Scripts
#  skullft_mock_ep  - This script can help user to setup a mock end point easily
#                     Run `skullft_mock_ep -h` for the help
#

description: An example test case, deploy the current project, then verify there is no errors during the testing

pre-run:
    - echo "pre-run"
    - skull build && skull build check && skull build valgrind-check
    - skull deploy ./project

run:
    - echo "run"
    - cd project && skull start ./ -D
    - sleep 1

verify:
    - echo "verify"
    - echo "hello skull" | nc 127.0.0.1 7758 -i 1 | grep "hello skull"
    - cat ${RUN}/project/log/skull.log | grep "skull engine is ready"
    - 'cat ${RUN}/project/log/skull.log | grep "receive data: hello skull"'
    - 'cat ${RUN}/project/log/skull.log | grep "module_pack(test): data sz:12"'
    - 'cat ${RUN}/project/log/skull.log | grep "config test_item: 123"'
    - 'cat ${RUN}/project/log/skull.log | grep "config test_rate: 1"'
    - 'cat ${RUN}/project/log/skull.log | grep "config test_name: module"'
    - 'cat ${RUN}/project/log/skull.log | grep "config test_bool: 1"'
    - 'echo "metrics" | nc 127.0.0.1 7759 | grep "global.response: 1"'

post-verify:
    - echo "post-verify"
    - killall skull-engine || exit 0
```

For this case, the flow is as following:
  1. In 'pre-run' step, it built the whole project, and deploy it to local
  1. In 'run' step, it started the skull project
  1. In 'verify' step, it validated:
    * Response
    * logs
    * counters
  1. In 'post-verify' step, it cleaned up the program to keep the environment clear.

The full output is like this:<br>
[![skull ft demo](http://g.recordit.co/blmQPVaIh0.gif)]()

Have fun :)