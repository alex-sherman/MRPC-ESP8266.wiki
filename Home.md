A library for the ESP8266 to facilitate simpler, and efficient development of wireless applications.

# General Overview

The core idea behind MRPC, is remote procedure call. Any functionality we want to implement on the ESP, we will just write a function for and be able to call remotely as we wish. These functions are referred to as a **service** in MRPC. Services are flexible as the take in and return Json values.

![](https://docs.google.com/drawings/d/16HAHWeJ8-HilS22Vmc00pYQiUevSUPRaiXSvHlPPUM8/pub?w=613&h=447)

# Defining a Service

Services have the following method signature:

```
Value service(Service *self, Value &arg, bool &success)
```

* The first argument `self` contains information about the service, and allows the service to store persistent data.
* The second argument `arg` will hold the Json value that the service gets invoked with.
* The third argument `success` denotes whether or not the service invocation was successful, and by default is `true`. If a failure occurs the service method should set `success` to `false` and optionally return a string error message.
The return value of the service is another Json value that will get passed back to the invoker.

<div>Icons made by <a href="http://www.flaticon.com/authors/madebyoliver" title="Madebyoliver">Madebyoliver</a> from <a href="http://www.flaticon.com" title="Flaticon">www.flaticon.com</a> is licensed by <a href="http://creativecommons.org/licenses/by/3.0/" title="Creative Commons BY 3.0" target="_blank">CC 3.0 BY</a></div>
<div>Icons made by <a href="http://www.flaticon.com/authors/vectors-market" title="Vectors Market">Vectors Market</a> from <a href="http://www.flaticon.com" title="Flaticon">www.flaticon.com</a> is licensed by <a href="http://creativecommons.org/licenses/by/3.0/" title="Creative Commons BY 3.0" target="_blank">CC 3.0 BY</a></div>

http://www.flaticon.com/authors/epiccoders