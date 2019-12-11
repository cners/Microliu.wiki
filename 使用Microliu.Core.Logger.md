本教程适用于 ASP.NET Core 3.0+

### # 0.创建一个ASP.NET Core 项目
In Visual Studio 2019.

### # 1.添加NuGet包依赖
Install the latest:
* Microliu.Core.Logger 1.0.2+

支持.NET Core 2.2

使用：
再安装一下Exceptionless.AspNetCore(4.3.2027)
 app.UseExceptionless(Configuration);
 services.AddTransient&lt;ILogger, Logger&gt;();
appSettings.json中新增
 "Exceptionless": {
    "ApiKey": ""
    "ServerUrl": "http://ip:port"
  }