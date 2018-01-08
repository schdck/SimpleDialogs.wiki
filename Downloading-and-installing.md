### Downloading and installing

You can install SimpleDialogs through [NuGet](https://www.nuget.org/packages/SimpleDialogs/) by running the following command in the NuGet Package Manager Console  
  
```bash
  PM> Install-Package SimpleDialogs
```
  
... or through NuGet Package Manager directly on your project/solution.

Then just add the following `Resource Dictionary` 
  
```XML
<ResourceDictionary Source="pack://application:,,,/SimpleDialogs;component/Controls/Design/SimpleDialogs.xaml" />
```
  
... to your application resources and you are good to go!