# home-k3s-first

A single-node k3s cluster on a home machine as the primary runner, with the
cloud as the checked fallback. This repository explains the concept in the
open; the working repository behind it is private and stays private.

I built this for my own teaching work and I am its only user. The tasks it
routes are real daily work: video renders, summary writes, calendar and
note updates.

## The problem

The tasks could always run in two places: an old desktop at home, or the
cloud, one throwaway instance per task. The side was chosen by hand, every
press, and the cloud path bills per minute while the desktop sits idle
most of the day. This design makes the desktop the automatic first choice
and keeps the cloud path as a fallback that already works.

## The rules

1. **Route at dispatch time, never mid-task.** A one-node cluster has
   nowhere else to restart a Job. A task that dies is re-dispatched, and
   only when the task is safe to run again from its inputs: a render is, a
   calendar write is not.
2. **One task at a time per side.** A press during a running task waits in
   a single queue slot; a press behind that is refused. Two concurrent
   runs would race on shared state, so they never happen.
3. **Probe, timeout, flip alerts.** The box is probed with a short
   timeout. One alert line fires when it flips from answering to not, and
   one when it returns. A line per press would be noise on every evening
   the machine is simply off.
4. **Numbers with sources.** Every number meant for publishing (cold start
   per side, fail-over count, cost per cloud task) comes from a command or
   a log, never from memory.

## Why k3s and not a lab cluster

One binary, one machine, no ops team, and every object and kubectl command
is the same one a managed cluster uses. Lab clusters are throwaway; this
one carries real work on a real schedule.

## What is deliberately absent

No names of people or businesses, no counts of anything personal, no
hostnames, ids, addresses, or account numbers, and nothing else that
points at the machines or services behind this design. Those live in the
private repository on purpose. If a detail here narrows the world down to a
specific person or system, that is a bug; please open an issue.
