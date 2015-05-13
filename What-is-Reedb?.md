Reedb is a _database_ unlike others. It creates secure storage containers called _Vaults_ that can store sensitive information in completely encrypted form on the file-system.
It is written in Ruby, can be installed by developers and users alike and brings most of it's own dependencies. Most importantly: it is made for native/ local app development. Yes it uses Ruby. Yes, it has an HTTP interface. No! Don't use it on the web. Ever! Thank you.

### Files? Vaults? What?

Reedb can be used in a multitude of ways. And the other documents in the reading list will go into more detail about that. For now you should know that Reedb creates and manages vaults. Vaults can be placed anywhere on the file-system where Reedb (aka the user that runs it) has access. That means that vaults can be moved, thrown into a Cloud storage and even taken with you on a USB thumb drive.

The idea is portability of data. In the end, a vault is just a folder with a custom extension (.reevault) and a very specific file/ folder layout inside.

Vaults are file-based storage containers (the word database might be a bit overkill) which means that data is sorted into data-sets (aka files). (More on vaults and files in a different document).


### Interfaces

Reedb is, in a way, just a way to interact with Vaults. It provides a variety of interfaces to do CRUD on vaults and handle large amounts of data. Theoretically you could write your own parser for vaults and handle all of the read/ write/ update/ delete actions on vaults manually.

So that you don't have to do that Reedb also provides a few interfaces to interact with vaults.


##### Ruby developer?

If you develop in Ruby you're in luck. You can just use Reedb as a gem! Yay. That means you use the Gem Interface and don't have to worry about anything like the daemon or HTTP wrappers. There is a whole section about how to use Reedb as a gem!

All you should know now is that it's rather simple and starts with `require 'reedb'` and ends with `Reedb::Core::terminate` :)


##### Everybody else

If you don't like or know Ruby, you're still in luck. You can use Reedb without having to use Ruby. Possible via a daemon and HTTP interface that lets you interact with almost everything Reedb has to offer. Things that it doesn't offer by default can be enabled with a config file change.

Again, there is a while section about how to use Reedb via HTTP. It is a bit more complex but the interface stack makes it just as easy to use!

===

I hope this document could roughly explain what Reedb is. Make sure to continue reading the documentation. To very quickly make your data look like this:

	dkt6ckZ6V0xvdHdCaWpWUFdaVVdDQT09JGxPVk9pSjNYMHFML3lCaGZ1UlpQ
	U0d4bmNaOWdySXpsd3ErOHdJQ20zQ0hzZFF6RmtFOTRBNWh2MWVqZQpXc0RG
	ZGQ5dXViL1Q0MjBGd2FwZW03eW94Vk1IcFlEWGlsRmt5dEl5ZHNTemVsTnNu
	eXY0dUFnaytick0KNGRHSzY4OENTenk0OUpINjFoNVJBdFhlSVJsZ1NLMng4
	elJYTHZZalkrUWFRdjZST3BtaHhzSFhUOXF3Ck05RE5xenduZHliRjJGa3A0
	KzRaZU82VUgwN2Z6WFBxQm1JZ3JJa3pBdkZ6c0JSaDNIZlpIUnBpb2tJRApT
	L1Zsbkp6U01IVnkvZGVMY3ZkKzk0L2pPbkp3Q1hQUnEzdzdNbTBGK05YU1Y0
	MTJsS0FYR3ZWWDhzN08Ka0JkeEtCd0xldmE3L05HZy9BNnBCcWdMcXh1L0NJ
	blAyWWhhN040cG13VXoxeGwvcU14NWo0MkhkaGtHCjVZMlkxL1N4WlZjVlFV
	M0VtQUxoeXlLZlBsZnpjTUIzRm1IYnpjcWdQU0RMRTBiSWtZbVpvL3NyN1VR
	RQpVRHVqVndnPQ==


[Next up in the reading list: [Vaults & Files](https://github.com/tr-lonelyrobot/reedb/wiki/Vaults-&-Files)]