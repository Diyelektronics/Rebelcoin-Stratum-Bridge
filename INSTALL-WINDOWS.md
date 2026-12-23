# Rebelcoin Stratum Bridge - Windows Installation Guide

Version 1.0.0-beta - DIY EleKtronics

## Step 1 - Install Python

Download Python from https://www.python.org/downloads/

Python 3.12 is the tested version. Select Add Python to PATH during installation.

Verify in PowerShell:

    python --version

## Step 2 - Install Git

Download Git from https://git-scm.com/download/win

Verify in PowerShell:

    git --version

## Step 3 - Install Rebelcoin Core

Install Rebelcoin Core from a trusted official source. Start Core and allow the blockchain to synchronize completely.

## Step 4 - Configure Rebelcoin Core

Locate rebelcoin.conf in your active Rebelcoin data directory. Add or update the following settings:

    server=1
    rpcuser=YOUR_RPC_USERNAME
    rpcpassword=YOUR_STRONG_RPC_PASSWORD
    rpcport=10506
    rpcbind=127.0.0.1
    rpcallowip=127.0.0.1

Choose your own private RPC credentials. Save the file and restart Rebelcoin Core.

## Step 5 - Verify Blockchain Synchronization

Open the Rebelcoin Core RPC console and enter:

    getblockchaininfo

Verify that blocks and headers match and initialblockdownload is false.

## Step 6 - Create a Mining Address

In the Rebelcoin Core RPC console enter:

    getnewaddress "DIY-Mining" "legacy"

Save the resulting Rebelcoin wallet address.

## Step 7 - Download the Stratum Bridge

Open PowerShell in the directory where you want to install the bridge.

    git clone https://github.com/Diyelektronics/Rebelcoin-Stratum-Bridge.git
    cd Rebelcoin-Stratum-Bridge

## Step 8 - Install Python Dependencies

    python -m pip install -r requirements.txt

## Step 9 - Configure the Stratum Bridge

    Copy-Item .\pool.conf.example .\pool.conf
    notepad .\pool.conf

Enter your RPC username, RPC password and Rebelcoin mining address.

Change serverurl to your computer LAN IP address followed by port 3338. Use ipconfig to identify your LAN IPv4 address.

Save the configuration file. Never publish or share pool.conf.

## Step 10 - Configure Windows Firewall

Allow inbound TCP port 3338 only from your authorized mining devices. Administrator privileges may be required.

Do not forward RPC or Stratum ports through your router.

## Step 11 - Start the Stratum Bridge

From the Stratum Bridge folder, run:

    python .\stratum_server.py .\pool.conf

Verify that the bridge connects to Rebelcoin Core, creates a mining job and begins listening on port 3338.

## Step 12 - Configure Your Miner

- Pool host: Your Stratum computer LAN IP address
- Pool port: 3338
- Username: Your Rebelcoin mining address
- Password: x

For miners requiring a complete URL, use stratum+tcp://YOUR_LAN_IP:3338

Verify that accepted shares appear in the Stratum console. The default share difficulty is 1000 and may need adjustment for low-hashrate devices.

## Step 13 - Restart After a Complete Computer Shutdown

1. Start Rebelcoin Core.
2. Wait until the blockchain is fully synchronized.
3. Open File Explorer.
4. Navigate to your Rebelcoin-Stratum-Bridge installation folder.
5. Click the File Explorer address bar.
6. Type powershell and press Enter.
7. Enter the following command:

    python .\stratum_server.py .\pool.conf

8. Verify that mining jobs are being generated.
9. Verify that your mining devices reconnect and submit accepted shares.

You do not need to reinstall Python, Git or the bridge after a normal shutdown.

## Step 14 - Safely Stop Mining

Press Ctrl+C in the Stratum Bridge PowerShell window. Then close Rebelcoin Core normally and allow it to finish shutting down before turning off the computer.

## Additional Notes

- Keep your mining computer awake while mining.
- Back up your Rebelcoin wallet regularly.
- Keep your RPC credentials private.
- Accepted shares do not necessarily represent solved blocks.
- Mining rewards must mature before they become spendable.
- Mining rewards are not guaranteed.

Copyright 2026 DIY EleKtronics
