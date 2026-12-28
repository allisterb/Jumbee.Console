# Contributing to Jumbee.Console

## Clone with submodules

The library depends on forks of several libraries (ConsoleGUI, Spectre.Console and a few others) that live under `ext/` as git submodules.

    git clone --recurse-submodules https://github.com/allisterb/Jumbee.Console

Or from an existing clone:
    git submodule update --init --recursive

## Build

    .\build.cmd     # Windows
    ./build         # Linux/macOS

With no target that builds the four packable libraries — `Jumbee.Console`, `.Documents`, `.Snapshot` and `.Mesh` — and
nothing else. A target picks something bigger or narrower, using the same names `examples.cmd` / `examples.sh` use
to *run* them:

    .\build.cmd examples        # every example app
    .\build.cmd wolf3d          # just one
    .\build.cmd all             # libraries, then every example app
    .\build.cmd --help          # the full list

Add `--verify` to run each demo's headless smoke check after building it, failing if any does not pass. Anything
else is handed to `dotnet build`, so `./build examples -v n` works. To build the whole solution directly:

    dotnet build src/Jumbee.Console.sln

You'll' need the .NET 10 SDK.

## Test

The first-party test suite is an xUnit project:

    dotnet test tests/Jumbee.Console.Tests/Jumbee.Console.Tests.csproj

Or run everything in the solution with `dotnet test src/Jumbee.Console.sln`.

## Where 

- `src/` contains the main library code, and it's where most changes will land.
- `ext/` contains third-party code the libraries are built with. Some of it is submodules and some is ordinary folders, and that decides where a PR goes: see [Changes under `ext/`](#changes-under-ext). Raise an issue before changing anything there.
- Match the surrounding style: 4-space indentation, `#region` grouping, and the public → internal → protected → private member ordering the files already use. Target .NET 10 / C# 14.

The architecture (how the ConsoleGUI layout engine and the Spectre.Console rendering pipeline are bridged, plus other core design points) is written up under [docs/internal](docs/internal/). Read that before attempting a large change.

## Pull requests

- Keep a PR focused on one thing.
- Say what you changed, why, and how you tested it.
- New public API should carry XML-doc comments and, where it makes sense, a snapshot test (see the `Jumbee.Console.Snapshot` package and the existing tests).

### Changes under `ext/`

These are ordinary folders in this repo, so change them in a normal PR here:

- `ColorCode.Core`
- `Mermaider`
- `RazorConsole.Core.Syntax`
- `Vezel.Cathode.AnsiControlSequenceBuilder`

These are submodules, each pointing at a fork with its own repo:

- [`C-sharp-console-gui-framework`](https://github.com/allisterb/C-sharp-console-gui-framework)
- [`ConsolePlot`](https://github.com/allisterb/ConsolePlot)
- [`NTokenizers.Extensions.Spectre.Console`](https://github.com/allisterb/NTokenizers.Extensions.Spectre.Console)
- [`spectre.console`](https://github.com/allisterb/spectre.console)
- [`VtNetCore`](https://github.com/allisterb/VtNetCore)

This repo records only which commit of each submodule to use, so a PR here can't include changes to their files. Changing one takes two PRs:

1. Open a PR against the fork, based on its `jumbee-console` branch. GitHub preselects a different base branch, and may preselect the original upstream repo, so check both. Link the PR to the issue in this repo.
2. Once that is merged, open a PR here that moves the submodule to the merged commit. One PR can move several submodules.

For step 2, using `ConsolePlot` as the example:

    git -C ext/ConsolePlot fetch https://github.com/allisterb/ConsolePlot.git jumbee-console
    git -C ext/ConsolePlot checkout FETCH_HEAD
    git add ext/ConsolePlot

Always point at a commit that is on the fork's `jumbee-console` branch. A commit that exists only in your own fork, or that was squashed or rebased when the PR was merged, can break a fresh clone.
