# BMD Agent

BMD Agent is a persistent, physics-grounded scientific reference,
troubleshooting, and coordination agent for the BMD Lab.

It helps researchers connect information from the group's computational
infrastructure, scientific documentation, curated knowledge, research data,
and software while preserving clear boundaries between those systems.

BMD Agent is an independent project. It is not part of BMD Compute, BMDex,
BMDwiki, or the BMD Lab website.

## What it is for

Use BMD Agent when you need help to:

- understand what a calculation did and what evidence exists;
- inspect BMD Compute runs and VASP outputs;
- compare related runs;
- diagnose convergence or termination problems;
- check the BMD PowerSLURM queue;
- understand how BMD Compute capabilities are advertised;
- decide what information should be checked next.

## Current scope

BMD Agent v0 is observational. It can inspect authorized resources, perform
analysis, and provide evidence-backed scientific and technical advice.

It may not modify authoritative BMD resources, submit or cancel jobs, edit
repositories, deploy software, publish information, or adopt scientific
standards.

Scientific conclusions still require human validation. The agent should keep
important distinctions clear, for example:

- an ML prediction is not a DFT result;
- a completed calculation is not automatically a validated calculation;
- a workflow implementation is not evidence that the workflow has been
  scientifically validated;
- absence from a database does not prove novelty;
- negative formation energy is not the same as thermodynamic stability against
  competing phases.

## Command-line use

Where BMD Agent is installed and configured, the command is:

```bash
bmd-agent
```

With no command, it displays the status of configured BMD repositories.

Common commands:

```bash
bmd-agent status
bmd-agent queue
bmd-agent compute
bmd-agent structure <remote-directory>
bmd-agent inspect-run <remote-flow-root>
bmd-agent compare-runs <flow-a> <flow-b> [<flow-c> ...]
bmd-agent diagnose-run <remote-flow-root>
```

The remote path commands read only from authorized PowerSLURM locations.

## Configuration

A deployment needs a local resource configuration telling BMD Agent what it may
inspect. The default Linux location is:

```bash
~/.config/bmd-agent/resources.toml
```

On Windows:

```powershell
%APPDATA%\bmd-agent\resources.toml
```

You can also point BMD Agent to a specific file:

```bash
export BMD_AGENT_RESOURCES=/path/to/resources.toml
```

Normal users should not edit deployment configuration unless asked by the
maintainer.

## Related tutorials

- [Working on the TAU Supercomputer](https://github.com/bmd-lab/tutorials/wiki/Working-on-the-TAU-Supercomputer)
- [High-throughput computing on POWER](https://github.com/bmd-lab/tutorials/wiki/High%E2%80%90Throughput-Computing)
- [Using PyMatGen](https://github.com/bmd-lab/tutorials/wiki/Using-PyMatGen)
