# Important
* Test coverage

* Documentation

* Refactor the base classes and initialisers. Some use #instance some #new methods to return objects. This should be unified.

* User context inside controller
  * Provide a way to get user identification and user storage to allow storing information
  * Also a way to unify the same user between several interfaces may be necessary. This would require some kind of mapper that would map interface wise user IDs to system wise IDs, and a way to define this mapping either in code or dynamically at runtime.

* Create routing generator
  * Extend generators to trigger routing generator on new skill.

* ~~Create installer generators for all add-ons that will be automatically called when creating a new project, or manually when installing new add-on~~ **Done in v0.2.8**

* ~~Remove language parsers from the system, this is a NLP specific thing that should be part of said NLP (currently Adapt)~~ **Done in v0.2.6**

* Gather multiple reply messages in single block that will be returned to interface after controller action is finished. 

* Allow the reply function to be delayed by some period of time. The interface then should be responsible for sending the message later. This should be done to avoid sleeps in code until scheduled tasks are available.

## On the list
* Redis storage provider (see: https://github.com/Charyf/charyf-core/issues/2)

* Advanced routing

* Mapping for Intent processors
  * Some may have build in entities which may have different names than expected. 
  * Mapping should help keep the controllers clean by providing the same values in entities. 
  * This would probably need a system class Entity that will be used as unified entry.

* Support for other languages