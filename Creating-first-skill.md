## Notes

As you continue, you may notice many similar practices and conventions used in rails framework.  

When writing skills, its important to remember, that charyf **does not** uses request-response methodology as opposed to http protocol.  

Charyf skill, can reply to a request multiple times, or not even once. Also skills can send a message (not as reply - as there is no communication beforehand) without a request.

To implement new skill, developer has to provide following definitions:
* intent definitions
* routing of intents to controller actions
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
      create    app/skills/weather/intents/adapt/default_routing.adapt.rb
```

This will generate the structure of the skill.  Intent definitions are created for every intent processor that you have enabled and uses offline definitions. In this example we are using **adapt** intent processor, which generated local definitions and wit.ai, which defines intents online inside wit.ai console.

### Generated Adapt intent definition

**This code was generated only for adapt intent processor and acts as an example for documentation purposes**  
**To define intents for you intent processor consult [[Intent Processors]]

By looking in the contents of *app/skills/weather/intents/adapt/default_routing.adapt.rb* you can see that example intent was defined for us
```
Adapt.instance.load do |routing|

  routing.register_keywords 'skill_name', 'Weather'

  routing.intent('Weather/example')
      .required('skill_name')

end
```

If you use *Adapt* you can try running a command line interface by typing ``charyf cli`` and writing the skill name "weather" to your chatbot.

```
$ charyf cli
Created program interface for process #16667.
  Initialized development environment (Charyf 0.1.1)
  Welcome to the Charyf CLI Interface.
  Type ":help" for ist of available commands
  To exit pres ctrl + c
[User]   weather
[Charyf] Don't know where to route intent 'Weather/example'
 - - - 
[User]  
```

This is the deafult action invoked when unknown intent name is called. You can override this action inside the *app/skill_controller.rb*.

To define routing, open the *config/routes.rb* file and insert following line

```
route 'weather/example', to: 'weather/base#example'
```

now run ``charyf cli`` again and you should see following output:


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

This is the default controller action provided by the generator. If you have received similar response, the skill has been loaded and its working.

### Changing the intent definitions
*This part is demonstrated on **Adapt** intent processor.*

As we seen above, the generator created routing file for our new skill.
```
      create    app/skills/weather/intents/adapt/default_routing.adapt.rb
```

Default routing defines utterances that are visible system-wide and act like an entry point to our skill.  

To defing adapt intent definitions, we can take look at and understand our current content of file *app/skills/weather/intents/adapt/default_routing.adapt.rb*

```ruby
# We are defining public routing for the weather skill and adapt intent processor
# To define routing for other intent processor, simply replace adapt with the name of desired intent processor.
# Inside the do block, syntax specific for selected processor begins.
Adapt::Intent::Processor.instance.define do |nlp|


  # First we define keyword we want to spot.
  # register_keywords(category, word, words*) - we can provide multiple alternative words for the same category
  nlp.register_keywords 'skill_name', 'Weather'
  
  # Once we are satisfied with our keyword definitions, we can continue to the routing.
  
  # We define the intent name, in our case "Example" 
  nlp.intent('Example')
      # Than we specify required keywords, that should appear in the utterance.
      # optional can be used to defined optional entities/
      .required('skill_name')

end
```

Now we can edit the routing to handle requests for weather. We would like to match all sentences that contain words **what**, **weather** and location, e.g.: **in New York**. We can set the location as optional, when we ask for weather without specifying location, default location can be used.

```ruby
Adapt::Intent::Processor.instance.define do |nlp|

  nlp.register_keywords 'weather_kw', 'Weather'
  nlp.register_keywords 'what', 'what'
  
  # As you may notice, the regex notation is in python. This is due to adapt using python internally.
  # Only difference in our case is the P inside ?P<.
  nlp.register_regex 'in (?P<location>.*)'
  
   
  nlp.intent('weather/current')
      # Required and optional keywords are not ordered.
      .required('what')
      .required('weather_kw')
      # By using regexs as block, specifying only one named capture, we can reference them by this single capture name.
      .optional('location')
end
```

To learn more about adapt's syntax check, [Adapt intent processor Github page](https://github.com/Charyf/charyf-adapt-processor)

Now that we have defined intent for current weather, we have to define that ``weather/current`` should be routed to our future current method inside the controller.

Open *config/routes.rb* and append new route insde the do block
```
route 'weather/current', to: 'weather/base#current'
```

Running the cli now, we should expect error at this state:
```
[User]   What is the weather like in New York?

#<NoMethodError: undefined method `current' for #<Weather::BaseController:0x007fdc760710c0>>
	/Users/rycco/.rvm/gems/ruby-2.2.2@charyf/gems/charyf-0.2.4/lib/charyf/engine/dispatcher/base.rb:78:in `spawn_controller'
	/Users/rycco/.rvm/gems/ruby-2.2.2@charyf/gems/charyf_sig-1.1.2/lib/charyf_sig.rb:26:in `block in define'
	/Users/rycco/.rvm/gems/ruby-2.2.2@charyf/gems/charyf-0.2.4/lib/charyf/engine/dispatcher/default.rb:44:in `dispatch_internal'
	/Users/rycco/.rvm/gems/ruby-2.2.2@charyf/gems/charyf-0.2.4/lib/charyf/engine/dispatcher/base.rb:17:in `dispatch
```

Controller action doesn't exists yet. The same error can be seen inside *log/development.log* file

### Writing the controller body

Now we can jump into the skill controller. Let's assume we have a simple service ready that returns simple weather descriptions like *sunny*, *rainy*, etc for a provided location.

```ruby
WeatherService.current("New York")
=> "Sunny with few clouds"
```

We can delete the generated action inside our base controller
```ruby
  def example
    msg = "I am an example response for skill 'Weather'"
    msg << "\nFind me in #{__FILE__}"

    reply(text: msg)
  end
```
and implement our skill logic.
```ruby
  # In intent definition we routed the intent to action 'current'
  def current

    # We can use intent.matches to see what words has been matched on our keywords and regexs
    location = intent.entities['location'] || 'Brno'
    weather = WeatherService.current(location)

    # Reply automatically replies on the interface that dispatched the message.
    reply(text: "It is #{weather} in #{location}."

  end
```

Congratulations, you have implemented you first response.

### Using the responses folder
Sometimes you want to express the same response with multiple similar sentences. Charyf has builtin rendering and user can use responses folder the same way as views in RoR.

To use responses rendering, first make **weather** and **location** instance variables inside the controller. This way we can access the in views using **@weather** and **@location**.

Also we change ``reply(text: "..")`` to ``reply``. With no arguments, charyf will look into responses folder.

Now we create a file *current.txt.erb* inside the *[skill]/responses/[controller]/* folder.  
In our case the path is *weather/responses/base/*
```erb
<%= "It is #{@weather}." %>
###
<%= "It's #{@weather} in #{@location.capitalize}." %>
###
<%= "#{@weather} in #{@location}." %>
```

Using **###** as delimiter we can split the response to several equivalent responses. The engine will randomly pick one.

---
> Back: [[Running the application]]  
> Next: [[Installing new interface]]