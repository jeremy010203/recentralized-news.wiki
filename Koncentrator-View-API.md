# Hello World

Get `Hello World`:
```
GET /hello-world
```

Value returned:
```
<html>Hello World!</html>
```

Yes this is really in the global API. This can be used in order to test the connection to the Koncentrator... or just to show a nice HTML page with `Hello World!` inside it.

# List all modules

Get a list of all modules:
```
GET /info/list/module
```

Example of value returned:
```
{"<id>" : "hello-world"}
```

The returned value is in JSON, it can be empty if no module has already register the Koncentrator.
At the moment, the `<id>` is only a number that is unique for each module.

# Info about the Koncentrator

Get some info about the Koncentrator and its settings:
```
GET /info/koncentrator
```

Example of value returned:
```
{"name":"koncentrator","version":"v0.1"}
```

This JSON entry may have more entries, it depends on the implementation. The goal of this is just to have some basic information about the queried Koncentrator.

# Get the content of a module

It is possible to get the content of a module with the following request:
```
GET /module/<id>/content
```

The `<id>` here can be retrieved from the list of modules.

When the `<id>` matches a module that is still up in the Koncentrator, this will return its HTML page.

For example, getting the content of a module `hello-world` would return the following:
```
<html>Hello World!</html>
```

An error can be raised when the id does not match any module, or when the module has suddenly disconnected when pulling its data. In this case, the status code is set to `404`, and a page similar to this one would be sent by the Koncentrator:
```
<html>Error!</html>
```

This command is still very dummy but will be upgraded later.