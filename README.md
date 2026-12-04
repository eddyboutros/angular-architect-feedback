# Angular Architect: Feedback & Support

This is the public issue tracker for [Angular Architect](https://plugins.jetbrains.com/plugin/31306-angular-architect), a plugin for JetBrains IDEs. The plugin's source code is in a private repository, so this is where bugs, feature requests and questions go.

- [Report a bug](https://github.com/eddyboutros/angular-architect-feedback/issues/new?template=bug_report.yml)
- [Request a feature](https://github.com/eddyboutros/angular-architect-feedback/issues/new?template=feature_request.yml)
- [Report a false positive](https://github.com/eddyboutros/angular-architect-feedback/issues/new?template=false_positive.yml) from an inspection
- [Ask a question](https://github.com/eddyboutros/angular-architect-feedback/discussions) in Discussions

Since version 2.3.0, Angular Architect is a paid plugin with a 7-day free trial. See [Licensing](#licensing) below.

## What is Angular Architect?

Angular Architect is two things in one plugin: a set of Angular tools and a Kubernetes panel.

### Angular tools

The plugin reads your Angular project as a set of connected parts: components, services, stores, routes and modules. It uses that picture to generate code, wire files together, find problems, and help you move around a large codebase.

It checks the Angular and TypeScript versions in your `package.json` (Angular 12 to 22, TypeScript 4 to 7) and writes code that fits them. On an older project you get `@Input()`, `*ngIf` and class-based guards. On a newer one you get `input()`, `@if` and functional guards.

What you get:

- Generators for components, feature modules, NgRx stores and action flows, guards, pipes, directives, interceptors, resolvers, CRUD services, reactive and signal forms, interfaces from JSON, feature clone, Extract Component, GraphQL+NgRx features, and Angular Material schematics run through your project's own CLI.
- 64 inspections. They cover architecture boundaries, circular dependencies, template binding errors, signal misuse, accessibility, dead routes, unused NgRx code, deep imports, deprecated APIs in Angular and in third-party libraries, RxJS operator advice, the control-flow, standalone and signal migration assistants, and Angular's style guide (from Angular 20).
- Refactoring detectors, SOLID analysers, code-review rules and Alt+Enter intentions.
- Project Health per feature, a Performance grade per component, security advisories, a license scan, dependency freshness, duplicated code, unused dependencies, code-ownership stats from git history, and coverage markers in the gutter.
- Navigation and diagrams: Feature Graph, Go to Related File, gutter icons, blast-radius and ripple widgets in the status bar, NgRx Flow Tracer, the architecture diagram, the Signals graph, component and HTTP API catalogs, route and DI trees, the communication map and the command palette.
- Upgrade Readiness. It shows the angular.dev update-guide steps for the exact versions you are moving between, the breaking changes, the `ng update` migrations, and anything that blocks the upgrade. Migration hints show the same findings in the editor gutter.
- Error Analysis. Paste what the browser console printed and it explains the NG error codes, points to the cause in your own source, and resolves minified frames through your source maps.
- Unit test generation. It writes a runnable `.spec.ts` for the selected file that matches your test runner (Vitest, Jest or Karma) and your Angular version.
- OpenAPI / Swagger Studio. Scaffold a typed feature from a spec, re-sync when the spec changes, send live requests, and run a mock server.
- Provenance X-Ray, which traces where a value comes from across files, and Impact Analysis, which lists everything that depends on a file.
- AI Prompt export and Copy Architecture Context. They turn 22 kinds of scan into markdown you can paste into an AI assistant.
- A dev-server launcher, the pre-commit Quality Gate and an API mock generator.

### Kubernetes panel

The Kubernetes panel is for the app you are working on, frontend or backend, and you don't need an Angular project to use it. It runs through your own `kubectl` and kubeconfig, so if your login works in the terminal it works here too, and every view shows the command it ran. With it you can:

- See what is running and what is unhealthy: workloads, pods, services, ingress, config, events, nodes, Helm releases and custom resources. You can connect several contexts at once, and a Connections map shows which workloads call which.
- Find out why a pod is failing. The panel explains exit codes, OOM kills, failed probes, scheduling and mount problems in plain words. You can open up to four logs side by side, set alerts on a log you are following, and jump from a stack frame to your source.
- Check a namespace before something breaks: missing probes or resource requests, routes that point at nothing, TLS certificates close to expiry, and similar problems.
- Call your app through a port-forward from the Requests pane, with REST or GraphQL.
- Make changes: restart or undo a rollout, scale, edit YAML with a dry run and a diff, forward ports (and point `ng serve`'s proxy at them), open a shell in a container, and install, upgrade or roll back Helm charts.
- Deploy. A wizard takes an Angular app, or a Java, Node, Python, Go or .NET backend, from source to a running rollout. It can also deploy something you have already built, such as a JAR, a WAR, an Angular build or an image.

Every change asks for confirmation and shows the exact command first. There is a read-only mode that hides all writes. Nothing gets installed in your cluster.

### MCP server

The plugin can also act as an MCP server, so an AI agent can use the same analysis the panels show, for Angular and for Kubernetes. The tools are read-only and cannot change files. The server listens on localhost only and stays off until you start it.

## Requirements

- The Kubernetes panel, the Deploy wizard and the MCP server work in every IntelliJ-based IDE from 2025.2: IntelliJ IDEA, WebStorm, PyCharm, GoLand, Rider, CLion and the others.
- The Angular tools need the JavaScript and TypeScript plugin, which comes with IntelliJ IDEA Ultimate and WebStorm (2025.2 or later). In other IDEs the Angular window is replaced by a greyed icon that tells you why.

To install, search for "Angular Architect" in **Settings → Plugins**, or get it from [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/31306-angular-architect).

## Licensing

From version 2.3.0, every feature needs a license. There is no free tier any more. Versions 2.0 to 2.2 had a free tier and a Pro tier, and versions before 2.0 were free.

You can try the plugin free for 7 days. Start the trial from the prompt that any of the plugin's windows or actions shows, or from **Help → Register**. Prices are on the Pricing tab of the [Marketplace page](https://plugins.jetbrains.com/plugin/31306-angular-architect), and you activate a license in the same **Help → Register** dialog. If you already had a license, it keeps working.

Without a license or trial, each tool window shows an unlock screen and the actions open the license dialog. Inspections, intentions, gutter markers, live templates, the status-bar widgets and the MCP tools stay off until a license is active. Settings stay open. When you start a trial or activate a license, everything turns on straight away, with no restart.

### Billing and refunds

Licenses are sold by JetBrains, not by me. I can't see your payment, send an invoice or issue a refund. For any of that, please contact [JetBrains sales support](https://sales.jetbrains.com/hc/en-gb).

If the plugin gets licensing wrong, that is a bug and it belongs here. For example: a window stays locked although **Help → Register** shows an active license or trial.

## Privacy

The plugin has no telemetry, no analytics, and needs no account. It makes two kinds of network request on its own: the dependency checks (security advisories and the license scan, which send only package names and versions from `package.json`) and a daily rule-pack update. You can turn both off under **Settings → Tools → Angular Architect**, and offline mode stops all of them. The Deploy wizard downloads a build only from a link you give it, and the Requests pane only sends a request when you press Send. The full [privacy policy](https://plugins.jetbrains.com/plugin/31306-angular-architect/privacy-policy) is on Marketplace.

## Before you file a bug

1. Update to the latest plugin version (**Settings → Plugins → Updates**).
2. Check your IDE version. The plugin needs 2025.2 (build 252) or later, and the Angular tools need IntelliJ IDEA Ultimate or WebStorm.
3. Search the [existing issues](https://github.com/eddyboutros/angular-architect-feedback/issues?q=is%3Aissue) in case someone has already reported it.

Then pick a template. The forms ask for the details I need to reproduce the problem. The bug form also asks whether you are on a trial, a paid license or neither, because a locked window and a broken one look the same in a screenshot.

Use the false-positive form when an inspection flags code that is fine, or when its advice is wrong for your case. If you can't tell whether it is a false positive or a real bug, use that form anyway.

If your report involves Kubernetes, please remove cluster names, hostnames, tokens and Secret values from logs and screenshots first. Issues here are public.

## Other ways to help

- Leave a review on [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/31306-angular-architect/reviews). A sentence about what you use the plugin for helps other people decide.
- Tell another developer about it.

## Recently shipped

- 2.3 (December 2026): the plugin became paid, with a 7-day trial. The Kubernetes panel now works in every IntelliJ-based IDE, and the MCP server has its own window and serves non-Angular projects too. New in the Kubernetes panel: the Requests pane, Check Namespace, Check All Certificates, log alerts, and times shown in your own time zone.
- 2.2 (November 2026): the Kubernetes Deploy wizard, Helm chart install, upgrade and rollback, the Connections map and Troubleshoot Connection, and the Angular CLI's `ng update` migrations in Upgrade Readiness.
- 2.1 (October 2026): the Kubernetes dashboard as an editor tab, Helm releases, and workload timelines.

If there is something you would like next, [file a feature request](https://github.com/eddyboutros/angular-architect-feedback/issues/new?template=feature_request.yml).

## Security

Please don't report security problems in a public issue. [SECURITY.md](./SECURITY.md) explains how to report them privately.

## About this repository

This repository does not contain the plugin. There is no source code, build output or download here.

The plugin is proprietary. Its license, EULA and third-party notices are at [github.com/eddyboutros/angular-architect-legal](https://github.com/eddyboutros/angular-architect-legal). Please read them before using the plugin.

The contents of this repository are © 2026 Eddy Boutros, all rights reserved. You can read them freely, but please don't redistribute or reuse them without permission. See [NOTICE.md](./NOTICE.md).
