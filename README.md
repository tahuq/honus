# honus

CIDR overlap checker tool: honus reads your network definitions from several sources and finds address ranges that collide before a tunnel or peering does.

## Where collisions come from

Every team picks `10.0.0.0/16` because it is the example in the documentation. Nothing goes wrong until two of those networks need to talk, and then routes prefer one side and packets for the other quietly disappear.

## Usage

```sh
honus plan.csv vpn.conf cloud-export.json
```

```
CONFLICT  10.0.0.0/16      prod-vpc  and  office-lan 10.0.12.0/24
CONFLICT  172.17.0.0/16    docker default  and  data-center
NESTED    10.8.1.0/24      inside 10.8.0.0/16 (same owner)
free      10.64.0.0/10     largest unused block
```

The second row catches many people: a container engine installed with defaults takes a range that the corporate network may already use, and that host then cannot reach those servers.

## Asking for space

```sh
honus alloc --size 22 --from 10.64.0.0/10 plan.csv
```

It returns the first aligned block of that size which overlaps nothing known, and prints the usable host count after the addresses your provider reserves.

## Inputs

CSV with `cidr,name,owner`, WireGuard and OpenVPN configuration, route table dumps and JSON exports from the major clouds. Both address families are handled, though free space reports for version six are rarely interesting.

## Install

```sh
zig cc -O2 honus.c -o honus
```

A plain C program; any compiler works.

## Flags

| Flag | Effect |
|---|---|
| `--ignore-nested` | report only partial and duplicate overlaps |
| `--reserve file` | ranges that must never be allocated |
| `--summarise` | merge adjacent blocks of one owner |
| `--dot` | graph of containment for Graphviz |

## Exit codes

0 no conflicts, 1 conflicts found, 2 a line could not be read, with its number.

## Planning advice

Carve a large private block into regions, then environments, and record each allocation in one file under version control. Run the check in review so a new range is compared before anyone builds on it. Renumbering a live network is among the most tedious jobs there is.

## Limits

honus knows only what you give it. A partner's internal ranges, a home router on a remote worker's desk or a forgotten lab network can still collide. Address translation can work around a conflict you cannot remove, at the price of harder debugging.

## A sample plan file

```
10.1.0.0/16,prod-eu,platform
10.2.0.0/16,prod-us,platform
10.3.0.0/20,ci-runners,build
10.4.0.0/24,office,facilities
```

Owners matter because nesting inside your own block is normal, while landing inside somebody else's deserves a conversation.

When two companies merge, run both plans through the checker on the first day. The list of conflicts becomes the migration backlog, and knowing its length early changes how the network work is scheduled. For each pair, decide which side moves based on how many hosts and how many hard coded addresses each one has, not on which team complains first. Record the decision beside the range.
