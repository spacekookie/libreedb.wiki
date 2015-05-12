_This document aims to explain vaults and their files._

As the introduction to Reedb already covered, vaults are essentially just special folders with a fancy ending and layout inside. They are identified by their config and contain folders for data, logs and checksums as well as additional files for cryptography keys and buffers. It is recommended not to meddle with the internal processes of a vault. It makes them angry.

### Basic Layout

The following `tree` command shows very well how vaults are structured

```
[ Desktop ] $>  tree default.reevault/
default.reevault/
├── cey
├── config
├── data
│   └── 338cc90cf8200e700257371f8be77c207f8e474b3be6028501f1057151984736.ree
├── logs
│   ├── 2015-05-07.log
│   ├── 2015-05-08.log
│   ├── 2015-05-10.log
│   └── 2015-05-11.log
└── shasums
    └── 338cc90cf8200e700257371f8be77c207f8e474b3be6028501f1057151984736.sum
```

The **config** is the most important bit of the vault. It contains information about when and where it was created, what version of Reedb with and lock/ encryption status flags.
Don't remove it. Ever. If you do I wish you good luck in stealing a super computer to brute-force your data to get it back :)

The **cey** file contains the encrypted encryption key (according to c-lang). However without some parameters from the config this file is useless. Still...don't delete it.

The **data** folder contains actual data-files (more on those in a byte). Files are never written onto disk in unencrypted form. Their data is _sometimes_ cached into ram but Reedb tries very hard to scrub data from memory as much as possible so that, even if your entire ram could be leaked, as little information as possible is being lost.

The **logs** folder contains logs. Duh. These logs are mostly debugging and verbose information about what the vault is doing, when a cache cycle was started and when massive file corruptions are detected. Most of the logs are thus found in the Reedb Master directory, not in the vaults themselves.

The **shasums** folder contains SHA-1 checksums of data-files. They provide a way for Reedb to quickly check if a file is or was corrupted. (Check the road-map on data integrity checkers btw)

