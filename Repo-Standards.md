The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

### Oneliners

1. MUST be named in regards the purpose or core feature.
2. MUST be human readable and in source code form.
3. SHOULD NOT contain loops, ifs, or variable assignment.
4. SHOULD be written in pure shell script.
5. SHOULD rely on `$BLOCK_INSTANCE` for making core selections.
6. MUST NOT require root privileges for any reason.
7. MAY be a simplified version of any existing full blocklet.
8. SHOULD NOT duplicate existing oneliners' functionality.

### Blocklets

1. MUST be named in regards the purpose or core feature.
2. MUST be named in all lower case, numbers, hyphens, and underscore characters. i.e. [0-9a-z\_-].
2. MUST be human readable and in source code form.
3. MAY be written in any language (compiled, assembled, or interpreted).
4. SHOULD NOT duplicate existing blocklets' functionality.
5. SHOULD rely on `$BLOCK_INSTANCE` for making core selections.
6. MUST NOT require root privileges for any reason.

### Blocklet's Directory

1. MUST be named the same as the core executable.
2. MUST hold all the blocklet's related files and resources.
3. MUST contain a `README.md`.
4. MAY include a `LICENSE.md` file that separately licences the blocklet from the main repo.
5. MAY include a `.gitignore` file.
6. MAY include a `Makefile` for the purposes of compiling the blocklet source.
7. MUST NOT contain any superfluous files.
8. MUST apply permission mask 644 to all files.
9. MAY break rule #8 when the core blocklet script may be directly executed. In this case, permission mask 755 SHOULD be applied to the script.

### Blocklet's README.md

1. MUST mirror the blocklet's wiki sections: name, screenshot(s), description, dependencies, optional dependencies, and installation.
2. MUST NOT include maintainers.
3. MUST change the name href from the blocklet's repo directory to the blocklet's wiki page.
4. SHOULD NOT include any additional information.
5. MUST NOT manually wrap lines of any length.
6. SHOULD NOT include an installation section.

### Blocklet's Wiki Entry

1. The creation of a blocklet wiki entry is REQUIRED.
2. MUST be accurate and up to date prior to any pull request.
3. MUST adhere to the most recent version of `Blocklet-Wiki-Template.md`.
4. SHOULD use https://imgur.com to host all screenshots.
5. MUST NOT manually wrap lines of any length.
6. SHOULD NOT include an installation section.

### Pull Requests

1. SHALL contribute changes to only one blocklet.
2. MUST be merged as a single squashed commit.
3. Commit messages MUST begin with the name of the blocklet.
4. Commit messages SHOULD be written in imperative form. i.e. what the commit will do, not what you did. e.g. `myscript: add option to configure colors`, instead of `myscript: added option to configure colors`.
5. Commit messages first line SHOULD be 72 characters or less.
6. Commit messages SHOULD use \* bulleted lists below the first to outline each change made in the commit.
6. A contributor with write access SHALL NOT merge or push any changes they have made into the contrib repo.
