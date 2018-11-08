# New Project

* Create a new `ASP.NET Core Web Application` in Visual Studio
* In the wizard, select `.NET Core` and `ASP.NET Core 2.0` from the top dropdowns
* Select `Web Api`

# Configuring Services

Since large applications could potentially contain many services, this implementation uses extension methods for each configuration.
* Create a folder called `Extensions` in the project
* Create a class within the folder called `ServiceExtensions`

```c#
using Microsoft.Extensions.DependencyInjection;

namespace AccountOwnerServer.Extensions
{
    public static class ServiceExtensions
    {
    }
```

# CORS Configuration

The code below uses only the basic settings for adding the CORS policy, allowing any origin, method, and header.

You can be more restrictive with those settings if you want. Instead of the `AllowAnyOrigin()` which allows requests from any source, you could use the `WithOrigins("http://www.something.com")` which will allow requests just from the specified source. Also, instead of `AllowAnyMethod()` that allows all HTTP methods,  you can use `WithMethods("POST", "GET")` that will allow only specified HTTP methods. Furthermore, you can make the same changes for the `AllowAnyHeader()` method by using, for example, the `WithHeaders("accept", "content-type")` method to allow only specified headers.

Add the following code to `ServiceExtensions`:

```c#
public static void ConfigureCORS(this IServiceCollection services)
        {
            services.AddCors(options =>
            {
                options.AddPolicy("CorsPolicy",
                    builder => builder.AllowAnyOrigin()
                    .AllowAnyMethod()
                    .AllowAnyHeader()
                    .AllowCredentials());
            });
        }
```


# IIS Configuration

Configuring an IIS integration will assist with deployment to IIS.

We do not initialize any of the properties inside the options because we are just fine with the default values.

```c#
public static void ConfigureIISIntegration(this IServiceCollection services)
        {
            services.Configure<IISOptions>(options =>
            {

            });
        }
```


# Editing Startup To Add Services and Middleware

```c#
// This method gets called by the runtime. Use this method to add services to the container.
        public void ConfigureServices(IServiceCollection services)
        {
            services.ConfigureCORS();

            services.ConfigureIISIntegration();

            services.AddMvc().SetCompatibilityVersion(CompatibilityVersion.Version_2_1);
        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app, IHostingEnvironment env)
        {
            if (env.IsDevelopment())
            {
                app.UseDeveloperExceptionPage();
            }

            app.UseCors("CorsPolicy");

            app.UseForwardedHeaders(new ForwardedHeadersOptions
            {
                ForwardedHeaders = ForwardedHeaders.All
            });

            // Will get route to index.html of Vue application.
            app.Use(async (context, next) =>
            {
                await next();

                if(context.Response.StatusCode == 404 
                    && !Path.HasExtension(context.Request.Path.Value))
                {
                    context.Request.Path = "index.html";
                    await next();
                }
            });

            app.UseStaticFiles();

            app.UseMvc();
        }
    }
```

