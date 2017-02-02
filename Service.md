# Defining a Service

Services have the following method signature:

```
Value service(Service *self, Value &arg, bool &success)
```

* The first argument `self` contains information about the service, and allows the service to store persistent data.
* The second argument `arg` will hold the Json value that the service gets invoked with.
* The third argument `success` denotes whether or not the service invocation was successful, and by default is `true`. If a failure occurs the service method should set `success` to `false` and optionally return a string error message.
The return value of the service is another Json value that will get passed back to the invoker.