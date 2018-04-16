To create new project, make sure *charyf* gem is installed and executable is working by typing ```charyf``` into your terminal.

Generating new project is very easy if you are familiar with the [*rails*](https://github.com/rails/rails) framework, as *charyf* uses [*thor*](https://github.com/erikhuda/thor) for building command line tools as well.

To generate new project run ``charyf new example_bot`` in your terminal.  
This will create directory called *example_bot* with application *ExampleBot*.  
Running said command will also initialize git repository: use ``-G`` or ``--skip-git`` to skip this feature.

Using ``-lib`` option, ``-skip-git`` option will be forced. When installing charyf as library, all files will be nested into directory named **charyf** insite the app directory. This is meant to prevent collisions with similar file structures such as ruby on rails. One can then install charyf inside the rails application by running ``charyf new my_rails_app -lib``. This way gem entries will be added to the existing gemfile and all source coude will be nested in said *charyf* folder inside your rails application.

You can configure your charyf application during generation phase by setting enabled intent processors and storage providers. See [[Configuration]] to learn more. 

Available strategies are always listed in command help. ``charyf -h``  
Consult [[Intent processors]] and [[Storage providers]] to learn more about avaiable strategies.

``charyf new WeatherBot --intent-processors=adapt wit`` will create Charyf application named WeatherBot with two intent processors Adapt and Wit.AI.

---
> Back: [[Getting Started]]  
> Next: [[Running the application]]