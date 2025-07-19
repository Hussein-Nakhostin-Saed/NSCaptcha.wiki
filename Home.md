# 🛡️ NSCaptcha: A Modern and Lightweight CAPTCHA Library for .NET

## 📌 Overview

**NSCaptcha** is an open-source, lightweight CAPTCHA library designed to enhance form security and prevent automated bot access in .NET applications. It offers seamless integration with ASP.NET Core, WPF, and other .NET-based projects, enabling developers to easily implement customizable CAPTCHA challenges.

## 🚀 Key Features

- **Easy Installation:** Available via NuGet with a single command.  
- **Full Customization:** Configure fonts, colors, noise levels, and complexity of the CAPTCHA images.  
- **.NET Compatibility:** Supports ASP.NET Core, WPF, and a wide range of .NET frameworks.  
- **Robust Security:** Secure CAPTCHA generation and validation mechanisms to prevent bypassing.  
- **Cross-Platform Support:** Compatible with various operating systems and containerized environments like Docker.

## ⚙️ Installation & Usage

### Installing via NuGet

```bash
dotnet add package NSCaptcha --version 1.0.7
```

### Register the services in Program.cs or Startup.cs in lower versions
```csharp
builder.Services.AddDataProtection()
    .SetApplicationName("<Your App Name>")
    .PersistKeysToFileSystem(new DirectoryInfo(Path.Combine("<File Location In System>")));
builder.Services.AddMemoryCache();

captchaBuilder.AddCaptcha(new CaptchaOptions(new TimeSpan(0, 0, 30)))
    .AddCaptchaTokenEncryptionService<DefaultDataProtectionService>()
    .AddCaptchaTokenSerializer<InCookieCaptchaTokenSerializer>()
    .AddCaptchaTokenCacheService<InMemoryCaptchaTokenCacheService>()
    .Build();
```

### Generating CAPTCHA via API

```csharp
[Route("api/captcha/create")]
[ApiController]
public class CreationController : ControllerBase
{
    private readonly ICaptchaServices _captchaService;
    public CreationController(ICaptchaServices captchaService)
    {
        _captchaService = captchaService;
    }

    [Route("image")]
    [HttpGet]
    public async Task<FileContentResult> GetImage()
    {
        var captcha = _captchaService.Create();
        return new FileContentResult(captcha.Image, "image/png");
    }
}
```

### 📚 Comprehensive Documentation
For detailed guides, advanced examples, and full documentation, please visit the official project website:

👉 [hussein-nakhostin-saed.github.io](https://hussein-nakhostin-saed.github.io)

### 🔗 Useful Links
[NSCaptcha GitHub Repository](https://github.com/Hussein-Nakhostin-Saed/NSCaptcha)
[NSCaptcha NuGet Package](https://www.nuget.org/packages/NSCaptcha)
[Hussein Nakhostin's Dev.to Profile](https://dev.to/hussein_nakhostin_f9aa5b1)

### 💬 Contribution & Support
To report bugs, request features, or contribute to the project, please use the GitHub Issues page. Pull requests are welcome and appreciated to help improve NSCaptcha.