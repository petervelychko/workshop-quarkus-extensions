# Generate and integrate the MessageKit extension

This exercise is part of Lab 1. At `workshop-00` the application uses the
plain Java library directly and owns its CDI producer. There is no
*quarkus-messagekit/* module yet. You will create the actual extension used
in the remaining labs.

## 1. Check the baseline

Start on your own branch based on `workshop-00`. From the repository root:

```bash
git status
mvn clean install
```

The root *pom.xml* lists only *messagekit-core/* and *demo-app/*. The application depends on
*messagekit-core* and uses its own *MessageFormatterProducer*.
Stop dev mode before changing Maven modules.

If you previously built the completed project, ignored build output can
remain under *quarkus-messagekit/* even though `workshop-00` does not track
that directory. Check it before generating. If it contains only old build
output, move that directory outside the clone or use a fresh worktree.
Preserve any personal source changes. The destination must not exist before
Step 3. You can check the tracked baseline with:

```bash
git ls-tree --name-only workshop-00
```

## 2. Generate the extension

Use an empty sibling directory to ensure that the generator uses the
standalone layout instead of attempting to modify the workshop parent POM.
The generated project will be moved into the workshop repository in Step 3.
From the repository root:

```bash
mkdir ../messagekit-generation
cd ../messagekit-generation
mvn io.quarkus.platform:quarkus-maven-plugin:4.0.2:create-extension -N \
  -DgroupId=dev.demo -DextensionId=messagekit \
  -DnamespaceId=quarkus- -Dversion=1.0.0-SNAPSHOT \
  -DjavaVersion=25 -DpackageName=dev.demo.quarkus.messagekit \
  -DquarkusVersion=4.0.2 -DquarkusBomVersion=4.0.2 \
  -DwithoutTests=true
```

If the generation directory already exists, choose another empty directory.
On Windows cmd or PowerShell, enter the Maven command on one line without
trailing backslashes. Maven may download the generator on its first run.
Tests are omitted here because you will write extension tests in Lab 5.

## 3. Explore and move the generated project

Locate the generated project containing *pom.xml*, *runtime/* and
*deployment/*. It should be named *quarkus-messagekit/*. Inspect the
parent POM and the dependency from the deployment artifact to the runtime
artifact. Find the extension metadata, descriptor plugin and generated
processor. Notice that an application needs only the runtime artifact as
its dependency.

Move the generated project into your workshop clone. The following commands
assume the default clone and generated directory names. Adjust them if your
names differ. Run them from the generation directory:

```bash
mv quarkus-messagekit ../workshop-quarkus-extensions/quarkus-messagekit
cd ../workshop-quarkus-extensions
```

Before running the move, confirm that the destination does not exist.
If the generator names the directory differently, move it to the destination
*quarkus-messagekit/* instead. Do not copy a second project into the workshop.
Keep the generated parent, runtime and deployment modules. Standalone-only
files such as wrapper scripts, a generated README or nested Git metadata are
not needed in the extension submodule. Do not remove the workshop root
*.git/* directory. Do not run `mvn install` on the standalone project.

## 4. Integrate the generated modules into the Maven reactor

All paths below are relative to the workshop repository root.

The completed `workshop-01` checkpoint provides three POMs with the Maven
wiring required by the rest of the workshop. Compare them with your generated
POMs. You can apply these changes manually or use the commands below to
reuse only the POM configuration while keeping your generated project.

- *quarkus-messagekit/pom.xml*: inherit from the workshop parent
  `dev.demo:workshop-quarkus-extensions:1.0.0-SNAPSHOT` rather than use a
  separate standalone build. The artifact ID is `quarkus-messagekit-parent`.
  The two child modules are runtime and deployment. Quarkus and Java versions
  are inherited from the workshop root.
- *quarkus-messagekit/runtime/pom.xml*: inherit from the extension parent
  and use artifact ID `quarkus-messagekit`. Add dependencies on
  `dev.demo:messagekit-core:${project.version}`, `io.quarkus:quarkus-core`
  and `io.quarkus:quarkus-arc`. Keep the extension descriptor plugin and the
  Quarkus extension annotation processor.
- *quarkus-messagekit/deployment/pom.xml*: inherit from the extension parent
  and use artifact ID `quarkus-messagekit-deployment`. Depend on the runtime
  artifact, `quarkus-core-deployment` and `quarkus-arc-deployment`.
  Include `quarkus-junit-internal` in test scope for Lab 5 and configure the
  extension annotation processor.

To apply the reference Maven configuration directly, run from the root:

```bash
git show workshop-01:quarkus-messagekit/pom.xml > quarkus-messagekit/pom.xml
git show workshop-01:quarkus-messagekit/runtime/pom.xml > quarkus-messagekit/runtime/pom.xml
git show workshop-01:quarkus-messagekit/deployment/pom.xml > quarkus-messagekit/deployment/pom.xml
```

Next edit the root *pom.xml*. Add the extension module between the library
and the application:

```xml
<modules>
    <module>messagekit-core</module>
    <module>quarkus-messagekit</module>
    <module>demo-app</module>
</modules>
```

In *demo-app/pom.xml* replace the direct `dev.demo:messagekit-core`
dependency with the runtime extension dependency:

```xml
<dependency>
    <groupId>dev.demo</groupId>
    <artifactId>quarkus-messagekit</artifactId>
    <version>${project.version}</version>
</dependency>
```

Remove the explicit `io.quarkus:quarkus-arc` dependency from the app POM if
matching the reference checkpoint: it now arrives through the extension.
Leave the REST dependency, test dependencies and Quarkus Maven plugin intact.
Keep the application-owned *MessageFormatterProducer* until Lab 2.

## 5. Prepare extension metadata and the processor

Ensure the generated metadata file is at
*quarkus-messagekit/runtime/src/main/resources/META-INF/quarkus-extension.yaml*.
Use the following metadata or adapt the generated file:

```yaml
name: "MessageKit"
description: "Simple configurable Java message formatter"
metadata:
  short-name: "messagekit"
  keywords:
    - "message"
    - "greeting"
```

Locate the generated processor. Rename it if needed to *MessageKitProcessor*
and use the package `dev.demo.quarkus.messagekit.deployment`. Its path must be
*quarkus-messagekit/deployment/src/main/java/dev/demo/quarkus/messagekit/deployment/MessageKitProcessor.java*.
Avoid leaving a second generated processor that registers the same feature.

Continue with the first build step in
[*workshop/labs/01-baseline-and-architecture.md*](labs/01-baseline-and-architecture.md).
You will build the entire reactor and check that the app still works.

## Further reading

- https://quarkus.io/guides/building-my-first-extension
- https://quarkus.io/guides/quarkus-maven-plugin/#quarkus-create-extension
- https://quarkus.io/guides/writing-extensions
