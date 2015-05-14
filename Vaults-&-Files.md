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
│   └── 338cc90cf8200e700257371f8be77c207f8e474b3be6028501f1057151984736.ree
├── logs
│   ├── 2015-05-07.log
│   ├── 2015-05-08.log
│   ├── 2015-05-10.log
│   └── 2015-05-11.log
└── shasums
    └── 338cc90cf8200e700257371f8be77c207f8e474b3be6028501f1057151984736.sum
```

The **config** is the most important bit of the vault. It contains information about when and where it was created, what version of Reedb with and lock/ encryption status flags.
Don't remove it. Ever.

The **cey** file contains the encrypted encryption key (according to c-lang). Delete it and say good-bye to any of your data. So...don't!

The **data** folder contains actual data-files (more on those in a byte). Files are never written onto disk in unencrypted form. Their data is _sometimes_ cached into ram but Reedb tries very hard to scrub data from memory as much as possible so that, even if your entire ram could be leaked, as little information as possible is being lost.

The **logs** folder contains logs. Duh. These logs are mostly debugging and verbose information about what the vault is doing, when a cache cycle was started and when massive file corruptions are detected. Most of the logs are thus found in the Reedb Master directory, not in the vaults themselves.

The **shasums** folder contains SHA-1 checksums of data-files. They provide a way for Reedb to quickly check if a file is or was corrupted. (Check the road-map on data integrity checkers btw)

===

Now that you understand what a vault looks like on the inside, let's have a look at data-files. On the disk they kinda look like this:
```
UG44bUNSF4fWVZRSttUVRPMDh3QT09JEY1dENRL2gwS3A1ak9nSWFJUDFM
NG9oOTlGN3ZJbXVEbVZJWW9FNVBjWDlEb0w1YXNHTzdsf31fdnh3bApNc2xE
bm00QnU1RFdMQzBEcTV2F45dFU2UTZtZlZ3cEFic1JZNGZST2pZT0JPODRE
Yq4s5bNucW1mSXoKOTBUN040cGMyRzJaN2JTZnNoVlJIYXpDYlBmb3U4a045
bFA4WHAzOVg0RExhNE1JUVlF9AEvWk1lSUJ6CitWR0lpS0l2UmZlN3g2aVh4
OGhPRjhqbktPNzladjdZ33fltUG82UHk4OStXNzlXbktCeWZiMDZVbQoy
ZCtuNVNtd0UrRVEwTWhXcy9EQW41b2V5U0hCZXBkWTFzS29LSWFsM0tUY3RL
bTVVan35rsdgnNCd3pwZz0=
```

But that's not what you're interested in. After deciphering a file, it looks somewhat like this:
```
{
	"header"=>{
		"name"=>"Lonely Robot",
		"urls"=>["www.myface.com", "mobile.myface.com"],
		"tags"=>["social media", "awesome", "web login"]
	},

	body"=>{
		"R1::1431604078567"=>
			"username"=>"jane",
			"password"=>"my_password_is_not_good"
		}, 
		"R2::1431604135400"=>{
			"password"=>"th1sP4ssW0RdIsAlittleBetter.HORSE_STAPLE_CAR_BATTERY!"
		}
	}
}
```

As you can see the file is broken into two parts. The header and the body. The header contains interesting information about what kind of file we're dealing with (a.k.a. metadata). It is cached in a variety of ways, it can be searched and it should **NEVER** be used to save sensitive information. The header is there to make interacting with files easier.
Below that, there is the body which contains the actual information we want to keep secure. But the body doesn't just contain that. As you can see, there is...version-ing! Each write action is considered a new version of a file. It then creates incremental changes to the file in new revision sections. The first part of a revision number is just a big 'R' and an integer to count a human readable version. For sorting purposes and to provide a better history, the second part of the version contains a time-stamp.

To interact with the file you can either choose the `history` flag to be `true` to get the entire file with all it's changes (to give users the ability to look up information they deemed to have lost).
Or you can set the `history` flag to `false` and only get the latest version of a file:

```
{
	"header"=>{
		"name"=>"Lonely Robot",
		"urls"=>["www.myface.com", "mobile.myface.com"],
		"tags"=>["social media", "awesome", "web login"]
	},

	"body"=>{
		"username"=>"jane",
		"password"=>"th1sP4ssW0RdIsAlittleBetterHORSE_STAPLE_CAR_BATTERY!!!"
	}
}
```

> Deleting fields at this time can only be done by writing `NIL` to the field. The old values will still show up in the version history BUT will be overwritten with `NIL` when compiling the current set of a file!