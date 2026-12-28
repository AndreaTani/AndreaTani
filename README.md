# Hi, I'm Andrea

Senior .NET back-end engineer from Italy, with 15+ years of C# and SQL Server behind me, some of them as a DBA.
I work best where application code meets large amounts of data: I've cut a nightly batch from about 6 hours to 2–3, and helped move a monolith to .NET 8 microservices.

## What I'm building

**[SqlServerMcp](https://github.com/AndreaTani/SqlServerMcp)**: a C# MCP server that gives AI agents safe, read-only access to SQL Server.

- The agent never sends SQL, only structured requests on an allow-list of tables
- A dedicated database user, with `SELECT` granted table by table and explicit `DENY`s
- Known risks and countermeasures, including the ones still missing, in [SECURITY.md](https://github.com/AndreaTani/SqlServerMcp/blob/main/SECURITY.md)

Work in progress: `list_tables` and `describe_table` are done, `query_table` is next.

## Also

- **[BB_RPG_DiceSet](https://github.com/AndreaTani/BB_RPG_DiceSet)**: a dice library for tabletop RPGs, [on NuGet](https://www.nuget.org/packages/BB_RPG_DiceSet). You can [try it in the browser](https://andreatani.github.io/BB_RPG_DiceSet/).
- **[ConwayDesk](https://github.com/AndreaTani/ConwayDesk)**: Conway's Game of Life for the Windows desktop, in WPF.

## Tools I use

C# · .NET 10 / .NET 8 · ASP.NET Core · SQL Server · T-SQL · Dapper · xUnit · Moq · Docker

## Get in touch

[LinkedIn](https://www.linkedin.com/in/andrea-tani/)
