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

This will generate the structure of the skill. You can try running a command line interface by typing ``charyf cli`` and writing the skill name "weather" to your chatbot.

This is the default functionality provided by the generator.