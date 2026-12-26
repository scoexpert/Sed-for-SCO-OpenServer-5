# GNU sed for SCO OpenServer 5

Change text in files with one command, using `-i` to edit a file in place and `-E` for modern patterns. SCO's own `sed` has neither.

It installs as `gsed`, so SCO's `sed` stays as it is.

This is GNU sed 4.10, packaged by SCO Expert and tested on OpenServer 5.0.5, 5.0.6 and 5.0.7. It needs nothing else installed.

**[Download GNU sed 4.10](https://github.com/scoexpert/Sed-for-SCO-OpenServer-5/releases/latest)** · [More SCO OpenServer 5 binaries](https://scoexpert.com/guides/sco-openserver-5-binaries/)

## Install

If you already have our 4.8, read [Update from 4.8](#update-from-48) first.

As root, in an empty directory on the SCO machine, download the package with [our curl](https://github.com/scoexpert/curl-for-SCO-OpenServer-5):

```sh
/usr/local/bin/curl -LO https://github.com/scoexpert/Sed-for-SCO-OpenServer-5/releases/download/v4.10/sed-4.10-vols.tar.gz
```

Or download it on another machine and copy it over. Then, in the same directory:

```sh
gunzip -c sed-4.10-vols.tar.gz | tar xf -
/etc/custom -i -z `pwd`/sed-4.10-vols -p Scoexpert:GSED
/etc/custom -v strict -p Scoexpert:GSED
/usr/local/bin/gsed --version
```

The third command should report 0 discrepancies, and the last one should show 4.10. If it doesn't, the reason is in `/var/adm/sed-ccs.log`.

## Update from 4.8

If you installed our 4.8 package, remove it before you install the new one:

```sh
/etc/custom -p Scoexpert:GSED::4.8 -r
```

If you unpacked 4.8 by hand, it stays in `/usr/local/sed-4.8`. Take that directory out of your `PATH` when you no longer need it.

## Use it

```sh
gsed -i.bak 's/oldserver/newserver/g' settings.conf     # edit the file, keep a copy
gsed -E 's/([0-9]+)-([0-9]+)/\2-\1/' list.txt           # modern patterns
gsed -n '/START/,/END/p' app.log                        # print one section
```

`-i.bak` keeps the original as `settings.conf.bak`. Use `-i` alone if you don't want the copy.

## What's new since 4.8

- The GNU project's own fixes since 4.8
- Tested as a package on 5.0.5 and 5.0.6 as well as 5.0.7

## Good to know

- **Limits:** files up to 2 GB. Accented letters and other UTF-8 characters are treated as separate bytes.
- **The earlier version** is still available as [GNU sed 4.8](https://github.com/scoexpert/Sed-for-SCO-OpenServer-5/releases/tag/v1.1.0).

## Remove

```sh
/etc/custom -p Scoexpert:GSED -r
```

## Source

`sed-4.10-source.tar.gz` on the [release page](https://github.com/scoexpert/Sed-for-SCO-OpenServer-5/releases/latest) has the original source, which we didn't change, and how it was built. That is also in [sco](sco/README).

## Licence

GNU sed is free to use and share under the [GNU GPL version 3](LICENCE).
