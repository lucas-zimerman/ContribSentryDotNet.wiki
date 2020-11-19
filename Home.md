# ContribSentry V3.1.7 

#### Unnoficial addons for [Sentry-dotnet](https://github.com/getsentry/sentry-dotnet).

# Status [BETA]

#### Nuget: 
Main SDK: https://www.nuget.org/packages/ContribSentry/3.1.7

AspNetCore Integration: https://www.nuget.org/packages/ContribSentry.AspNetCore/

# Current Addons
* [Session](Session)/Release Health
* [Tracing](Tracing)/Performance Monitor
* [Cache](Cache) Service

# Configuration

To initialize the addon you'll need to add the ContribSentrySdkIntegration to your SentryOptions integration.
```C#
var option = new SentryOptions();
option.AddIntegration(new ContribSentrySdkIntegration());            
SentrySdk.Init(option);
```

# Debug
If you need additional debug information, ContribSentry will respect the Debug flag in SentrySDK so if you set it to True you'll also receive debug information from ContribSentrySdk.

# Xamarin
For transactions to be registered you may have to add a linker rule for your Android/IOS project
```XML
  <assembly fullname="ContribSentry">
	  <type fullname="*" preserve="all"/>
  </assembly>	
```