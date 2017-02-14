So you're looking for inspiration for your Google Summer of Code project application? Here's a collection of ideas to get you started. You don't *have* to take something from this list; If you've got an interesting idea of your own, feel free to propose it. This is a list of pre-approved ideas.

If you want to propose something of your own, keep in mind that we're looking for contributions to improve BeeWare libraries, not projects that *use* BeeWare libraries. Proposals to "build an app that does X using Toga" will not be accepted.

## Two Major projects: Python on the JVM; Python in the Browser

BeeWare is an umbrella covering a large number of projects, but the two projects we're focussing on for the Google Summer of Code are **VOC** and **Batavia**. 

**VOC** is a transpiler that converts Python code into Java class files so Python code can run in the JVM. This enables you to run Python code anywhere that there is a JVM - which includes Android phones. VOC exposes Java classes as Python classes, so you can extend Java code, implement Java interfaces, and access Java APIs from within Python. 

**Batavia** is a bytecode machine, written in Javascript, that allows CPython bytecode to run in a browser. This means any server-side logic (say, validation logic for a credit card field) can be shipped to the browser and run exactly the same as it would on the server. You also have full access to the DOM, and any native Javascript code, which can be accessed as native Python objects, so if you want, you can write a web app with dynamic on-screen behavior without ever writing a line of Javascript.

### Project Details

Despite the different targets, both projects have very similar requirements. There is a core engine that converts basic Python syntax into a format that will run in Java or Javascript - but the core language syntax is only a small part of what makes Python "Python". 

There's also the behaviour of the builtin data types. If you construct a primitive object (say, a `str` or `int`) in Python, you can manipulate it - you can use standard operators (`+`, `-`, and so on), and each data type will have a number of methods associated with it (for example, you can call `upper()` on a string to turn it into upper case). We need to make sure that every data type provided by Python is available to VOC or Batavia, implementing the same behaviour as CPython. In many cases, this will just mean throwing an exception - for example, if you try and *subtract* anything from a Python `str`, Python will raise an error, no matter what the other object is. But in other cases, you may need to implement complex logic (for example, the format substitution behaviour of the `%` operator on a `str`).

The Python standard library also needs to be implemented. CPython ships with an extensive "batteries included" standard library - it's this library that allows you to do so much with CPython out of the box. In order to have a fully compliant Python implementation, we need to reproduce this standard library. In many cases, we can use the CPython implementation itself (because it's written in Python) - but in other cases, we need to reproduce the interface in native code. For example, the `json` module in the standard library is written in C; so we need to re-implement the API provided by the `json` module in pure Python, or write a native implementation using the capabilities of Java/Javascript (for example, we can use the native `JSON` parser provided by a browser, or the network stack provided by Java).

Implementing the data types and the standard library is a big task. We've implemented many of the common APIs as we've found a need for them - but in order to run *any* Python code, we need to implement *all* the APIs. That's what you can contribute as part of the Summer of Code. Pick either Batavia (if you know or want to learn Javascript) or VOC (if you prefer Java) - and then:

* **Complete the implementation of one or more builtin data types.** Pick a builtin data type (`str`, `float`, `int`, etc), and work on that data type until the API provided by Batavia/VOC is the same as that provided by CPython. Build a list of all the operations that are valid on a given data type, and all the methods you can invoke on a data type, and work your way down that list, one operator and data type at a time.

* **Implement part of the standard library.** Pick a module in the standard library (e.g., `json`), and re-implement that library. Depending on which library you choose, you may be able to re-use parts of the CPython implementation; or, you may have to start from scratch and write a native implementation of the documented API.

When preparing your proposal, you should nominate which project you're intending to work on (VOC or Batavia), and describe which type(s) or standard library module(s) you're planning to work on. Depending on your level of proficiency with Javascript or Java, you may find that you have enough time to work on more than one data type, or more than one standard library module - if that's the case, suggest as many data types or libraries as you feel you'll be able to manage.

### Skills

**VOC** requires a working knowledge of Java programming. This includes basic syntax and semantics, and the capabilities of the standard library when dealing with collections, primitive data types, and so on.

**Batavia** requires a working knowledge of Javascript programming. Knowledge of Webpack, npm packaging, and emerging ES201X language extensions would be beneficial, but not essential.

Extensive Python coding experience is not necessary, but prior Python experience would be highly valuable.

Knowledge of Github Pull Request workflows and unit testing methodology would also be beneficial.

### Project Outcomes

BeeWare has a history of mentoring contributors to their first open source contributions. We've been able to take contributors with very little coding experience and get them a commit in a BeeWare project. We'd expect to see the same for a GSoC student. The work can be delivered in small pieces; we'd expect to see small pull requests submitted regularly for review as candidates for merging into the master branch. Completing a single data type and all it's interfaces should be entirely achievable; completing several data types is not out of the question, depending on the student. If the student's work is of a high enough quality, they may even be offered a position on the maintainer team.

### Additional info

The primary mentors for this project will be [Russell Keith-Magee](@freakboy3742) and [Katie McLaughlin](@glasnt). Additional Batavia mentoring will be provided by [Chris Swenson](@swenson) and [Philip James](@phildini). Additional VOC mentoring will be provided by [Elias Dorneles](@eliasdorneles) and [Chiang Fong Lee](@cflee).

### Questions?

If you want any more details about these projects, jump onto our [Gitter channel](https://gitter.im/pybee/general) and ask!

## Quickfire list

If the two main projects aren't of interest to you, here's a selection of project ideas that need more elaboration. All of these could be turned into a full GSoC project - they just need a bit more thought on your part. Again, if you want any more details about any of the projects on this list, jump onto our [Gitter channel](https://gitter.im/pybee/general) and ask!

### VOC

VOC is the transpiler that converts Python code into Java classifies. It is used to deploy Toga apps on Android.

* [Issue #38](https://github.com/pybee/voc/issues/38) Implement the methods on one or more builtin types (e.g., the methods you can invoke on a `dict` instance, like `keys()` and `values()` 
* Implement a language construct that isn't currently supported, such as context managers or lambdas (e.g., [Issue #171](https://github.com/pybee/voc/issues/171) and [Issue #347](https://github.com/pybee/voc/issues/347))
* [Issue #348](https://github.com/pybee/voc/issues/348) Integrate the Ouroboros standard library into the build.
* [Issue #74](https://github.com/pybee/voc/issues/74) Implement a part of the Python standard library that requires a native implementation (e.g., httplib)
* [Issue #301](https://github.com/pybee/voc/issues/301) Implement support for asynchronous operations, including `yield from` and `async`.
* [Issue #14](https://github.com/pybee/voc/issues/14) **Advanced** Add support for StackMapFrames in Java class files.
* [Issue #75](https://github.com/pybee/voc/issues/75) **Advanced** Optimize Java bytecode generated by VOC.  
  
### Batavia

Batavia is a CPython bytecode interpreter written in Javascript. It is used to deploy Toga applications into browsers.

* [Issue #46](https://github.com/pybee/batavia/issues/46) Implement the methods on one or more builtin types (e.g., the methods you can invoke on a `dict` instance, like `keys()` and `values()` 
* Implement a language construct that isn't currently supported, such as context managers or lambdas
* [Issue #13](https://github.com/pybee/batavia/issues/13) Integrate the Ouroboros standard library into the build.
* [Issue #71](https://github.com/pybee/batavia/issues/71) Add support for Python 3.6 wordcode format.
* [Issue #410](https://github.com/pybee/batavia/issues/410) Implement a part of the Python standard library that requires a native implementation (e.g., httplib)
* Implement support for asynchronous operations, including `yield from` and `async`.
* [Issue #414](https://github.com/pybee/batavia/issues/514) **Advanced** Implement a converter from Python bytecode to ASM.js.
* [Issue #415](https://github.com/pybee/batavia/issues/415) **Advanced** Reimplement the bytecode engine using ASM.js
 
### Ouroboros

Ouroboros is a pure Python implementation of the Python standard library. It is used at runtime by Batavia and VOC.

* Provide a pure python implementation of one or more modules from the standard library that are implemented in C.
* Improve the packaging of Ouroboros
* Create a Python compliance test suite. This could be achieved by porting CPython's test suite into a format that other Python implementations can execute.

### Toga

Toga is a cross-platform native widget toolkit.

* Develop one or more widgets for a supported platform

### Colosseum

Colosseum is a pure Python implementation of the CSS box model. It is used by Toga to lay out widgets.

* Improve CSS standard compliance for the rendering engine.