As you can read here
https://github.com/roleoroleo/yi-hack-Allwinner-v2/issues/270
there is a problem with the model h60ga with firmware release 9.0.27.20

This version writes 2 files to the "backup" file system which has very little free space. Any change to a file on this partition can break the boot of the cam.

So both the hack procedure and the unhack procedure (which write the init.sh file) can brick your camera.
In this case, the only solution is to use the serial unbrick procedure described in the wiki https://github.com/roleoroleo/yi-hack-Allwinner-v2/wiki/Unbrick-the-cam

To avoid this problem, I prepared a different hacking procedure that completely overwrites the file system but I haven't tested it very much:
[sdhack_mtd_h60ga.tar.gz](https://github.com/roleoroleo/yi-hack-Allwinner-v2/files/7492119/sdhack_mtd_h60ga.tar.gz)