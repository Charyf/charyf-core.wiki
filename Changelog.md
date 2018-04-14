# Charyf v0.2.6

## Language parsers

Language parsers used to normalise text has been removed from charyf core. Those were not core functionality and were used only by Adapt intent processor. They are now part of it

***

# Charyf v0.2.0

## Routing update

Navigation (or routing) of intents to controller actions is now **not** a part of intent processor. Intent processors now act as a pure NLP services for intent determination and entity tagging.    
Router is then used to dispatch the intent to correct skill -> controller -> action. 

This change reduces the amount of duplicate code needed for routing when using more intent processors and provides a simpler, cleaner and unified way of declaring the logic.

***
