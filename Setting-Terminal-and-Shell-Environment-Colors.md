SUSE has a nice enough color scheme but the dark blue on black background for directories is tough to see, so I figured out how to change it to Cyan.

![](https://github.com/gkhays/bash/blob/master/images/dircolors_darkblue.png)

My first attempt was a little heavy-handed and I edited /etc/DIR_COLORS and modified the DIR entry and set it to 01;36 (where 36 is cyan).

![](https://github.com/gkhays/bash/blob/master/images/dir_colors.png)

http://www.cyberciti.biz/tips/where-is-color-of-ls-command-defined.html

However, it might be a little more elegant to override LS_COLORS in your local .bashrc. E.g.

`# export LS_COLORS='di=33:fi=0:ln=31:pi=5:so=5:bd=5:cd=5:or=31:mi=0:ex=35:*.rpm=90'`

![](https://github.com/gkhays/bash/blob/master/images/export_dircolors.png)

It seems to be additive, so you could just change a single color, e.g.
`export LS_COLORS='di=33'`

Here is a screen-shot that shows directories as light blue, e.g.
`export LS_COLORS='di=94'`

![](https://github.com/gkhays/bash/blob/master/images/dircolors_lightblue.png)

* `di = directory`
* `fi = file`
* `ln = symbolic link`
* `pi = fifo file`
* `so = socket file`
* `bd = block (buffered) special file`
* `cd = character (unbuffered) special file`
* `or = symbolic link pointing to a non-existent file (orphan)`
* `mi = non-existent file pointed to by a symbolic link (visible when you type ls -l)`
* `ex = file which is executable (ie. has 'x' set in permissions).`

* `0   = default colour`
* `1   = bold`
* `4   = underlined`
* `5   = flashing text`
* `7   = reverse field`
* `31  = red`
* `32  = green`
* `33  = orange`
* `34  = blue`
* `35  = purple`
* `36  = cyan`
* `37  = grey`
* `40  = black background`
* `41  = red background`
* `42  = green background`
* `43  = orange background`
* `44  = blue background`
* `45  = purple background`
* `46  = cyan background`
* `47  = grey background`
* `90  = dark grey`
* `91  = light red`
* `92  = light green`
* `93  = yellow`
* `94  = light blue`
* `95  = light purple`
* `96  = turquoise`
* `100 = dark grey background`
* `101 = light red background`
* `102 = light green background`
* `103 = yellow background`
* `104 = light blue background`
* `105 = light purple background`
* `106 = turquoise background`

http://linux-sxs.org/housekeeping/lscolors.html<br>
http://leocharre.com/articles/setting-ls_colors-colors-of-directory-listings-in-bash-terminal/

Additional Links<br>
http://unix.stackexchange.com/questions/148/colorizing-your-terminal-and-shell-environment<br>
http://www.tldp.org/HOWTO/Bash-Prompt-HOWTO/x329.html<br>
http://www.askapache.com/linux/bash-power-prompt.html<br>