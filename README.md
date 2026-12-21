# ci-cd-hub

Reusable GitHub Actions building blocks for .NET applications (class libraries and ASP.NET Core web apps).

## Reusable workflows (`.github/workflows`)

Call these from a job with `uses:`. They run as their own job.

| Workflow | What it does |
| --- | --- |
| `dotnet-build-test.yml` | Setup .NET, restore, build (version from the tag), run tests, optional coverage. |
| `dotnet-nuget-pack.yml` | Setup .NET, restore, build, `dotnet pack` (version from the tag), upload the `.nupkg` as an artifact, optional push to a feed. |

## Composite actions (`.github/actions`)

Use these as steps inside your own job.

| Action | What it does |
| --- | --- |
| `dotnet-setup` | Installs the .NET SDK. Turns NuGet caching on only when `packages.lock.json` files exist. |
| `dotnet-restore` | `dotnet restore` for a project, solution or folder. |
| `dotnet-build` | `dotnet build`, with an optional `version`. |
| `dotnet-test` | `dotnet test` with TRX results and optional coverage. |
| `dotnet-pack` | `dotnet pack` into `artifacts/packages`. `force-packable: 'true'` is needed for ASP.NET Core projects. |
| `version-from-tag` | Turns a tag such as `v1.2.3` into `1.2.3`. |
| `nuget-push` | `dotnet nuget push` to a feed. |
| `powershell-run` | Runs a PowerShell script. |

## Example: release on a version tag

```yaml
name: Release

on:
  push:
    tags:
      - 'v*.*.*'

permissions:
  contents: read

jobs:
  build-and-test:
    uses: aik0n/ci-cd-hub/.github/workflows/dotnet-build-test.yml@main
    with:
      dotnet-version: '8.0.x'
      project-path: './WebApp'
      test-project-path: './Tests/WebApp.Tests.Unit/WebApp.Tests.Unit.csproj'

  nuget-pack:
    needs: build-and-test
    uses: aik0n/ci-cd-hub/.github/workflows/dotnet-nuget-pack.yml@main
    with:
      dotnet-version: '8.0.x'
      project-path: './WebApp/WebApp.csproj'
      force-packable: true          # only for ASP.NET Core projects
      # push-package: true          # to publish as well
    # secrets:
    #   nuget-api-key: ${{ secrets.NUGET_API_KEY }}
```

## Example: using the actions as steps

```yaml
steps:
  - uses: actions/checkout@v4
  - id: version
    uses: aik0n/ci-cd-hub/.github/actions/version-from-tag@main
  - uses: aik0n/ci-cd-hub/.github/actions/dotnet-setup@main
    with:
      dotnet-version: '8.0.x'
  - uses: aik0n/ci-cd-hub/.github/actions/dotnet-restore@main
    with:
      project-path: './src/MyLib/MyLib.csproj'
  - uses: aik0n/ci-cd-hub/.github/actions/dotnet-build@main
    with:
      project-path: './src/MyLib/MyLib.csproj'
      version: ${{ steps.version.outputs.version }}
  - uses: aik0n/ci-cd-hub/.github/actions/dotnet-pack@main
    with:
      project-path: './src/MyLib/MyLib.csproj'
      version: ${{ steps.version.outputs.version }}
```

## Notes

- Workflows and actions are referenced with `@main`. For stricter stability, pin a tag or a commit SHA instead, as the [GitHub documentation on reusing workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows) recommends.
- `actions/setup-dotnet` caching needs `packages.lock.json` files ([Building and testing .NET](https://docs.github.com/en/actions/use-cases-and-examples/building-and-testing/building-and-testing-net)). Generate them with `<RestorePackagesWithLockFile>true</RestorePackagesWithLockFile>` to enable caching.
- Secrets are not passed to reusable workflows automatically. Pass `nuget-api-key` explicitly, or use `secrets: inherit`.
