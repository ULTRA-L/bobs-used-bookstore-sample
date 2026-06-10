# Next Steps

## Issues resolved
- Transformed Bookstore.Domain.csproj to net8.0
- Transformed Bookstore.Data.csproj to net8.0
- Transformed Bookstore.Web.csproj to net8.0
- Transformed Bookstore.Cdk.csproj to net8.0
- Transformed Bookstore.Domain.Tests.csproj to net8.0

## Summary

The transformation appears to have completed successfully. No build errors were detected across any of the projects in the solution:

- `Bookstore.Data`
- `Bookstore.Domain.Tests`
- `Bookstore.Cdk`
- `Bookstore.Web`
- `Bookstore.Domain`

The steps below outline how to validate, test, and deploy the migrated solution.

---

## 1. Restore Dependencies

Run a full NuGet package restore to ensure all dependencies are resolved correctly in the new target framework:

```bash
dotnet restore
```

Review the output for any warnings related to package compatibility or version conflicts. If any packages reference `net4x` or other legacy target frameworks, consider finding cross-platform compatible alternatives on [NuGet](https://www.nuget.org/).

---

## 2. Build the Solution

Perform a full solution build to confirm there are no compilation issues:

```bash
dotnet build --configuration Release
```

Address any warnings that surface during the build, particularly those related to nullable reference types, deprecated APIs, or platform-specific code paths.

---

## 3. Run Unit Tests

Execute the test project to verify that existing logic behaves correctly after migration:

```bash
dotnet test app/Bookstore.Domain.Tests/Bookstore.Domain.Tests.csproj --configuration Release --verbosity normal
```

Review the test output for:
- Any failing tests that may indicate behavioral regressions introduced during migration.
- Skipped tests that may need to be re-enabled or updated for the new framework.

---

## 4. Validate the Web Application Locally

Run the `Bookstore.Web` project locally to confirm the application starts and functions as expected:

```bash
dotnet run --project app/Bookstore.Web/Bookstore.Web.csproj --configuration Release
```

Manually verify the following:
- The application starts without runtime exceptions.
- Database connectivity through `Bookstore.Data` is functioning (check connection strings in `appsettings.json`).
- Core application routes and pages load correctly.
- Any authentication or authorization flows work as expected.

---

## 5. Validate Data Layer

If the project uses Entity Framework Core, verify that migrations are up to date and compatible with the new framework version:

```bash
dotnet ef migrations list --project app/Bookstore.Data/Bookstore.Data.csproj
```

If migrations are out of sync or missing, generate a new migration:

```bash
dotnet ef migrations add PostMigrationValidation --project app/Bookstore.Data/Bookstore.Data.csproj
```

Apply pending migrations against your target database:

```bash
dotnet ef database update --project app/Bookstore.Data/Bookstore.Data.csproj
```

---

## 6. Review the CDK Project

The `Bookstore.Cdk` project likely defines infrastructure. Review it to ensure:
- All resource definitions are compatible with the updated runtime (e.g., Lambda runtimes, EC2 configurations, or Elastic Beanstalk platform versions now target a supported .NET version).
- Any hardcoded framework monikers (e.g., `netcoreapp3.1`, `net5.0`) have been updated to match the new target framework in the application projects.

Synthesize the CDK stack to validate the infrastructure definition:

```bash
cdk synth
```

Review the synthesized CloudFormation template for any inconsistencies.

---

## 7. Deploy the Application

Once all validation steps above pass, deploy using the CDK project:

```bash
cdk deploy
```

After deployment, perform a smoke test against the deployed environment to confirm the application is operating correctly in the target environment.