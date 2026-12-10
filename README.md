# xScout Ledger seals

[xScout](https://xscout.co.uk) publishes a probability for each football transfer, the xScout Index, and keeps every reading of it and every fan's call in a record called the Ledger.

Once a day the site works out a seal for each finished day of that record and puts it here, one small file per day in `seals/`. A day's seal is a hash of everything recorded that day, chained to the seal of the day before. Change one past figure and every seal from that day on comes out different.

Each file is one line: the day, the number of records, and the seal.

    2026-12-09 456 6ff10ee2dacd5cbb1859e5cce46076bc70d281a692d4ecfec90dccc5acc20061

A file is never changed once it's here. Keep a copy and you can check the record against it at any time. The seals as the site works them out now are at https://xscout.co.uk/ledger.

## One change to this repository's history

On 10 December 2026 the 39 commits made up to then were re-stamped. They carried a personal account name and an email address belonging to another company, neither of which was meant to be public. Their author and committer now read "xScout".

Nothing else changed. Every seal file has the same contents, and every commit keeps its date, its message and its place in the order. The files as they stood at the last of those commits have the same Git tree before and after: `b02ceb80b9414e932b57a076963974f06aed8b76`.

Changing a name changes a commit's ID, so the IDs are new. The last of those commits is now `8399a1511d8f972be91e5c67d803eb9a43956082`. If you kept a copy from before, its last commit has that same tree.

This was a one-off.
