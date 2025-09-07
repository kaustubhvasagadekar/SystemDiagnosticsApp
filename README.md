# System Diagnostics App

A simple yet powerful diagnostics tool for Windows to monitor system performance, analyze resource usage, and capture detailed ETW traces.

## Features

-   **Real-time Monitoring:** Keep an eye on CPU usage and available memory in real-time.
-   **Diagnostic Reports:** Generate on-demand diagnostic reports with a basic analysis of your system's health.
-   **ETW Tracing:** Capture detailed system-wide performance data using Event Tracing for Windows (ETW). This is ideal for in-depth analysis of performance issues.
-   **Self-Contained:** The application can be built into a single, self-contained executable that doesn't require any external dependencies (other than the .NET runtime, if not self-contained).

## Requirements

-   Windows 10 or later.
-   .NET 8.0 SDK (for building and running from source).
-   **[Optional]** Windows Performance Toolkit: Required for the ETW tracing feature. This can be installed as part of the Windows ADK.

## How to Build

To build the application into a single, self-contained executable, run the `build.bat` script.

```batch
build.bat
```

The executable will be located in `SystemDiagnosticsApp/bin/Release/net8.0-windows/win-x64/publish/`.

Alternatively, you can use the .NET CLI:

```bash
cd SystemDiagnosticsApp
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true
```

## How to Run

You can run the application in two ways:

1.  **From the published executable:** After building the project, simply run the `SystemDiagnosticsApp.exe` file.
2.  **From source:** Use the `run.bat` script or run the following command in the root directory:

```bash
dotnet run --project SystemDiagnosticsApp/SystemDiagnosticsApp.csproj
```

**Note:** For ETW tracing to work, you must run the application as an administrator.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
