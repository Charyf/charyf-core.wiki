**Charyf** supports few options to run your application straight out of box.

Developers working with *Ruby on Rails* may be familiar with commands ``rails server`` and ``rails console``.

*Charyf* provides same commands as well as ``charyf cli`` command, all of them are described below.

## Charyf server
``charyf server`` or ``charyf s`` will initialize and start the whole application stack. This commands load full environment and start all interfaces and will block the process until the server is stop.

Server can be stopped by using the ``ctrl + c`` shortcut.

> It is important to understand that charyf comes with command line interface (cli) only when installed. Running server command without any additional interfaces will return and error and stop the server. The process starts pipeline that waits for incoming requests, however there are no other threads alive to produce them (deadlock). Installing charyf to existing application, running command line interface or adding another interface will then introduce more threads to the system, which will allow the pipeline to wait for requests

## Charyf console

``charyf console`` or ``charyf c`` will load the source code, as well as run initializers but wont start the interfaces and the pipeline. An interactive console will start instead with all source code loaded. To dispatch synthetic request, synchronous dispatch may be used.

## Charyf cli

``charyf cli`` will start the application as *server* but wont start any installed interfaces. Instead, only command line interface is enabled to allow quick testing of textual inputs and outputs of your chatbot.

---
> Back: [[Creating new project]]  
> Next: [[Creating first skill]]