The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", 
"SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be 
interpreted as described in [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

### Blocklets

1. MUST be named in regards the purpose or core feature.
2. MUST be named in all lower case with only the hipehen and underscore 
charecters. i.e. [0-9a-z\_-]
2. MUST be human readable and in source code form.
3. MAY be written in any language (compiled, assembled, or interpreted).
4. SHOULD NOT duplicate existing blocklets' functionality.
5. SHOULD rely on `$BLOCK_INSTANCE` for making core selections.
6. MUST NOT require root privileges for any reason.

### Blocklet's Directory

1. SHOULD be named the same as the core executable.
2. MUST be self contained and hold all the blocklet's related files and 
resources.
3. MUST contain a `README.md`.
4. MAY include a `LICENSE.md` file that separately licences the blocklet from 
the main repo.
5. MAY include a `.gitignore` file.
6. MAY include a `Makefile` for the purposes of compiling the blocklet source.
7. MUST NOT contain any superfluous files.
8. MUST apply permission mask 644 to all files.
9. MAY break rule #8 when the blocklet is a script that may be directly 
executed. In this case, permission mask 755 SHOULD be applied.

### Blocklet's README.md

1. MUST mirror the blocklet's wiki page from the top of the file up to but not 
including `### Usage` but exclude the line of maintainers.

### Blocklet's Wiki Entry

1. The creation of a blocklet wiki entry is REQUIRED.
2. MUST be accurate and up to date prior to any pull request.
3. MUST adhere to the most recent version of `Blocklet-Wiki-Template.md`.
4. SHOULD use https://imgur.com to host all screenshots.
5. The wiki sidebar's blocklet list MUST be in alphabetic order.

### Pull Requests

1. SHALL contribute changes to only one blocklet.
2. MUST be merged as a single squashed commit.
3. Commit messages MUST begin with the name of the blocklet.
4. Commit messages SHOULD be written in imperative form. E.g. `myscript: add 
option to configure colors`, instead of `myscript: added option to configure 
colors`.
5. Commit messages first line SHOULD be 72 characters or less.
6. Commit messages SHOULD use lines below the first to outline each change made 
in the commit.
6. A contributor with write access SHALL NOT merge or push any changes they 
have made into the contrib repo.
