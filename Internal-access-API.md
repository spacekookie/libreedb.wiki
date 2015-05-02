This document tries to describe the access interface when using Reedb as a Gem. It also outlines what functions are even available to the HTTP interface and what other information is abstracted away from external applications.


	# Returns a list of all vaults tracked by Reedb (by the current user).
	# Vaults are ordered in a dictionary under their UUID that's used by the
	# Reedb daemon.
	# Note that vault information are abstracted down to the UUID, name, path
	# and size.
	#
	# => A dictionary of all vaults available for transactions
	#	
	available_vaults()


	# Creates a new vault on the current system. Returns nil if 
	# vault already existed at location. 
	# Returns a token if the creation and authentication was 
	# successful on the user side.
	#
	# Also adds that token to the @@tokens list
	#
	# Params: 	
	# 		'name' of the vault
	# 		'path' of the vault
	# 		user 'passphrase'
	# 		'encryption' method (:aes, :twofish, :auto)
	#
	# => Base64 encoded token | nil if errors occured.
	#
	create_vault(name, path, passphrase, encryption = :auto)


	# Removes a vault from the file system. This requires special privileges 
	# to do via this interface to prevent deleting vaults without the users 
	# permission. Will also fire a user interrupt to alert them of this 
	# behaviour depending on platform.
	#
	# Params: 	
	# 		'uuid' of the vault
	# 		'passphrase' of the vault
	# 		'token' of an application that 
	# 			needs to be authorised
	#
	# => Returns boolean describing success
	#
	remove_vault(uuid, passphrase, token)


	# Adds a new vault to the tracking scope of this Reedb daemon. 
	# Does not grant access or generate a new token for 
	# application interaction.
	# On a new install usually called just before requesting a token
	# 
	# Params: 	'name' of the vault
	# 		'path' on the systen
	#
	scope_vault(name, path)


	# Removes a vault from the application scope with a uuid.
	# Closes the vault from the active vault set.
	#
	# => Returns nil if no such vault was scoped before.
	#
	unscope_vault(uuid)


	# Request token for a vault permanently.
	# Only used if @@no_token == false. Unlocks a vault as well
	# with the user passphrase
	#
	# Params: 	'name' of the vault
	# 		'passphrase' to unlock
	#
	# => Returns token for vault
	#
	request_token(uuid, passphrase)


	# Request token for a vault permanently.
	# Only used if @@no_token == false. Unlocks a vault as well
	# with the user passphrase
	#
	# Params: 	'uuid' of the vault
	# 		'search' search queury as described in the wiki
	#
	# => Returns list of headers present in the vault
	#	according to the search queury
	#
	access_headers(uuid, search)


	# Request token for a vault permanently.
	# Only used if @@no_token == false. Unlocks a vault as well
	# with the user passphrase
	#
	# Params: 	'uuid' of the vault
	# 		'file_name' file identifier to access
	#
	# => Returns contents of a file either as it's current
	# 	version or it's edit history
	#
	access_file(uuid, file_name, history = false)


	# Ends the exchange with a vault. Removes token from active vault record
	# but keeps it in config memory for future reference unless called with
	# perm == true
	#
	# => Returns boolean describing success
	#
	close_vault(uuid, token, perm = false)