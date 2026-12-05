# Lab 1 - Baseline application and extension architecture

Start tag: `workshop-00`. Reference checkpoint: `workshop-01`.

## Goal

Understand the existing Java library and manual CDI integration. Generate
and integrate the actual Quarkus extension and implement its first build step.

## Starting point

The root Maven reactor contains *messagekit-core/* and *demo-app/* only.
The application uses the Java library directly and owns a CDI producer.
There is no *quarkus-messagekit/* directory at `workshop-00`.

## Tasks

1. Run `mvn clean install` from the repository root. Start the baseline
   application with `cd demo-app` followed by `mvn quarkus:dev`. In another
   terminal run `curl http://localhost:8080/hello/Ada` and verify `Hello Ada`.
   Stop dev mode and return to the repository root.
2. Inspect *MessageFormatter* and *MessageCatalog* in
   *messagekit-core/src/main/java/dev/demo/messagekit/*.
3. Find the manual *MessageFormatterProducer* and the REST endpoint in
   *GreetingResource* under *demo-app/src/main/java/dev/demo/app/*.
4. Follow [*workshop/GENERATE_EXTENSION.md*](../GENERATE_EXTENSION.md) to
   generate the actual extension, integrate its Maven modules and update
   the application dependency. Keep the generated project on your branch.
5. Inspect *quarkus-messagekit/runtime/pom.xml* and
   *quarkus-messagekit/runtime/src/main/resources/META-INF/quarkus-extension.yaml*.
   Explain why the application depends on the runtime artifact only.
6. Open *quarkus-messagekit/deployment/src/main/java/dev/demo/quarkus/messagekit/deployment/MessageKitProcessor.java*.
   Add or adapt the generated `@BuildStep` method so that it returns
   `new FeatureBuildItem("messagekit")`. There should be one feature
   registration for MessageKit.

## Check

From the repository root:

```bash
mvn clean install
cd demo-app
mvn quarkus:dev
# In another terminal: curl http://localhost:8080/hello/Ada
```

The endpoint should still return `Hello Ada`. Look for `messagekit` in
Quarkus's installed features. The app still owns its CDI producer; the new
fact is that augmentation discovers extension deployment logic.
Stop dev mode and return to the repository root before Lab 2.

## Hints

- Use *io.quarkus.deployment.annotations.BuildStep*.
- Use *io.quarkus.deployment.builditem.FeatureBuildItem*.
- Build items are results consumed by Quarkus or other build steps.
- Compare your result with `git diff workshop-01` after saving your work.
- If you need a completed reference instead, commit your work and create a
  new branch with `git switch -c recovery-lab-2 workshop-01`.

## Discussion

What does the extension deployment artifact do that the runtime artifact
should not do? Why does this small library not need an extension yet?
