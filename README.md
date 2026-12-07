# home-k3s-first

Run daily studio jobs on a home PC for free, and fall back to AWS only when that PC is off or unreachable.

I built this for my own teaching work and I am its only user. Every day it runs real background tasks: video renders, lesson summary writes, and calendar or note updates. This public repository documents the architecture and rules; the working deployment repository stays private.

## The problem

These tasks can run in two places: an old desktop sitting at home, or a temporary cloud machine on AWS. Picking the target by hand every time wastes effort, and running everything on AWS bills per minute while the home PC sits idle most of the day. This setup checks the home PC first and falls back to AWS automatically when it is offline.

## Operating rules

1. **Choose the target before a job starts, never halfway through.** Because the home setup is a single machine, a job that fails mid-run cannot move to another node. If it dies, it has to be dispatched again from the beginning, and only when repeating it is safe (a video render can run twice; a calendar booking cannot).
2. **Run one job at a time on each side.** If a second request arrives while a job is already running, it waits in a single queue slot, and any request after that is refused. That prevents two runs from editing the same files or records at the same time.
3. **Alert only when the home PC changes state.** The dispatcher checks the home PC with a short timeout. It sends one alert when the PC stops answering and one when it comes back online, rather than spamming alerts every evening the machine is simply turned off.
4. **Publish only measured numbers.** Every published metric (cold-start time on each side, failover count, and cloud cost per task) comes directly from a command or log output, never from memory.

## Why k3s instead of a throwaway lab cluster

k3s installs as one binary on one machine with no ops team, yet uses the same Kubernetes objects and `kubectl` commands as a managed cloud cluster. Unlike a throwaway lab setup, this node runs real daily work on a real schedule.

## What is deliberately absent

No names of people or businesses, no personal counts, and no hostnames, IDs, IP addresses, or account numbers appear here. Those details stay in the private repository on purpose. If anything in this repo narrows down to a specific person or machine, please open an issue.
