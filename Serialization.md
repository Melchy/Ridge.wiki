### Serialization

Serialization library is automatically determined based on asp.net core settings. For custom serialization
implement `IRidgeSerializer` and use `WebApplicationFactory.AddCustomRequestResponseSerializer`.

```csharp
webApplicationFactory.WithRidge(x =>
{
    x.RequestResponseSerializer = new CustomRequestResponseSerializer(new RidgeSerializer());
});
```

Request response serializer is used as the name suggests to serialize requests and deserialize responses when
`Result` property is accessed in `RidgeResponse<T>` class.