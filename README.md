# Developing Quarkus Extensions

In this workshop you will turn a small Java library into a reusable
Quarkus extension. Follow the hands-on labs to explore build steps, build
items, CDI integration, runtime configuration, recorders, synthetic beans
and extension tests.

## Requirements

- JDK 25 (both `java -version` and `mvn -version` must show Java 25).
- Maven 3.9.16 or later.
- Git and a Java IDE.
- Internet access on the first build to download Maven dependencies.

This project uses Quarkus 4.0.2 and Java 25 settings.
The Maven parent artifact is `dev.demo:workshop-quarkus-extensions`.

## Get the repository

Clone the GitHub repository so that the checkpoint tags are available:

```bash
git clone https://github.com/petervelychko/workshop-quarkus-extensions.git
cd workshop-quarkus-extensions
```

If you received an archive instead, extract it with its hidden *.git*
directory intact and open a terminal at the repository root.

## Quick start: complete example

The default `main` branch is the finished, working reference implementation.
To build all modules and run all tests:

```bash
mvn clean install
```

Then start the consuming application:

```bash
cd demo-app
mvn quarkus:dev
```

From another terminal:

```bash
curl http://localhost:8080/hello
# Hello Quarkus
curl http://localhost:8080/hello/Ada
# Hello Ada
```

The consuming app depends on the runtime extension artifact. Quarkus resolves
its corresponding deployment artifact using the generated extension descriptor.


## Guided learning path

Follow [*workshop/FAST_TRACK.md*](workshop/FAST_TRACK.md) for a guided sequence
of the five labs with optional starter templates for configuration, recorders,
synthetic beans and the first extension test. The complete lab instructions
remain available for further practice.

The templates in *workshop/starter/* end in `.java.txt` and are intentionally
excluded from Maven compilation until you copy them into the appropriate
source directory. They contain `TODO` comments and are not reference
solutions. All completed `workshop-NN` checkpoints remain buildable.

## Quick start: hands-on labs

This repository includes Git tags for each lab checkpoint. If you are using
an archive, make sure *.git* was preserved during extraction. From the root:

```bash
git tag --list 'workshop-*'
git switch -c my-workshop-work workshop-00
mvn clean install
```

At `workshop-00`, only the Java library and consuming app are present.
Lab 1 guides you through generating the actual extension and integrating it
into the Maven reactor using
[*workshop/GENERATE_EXTENSION.md*](workshop/GENERATE_EXTENSION.md).
The generated project stays in your workshop branch for the later labs.

Keep working on your own branch as you complete the five labs in order:

1. [Baseline, extension generation and first build step](workshop/labs/01-baseline-and-architecture.md)
2. [Build steps, build items and CDI](workshop/labs/02-build-steps-and-cdi.md)
3. [Configuration](workshop/labs/03-configuration.md)
4. [Recorders and synthetic beans](workshop/labs/04-recorders-and-synthetic-beans.md)
5. [Extension tests](workshop/labs/05-extension-tests.md)

Each `workshop-NN` tag represents the *completed* state after that lab
(`workshop-00` is the working starting point).

**Keep your work safe:** The project has no script that discards changes.
Commit your progress before switching branches. If you get stuck, use a fresh
branch from a completed checkpoint, for example:

```bash
git add .
git commit -m "Save my progress"
git switch -c recovery-from-03 workshop-03
```

You can examine a solution without changing your worktree:

```bash
git diff workshop-02 workshop-03
```

To inspect an exact tag, stop dev mode and save your work before switching:

```bash
git status
git switch --detach workshop-03
# Inspect or build this completed checkpoint.
git switch my-workshop-work
```

Use your actual working branch name when returning. For a fresh coding
attempt use `git switch -c my-lab-4 workshop-03`. See
[*workshop/STUDENT_GUIDE.md*](workshop/STUDENT_GUIDE.md#switch-to-a-git-tag-safely)
for fetch, stash, detached HEAD and recovery instructions. Do not run a
destructive reset to move between lab stages.

## Repository modules

The table describes the completed project. The extension modules are created
in Lab 1 and the extension tests are added in Lab 5.

| Module or file                            | Purpose                                              |
| ----------------------------------------- | ---------------------------------------------------- |
| *messagekit-core/*                        | Plain Java formatting library                        |
| *quarkus-messagekit/runtime/*             | Configuration mapping, CDI producer and recorder     |
| *quarkus-messagekit/deployment/*          | Build steps and synthetic bean registration          |
| *quarkus-messagekit/deployment/src/test/* | Extension tests                                      |
| *demo-app/*                               | REST application that consumes the extension         |
| *workshop/labs/*                          | Step-by-step participant exercises                   |
| *workshop/STUDENT_GUIDE.md*               | Lab checkpoints, troubleshooting and self-checks     |
| *workshop/GENERATE_EXTENSION.md*          | Generate and integrate the extension                 |
| *workshop/FAST_TRACK.md*                  | Guided learning path with optional starter templates |
| *workshop/starter/*                       | Partially completed Java starter files               |

## Runtime configuration (completed solution)

*MessageKitConfig* defines three properties:

```properties
quarkus.messagekit.language=nl
quarkus.messagekit.prefix=Welkom
quarkus.messagekit.uppercase=true
```

With these values, `/hello/Noor` returns `WELKOM HALLO NOOR`.
For Spanish, use:

```properties
quarkus.messagekit.language=es
quarkus.messagekit.prefix=Bienvenido
quarkus.messagekit.uppercase=true
```

With these values, `/hello/Lucia` returns `BIENVENIDO HOLA LUCIA`.
The default is English (`en`) with no prefix and no uppercase conversion.
The catalog falls back to English for unknown language codes.

## Why the extension has two modules

- `deployment` runs at augmentation time. *MessageKitProcessor* produces
  *FeatureBuildItem*, *AdditionalBeanBuildItem* and *SyntheticBeanBuildItem*.
- `runtime` supplies application code, *MessageKitConfig* and
  *MessageKitRecorder*. The recorder is invoked through a build-time proxy,
  while the recorded operation executes at the selected initialization phase.
- The runtime producer creates a configured *MessageFormatter* using the
  injected *MessageCatalog* synthetic bean.

The recorded `createCatalog()` call is marked `RUNTIME_INIT` and the synthetic
bean is also marked `.setRuntimeInit()` to keep those phases aligned. The
purpose is to demonstrate lifecycle and extension integration; no performance
benefit is claimed for this small formatting library.

## Tests

- *messagekit-core* has regular JUnit tests for formatting and fallback.
- *quarkus-messagekit/deployment* has *QuarkusExtensionTest* tests for
  injected services, Spanish/Dutch configuration and an empty prefix.
- *demo-app* has HTTP tests for the consuming application's REST endpoint.

Use `@DisplayName` for test descriptions. Test data and project text are
ASCII-only (including Spanish and Dutch strings).

## Official resources

- https://quarkus.io/guides/building-my-first-extension
- https://quarkus.io/guides/writing-extensions
- https://quarkus.io/guides/cdi-integration
- https://quarkus.io/guides/config-mappings
