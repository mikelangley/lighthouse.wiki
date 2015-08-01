A good way to test your changes is to run multiple copies of the app locally, pointed to a miniature test Bitcoin network + Lighthouse server. This page explains how to set it up.

# Set up a regtest network

Grab Bitcoin XT. Run it like this

    $ bitcoind -regtest &
    $ mkdir /tmp/lh
    $ bitcoind -regtest -datadir=/tmp/lh/regtest2 -listen -connect=127.0.0.1 -port=18445 -rpcport=18000 &
    $ bitcoin-cli -regtest generate 130



You should now have two Bitcoin nodes connected to each other, with a custom block chain just for you. The ports are important: Lighthouse expects the nodes to be on ports 18444 (default) and 18445.

# Run a local Lighthouse server

Find the PledgeServer class and create a run config in IntelliJ for it. Call it something like "Server (regtest)", and then set the program arguments to be:

    --dir=/tmp/lh/server --net=regtest --log-to-console

Make sure you created /tmp/lh/server first.

Now run the server and you should see it print out a message saying it's listening on port 13765.

# Create run configs for a few characters

Find the class Main in the client module, right click on it to create a run config for it. Call it something like "Alice (regtest)".

Give it the following command line args:

    --name=alice --net=regtest --appdir=/tmp/lh/alice --debuglog --resdir=/Users/mike/Source/Lighthouse/app/client/src/main/resources/lighthouse --updates-url=http://localhost:8000/

Obviously, adjust the --resdir flag to point to wherever you have checked out the Lighthouse source.

Now duplicate it a few times (there's a button above the list on the left) and change "alice" to "bob" and "charlie", so now you have a few run configs that lets you run the app in parallel to simulate different users.

# Run Alice+Bob and send some money to them

Run the Alice and Bob apps. Move the windows so they don't overlap - the app will remember the positions across restarts. Copy the address of Alice's wallet and then send some local test coins:

    $ bitcoin-cli -regtest sendtoaddress <bitcoin address> 2.0

You should see the balance go up in the Alice window. Do the same for Bob.

# Create a project and distribute it

In Alice, create a project and call it something like "Test 1". Set the server to localhost. Save it to the directory the app is using (/tmp/lh/server). On MacOS X you can press / in the file chooser to open up a path selector window so you can navigate there directly. Otherwise you can save it and copy it manually.

Now simulate sending it to Bob. You can just drag the project from Alice's overview screen directly into Bob and it should slide in from the top.

If you open the project in Bob you should see the pledge button. If you get an error about the server not knowing about it, you probably need to press Cmd+R to force a server refresh or just restart the app. In future this problem will go away and no manual refresh will be needed.

# Make a pledge

In Bob click pledge and pledge some money. You should see the pie slice animate in. Switch back to Alice and press Cmd/Ctrl+R and you should see Bob's pledge appear. Alice can pledge to her own project too, and then try claiming the project. If that all works, congrats, you're fully set up.