## Using `screen`

The following script contributed by @riddlez666 can help you to start the pool using `screen`:

```
#!/bin/bash

#ellamain:
screen -dmS ellageth /root/go/bin/geth --rpc --ws --unlock="ella_address" --password="/var/www/pool.ellaism.io/ellapass" --max-peers=500 --extra-data="" --identity="" --cache=128 

sleep 5

#pool2b:
screen -dmS ellapool2b /var/www/pool.ellaism.io/open-ethereum-pool /var/www/pool.ellaism.io/pool2b.json

sleep 5

#pool4b:
screen -dmS ellapool4b /var/www/pool.ellaism.io/open-ethereum-pool /var/www/pool.ellaism.io/pool4b.json

sleep 5

#pool9b:
screen -dmS ellapool9b /var/www/pool.ellaism.io/open-ethereum-pool /var/www/pool.ellaism.io/pool9b.json

sleep 5

#api:
screen -dmS ellaapi /var/www/pool.ellaism.io/open-ethereum-pool /var/www/pool.ellaism.io/api.json

sleep 5

#unlocker:
screen -dmS ellaunlocker /var/www/pool.ellaism.io/open-ethereum-pool /var/www/pool.ellaism.io/unlocker.json

sleep 5

#payout:
screen -dmS ellapayout /var/www/pool.ellaism.io/open-ethereum-pool /var/www/pool.ellaism.io/payout.json

exit 0
```