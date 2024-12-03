# Fhi.HelseId.Worker instructions for use

## Setup in your application

The assumption is that you have some kind of asp.net core background process, and that you have enabled a StartUp file. 

The Startup file is not strictly necessary, but it looks nicer that way:

```cs
public static IHostBuilder CreateHostBuilder(string[] args) =>
    Host.CreateDefaultBuilder(args)
    .ConfigureWebHostDefaults(webBuilder =>
    {
        webBuilder.UseStartup<Startup>();
    })
    .ConfigureServices(services =>
    {
        services.AddHostedService<Worker>();
    });
```

In the startup file, all you need to do is:

```cs
public class Startup
    {
        private WorkerSetup WorkerSetup { get; }

        public Startup(IConfiguration config)
        {
            WorkerSetup = new WorkerSetup(config);
        }

        public void ConfigureServices(IServiceCollection services)
        {
            WorkerSetup.ConfigureServices(services,"nextApi");
        }

        public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
        {
        }
    }
```

The ```WorkerSetup``` class comes from the Fhi.HelseId.Worker package.

## Implementing the worker

The code could look like this:
```cs
public class Worker : BackgroundService
    {
        private readonly ILogger<Worker> logger;
        private readonly HttpClient apiClient; // alt 1
        private readonly NextApiService nextService; // alt 2

        public Worker(ILogger<Worker> logger, IHttpClientFactory factory)
        {
            this.logger = logger;
            apiClient = factory.CreateClient("nextApi");
            nextService = new NextApiService(apiClient);
        }

        protected override async Task ExecuteAsync(CancellationToken stoppingToken)
        {
            while (!stoppingToken.IsCancellationRequested)
            {
                // Do your work here
                var result1 = await apiClient.GetSomething();
                // or here
                var result2 = await nextService.GetSomething();
            }
        }
    }    
```
The example show two ways of using it, either using the HttpClient directly, or using it through a service.  The service may be implemented using e.g. [Refit](https://www.nuget.org/packages/Refit/).  In either case, the setup done earlier ensures the httpclient you get back from the factory already have the token management needed.  There is no need to do any more with headers and the like.

The key "nextApi" is just a chosen string you use to ensure the setup and the worker uses the same httpclient client. It can be anything. 

## Configuration settings

You need to add a HelseIdWorkerKonfigurasjon section to the appsettings file.  It can look like:

```json
"HelseIdWorkerKonfigurasjon": {
    "Authority": "https://helseid-sts.test.nhn.no/connect/token",
    "ClientId": "whatyougetfromHelseId",
    "ClientSecret": "whatyougetfromHelseId",
    "Apis": [
      {
        "Name": "nextApi",
        "Url": "https://test-nextApi.fhi.no",
        "Scope": "fhi:nextApi/api"
      }
    ]
  }
```


