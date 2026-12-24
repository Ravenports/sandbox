# sandbox

### Contributer Ravenports - Request Reviews and Assistance

This is the replacement for the [customsource](https://github.com/Ravenports/customsource) repository.
The problem with customsource is that it is a shared resource for unlimited contributers, and
a broken port by another contributer can prevent specification sheets from being generated,
or that contribution changes the current behavior of Ravenports.

This repository is meant for getting help finishing a new port, or to get feedback on changes
to existing ports, but completely in isolation.

#### Concept of Operations

This repository is essentially a template.  It will never change.
The contributer is expected to fork this repository into their own account.
From that fork, they should create a branch and place their ports on that branch.
When the import is complete, use the "create PR" option and submit the Pull Request
against this repository.

The PR will never be merged.  But it will send a signal to the Ravenports developers who
will close the fork's branch, and test the port.  If the port is in good shape, it will
be finished off and imported into Ravenports, otherwise the PR will be rejected with
detailed comments.  Actually the PR will be rejected in every case, but if it's accepted
the PR comments will reflect that.

#### Port Location

The every port is place in one of the 256 "Bucket" folders.  The directory name format is
"bucket_XX" where "X" is a hexidecimal character (0 .. 9, A .. F).  To determine which
bucket directory to use, use ravenadm to locate it.  For example, port names are case
sensitive.  if the port will be named "Jupiter", run this command:

    ravenadm locate Jupiter
	
You will see this response:

    Does not exist at [Conspiracy directory]/bucket_88/Jupiter

That informs you to create the "bucket_88" directory, and the "Jupiter" directory inside
that one.
