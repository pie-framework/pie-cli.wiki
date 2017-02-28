There are 2 contexts where you can run a `pie` command: 
* at the root of a pie
* in a pie item directory

## root of pie commands

* pie preview - run server w/ catalog ui, displaying readme etc, uses `docs/demo` as the item src
* pie publish - build catalog archive and send to catalog host
* pie clean - clean `docs/demo`

## pie item directory commands

* pie item pack - pack the item
* pie item clean - clean the item 
* pie item preview - run server that renders the item