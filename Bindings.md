# Status Bindings

### CreateAccount(password string)
### RemindAccountDetails(password, mnemonic string)

### Login(address, password string)

When called `address` is used to locate geth account.

### UnlockAccount(address, password string, seconds int)

This method is deprecated, and will return error (asking you to rely `Login()` instead)

### CompleteTransaction(hash, password string)

### StartNode(datadir string)

### addPeer(url string)

### addWhisperFilter(filterJson string)

### removeWhisperFilter(id int)

### cleanWhisperFilters()