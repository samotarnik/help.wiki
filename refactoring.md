## refactoring in ruby (wake, rutherford)

### Basics

* Fowler's definition: 
> Refactoring is the process of changing a software system in such a way that it does not alter the external behavior of the code yet improves its internal structure.

* Implications
  - Although refactoring should always be part of the process used to create new code, it’s not the part that adds new features.
  - Refactoring is not rewriting from scratch. Rather, it preserves the knowledge embedded in the existing code.
  - (A series of) refactorings are safe transformations. It's _not_ a refactoring if it leaves the code not working for longer than a working session.
  - Refactoring lowers the cost and risk of _emergent design_ (i.e. design intertwined with implementation) vis-a-vis _up-front design_ (i.e. design done in advance of implementation)
  - Ideally, small refactorings are applied “mercilessly” enough that large refactorings are rarely needed. Even when applying large-scale refactorings, the approach should be to refactor as we go and keep the system running at all times.

* **Code smells** are warning signs about potential problems in code, i.e. a smell is an indication of a potential problem, not a guarantee of an actual problem.

* The basic pattern for refactoring ("refactoring cycle"):
  - start with working, tested code
  - while the design can be simplified:
    - choose the worst smell (it’s best to start with the easy stuff, for example, breaking up large methods or renaming things for clarity)
    - select a refactoring that will address the smell
    - apply the refactoring
    - check that the tests still pass

* Stop condition for refactoring? Kent Beck's [4 rules](http://c2.com/xp/XpSimplicityRules.html).

* It’s hard to clean up code that hasn’t been kept clean for a while because, usually you have no time that would be required to do this (instead of doing feature work). So in order to be happy, **refactor as you go**.

### Process

* Fowler says: 
> If you want to refactor, the essential precondition is having solid tests.

* If there are no tests, add them at least to the areas affected by the refactoring. Sometimes this is tricky—you may be unable to test effectively without changing the design, and yet it’s unsafe to change the design without tests. And note, by the way, that areas that are tricky to test often indicate other problems in the design.

* Generic refactoring micro-process:
  1. Check whether the refactoring will run into any problems
  2. Introduce a new code element
  3. For each thing to migrate:
    (a) Migrate one client of the old element to use the new one
    (b) Test
  4. Delete the old element
  5. Test

* [Catalog of refactorings](http://refactoring.com/catalog/)

### Code smells

#### Measurable smells

| Smell  | Why it's bad | What to do |
| --- | --- | --- |
| **Comment**  | unless it explains why something was done (or even better "why not"), it's just duplicate information that needs to be kept in sync and creates cognitive drag | remove comment and  either (1) extract code segment into a new method ([_Extract Method_](http://refactoring.com/catalog/extractMethod.html)), (2) find a better name for the current method ([_Rename Method_](http://refactoring.com/catalog/renameMethod.html)) or (3) introduce an assertion ([_Introduce Assertion_](http://refactoring.com/catalog/introduceAssertion.html)) |
| **Long Method** | longer methods usually have more than one responsibility (**Greedy Method**) which makes them difficult to test (lot of stubbing) and to maintain (**Divergent Change**) | break the method up into separate methods ([_Extract Method_](http://refactoring.com/catalog/extractMethod.html)) or even objects ([_Replace Method with Method Object_](http://refactoring.com/catalog/replaceMethodWithMethodObject.html)) |
| **Large Module** | same as **Long Method** (i.e. **Greedy Module**) | fix smells like **Long Method**, **Data Clump** and **Temporary Fields** first, then [_Extract Class_](http://refactoring.com/catalog/extractClass.html), [_Extract Module_](http://refactoring.com/catalog/extractModule.html), [_Extract Subclass_](http://refactoring.com/catalog/extractSubclass.html), or [_Duplicate Observed Data_](http://refactoring.com/catalog/duplicateObservedData.html) (if it's a GUI class) |
| **Long Parameter List** | might again indicate multiple responsibilities. or if the parameters have no meaningful grouping, it might indicate that the method is a poor abstraction in the problem domain. also, it means a large coupling between the caller and the callee. lastly, it can lead to bugs with passing order. | either (1) [_Replace Parameter with Method_](http://refactoring.com/catalog/replaceParameterWithMethod.html), (2) send an entire object as the parameter ([_Preserve Whole Object_](http://refactoring.com/catalog/preserveWholeObject.html)) or (3) group parameters into a data structure/object ([_Introduce Parameter Object_](http://refactoring.com/catalog/introduceParameterObject.html))

#### Names

* good names are important because they
  - provide a vocabulary for discussing our domain
  - communicate intent
  - support subtle expectations about how the system works
  - support each other in a system of names
* use a thesaurus
* use verbs for manipulators, and nouns and/or adjectives for accessors


| Smell | Why it's bad | What to do |
| --- | --- | --- |
| **Type Embedded in Name**  | unless it's there to distinguish from sth. else, it's just duplicate information that needs to be kept in sync on changes and creates cognitive drag | [_Rename Method_](http://refactoring.com/catalog/renameMethod.html) (field/variable/paramter) to sth. that expresses intent without being tied to a type |
| **Uncommunicative Name** | poor names (e.g. two-character names, names w/ vowels omitted, abbreviations, numbered names) slow down the reader by forcing her to (mis)interpret them to build a mental picture. they can also be more difficult to change (e.g. via search and replace). | rename |
| **Inconsistent Names** | using different names for the same thing introduces confusion. it may also hide duplication. | rename. also, introduce conventions, project dictionaries, etc. |

