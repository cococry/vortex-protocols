# vortex-protocols

**TL;DR:** This repository holds the Wayland protocols that are used by [vortex-client](https://github.com/cococry/vortex-client) and [vortex](https://github.com/cococry/vortex) for window management and UI/UX shell purposes. 

---

You can think of vortex as a server that not only serves regular Wayland clients but also compositor shells (*well, more like a singular shell and multiple shell-adjacent clients*). When I say shell-adjacent clients, I am referring to individual processes that are closely integrated with the shell. 

Take for example a window switcher GUI displaying the buffers of the windows on the current workspace or a bar displaying their geometric makeup. Those are clients that need to be able to retrieve information related to the shell itself. I will be referring to the combination of a singular shell process and multiple (mostly) read-only, shell-adjacent processes as simply *the shell* from now on.

The protocols through which the shell and vortex communicate are maintained here. [vortex-client](https://github.com/cococry/vortex-client) uses those protocols internally and wraps them in an easy to use C-client API that the shell can adopt. 

Excluding `vt-background-v1`, non-shell clients can only execute read-only actions such as enumerating window titles or their geometry. In case you're wondering, `vt-background-v1` sets the background buffer to the contents of a buffer described by the client. 
