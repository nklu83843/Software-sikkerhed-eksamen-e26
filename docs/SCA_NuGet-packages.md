```
# 2\. Fiks den KRITISKE Zip-slip sårbarhed i NuGet.Packaging 
dotnet add package NuGet.Packaging  

# 3\. Fiks ReDoS og DoS i runtime-pakkerne 
dotnet add package System.Text.RegularExpressions 
dotnet add package System.Text.Json 
dotnet add package System.Formats.Asn1 
dotnet add package System.Net.Http 

# 4\. Fiks SQLite native motoren 
dotnet add package SQLitePCLRaw.lib.e_sqlite3 


# Lås System.\* pakkerne til de stabile og patchede .NET 8 versioner: 
dotnet add WebGoat.NET/WebGoat.NET.csproj package System.Text.Encodings.Web --version 8.0.0 
dotnet add WebGoat.NET/WebGoat.NET.csproj package System.Text.Json --version 8.0.5 
dotnet add WebGoat.NET/WebGoat.NET.csproj package System.Formats.Asn1 --version 8.0.1 
dotnet add WebGoat.NET/WebGoat.NET.csproj package System.IO.Pipelines --version 8.0.0 
dotnet add WebGoat.NET/WebGoat.NET.csproj package Microsoft.Bcl.AsyncInterfaces --version 8.0.0 
# Lås NuGet.Packaging til den korrekte .NET Core/netstandard kompatible udgave: 
dotnet add WebGoat.NET/WebGoat.NET.csproj package NuGet.Packaging --version 6.13.1 
# Sikr at SQLite-motoren er på den patchede udgave uden sårbarheder: 
dotnet add WebGoat.NET/WebGoat.NET.csproj package SQLitePCLRaw.lib.e_sqlite3 --version 2.1.10


dotnet add WebGoat.NET.Tests/WebGoat.NET.Tests.csproj package System.Text.Encodings.Web --version 8.0.0 
dotnet add WebGoat.NET.Tests/WebGoat.NET.Tests.csproj package System.Text.Json --version 8.0.5 
dotnet add WebGoat.NET.Tests/WebGoat.NET.Tests.csproj package System.Formats.Asn1 --version 8.0.1 
dotnet add WebGoat.NET.Tests/WebGoat.NET.Tests.csproj package System.IO.Pipelines --version 8.0.0 
dotnet add WebGoat.NET.Tests/WebGoat.NET.Tests.csproj package Microsoft.Bcl.AsyncInterfaces --version 8.0.0 
dotnet add WebGoat.NET.Tests/WebGoat.NET.Tests.csproj package NuGet.Packaging --version 6.13.1


# 1. Genopret og byg løsningen 
dotnet clean 
dotnet build 
# 2. Afvikl enhedstests (alle 22 xUnit-tests skal være grønne) 
dotnet test 
# 3. Kør sårbarhedsscanningen igen (Software Supply Chain audit) 
dotnet list package --vulnerable --include-transitive
```