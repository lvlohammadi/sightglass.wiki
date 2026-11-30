# Optional helper

`sightglass-helper` is an optional root daemon that lets Sightglass measure the processes of macOS and of other accounts (for example WindowServer and kernel tasks) instead of counting them in the remainder row. This page covers what it adds, why it is installed the way it is, how to install and remove it, the files it creates, its security model and its status states.

**It has never been installed by the project.** It ships in 1.0.1, and the release notes list it under "Never tried by hand" (protocol 3, never installed): the code paths that run as root are covered by unit tests only, not by a run as root on a real Mac.

## What it adds

Without the helper, Sightglass reads every process the logged-in user can read. Processes owned by root and by other accounts cannot be read without privileges, so their CPU, memory and energy end up in the **remainder** row (see [[Accuracy]]).

With the helper running, each process sweep that finds unreadable processes asks the helper for them. The helper answers with their counters, which join the sweep and are attributed like any other process, and the unreadable count drops by as many as were added. If the helper is missing or does not answer, the sweep is exactly what it would be without it, and the helper is asked again only after 60 s.

For each process it returns only what attribution and the figures need: process id, parent id, user id, start time, name, executable path, CPU time, physical footprint, disk bytes read and written, energy, wakeups and thread count. It returns no arguments, no environment and no working directory.

The app works fully without it.

## Why a plain launchd daemon

macOS's `SMAppService.daemon` ties a daemon to the app's Team ID. Sightglass is signed ad hoc and has no Team ID, so registration is refused ("Operation not permitted"), or the job breaks at the first update with a launch constraint violation. A plain daemon in `/Library/LaunchDaemons`, installed by the owner with an administrator password, needs no certificate. (Source: [Packaging/README.md](https://github.com/lvlohammadi/sightglass/blob/main/Packaging/README.md).)

## Install and remove

### From the app

**Settings › Privacy › Privileged helper** shows what the helper does, its **Status**, and under **Administrator** the action that fits: **Install…**, **Update…** or **Remove…**. Each runs the bundled script through macOS's own administrator prompt; nothing is installed without the password. Cancelling the prompt changes nothing.

Install and remove work only from the app bundle (for example in Applications). A bare development build shows "Install and remove work from the app in Applications."

### From Terminal

```bash
# install, for the current user
sudo "/Applications/Sightglass.app/Contents/Resources/helper/install-helper.sh" "$(id -u)"

# remove
sudo "/Applications/Sightglass.app/Contents/Resources/helper/remove-helper.sh"
```

The install script:

1. refuses to run unless it is root, and unless the user id given is a number of 500 or more;
2. checks the bundled helper's signature with `codesign --verify --strict`;
3. copies `Contents/Helpers/sightglass-helper` to `/Library/PrivilegedHelperTools/io.github.lvlohammadi.sightglass.helper` (root:wheel, 0755);
4. writes `/Library/LaunchDaemons/io.github.lvlohammadi.sightglass.helper.plist` (root:wheel, 0644), which runs the helper as root with `--allowed-uid <uid>`, `RunAtLoad`, `KeepAlive`, `ProcessType` Background and `LowPriorityIO`;
5. loads it with `launchctl bootstrap system`.

The remove script stops the job (`launchctl bootout system`) and deletes the program, the launchd plist and the socket.

## Files it creates

| Path | Owner and mode | What |
|---|---|---|
| `/Library/PrivilegedHelperTools/io.github.lvlohammadi.sightglass.helper` | root:wheel, 0755 | The helper program |
| `/Library/LaunchDaemons/io.github.lvlohammadi.sightglass.helper.plist` | root:wheel, 0644 | The launchd job |
| `/var/run/io.github.lvlohammadi.sightglass.helper.socket` | the installing user, 0600 | The Unix socket it listens on; the only thing the helper itself writes |

## Security model

From [Sources/SightglassHelperKit](https://github.com/lvlohammadi/sightglass/tree/main/Sources/SightglassHelperKit) and [Sources/sightglass-helper](https://github.com/lvlohammadi/sightglass/tree/main/Sources/sightglass-helper):

- **Socket.** The helper creates its socket owned by the installing user with mode 0600, so other accounts cannot open it. Reads and writes have timeouts.
- **Caller's user id.** Each connection's user id comes from the kernel (`getpeereid`). It must equal the user id the helper was installed for, or the connection is refused.
- **Caller's signing identifier.** The caller's code is looked up from its audit token (`LOCAL_PEERTOKEN`), which, unlike a process id, cannot be reused by another process. Its signature must be valid, and its identifier must be `io.github.lvlohammadi.sightglass` (the app) or `io.github.lvlohammadi.sightglass.cli` (the command-line tool).
- **The ad-hoc limit.** With an ad-hoc signature there is no team to check, so the identifier proves less than it would with a Developer ID: any validly signed program can carry that identifier. What keeps other accounts out is the user id and the socket's mode. Within the installing user's account, a program that claims Sightglass's identifier can ask the same read-only question.
- **Read-only protocol.** One JSON object per line, version first. Two requests exist: `hello` (the helper's version and protocol) and `otherProcesses` (the counters above). Nothing in the protocol writes, sends a signal or runs anything. A request line over 512 bytes is refused unread, an unknown request fails to decode, and for `otherProcesses` the user id in the request must equal the connection's. An answer holds at most 16,384 processes.
- **Version.** The protocol is version 1 (`HelperProtocol.version`); the helper reports itself as `sightglass-helper 1, protocol 1` with `--version`. The app and the helper must speak the same version.

## Status

Settings shows one of these, from a `hello` request with a short timeout:

| Status | Meaning | Actions offered |
|---|---|---|
| Not installed | No answer and no launchd plist | Install… |
| Running, version *n* | Answering with the same protocol version | Remove… |
| Installed version *n* is out of date | Answering with another protocol version, after an app update | Update…, Remove… |
| Installed, not answering: *reason* | The launchd plist exists but the helper does not answer, or answers with an error | Remove… |

See also [[Privacy and permissions]], [[Troubleshooting and FAQ]].
