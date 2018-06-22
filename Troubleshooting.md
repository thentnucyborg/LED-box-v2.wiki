### Trouble uploading to Arduino within Linux
If you have access trouble when updating code to your Arduino within Linux, you have to set USB privlages in terminal:
```
$ sudo chmod 666 /dev/ttyACM0
```