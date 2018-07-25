ASP.NET Core 라이브러리에는 기본적으로 3가지 스테이징 환경이 있다.
Development, Staging, Production

이를 적용하는 방법에는 여러가지가 있지만, 우선 윈도우에 한정해서 살펴보자.

### 1. System의 환경 변수를 이용하여 호스팅 환경 설정
~~~
setx ASPNETCORE_ENVIRONMENT "Development"
setx ASPNETCORE_ENVIRONMENT "Development" /M
// /M은 시스템변수로 설정
~~~



### 2. CommandLine Argument를 이용하여 호스팅 환경 설정
WebHostBuilder CommandLine Argument를 제공해서 호스팅 환경을 지정 하려면 Microsoft.Extensions.Configuration.CommandLine 패키지의 ConfigurationBuilder클래스의 AddCommandLine() Extension Method를 사용해야 한다.
~~~cs
var config = new ConfigurationBuilder()  
    .AddCommandLine(args)
    .Build();

var host = new WebHostBuilder()  
    .UseConfiguration(config)
    // ...
~~~


### 3. 사용자 지정 호스팅 환경 추가 및 설정
개발에 있어서, 내/외부 를 구분하여 개발할 경우가 있는데,
예를 들어
Local, Test, TestExternal등의 환경을 추가한다던지, Developement가 아닌 DEV, STAGE, LIVE등으로 변경하고 싶은 경우가 있다.

IHostingEnvironment인터페이스를 확장하여 가능하다.

~~~cs
    public static class StagingEnvironment
    {
        public const string Development = "Development";
        public const string Staging = "Staging";
        public const string Production = "Production";

        public const string LOCAL = "LOCAL(Development)";
        public const string DEV = "DEV(Development)";
        public const string STAGE = "STAGE(Staging)";
        public const string STAGEExternal = "STAGE External(Staging)";
        public const string TEST = "TEST(Staging)";
        public const string TESTExternal = "TEST External(Staging)";
        public const string LIVE = "LIVE(Production)";
    }

    public static class EnvironmentExtensions
    {
        public static bool IsLOCAL(this IHostingEnvironment env)
        {
            return env.IsEnvironment(StagingEnvironment.LOCAL);
        }

        public static bool IsDEV(this IHostingEnvironment env)
        {
            return env.IsEnvironment(StagingEnvironment.DEV);
        }

        public static bool IsSTAGE(this IHostingEnvironment env)
        {
            return env.IsEnvironment(StagingEnvironment.STAGE);
        }

        public static bool IsSTAGEExternal(this IHostingEnvironment env)
        {
            return env.IsEnvironment(StagingEnvironment.STAGEExternal);
        }

        public static bool IsTEST(this IHostingEnvironment env)
        {
            return env.IsEnvironment(StagingEnvironment.TEST);
        }

        public static bool IsTESTExternal(this IHostingEnvironment env)
        {
            return env.IsEnvironment(StagingEnvironment.TESTExternal);
        }

        public static bool IsLIVE(this IHostingEnvironment env)
        {
            return env.IsEnvironment(StagingEnvironment.LIVE);
        }
    }
~~~

위 코드를 해당 프로젝트에 바로 넣을 수도 있겟으나, DLL로 따로 빼면 다른 프로젝트에서도 사용할 수 있으므로 분리하는 것을 추천한다.


이렇게 정의된 환경은 코드내에서
~~~cs
if (env.IsDevelopment () || env.IsTEST ()) 
{ 
        app.UseDeveloperExceptionPage (); 
        // ...
}
~~~

실행은
LaunchSettings.json을 통해서 적용가능하다.
물론 ASP.NET Core에서는 ASPNETCORE_ENVIRONMENT 환경변수를 통하여도 컨트롤 가능하긴 하지만
로컬개발환경에서(개발자PC) 소스코드 변경사항이 있을때마다 실행해주는 불편함을 덜어주기도 한다.

~~~
{
    "$schema": "http://json.schemastore.org/launchsettings.json",
    "iisSettings": {
        "windowsAuthentication": false,
        "anonymousAuthentication": true,
        "iisExpress": {
            "applicationUrl": "http://localhost:59097",
            "sslPort": 44371
        }
    },
    "profiles": {
        "IIS Express": {
            "commandName": "IISExpress",
            "launchBrowser": true,
            "launchUrl": "api/values",
            "environmentVariables": {
                "ASPNETCORE_ENVIRONMENT": "Development"
            }
        },
        "LOCAL": {
            "commandName": "Project",
            "launchBrowser": true,
            "launchUrl": "api/values",
            "applicationUrl": "https://localhost:5000;http://localhost:5001",
            "environmentVariables": {
                "ASPNETCORE_ENVIRONMENT": "Local"
            }
        },
        "DEV": {
            "commandName": "Project",
            "launchBrowser": true,
            "launchUrl": "api/values",
            "applicationUrl": "https://localhost:5000;http://localhost:5001",
            "environmentVariables": {
                "ASPNETCORE_ENVIRONMENT": "Development"
            }
        },
        "STAGE": {
            "commandName": "Project",
            "launchBrowser": true,
            "launchUrl": "api/values",
            "applicationUrl": "https://localhost:5000;http://localhost:5001",
            "environmentVariables": {
                "ASPNETCORE_ENVIRONMENT": "Staging"
            }
        },
        "TEST": {
            //dotnet run -c Debug --launch-profile TEST
            "commandName": "Project",
            "launchBrowser": true,
            "launchUrl": "api/values",
            "applicationUrl": "https://localhost:5000;http://localhost:5001",
            "environmentVariables": {
                "ASPNETCORE_ENVIRONMENT": "Test"
            }
        }
    }
}
~~~

이렇게 설정되었다면 아래와 같이 실행 할 수 있다.
~~~
dotnet run -c Debug --launch-profile TEST
~~~

위에서 잠깐 나왔지만 코드 수정후 매번 빌드할 필요 없이 dotnet watch 명령어를 통하여 실행하면 코드 수정이 되면 자동으로 빌드 된다
~~~
Microsoft Windows [Version 10.0.14393]
(c) 2016 Microsoft Corporation. All rights reserved.

C:\SrcRepo\Git\exthod.git\APIGateway2\APIGateway>dotnet watch run -c Debug --launch-profile TEST
watch : Started
Startup.cs(33,21): error CS1061: 'IHostingEnvironment'에는 'IsTest'에 대한 정의가 포함되어 있지 않고, 'IHostingEnvironment' 형식의 첫 번째 인수를 허용하는 확장 메서드 'IsTest'이(가) 없습니다. using 지시문 또는 어셈블리 참조가 있는지 확인하 세요. [C:\SrcRepo\Git\exthod.git\APIGateway2\APIGateway\APIGateway.csproj]

빌드하지 못했습니다. 빌드 오류를 수정하고 다시 실행하세요.
watch : Exited with error code 1
watch : Waiting for a file to change before restarting dotnet...
watch : Started
C:\SrcRepo\Git\exthod.git\APIGateway2\APIGateway\Properties\launchSettings.json의 시작 설정을 사용하는 중...
Hosting environment: Test
Content root path: C:\SrcRepo\Git\exthod.git\APIGateway2\APIGateway
Now listening on: https://localhost:5000
Now listening on: http://localhost:5001
Application started. Press Ctrl+C to shut down.
~~~
