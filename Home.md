# ContribSentry V3.0.0

#### Unnoficial addons for [Sentry-dotnet](https://github.com/getsentry/sentry-dotnet).

# Status
Currently, in Alpha, not all features were implemented and you may experience errors or loss of data.

#### Nuget: https://www.nuget.org/packages/ContribSentry.SessionSdk

# Current Addons
* [Session](Session)/Release Health
* [Tracing](Tracing)/Performance Monitor

# Configuration

To initialize the addon you'll need to add the ContribSentrySdkIntegration to your SentryOptions integration.
```C#
var option = new SentryOptions();
option.AddIntegration(new ContribSentrySdkIntegration());            
SentrySdk.Init(option);
```
