## exec user process caused "no such file or directory"

This would be happened due to format of `run.sh` on [pe3zx/misp-docker](https://github.com/pe3zx/misp-docker/blob/master/web/run.sh) is incorrect. Make sure EOL of `run.sh` file is Unix-style. You can change EOL on the file with `dos2unix` like this:

```
dos2unix run.sh
```