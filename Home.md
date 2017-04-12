- [Introduction](#introduction)
 - [Background](#background)
 - [Key Concepts](#key-concepts)
 - [Performance](#performance)
- [Useful Links](#useful-links)

##Introduction
_Skull_ is a serving framework, it can start fast, has high development productivity and is easy to maintain.

### Background
To start a new project, we usually need to read tons of documentations of the chosen framework/tech stack, then decide whether to use it and how to use it. It may take a week or more for a newbie, even for an expert, it sometimes still needs a batch of trivial efforts to build it from a scratch. It's really a terrible experience for us. Life is short, let's save the time on the most important things instead.

After we have a project, we will need to modify the code/configuration again and again, and do the test, sometimes we really want to switch to another language to solve a specific problem, but it's extremely hard to do that since we've already chosen a programing language for the project at the beginning. Have you ever regretted for the decision? For example, `C/C++` provides high runtime performance, but the development cycle is very long, people should be really careful to deal with the low-level memory issues; On another hand, `Python` has rich packages to solve the problems, but the performance is much worse than `C/C++`, could we use them all in one program, to choose the right language in the right place, and the different language can communicate with each other very easily and smoothly?

Besides, it's hard for people to understand the complex program, especially when the code become more complex and huge, it's just like a big black box, and no one knows how it works, it would become un-maintainable since no one can see it clearly, even a basic workflow. Imagine that, how could a programmer figure out the basic workflow of a complex program without documentation in 5 minutes?

Under this situation, _Skull_ was born to solve those kinds of problems. It's based on [Google Protobuf][1] and [Flibs][2], target to _Linux_ platform. _Skull_ is consist of 3 components:
 * **skull-core**
 * **skull-user-api**
 * **skull-project-management-scripts**

And, it provides the following key features for users who want to build a project easily:
* Modular Development Environment
* Project Management
* Workflow Based
* Lock-Free Environment
* Native Monitoring
* Native Async Network IO
* Native Background IO Job
* Native Timer
* Multi-Language Support (**_C/C++_**, **_Python_**)
* Integrated with _Nginx_
* Service Shareable
* Basic Functional Test Environment provided

### Key Concepts
There are also 3 major concepts in _Skull_: **Workflow**, **Module** and **Service**. Before using _Skull_, let's understand the core concepts first.

#### Module
_Module_ is a independent logic set, it defines what kind of data/things we should use/do in this step.

[[images/skull_concept_module.png|alt=skull concept module]]

#### Workflow
_Workflow_ is more like a *transaction rules*, *oriented automator* or *pipeline*, it controls how the transaction works, execute the modules one by one until be finished. Multiple modules can be chosen to join in a workflow, and there also can be multiple workflows in _Skull_.
Each _Workflow_ has its own _SharedData_, every _Module_ belongs to this _Workflow_ can read/write it.

[[images/skull_concept_workflow.png|alt=skull concept workflow]]

#### Service
_Service_ is designed for managing the data, and provide a group of APIs to access the data. _Module_ can use these APIs to access/consume the data, then decide what you want to do. Also the _Service_ is shareable, it's highly recommended that user to share their _Service_ to other *skull projects*, to make the world better.

[[images/skull_concept_service.png|alt=skull concept service]]

### Example of a Skull Application
[[images/skull_high_level.png|alt=skull high level]]

### Performance
No one would care/adopt a program, if it has a bad system performance result, so let's see how the _Skull_ performs.

* Testing Environment<br>

 Role  | CPU | Mem | NIC 
-------|-----|-----|-----
 perf client | 4 vcpus 2.3GHz | 8GB | 100 Mbps 
 **skull-engine**| 8 vcpus 2.3GHz | 16GB | 1Gbps 

* Hard KPI
 * The response _Latency_ must be lower than **50** milliseconds

#### Single Cpp Module
[[images/perf_cpp_module_only.png|alt=single cpp module]]

#### A Cpp Module Calling a Service
[[images/cpp_module_calling_service.png|alt=cpp module calling service]]

#### A Cpp Module Calling a Service(With EndPoint)
[[images/cpp_module_calling_service_ep.png|alt=cpp module calling service with ep]]

#### Service Timer Job (Read)
[[images/service_timer_job_read.png|alt=service timer job read]]

#### Service Timer Job (Write)
[[images/service_timer_job_write.png|alt=service timer job write]]

#### Single Python Module
[[images/python_module_only.png|alt=python module only]]

#### A Python Module Calling a Service
[[images/python_module_calling_service.png|alt=python module calling service]]

#### A Python Module Parsing Http Request
[[images/python_module_http_parsing.png|alt=python module http parsing]]

## Useful Links
* [How To Start][3]
* [How To Test][4]
* [How to Deploy][5]
* [Monitoring][6]
* [API Doc - Cpp][7]
* [API Doc - Python][8]
* [Integrate with Nginx][9]
* [Blog - Skull-Engine Released][10]

[1]: https://developers.google.com/protocol-buffers/
[2]: https://github.com/finaldie/final_libs
[3]: https://github.com/finaldie/skull/wiki/How-To-Start
[4]: https://github.com/finaldie/skull/wiki/How-To-Test
[5]: https://github.com/finaldie/skull/wiki/How-To-Deploy
[6]: https://github.com/finaldie/skull/wiki/Monitoring
[7]: https://github.com/finaldie/skull/wiki/API-Doc-:-Cpp
[8]: https://github.com/finaldie/skull/wiki/API-Doc-:-Python
[9]: https://github.com/finaldie/skull/wiki/Integrate-with-Nginx
[10]: http://finaldie.com/blog/?p=338
