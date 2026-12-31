<div align="center">

  <h1>Strands Box</h1>

  <h2>Run coding agents like Claude Code in a sandbox, under a policy you control.</h2>

</div>

## Overview

With `box`, you run a coding agent such as Claude Code, Codex, Kiro CLI, or pi in a box on your own
machine. The agent can work in your project and reach whatever you allow. Your other files, your
keys, and services that listen only on localhost stay out of its reach. You use the agent the way
you always do, with its permission prompts off if you like.

Underneath `box` is Box Core, an engine you can also use on its own. `box` itself is in
preview, and it works on Apple silicon Macs with macOS 15 or later and on Linux ARM64 and x86-64.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [Box-x64.7z](../../releases) | Run installer → launch Box |
| **Linux x64** | [Box-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [Box-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

## Run your first agent

You set up each agent once, in a profile, and then start it from any of your projects. For Claude
Code on Amazon Bedrock, install Claude Code with its native installer, then create the profile:

```sh
box profile create claude --with bedrock
```

Press Enter to take each default, then choose **Save profile** and **Exit**. You'll need to
connect to Bedrock, and choose a model if Claude Code doesn't already name one, before the first
run. Then start Claude Code from the folder you want it to work in:

```sh
cd ~/src/my-app
box run claude
```

## How Box works

![The agent runs in an OS sandbox inside the box. Its requests go to Box, which checks each one against your policy before it reaches files, commands, the network, or MCP tools. Denied requests stop there.](docs/cli/images/how-box-works.png)

The agent runs in an operating system sandbox, so its own reads and writes stay within the files you
grant it. Box checks each shell command, network request, and MCP tool call against your policy
before it happens, and it does that outside the model, where nothing the agent reads can change the
answer.

You write policies in Dogwood, or start from one that comes with `box`. A rule can even depend on
what the agent already did, such as a limit of 60 calls to a server in an hour.

Your keys stay outside the box, too. When the agent calls its model or another service you've set
up, it only sees a placeholder, and Box puts in the real key as the request leaves.

## Box Core

Box Core is the engine under `box`. You can run it yourself, on your own machine or a cloud host, or
embed it in a Rust application. Instead of a profile, you describe each box in `box.toml` and its
policy in `policy.dw`.

## License

Apache License 2.0.
