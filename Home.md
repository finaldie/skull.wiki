- [Introduction](##Introduction)
 - [Background](##Background)
 - [Key Concepts](##Key Concepts)
 - [Performance Results](##Performance Results)
- [Useful Links](##Useful Links)

##Introduction
_Skull_ is a serving framework which can be fast to start, easy to maintain and high productivity to development.

### Background
People is hard to understand the program, and especially when the code become complex and huge, it just like a big black box, and no one knows how it works, it would become un-maintainable since no one can see it clearly even the basic workflow.

Under this situation, _Skull_ was born to try to solve those problems. It's based on [Google Protobuf][1] and [Flibs][2], target to _Linux_ platform. And _Skull_ is compose of 3 components:
 * **skull-core**
 * **skull-user-api**
 * **skull-project-management-scripts**

And also, it provides the following key features for users who want to build a project easily:
* Modular Development Environment
* Project Management
* Processize
* Lockfree Environment
* Native Monitoring
* Native Async Network IO
* Native Background IO
* Native Timer
* Multi-Language Support (**_C/C++_**, **_Python_**)
* Integrated with _Nginx_
* Service Shareable
* Basic Functional Test Environment provided

### Key Concepts
There are also 3 major concepts in _Skull_: **Workflow**, **Module** and **Service**. Before using _Skull_, let's understand the core concepts first.

### Performance Results

## Useful Links


[1]: https://developers.google.com/protocol-buffers/
[2]: https://github.com/finaldie/final_libs