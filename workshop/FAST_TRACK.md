# Guided hands-on path

This path covers the same mechanisms as the five full labs but limits
boilerplate. The full exercises remain in *workshop/labs/* and can be
completed at your own pace.

## Before you begin

From the repository root, confirm that JDK 25 and Maven 3.9.16 or later are
available and build the complete project once. Make sure dependencies are
cached before starting the exercises.

```bash
java -version
mvn -version
mvn clean install
git tag --list 'workshop-*'
```

Create your own branch at the baseline:

```bash
git switch -c my-workshop-work workshop-00
```

The `workshop-NN` tags identify completed reference states. You do not need
to switch tags between labs if you successfully completed the previous one.
If you get stuck, commit your work first and create a separate branch from
the last completed checkpoint. Do not use `git reset --hard`.

## Learning sequence

Work through the labs in order. Complete the default extension test before
exploring the optional Spanish, Dutch and empty-prefix tests. If you need a
reference checkpoint, follow the safe navigation instructions in
[*workshop/STUDENT_GUIDE.md*](STUDENT_GUIDE.md#switch-to-a-git-tag-safely).

## Lab 1 - Generate the extension and add the first build step

Start at `workshop-00` and run the baseline application. Follow
[*workshop/labs/01-baseline-and-architecture.md*](labs/01-baseline-and-architecture.md)
and [*workshop/GENERATE_EXTENSION.md*](GENERATE_EXTENSION.md) to generate
and integrate the real extension. Reuse the reference POM configuration
from `workshop-01` to avoid typing Maven boilerplate. Implement or adapt the
first *FeatureBuildItem* in *MessageKitProcessor* and verify the app still
works. Keep the generated extension for Lab 2.

Completed reference: `workshop-01`.

## Lab 2 - CDI integration

Start with your Lab 1 result or use `workshop-01` on a new branch. Follow
[*workshop/labs/02-build-steps-and-cdi.md*](labs/02-build-steps-and-cdi.md). Move the producer into the runtime module
and use *AdditionalBeanBuildItem* to make it visible to the consuming app.

Completed reference: `workshop-02`.

## Lab 3 - Configuration with supplied starter files

Start with your Lab 2 result or `workshop-02`. To avoid typing imports and
annotations, copy the starter files from the repository root:

```bash
cp workshop/starter/03-MessageKitConfig.java.txt \
  quarkus-messagekit/runtime/src/main/java/dev/demo/quarkus/messagekit/runtime/MessageKitConfig.java
cp workshop/starter/03-MessageFormatterProducer.java.txt \
  quarkus-messagekit/runtime/src/main/java/dev/demo/quarkus/messagekit/runtime/MessageFormatterProducer.java
```

Complete the `TODO` comments: provide both configuration defaults and use
all three configuration values when constructing *MessageFormatter*.
Run `mvn clean install` from the repository root.

To check the Spanish and Dutch output, use the properties and expected
responses in [*workshop/labs/03-configuration.md*](labs/03-configuration.md). Restore English settings afterward.

Completed reference: `workshop-03`.

## Lab 4 - Recorder and synthetic bean with supplied starters

Start with your Lab 3 result or `workshop-03`. Copy these runtime and
deployment starter files from the repository root:

```bash
cp workshop/starter/04-MessageKitRecorder.java.txt \
  quarkus-messagekit/runtime/src/main/java/dev/demo/quarkus/messagekit/runtime/MessageKitRecorder.java
cp workshop/starter/04-MessageFormatterProducer.java.txt \
  quarkus-messagekit/runtime/src/main/java/dev/demo/quarkus/messagekit/runtime/MessageFormatterProducer.java
cp workshop/starter/04-MessageKitProcessor.java.txt \
  quarkus-messagekit/deployment/src/main/java/dev/demo/quarkus/messagekit/deployment/MessageKitProcessor.java
```

The formatter producer is already adapted to accept an injected catalog.
Implement the `TODO` in the recorder and the `TODO` in the synthetic bean
build step. Match `@Record(RUNTIME_INIT)` with `.setRuntimeInit()`.

Run `mvn clean install`. The greeting should still be `Hello Ada` because
the implementation mechanism changes without changing the public behavior.

Completed reference: `workshop-04`.

## Lab 5 - Test an extension-provided bean

Start with your Lab 4 result or `workshop-04`. Copy the supplied JUnit
starter from the repository root:

```bash
mkdir -p quarkus-messagekit/deployment/src/test/java/dev/demo/quarkus/messagekit/deployment
cp workshop/starter/05-MessageKitExtensionTest.java.txt \
  quarkus-messagekit/deployment/src/test/java/dev/demo/quarkus/messagekit/deployment/MessageKitExtensionTest.java
```

Replace the `TODO` expectation with the correct English greeting, then run:

```bash
mvn clean install
```

The completed `workshop-05` checkpoint includes additional tests for
Spanish, Dutch and an explicitly empty prefix. Review those tests for further practice.

## Checkpoints and recovery

Use `git diff workshop-03 workshop-04` to study a reference change without
altering your files. If you need a clean continuation after Lab 3:

```bash
git add .
git commit -m "Save my practice"
git switch -c recovery-lab-4 workshop-03
```

Run `mvn clean install` from the repository root after changing checkpoints.
Read [*workshop/STUDENT_GUIDE.md*](STUDENT_GUIDE.md) for tag switching,
troubleshooting and the full learning path.
