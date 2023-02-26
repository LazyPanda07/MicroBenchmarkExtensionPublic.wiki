## Usage
Video demonstration: [link](https://youtu.be/1FLnIwqtrEQ)
* If your function created in Blueprints or marked ```UFUNCTION(BlueprintCallable)``` you can find it in ```Benchmark Function```
![image](https://user-images.githubusercontent.com/40473939/221380486-d2d15d28-0200-4c90-afe2-699655e193d4.png)
* Now just select your function and fill parameters  
![image](https://user-images.githubusercontent.com/40473939/221380547-88d338a0-cb6e-483a-b919-26bf6b946c3a.png)
* After this you can see calculation time of your function in log  
![image](https://user-images.githubusercontent.com/40473939/221380598-b10fc2fe-0b7e-4202-a842-4703b6a8a732.png)

## C++ Setup
In your *.Build.cs file add plugin dependency
```
PublicDependencyModuleNames.Add("MicroBenchmarkExtension");
```

## C++ Usage
First of all you need to include this file to use benchmark logging  
```#include "FunctionExecutionTimeLogger.h"```  
Now you have all of these macros to benchmark
* ```LOG_EXECUTION_TIME(tag, function) - LOG_EXECUTION_TIME(SomeTag, call(firstParameter, secondParameter))```
* ```LOG_EXECUTION_TIME_WITH_EDGE_TIME(tag, edgeTime, function) - LOG_EXECUTION_TIME_WITH_EDGE_TIME(SomeTag, 0.2, call(firstParameter, secondParameter))```
* ```LOG_FUNCTION_EXECUTION_TIME() - LOG_FUNCTION_EXECUTION_TIME()```
* ```LOG_FUNCTION_EXECUTION_TIME_WITH_EDGE_TIME(edgeTime) - LOG_FUNCTION_EXECUTION_TIME_WITH_EDGE_TIME(0.2)```
* ```LOG_FUNCTION_EXECUTION_TIME_WITH_TAG(tag) - LOG_FUNCTION_EXECUTION_TIME_WITH_TAG(SomeTag)```
* ```LOG_FUNCTION_EXECUTION_TIME_WITH_TAG_WITH_EDGE_TIME(tag, edgeTime) - LOG_FUNCTION_EXECUTION_TIME_WITH_TAG_WITH_EDGE_TIME(SomeTag, 0.2)```

## Release Setup
If you want to benchmark your code in shipping mode you can do this with next steps:
* In your *.Target.cs file add two lines
```
bOverrideBuildEnvironment = true;
GlobalDefinitions.Add("MICRO_BENCHMARK_EXTENSION_SHIPPING=1");
```
* Now you can locate logs files in your build folder(```'YourGameName'/Binaries/'Platform'/Logs/```)

## Notes
Pure functions not yet supported
