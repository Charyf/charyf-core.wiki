## Notes

As you continue, you may notice many similar practices and conventions used in rails framework.  

When writing skills, its important to remember, that charyf **does not** uses request-response methodology as opposed to http protocol.  

Charyf skill, can reply to a request multiple times, or not even once. Also skills can send a message (not as reply - as there is no communication beforehand) without a request.

To implement new skill, developer has to provide following definitions:
* intent definitions
* controller actions
* responses (optional, can be part of controller actions)

## Creating your first skill

Let us demonstrate on following example: You want your chatbot to tell you the weather based on the location asked.

Using the charyf generate method, we can generate new skill structure using
```
charyf generate skill Weather
```

```
$ charyf generate skill Weather
      create  app/skills/weather.rb
      create  app/skills/weather/controllers
      create  app/skills/weather/controllers/base_controller.rb
      create  app/skills/weather/intents
      create  app/skills/weather/responses
      create  app/skills/weather/responses/base
      create  app/skills/weather/initializers
      invoke  intents
      invoke    adapt:intent
      create    app/skills/weather/intents/adapt_public.rb
      create    app/skills/weather/intents/adapt_private.rb
```

This will generate the structure of the skill.  Intent definitions are created for every intent processor that you have enabled. In this example we are using only **adapt** intent processor.

You can try running a command line interface by typing ``charyf cli`` and writing the skill name "weather" to your chatbot.

```
$ charyf cli
Created program interface for process #16667.
  Initialized development environment (Charyf 0.1.1)
  Welcome to the Charyf CLI Interface.
  Type ":help" for ist of available commands
  To exit pres ctrl + c
[User]   weather
[Charyf] I am an example response for skill 'Weather'
Find me in /example_bot/app/skills/weather/controllers/base_controller.rb
 - - - 
[User]  
```

This is the default functionality provided by the generator. If you have received similar response, the skill has been loaded and its working.

### Changing the intent definitions
*This part is demonstrated on **adapt** intent processor.*

As we seen above, the generator created two routing files for our new skill.
```
      create    app/skills/weather/intents/adapt_public.rb
      create    app/skills/weather/intents/adapt_private.rb
```

Public routing defines utterances that are visible system-wide and act like an entry point to our skill.  
Private routing on the other hand, defines utterances that are visible once we started 'session' with our skill. This means we have interacted with the skill right before. 

````diff
- The private routing is currently ignored, as sessions and dialogues are not supported at the moment.
````

To define public routing, we can take look at our current content of file *app/skills/weather/intents/adapt_public.rb*


### Writing the controller body

### Using the responses folder


