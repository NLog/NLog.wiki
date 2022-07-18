Render the posted body, e.g. FORM or Ajax POST 

> Platforms Supported: **All**. Note the special requirement for ASP.NET Core 3

> Introduced in NLog Web.AspNetCore 4.8.1 & NLog.Web 4.8.1

## Configuration Syntax
```
${aspnet-request-posted-body}
```

Render example: `{username:xyz,password:xyz}`

## Parameters:

- **MaxContentLength** - Max size in bytes of the body. 
   - Skip logging of the body when larger.
   -  Default 30720 Bytes = 30 KiB 
   - (0 = No limit, -1 = No Buffer Limit). 
   - Introduced in NLog.Web  4.8.2 + NLog.Web.AspNetCore 4.8.2

## Remarks

- Will re-read the input stream and will restore the position before reading (if allowed)

### ASP.NET Core 3


For ASP.NET Core 3 you need:

- NLog.Web.AspNetCore 5.1.0+
- This code in `Configure` method of `Startup` class:

     ```c#
    // needed for  ${aspnet-request-posted-body} with an API Controller.
    // The options default to only logging a maximum of 30KB, since above that the ASP.NET Core framework
    // uses a temporary file on disk instead of a memory buffer.  
    // Also, only content types starting with ‘text/‘, or those ending with ‘xml’, ‘html’, ‘json’, or content types
    // that have the word ‘charset’ are logged, since we desire to log strings and not binary content
    // Those can be overridden in the options if necessary.  But typically the default options should be adequate.
    app.UseMiddleware<NLog.Web.NLogRequestPostedBodyMiddleware>
        (new NLog.Web.NLogRequestPostedBodyMiddlewareOptions());
     ```

- Full Example:
    ```c#
    public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
    {
        if (env.IsDevelopment())
        {
            app.UseDeveloperExceptionPage();
        }
        else
        {
            app.UseExceptionHandler("/Home/Error");
            // The default HSTS value is 30 days. You may want to change this for production scenarios, see https://aka.ms/aspnetcore-hsts.
            app.UseHsts();
        }
        app.UseHttpsRedirection();
        app.UseStaticFiles();
        app.UseRouting();
        app.UseAuthorization();

        // needed for  ${aspnet-request-posted-body} with an API Controller.
        app.UseMiddleware<NLog.Web.NLogRequestPostedBodyMiddleware>(
            new NLog.Web.NLogRequestPostedBodyMiddlewareOptions());

        app.UseEndpoints(endpoints =>
        {
            endpoints.MapControllerRoute(
                name: "default",
                pattern: "{controller=Home}/{action=Index}/{id?}");
        });
    ```
- Available Properties on NLogRequestPostedBodyMiddlewareOptions
  - int MaxContentLength
    - The maximum request posted body that will be captured.  Defaults to 30 KB.  
    - HttpRequest.EnableBuffer() is documented as using memory buffer until 30 KB, then this will use temp files on disk, which could have a performance impact.

  - IList < KeyValuePair < string, string > > AllowContentTypes
    - The Key is the prefix value such as ‘text’.  
    - The Value is the suffix value such as ‘html’.  
    - The default contents of this property are:
       - ‘application’, ’json’
       - ‘application’, ’xml’
       - ‘application, ’json’
       - ‘text, ’’
       - ‘’, ’charset’
   - Predicate < HttpContext > ShouldCapture 
       - By default this method returns true if
         - The content length is not null and is <= MaxContentLength
         - The content type must match one of the entries in the AllowContentTypes List.  
         - For a match the ContentType must StartsWith the Key, case insensitive, and also have an IndexOf the Value, case insensitive.
         - An empty string for the Key or for the Value acts as a wildcard match.
         - The method has the HttpContext as the parameter, so a user wishing to override this property should have all the properties required to implement an override.
