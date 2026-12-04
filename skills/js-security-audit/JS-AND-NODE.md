# JavaScript, TypeScript, and Node Runtime Hunting

#### When to use this file

Reach for this file when JavaScript or TypeScript handles lower-trust input or makes a trust decision: framework-free (vanilla) browser scripts and jQuery-era plugins, React applications and component libraries, Node, Deno, or Bun services, serverless and edge handlers, SSR and meta-frameworks (Next.js, Nuxt, Remix, SvelteKit, Astro), Vue/Angular/Svelte applications, npm packages consumed by other code, Electron main and preload scripts, and CMS-embedded admin or editor scripts. Select a block because reconnaissance found the boundary it describes, not because a `package.json` exists.

Use alongside `ATTACK-CLASSES.md`. This file covers language semantics, runtime APIs, framework server/client boundaries, and npm toolchain trust that are specific to the JavaScript ecosystem. The vanilla and React blocks here own how markup, elements, and options get built (string-built HTML, executing attributes, markup-carried configuration, React escape hatches), whatever the source of the value. `CLIENT-SIDE.md` owns browser-controlled sources (`location`, `window.name`, messages), origin boundaries, messaging, storage, and service workers. When one path needs both, select both blocks for the same unit instead of seeding two units; `WEB-PROTOCOL-AND-AUTH.md` for sessions, CSRF, and auth protocols; `SUPPLY-CHAIN-AND-RELEASE.md` for CI, release, and signing; `DESKTOP-MOBILE-AND-LOCAL-IPC.md` for the native side of a webview or helper; and `MEMORY-SAFETY-AND-BINARY.md` for native addons (N-API, node-gyp) and hand-written WebAssembly glue.

## Core discipline (include in every agent prompt for this domain)

```
- TypeScript types, JSDoc, and editor inference are erased at runtime. A typed parameter is not validation. Find the runtime check (schema parse, typeof, allowlist) or record that none exists.
- Request-derived values are not strings until proved: query, body, header, cookie, and route parsers can yield arrays, nested objects, numbers, null, or absent keys. State the actual runtime shape that reaches the control and the sink.
- Any module reachable in a browser bundle is public: its code, constants, inlined environment values, and every check it performs. A control that exists only in client code is not a control for a server-side effect.
- An exported route handler, server action, RPC procedure, resolver, or IPC handler is an entry surface on its own, whether or not the shipped UI calls it.
- Do not run `npm install`, `npm ci`, `npx`, `pnpm`, `yarn`, `bun install`, `node-gyp`, or any command that resolves or builds dependencies. Lifecycle scripts execute target-controlled code. Read manifests and lockfiles as text; use only what is already present, inside the required sandbox.
- A dependency advisory, an outdated version, or a dangerous API name is a lead, not a finding. Require a reachable call with attacker-influenced input and a boundary result in this target.
- Use `confirmed` only for a complete source trace plus a bounded local result. Use `needs_validation` when the decisive fact is a runtime or framework version behavior, a bundler output, a deployed header, or a platform setting that source does not fix.
```

## Language and runtime semantics attack classes (subagent_type: `general`)

**Server-side prototype pollution and gadget**
A request-controlled key path (`__proto__`, `constructor.prototype`) reaches a recursive merge, deep clone, path setter, query-string or form parser, or object spread over a parsed nested object and writes shared prototype state in a long-lived process. Then a reachable gadget reads an undefined own property that now resolves from the prototype: process-spawn options, template-engine or serializer options, HTTP client options, or an authorization flag such as `isAdmin` or `role`. Check `Object.create(null)`, `Map`, key allowlists, frozen prototypes, and `--disable-proto` before claiming impact. Pollution without a gadget, or a gadget without the write, is not a finding.

**Runtime type and shape confusion**
A control assumes a string or scalar while the parser delivers an array, object, or coerced value. Review duplicate and bracketed query keys, JSON bodies where a string is expected, operator objects reaching a document-store or ORM filter (`$ne`, `$gt`, `$where`, raw `where` fragments), loose equality, truthiness of `"0"`, `[]`, and `NaN`, `parseInt` and `Number` truncation, numeric precision past the safe-integer range, `.length` and `.includes` behaving differently on arrays and strings, and array-valued headers. Name the check that accepted the shape and the sink that interpreted it differently.

**Dynamic code, module, and command execution**
Lower-trust input reaches `eval`, `new Function`, string-argument timers, `vm` contexts treated as a sandbox, `require` or dynamic `import()` with a computed specifier, a template engine compiling user-supplied template source or options, or a shell. For commands, separate `exec` and `spawn` with `shell: true` (string interpolation) from `execFile` and `spawn` with an argument array, and check option-style argument injection through a leading `-` even without a shell. `vm` and userland sandbox libraries are not a security boundary; require the escape or the unauthorized effect to be demonstrated, not assumed.

**Path, URL, and outbound-request handling**
`path.join` and `path.resolve` normalize but do not confine. Review prefix checks without a trailing separator, checks made before decoding or normalization, absolute-path and drive-letter inputs, static-file and `sendFile` calls without a fixed root, archive and upload filename use, and symlinks inside served directories. For outbound requests, compare the URL parser used by the allowlist with the one used by the HTTP client, then check redirect following, non-HTTP schemes, IPv6 and decimal host forms, and resolution at check time versus connect time. A blocklist of literal hostnames is not a destination policy.

**Async control flow and shared process state**
A promise-returning authorization or validation function is called without `await`, so its always-truthy promise is treated as approval. An async middleware or handler rejects without reaching the framework's error path, and the request continues or fails open. A check and its use are separated by an `await` during which the same record can change. Module-level or singleton state (caches, "current user", request-scoped config, memoized clients) is written per request in a server or SSR process and read by a different user's concurrent request. Name the two requests and the value that crosses between them.

**Regular-expression and event-loop blocking**
Attacker-controlled input meets a backtracking-prone pattern, or attacker-controlled text becomes the pattern itself, on a path lower-trust callers can reach without a size bound; or synchronous parsing, hashing, compression, or filesystem work on request-sized input runs on the shared event loop. One slow request is ordinary work. Establish the shared-process effect and the missing bound under `RESOURCE-EXHAUSTION-AND-AVAILABILITY.md` rules, with a bounded local measurement on a fixture, never against a live process.

## Vanilla JavaScript and React attack classes (subagent_type: `general`)

**Vanilla DOM construction and legacy library sinks**
Framework-free code builds markup or behavior from strings: `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `Range.createContextualFragment`, `DOMParser` output adopted into the page, template literals concatenated into HTML, and jQuery `.html()`, `.append()`, `.after()`, `.replaceWith()`, or `$()` called with a value that can begin with markup. Also review attribute and property writes that execute: `setAttribute` with an `on*` name, `href`, `src`, `action`, `formaction`, `srcdoc`, `style`, and assignment to `location`. There is no framework escaping here, so every sink needs its own encoding or a safe API (`textContent`, `createElement` plus property assignment, `setAttribute` with a fixed non-executing name). Name the source, which may be server-rendered markup, an API response, or stored content as well as a browser-controlled value.

**Markup-carried configuration and option parsing**
A script reads its configuration from the page (`data-*` attributes, `dataset`, hidden inputs, inline JSON, element `id`/`name`/`class`, global variables set by an inline script) and treats it as trusted: merged into an options object, parsed as JSON or as code, used as a selector, callback name, URL, or HTML template, or passed to a third-party plugin that evaluates option strings. Establish who can author that markup. Content from a lower-privilege author, a shortcode or block attribute, a sanitizer that keeps `data-*` attributes, or reflected input makes the attribute an input, not configuration. Follow the value into the library that consumes it and read that library's source before assuming how it interprets the option.

**Event, timer, and global-state handling in page scripts**
Handlers and timers take a string that is evaluated, look up a function by an attacker-influenced name on `window` or a namespace object, or dispatch on an attacker-influenced event type or delegated selector. Shared globals, namespace objects, and script-order dependencies let one script's lower-trust value become another script's trusted configuration. Third-party scripts loaded without integrity or from an attacker-influenceable URL inherit the page's full authority. Require the path from the lower-trust value to an executed function, navigation, or request made with the victim's session.

**React rendering and element-construction trust**
JSX interpolation escapes text, so findings live in the exceptions: `dangerouslySetInnerHTML`; URL-bearing props (`href`, `src`, `action`, `formAction`, `xlinkHref`) fed a user-controlled scheme; props spread from an untrusted object, which lets the object supply `dangerouslySetInnerHTML`, event handlers, or `ref`; `React.createElement` or a component map where untrusted data selects the element type or the whole props object; refs and effects that write `innerHTML` or call a DOM library directly, bypassing React; translation or rich-text helpers that interpolate values into HTML; and markdown or HTML-to-React renderers configured to pass raw HTML. For each, show the untrusted value, the prop or call that carries it past escaping, and the victim who renders it.

**React state, effects, and client-only enforcement**
Effects and hooks read `location`, `document.referrer`, storage, or message events and feed navigation, requests, or rendering without validation. Route guards, hidden controls, role checks in components, and feature flags are the only restriction on a server-side action. Context, global stores, query caches, or persisted state keep tokens, another account's data, or authorization decisions across logout, account switch, or tenant change. Server-rendered or server-component props serialize fields the view never shows. Client enforcement is interface behavior: find the server handler and report its missing check, or the stale state and the less-authorized reader that receives it.

## Framework and rendering attack classes (subagent_type: `general`)

**Framework escape hatches and server-rendered injection**
For React use the two React blocks above; this block covers the other frameworks and the server-rendering path. Attacker-influenceable content reaches a raw-HTML API (`v-html`, `{@html}`, `[innerHTML]`, trust-bypass helpers, raw template output), an attribute that executes (`href`, `src`, `formaction`, `srcdoc`, spread props from untrusted objects), or serialized state embedded in a server-rendered page without escaping for the script context. Where a sanitizer is present, check that its output goes straight to the DOM: a second parse, a string transform, a markdown or template pass after sanitization, or a different parser on server and client reopens the path. Auto-escaped interpolation is not a finding.

**Server and client boundary in meta-frameworks**
A server action, route handler, API route, loader, RPC procedure, or resolver performs a privileged read or write and relies on the page, layout, middleware matcher, or client component for authorization. Review each handler for its own identity and per-resource check, middleware path-matching gaps (case, trailing slash, encoded segments, locale and base-path prefixes, static and data routes), props and loader data that serialize more fields than the view renders, and caches or static generation keyed without the principal. A middleware bypass that depends on a framework version behavior is `needs_validation` unless the lockfile pins an affected version and the local check reproduces it.

**Build-time exposure to the client bundle**
A secret or privileged value reaches browser-delivered output through a public environment prefix (`NEXT_PUBLIC_`, `VITE_`, `REACT_APP_`, `PUBLIC_`), a bundler `define` or environment plugin, a server-only module imported into a client graph, server-rendered bootstrap data, or published source maps. Follow the value from its definition to an emitted client chunk or serialized payload, and state what a holder of that value can do. A publishable key designed for client use is not a finding.

**Token, session, and secret handling in JavaScript libraries**
A token is decoded but not verified, verified without a pinned algorithm or key type, or verified with a secret that falls back to a literal when the environment value is missing. Session and cookie middleware uses a default or committed secret, or signing is configured but the unsigned value is read. Security tokens come from `Math.random` or a timestamp, or secrets are compared with `===` where a remote caller can measure it. Use `WEB-PROTOCOL-AND-AUTH.md` for the protocol-level classes; this block is the library-usage path that defeats them.

**CMS-embedded and admin-interface scripts**
Editor, block, plugin, or admin scripts trust data the host page inlined (localized script data, bootstrap JSON, block attributes, saved post content) or enforce a capability only in the interface. Review stored content authored by a lower-privilege role that a higher-privilege user's editor or admin view renders as markup; inlined nonces, keys, or capability flags readable by roles that should not hold them; and REST or AJAX calls whose only restriction is a hidden control. The server handler is the control: read it, in whatever language it is written, before assigning impact.

## Package and toolchain attack classes (subagent_type: `general`)

**npm manifest, lockfile, and lifecycle trust**
Read, never execute. Review `preinstall`, `install`, `postinstall`, and `prepare` scripts in the target and in git or path dependencies; lockfile `resolved` URLs outside the expected registry, missing or mismatched `integrity`, and manifest/lockfile disagreement; unscoped internal package names and registry configuration that permit substitution by a public package; `overrides` and `resolutions` that redirect a trusted name; `bin` entries that shadow common commands; and `files`, `.npmignore`, and `exports` that publish secrets or unintended entry points. Report a boundary: who can cause which code to run with whose authority at install, build, or import time.

**Development server and tooling exposure**
A development server, hot-reload channel, inspector port, or build tool is reachable beyond the developer's own machine or accepts requests from arbitrary web origins, and exposes source, environment values, filesystem reads, or code execution. Check bind addresses, host and origin validation, filesystem allowlists, `--inspect` flags in start scripts, and whether a production start path enables a development mode. A tool bound to loopback with host checking is working as designed.

**Electron and embedded-runtime privilege**
A renderer that can display remote or attacker-influenced content has Node integration, lacks context isolation or sandboxing, or receives a preload bridge that exposes generic IPC, filesystem, or process primitives. Main-process IPC handlers act without validating the sender frame and arguments, or pass a renderer-supplied URL or path to `shell.openExternal`, a protocol handler, or a file API. Require the path from lower-trust content to a main-process effect.

## Universal moves (apply across the above)

- In vanilla and React code, list every sink that bypasses escaping first (string-built HTML, executing attributes, raw-HTML props, direct DOM writes), then trace each backward to its source, including markup attributes and stored content rendered into the page.
- Start from the runtime shape. For each entry surface, write down what the parser can actually deliver, then read every control and sink against that shape instead of the declared type.
- Enumerate handlers from the framework's routing convention (file-system routes, decorators, router registrations, action exports, IPC channel names), not from what the interface calls. Compare sibling handlers for the same resource and report the one whose check differs.
- For every value that reaches the browser, ask where it was defined and whether the server needed to keep it. For every check in client code, find the server-side equivalent or record its absence.
- Read `package.json` scripts, lockfile, and framework and bundler configuration as source. Pin version-dependent claims to the locked version; when the lockfile is absent or the range is open, the version is an unobserved fact.
- Prefer an existing unit test or a minimal function harness that imports one module with dummy input over starting the application. Never install, fetch, or build dependencies to make a check runnable.

## Validation rules (apply before reporting ANY finding here)

1. Cite the entry surface, the runtime shape of the input, the control that should have rejected or bound it, the sink, and the affected principal or resource.
2. For prototype pollution, prove the write and a security-relevant gadget in the same process lifetime. For type confusion, show the accepted shape at the check and its different interpretation at the sink.
3. For dynamic execution and command classes, show attacker influence over code, specifier, template source, or argument, not merely the presence of the API.
4. For vanilla DOM, markup-configuration, and React rendering classes, show who authors the source value, the exact sink or prop that carries it past escaping, any sanitizer and what it preserves, and the different user whose session renders it. Self-injection is not a finding.
5. For server/client boundary and bundle-exposure classes, show the handler or emitted client artifact, the missing server-side check or the exposed value, and what a caller who never loads the interface can do.
6. For package and toolchain classes, name who controls the input (publisher, contributor, network position, co-tenant) and whose authority the resulting code runs with. An advisory match alone is a hardening note.
7. Return `confirmed` only with a complete source path and bounded local evidence obtained without installing dependencies. Return `needs_validation` with the exact runtime version, framework behavior, bundler output, deployed header, or platform setting an owner must verify.
