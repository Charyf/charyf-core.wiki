# Important
* Test coverage

* Documentation

* User context inside controller
  * Provide a way to get user identification and user storage to allow storing information
  * Also a way to unify the same user between several interfaces may be necessary. This would require some kind of mapper that would map interface wise user IDs to system wise IDs, and a way to define this mapping either in code or dynamically at runtime.

* Create routing generator
  * Extend generators to trigger routing generator on new skill.

* Create installer generators for all add-ons that will be automatically called when creating a new project, or manually when installing new add-on.

* Remove language parsers from the system, this is a NLP specific thing that should be part of said NLP (currently Adapt)



## On the list
* Redis storage provider (see: https://github.com/Charyf/charyf-core/issues/2)

* Advanced routing

* Mapping for Intent processors
  * Some may have build in entities which may have different names than expected. 
  * Mapping should help keep the controllers clean by providing the same values in entities. 
  * This would probably need a system class Entity that will be used as unified entry.

* Support for other languages