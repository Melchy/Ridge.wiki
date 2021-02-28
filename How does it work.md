# How does Ridge works?

Ridge uses [castle interceptor](httpsgithub.comcastleprojectWindsorblobmasterdocsinterceptors.md) to override method implementation with custom logic. Castle needs to create instance of class to intercept it. Instance of controller is created using [FormatterServices.GetUninitializedObject](httpsdocs.microsoft.comcs-czdotnetapisystem.runtime.serialization.formatterservices.getuninitializedobjectview=net-5.0) which creates object without calling constructor.

After the method is intercepted Ridge obtains basic infromation like http body, query parameters and headers from controller method. Additional information like area are obtained from [ControllerActionDescriptor](httpsdocs.microsoft.comen-usdotnetapimicrosoft.aspnetcore.mvc.controllers.controlleractiondescriptorview=aspnetcore-5.0). Those infomations are then passed to `PreCallMiddleware`.

All routing informations are passed to [LinkGenerator](httpsdocs.microsoft.comen-usdotnetapimicrosoft.aspnetcore.routing.linkgeneratorview=aspnetcore-5.0) which creates request url. After this step full request is built and passed to `CallMiddlewares`. Last CallMiddleware calls the application.

`ControllerResult` is very similar to `ActionResult`. Controller returns `IActionResult` which is saved in `ControllerResult` and then returned to asp.net core using `IConvertToActionResult` interface.

Last interesting part in this package is `ExceptionSavingMiddleware`. This middleware saves all exceptions which are thrown by the application. Exceptions are saved to thread safe singleton dictionary. Key used in this dictionary is passed from interceptor in `CallId header`. After each call the dictionary is checked if it contains exception for given `CallId`. If exception is present it is rethrown using `ExceptionDispatchInfo.Capture(exception).Throw();` which uses the original exception stack.
