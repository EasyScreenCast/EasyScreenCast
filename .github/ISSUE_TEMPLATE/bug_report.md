---
name: Bug report
about: Create a report to help us improve
title: ''
labels: 'TYPE: bug'
assignees: ''
type: Bug

---

**Describe the bug**
A clear and concise description of what the bug is.

**To Reproduce**
Steps to reproduce the behavior:
1. Go to '...'
2. Click on '....'
3. Scroll down to '....'
4. See error

**Expected Behavior**
A clear and concise description of what you expected to happen.

**Current Behavior**
Tell us what happens instead of the expected behavior.

**Screenshots**
If applicable, add screenshots to help explain your problem.

**Logs**
Providing logs helps us come up with a solution that is most useful in the real world.

* Use `journalctl /usr/bin/gnome-shell -f` to monitor Gnome shell activity. Maybe the crash will log something.
* Log, **enable verbose debug logs** into options window, and after that try  
  `journalctl --since=today --no-pager | grep js`
* webcam info (needs "v4l-utils"):
  `v4l2-ctl --all`
* webcam info:
  `for VIDEO_DEVICE in /dev/video* ; do echo ; echo ; echo $VIDEO_DEVICE ; echo ; v4l2-ctl --device=$VIDEO_DEVICE --list-inputs ; done`
* webcam info (needs "gstreamer1.0-tools"):
  `GST_DEBUG=v4l2src:5 gst-launch-1.0 v4l2src num-buffers=1 ! fakesink | grep probed`

**Your Environment**
Include as many relevant details about the environment you experienced the bug in.

* Where did you download the extension?
  [ ] Gnome shell extension website
  [ ] From Git (Add commit tag)
  [ ] From your distribution

* Gnome shell version (`gnome-shell --version`):

* Operating System and version (`lsb_release -a`):

* Display server: Wayland / X11 / Other

**Possible Solution**
Not obligatory, but suggest a fix/reason for the bug.

**Additional context**
Add any other context about the problem here.
