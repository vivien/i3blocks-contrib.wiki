# [Script Name](https://github.com/vivien/i3blocks-contrib/tree/master/script_name)

*Maintainers is for current maintainers, not authors. If you do not want to be contacted about supporting this script and Wiki entry, you are not a maintainer, regardless of your contribution history. Maintainers is alphabetic. If nobody is maintaining the script, use `Maintainers: orphaned`. If you as a user are reading this, DO NOT contact maintainers directly. Open an issue or pull request and @mention the maintainers in your post (Github will alert them). There are likely others in the community that can and will help with your problem (do not worry if there are no maintainers). Also, your problem may be of interest to others both now and in future. If you find orphaned scripts, feel free to become a maintainer if you feel familiar enough with the code. Delete this italic text when posting.*

Maintainers: @jpleau, @Nycroth, @Zopieux

*Screenshot(s) (Cropped), minimum of one. Delete this italic text when posting.*

[![Screenshot](https://i.imgur.com/Ytxua6Z.png)](https://i.imgur.com/Ytxua6Z.png)
[![Screenshot](https://i.imgur.com/tWYjhOl.png)](https://i.imgur.com/tWYjhOl.png)

1 paragraph follows with information on the script and it's design goals. Why was it written? What does it do? DO NOT answer how it is used or works here!

### Dependencies

* i3blocks Version >= 1.5
* Unicode Font Support
* [Font Awesome](https://fortawesome.github.io/Font-Awesome/)
* [boost-libs](http://www.boost.org/)

##### Optional

* [python3-feedparser](https://pypi.python.org/pypi/feedparser)

### Installation

This section is allowed and notes anything special required to install and use the script. You SHOULD NOT need this section and may thus delete it. Refer to the [[Installation]] page in the wiki to see how your script can be structured to disregard this section. Again, use of this section is highly discouraged.

### Usage

*Remove any unused fields in the config below. Leave in ONLY fields that must be filled for your script to function (choosing any reasonable default is fine). Avoid modifying any fields that are not critical to your script running successfully (eg. color). Delete this italic text when posting.*

```ini
[script]
#label=
command=script_name.ext -f -l -s
interval=30
#signal=
#full_text=
#short_text=
#color=
#min_width=
#align=
#name=
#instance=
#urgent=
#separator=
#separator_block_width=
#markup=
#format=
```

```
script_name.ext [-f [-l]] [-a] [-g] [-s]
    -f    Force execution
    -l    Leave alone
    -a    Always run
    -g    Use grep instead of internal
    -s    Suppress information
```

This is where everything else should go about the script. Examples would include:
* MUST be run with the `-s` flag for it to work with i3blocks
* SHOULD be run with `interval=30` or less
* Is Pango mandatory? Optional? Unusable?

Or perhaps, a paragraph about how your dependencies work. For example, maybe this script only needs python3-feedparser if the `-f` or `-a` flags are used.

Perhaps you have a paragraph or two about internals of the program itself so that users can make minor configuration changes such as a hard coded colour or design choice without a patch or Github issue.

Another paragraph perhaps about how you could go about filtering the output with another program and a pipe? Explain how the clickable icons in the blocklet work? Any environment variables? This section is similar to a man page for your script, so be through. You get the idea...

#### Examples

This is where some handy example usages may be placed (if needed/desired). This section will often not be needed (and thus omitted) but may be used here if it will aid usability.

### Related Scripts

* [mutt_script.py](https://github.com/vivien/i3blocks/wiki/mutt_script.py) -
This version focuses on Mutt instead
* [script_nameng.ext](https://github.com/vivien/i3blocks/wiki/mutt_script.py) -
Forked to redesign the render engine

---

*The included patch is for those wishing to make a patch contribution and should be unneeded when posting initially. Simply delete everything below the above horizontal rule when posting initially. At the very least, delete this italic text when posting.*

### Patch: Unicode Removal

Maintainers: orphaned

Last Update: 2015-06-19

*Screenshot(s) (Cropped), if any. Delete this italic text when
posting.*

```diff
t a/script_name.ext b/script_name.ext
index cafe476..f687073 100755
--- a/script_name.ext
+++ b/script_name.ext
@@ -80,7 +80,7 @@ def check():
             log.write(str(datetime.datetime.today()) + ' ' +
                       '(' + str(feed.get('status', '---')) + ') ' +
                       str(feed.get('href', 'No URL Available')) + ' - ' +
-                      str(['', 'Poorly Formatted Feed ~'][feed.bozo]) + "\n")
+                      str(['', 'Poorly Formatted Feed'][feed.bozo]) + "\n")

         if feed.get('status') != 200:
             continue
```

This is a few paragraphs about the patch. The patch MUST be git compatible. Now explain the who, what, when, where, why, and how of the patch. When explaining, write pretending that, following an update to the script, a user can no longer use your patch (you're no longer here) but wants to change the script themselves. Explain why the changes take place and what you roughly did. You can assume a user manually modifying the script is semi-literate in the language. Any secret sauce should be explained however. Also, patches should only be posted here if their goal conflicts with that of the script itself. For example, a patch to remove Unicode/Font Awesome characters makes sense. Think about contributing or forking the script first before adding your patch here. Wiki patches should always be a last resort as updates to the script require new patches to be created.
