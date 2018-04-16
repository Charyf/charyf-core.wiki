# Table of available storage providers

| Name | Install name | Description |
| --- | --- | --- |
| [Memory](https://github.com/Charyf/charyf-memory-storage) | memory | In memory (RAM) only implementation of storage provider |
---

Install name is the name of the strategy used with ``--storage-provider=`` argument during project generation.

# Note

Storage providers are used by internal mechanics and components to preserve the current state or any other required information. By providing for example Redis storage, you can have multiple instances sharing the same state.

# Contract

TODO - define strategy contract here