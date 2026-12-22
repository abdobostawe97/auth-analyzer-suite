# auth-analyzer

**Semi-automated authorization testing for Open Suite.** A similar plugin of the Burp Suite extension
[Auth Analyzer](https://github.com/PortSwigger/auth-analyzer) by Simon Reinhart but this for OpenSuite

Auth Analyzer helps you find authorization bugs. Navigate through the web application with a high-privileged user,
and the extension repeats your requests for every defined non-privileged user session. Defined parameters (headers,
cookies, URL, body, JSON parameters, and path segments) have their values extracted and replaced automatically —
from Set-Cookie headers, HTML input fields, JSON objects, or any value between a From and To string — so you
don't have to know the contents of the data being exchanged. Each repeated response is analyzed and tagged with
its bypass status: **SAME** (same body and status code), **SIMILAR** (same status code and within the length
deviation), or **DIFFERENT**.

## What you get

- An **Auth Analyzer** tab mirroring the original Burp GUI: session configuration on the left, results table on the right, each session shown in its own tabbed panel.
- **Sessions** for every user role you want to test — create, clone, rename, and delete sessions. Each session defines its own headers to replace/add, headers to remove, scope restriction URL, and optional CORS testing (HTTP method forced to OPTIONS).
- **Parameters** per session with the original's extraction modes:
  - **Static value** — a fixed replacement value
  - **Auto Extract** — extracted from Set-Cookie headers, HTML input fields, or JSON objects in responses
  - **From To String** — extracted from between two marker strings in response headers or body
  - **Prompt for input** — you're asked for the value when a matching parameter is repeated (e.g. 2FA codes)
- Parameter replacement at **Path, URL (GET), Cookie, Body (URL-encoded/Multipart), Body (JSON)** locations,  wildcard `*` replacement, parameter aliases, case sensitivity, URL encode/decode, and add-if-not-exists.
- **Match and Replace** string-literal rules applied to every repeated request of a session.
- **Filters**: Only In Scope, Only Proxy Traffic, Exclude Filetypes, Exclude HTTP Methods, Exclude Status Codes, Exclude Paths, Exclude Queries/Params.
- **Bypass status per session** shown as table columns (code, length, diff, SAME/SIMILAR/DIFFERENT), colored rows, and table filters to show only bypassed / potential / not-bypassed / N/A entries.
- **Compare view** — side-by-side request/response viewers for the original request and every session's repeated request, with synced tabs and a real-time line diff.
- **Repeat requests** from the table context menu, including a "Repeat Requests with Filter Options" dialog (duplicates, pattern, HTTP methods, response content types).
- **Context menus on the message editors** — mark any text as a parameter name, static value, extract field name, or From-To string directly from a selection.
- **Export table data** to HTML or XML, with per-session bypass status color coding.
- Setup **auto-saved** between sessions; manual save/load to JSON files.

## Requirements

- Open Suite, the **2026-12-18 build or newer** (the extension API first appears in that build).

## Install

1. Take `auth-analyzer.jar` from this repository (or from Releases, if one is attached).
2. In Open Suite: **Extensions > Installed > Add**, and choose the jar.
3. Open the **Auth Analyzer** tab and create your sessions.

**OR** you can build it yourself as described below.

## Building from source

Open Suite ships a complete JDK 25 (`runtime/bin/javac`), so you need no other toolchain. The suite's classes
are Java 25, so any JDK older than 25 cannot compile against them — use the bundled one, or a JDK 25 of your own.

### Windows, with the build script

```bat
build.bat "C:\path\to\OpenSuite"
```

or set `OSROOT` once and run it bare:

```bat
set OSROOT=C:\path\to\OpenSuite
build.bat
```

### Linux / macOS, with the build script

```sh
./build.sh /path/to/OpenSuite
```

or set `OSROOT` once and run it bare:

```sh
export OSROOT=/path/to/OpenSuite
./build.sh
```

If your browser downloaded the script rather than running it, mark it executable first: `chmod +x build.sh`.

## How it works

Auth Analyzer keeps a list of sessions, each with headers to replace/remove and a set of parameters (tokens).
When running, an HTTP listener watches proxy traffic; for every qualifying request it clones the request once per
session, applies the session's modifications (headers, parameter replacement/removal/addition, match-and-replace,
path replacement, CORS method), sends it with the suite's own `HttpClient`, and compares the session response
against the original to assign a SAME/SIMILAR/DIFFERENT bypass status. Results are recorded in a per-session map
and rendered as table columns in the Auth Analyzer tab.

Repeats run through the suite's traffic-handler hook with handler re-entry disabled, so replaying a request never
triggers the extension's own listener again — exactly like Burp's `makeHttpRequest`.

## Credits

- [Auth Analyzer](https://github.com/PortSwigger/auth-analyzer) by Simon Reinhart


