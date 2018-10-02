This page introduces the main features of the CoCalc Terminal Environment.

**Linux Shell in a Browser Tab.** The CoCalc terminal environment brings the Linux command line to you in a browser tab. It appears when you open a file with extension `.term`.

**Extended Command Set.**
In addition to the usual commands available at user level in [Ubuntu Linux](https://www.ubuntu.com/), there are command line programming interfaces for sage, python2, python3, R, gap, java, julia, and octave. There is an extensive list of added executables at the [CoCalc installed software list](https://cocalc.com/doc/software.html).

**Collaboration and Side Chat.**
Like any other application in CoCalc, the terminal environment allows
more than one user to enter commands and view results in the same session. It also allows users participating in the same session to share comments by opening a chat for the terminal session by clicking the Chat icon at upper right.

**Disconnect and Resume.** If you disconnect your browser from CoCalc while you have a terminal session open, the contents are preserved until you reconnect, as long as the project is not restarted.

**Multiple Terminals in a Single Browser Tab.** You can use buttons at upper right to split the terminal frame vertically or horizontally. The split defaults to the middle of the frame, but the dividing line can be dragged to give more space to one of the new frames and less to the other. You can continue splitting to get even more frames in a single browser tab. Click the `x` icon at upper left to close a frame.

![](images/terminals4.png)

**Terminal Environment in Split Frame with File Editor.** If you open a source code file in CoCalc for editing, for example a .sh, .py, .R, or .rb file, you can split the editor frame and add a command session. That way, you can easily move between editing and running the code. There's a screenshot of this at the [Programming](https://github.com/sagemathinc/cocalc/wiki/Programming#question-i-would-like-a-split-browser-window-with-code-editing-in-one-half-and-a-command-line-terminal-in-the-other-half) page in the [CoCalc wiki](https://github.com/sagemathinc/cocalc/wiki).

**Anaconda Environment.** To use the [Anaconda data science platform](https://www.anaconda.com/), enter the command `anaconda5` in a terminal session. The shell prompt will change to notify you that you're now working in the default ("base") anaconda environment. To exit the
anaconda platform and continue your terminal session, use the command `exit-anaconda`.

*Note: an older version of anaconda is temporarily available with the command `anaconda3`. We recommend all new applications use `anaconda5`.*

**Learn more.** Find out more about the Linux command line at the [Linux Tutorial](http://ryanstutorials.net/linuxtutorial/), which
is one of several introductory topics at [Ryan's Tutorials](http://ryanstutorials.net/).

**Problems?** Are you experiencing any problems or is something missing? Click the `help` button at upper right while you are logged into CoCalc
to open a help request, or send email to help@sagemath.com.