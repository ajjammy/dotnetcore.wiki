[.NET Core CLI Document](https://docs.microsoft.com/en-us/dotnet/core/tools/?tabs=netcore2x)

## คำสั่งที่ใช้บ่อยๆ
+ `$dotnet --version` ตรวจสอบ version ของ .NET Core
+ `$dotnet new [template]` เช่น `$dotnet new web`
+ `$dotnet restore` 

   ใน .NET Core 2.x ถูกรวมไปเป็นส่วนหนึ่งของ `$dotnet build` และ `$dotnet run`
+ `$dotnet build` 
+ `$dotnet run`
+ `$dotnet test` สั่งรันการทดสอบ
+ `$dotnet publish`

  เช่น `dotnet publish --framework netcoreapp1.1 --runtime osx.10.11-x64`
+ `$dotnet add package` เพิ่ม Package เข้าไปใน project

  เช่น `dotnet add package xnit`
+ `$dotnet add reference` เพิ่ม reference project อื่นเข้าไปใน project

  เช่น `dotnet add package ../src/dotne-core-2x/dotne-core-2x.csproj`