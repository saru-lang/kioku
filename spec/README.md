# What kioku is

This is a draft until the first feature is built.

kioku keeps data in memory and answers over the protocol of [Redis](https://redis.io/docs/latest/develop/reference/protocol-spec/), so that existing clients work with it.

## What it does

Strings, hashes, lists, sets and sorted sets, keys that expire, messages to subscribers, and a log on disk from which the data comes back after a restart.

## What it does not do

Scripts in Lua, modules, and clusters.

## What is to be proved

The commands do what a simple model of the data says, and reading the log gives the state that wrote it. It is written from the public documentation of the protocol and the commands, never from the source of Redis, whose license does not allow that for a program under this one.
