```
sudo apt-get install git-core make gcc libjpeg62-dev zlib1g-dev libc6-dev automake yasm
git clone https://github.com/FFmpeg/FFmpeg.git ffmpeg
cd ffmpeg
./configure --prefix=/home/user/ffmpeg/out
make
make install
cd ..
git clone https://github.com/Mr-Dave/motion.git
cd motion
autoreconf -fiv
./configure --prefix=/home/user/ffmpeg/out
```
`vi Makefile` and append to LIBS: `-lswresample -lrt` (some systems would also require `-llzma -lva`). This is a temporary workaround, solution is being discussed on the mail list
```
make
./motion -h
motion Version Unofficial-Git-5c6f4be, Copyright 2000-2005 Jeroen Vreeken/Folkert van Heusden/Kenneth Lavrsen

usage:	motion [options]


Possible options:

-b			Run in background (daemon) mode.
-n			Run in non-daemon mode.
-s			Run in setup mode.
-c config		Full path and filename of config file.
-d level		Log level (1-9) (EMG, ALR, CRT, ERR, WRN, NTC, ERR, DBG, ALL). default: 6 / NTC.
-k type			Type of log (COR, STR, ENC, NET, DBL, EVT, TRK, VID, ALL). default: ALL.
-p process_id_file	Full path and filename of process id file (pid file).
-l log file 		Full path and filename of log file.
-m			Disable motion detection at startup.
-h			Show this screen.

Motion is configured using a config file only. If none is supplied,
it will read motion.conf from current directory, ~/.motion or /usr/local/etc/motion.
```
