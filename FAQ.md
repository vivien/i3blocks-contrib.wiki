###  What is a blocklet?

A blocklet is the configuration of a single block, part of the status line. This repository is dedicated to collecting the vast work of the i3blocks community in creating these blocklets.

### Can I share a blocklet that I've written?

Absolutely! See the [guidelines](https://github.com/vivien/i3blocks-contrib/wiki/Contributing#blocklet-contributions) on blocklet contributions.

### What if there is already a similar blocklet to mine in the repo?

Still okay! There are many different ways to write the same blocklet. Some people don't want certain dependencies. Some people like one look and feel over another. Some people want bells and whistles. Some people want minimalism. If you think your blocklet is different enough, submit it.

### Can I request a blocklet that doesn't exist yet?

Yes, create an issue on the [issues page](https://github.com/vivien/i3blocks-contrib/issues) with your request. Please include [Request] in the title of the issue. Contributors will discuss the request and if you are lucky the request may be implemented.

### What is the difference between blocklets here and those in [i3blocks](https://github.com/vivien/i3blocks)?

The blocklets in the main i3blocks repository are considered core blocklets that most users would want enabled by default, and that depend only on GNU standard utilities like bash and perl. The blocklets in this repository are allowed to have reasonable dependencies and are not required to be desirable for everyone. If you want to contribute a blocklet, you should most likely contributed it here, not to i3blocks.

### A blocklet doesn't work or I've found a bug, how can I best report it?

Create an issue on the [issues page](https://github.com/vivien/i3blocks-contrib/issues). Make sure to  include as much information as possible. If a blocklet is showing no output or wrong output, also make sure to try running it from the command line and to post any interesting results.

### Blocklets refer to `$SCRIPT_DIR`, what does that mean? How can I use it?

`$SCRIPT_DIR` is a generic stand-in for the location of the current script.
For example, if a blocklet recommends the config                                
                                                                                   
```                                                                                
[example]                                                                          
command=$SCRIPT_DIR/example.ext                                                    
interval=5                                                                         
```                                                                                
                                                                                   
and you cloned i3blocks-contrib into ~/i3blocks-contrib you might put                                                                   
                                                                                   
```                                                                                
[example]                                                                          
command=~/i3blocks-contrib/example/example.ext                                            
interval=5                                                                         
```                                                                                
                                                                                   
Alternatively, you can pass `$SCRIPT_DIR` as an environmental variable to i3blocks from your i3 config.         
E.g. if you keep all the scripts you use in ~/blocklets, then in your i3 config you could put                                                                      
                                                                                   
```                                                                                
bar {                                                                              
        status_command SCRIPT_DIR=~/blocklets i3blocks                              
}                                                                                  
```                                                                                
                                                                                   
Then anywhere in your i3blocks config you can refer to `$SCRIPT_DIR`.              
If you keep all the scripts in a flat hierarchy, then you could use                
                                                                                   
```                                                                                
[example]                                                                          
command=$SCRIPT_DIR/example.ext                                                    
interval=5                                                                         
```                                                                                
                                                                                   
Or if you leave each blocklet in its own directory you could use                   
                                                                                   
```                                                                                
[example]                                                                          
command=$SCRIPT_DIR/example/example.ext                                            
interval=5
```

### My persistent blocklet works on the command line, but doesn't work in my bar

Commands like grep and sed do tricky buffering that may produce different behavior when run from the command line versus when called from i3blocks. In many cases this is useful but for persistent blocks using grep or sed, not flushing stdout immediately means your bar doesn't update. To fix this issue, use `stdbuf -oL` to prevent this kind of output buffering. See the [bandwidth blocklet](https://github.com/vivien/i3blocks-contrib/blob/master/bandwidth/bandwidth) for an example in action.
            
---

#### Take a look at [i3blocks' FAQ](https://github.com/vivien/i3blocks/wiki/FAQ) for more often confusing details.
