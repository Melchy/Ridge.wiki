Ridge uses midleware which records all exceptions and rethrows them from correct place. This causes that calls do not return 500 for exceptions
but throw an exception like regular method calls.

One downside of this package is that exceptions thrown from synchronous controller methods are wrapped in aggregate exception.