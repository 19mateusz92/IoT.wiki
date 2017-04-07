# _Install_

`sudo pip install klein`

`sudo pip install --upgrade pyopenssl`

modify file /usr/local/lib/python2.7/dist-packages/packaging/requirements.py
change MARKER_EXPR = originalTextFor(MARKER_EXPR())("marker") to MARKER_EXPR = originalTextFor(MARKER_EXPR)("marker")

`sudo apt-get install python-dev python-rpi.gpio`