### Changed

- **Up to 5120 connections per download** once **Options → Connection → Allow more than 32 connections** is ticked (was 128): the default number, a server's exception, a site rule, the command line's `-c` and aria2's `split` take 1 to 5120. The memory a download holds for the disk stays the same, shared among its connections. More connections help only on a server that sends each one at a limited speed and allows that many from one address; most allow far fewer, and MDM learns a server's limit and asks for fewer there.
