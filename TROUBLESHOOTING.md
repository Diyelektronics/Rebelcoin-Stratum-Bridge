# Rebelcoin Stratum Bridge - Troubleshooting Guide

Version 1.0.0-beta - DIY EleKtronics

## Python Is Not Recognized

Run python --version in PowerShell. If Python is not recognized, verify that Python is installed and added to PATH.

## Missing Python Dependencies

From the Stratum Bridge folder, run:

    python -m pip install -r requirements.txt

## RPC Connection Refused

- Verify Rebelcoin Core is running.
- Verify server=1 is present in rebelcoin.conf.
- Verify RPC port 10506 is configured correctly.
- Verify the RPC username and password match pool.conf.
- Restart Rebelcoin Core after configuration changes.

Check the RPC listener using PowerShell:

    Get-NetTCPConnection -LocalPort 10506 -State Listen

## Invalid Mining Address

Create a legacy Rebelcoin address using the Core RPC console:

    getnewaddress "DIY-Mining" "legacy"

Verify the address using the validateaddress command in the Core RPC console.

## Invalid Configuration File

Check pool.conf for missing commas, quotation marks or brackets. Validate the JSON using:

    python -m json.tool .\pool.conf > $null

Never post your configuration file publicly because it contains private RPC credentials.

## Miner Cannot Connect

- Verify the Stratum Bridge is running.
- Verify the computer LAN IP address.
- Verify the miner is configured for port 3338.
- Verify Windows Firewall permits connections from the authorized miner IP address.
- Check for guest network or wireless client isolation.

Check the Stratum listener:

    Get-NetTCPConnection -LocalPort 3338 -State Listen

## Address Already in Use

Another application or Stratum Bridge instance may already be using port 3338. Check the listening process before starting another instance.

## Miner Connected but No Accepted Shares

- Verify the mining hardware supports SHA-256d.
- Verify the mining address and pool settings.
- Check the configured share difficulty.
- Low-hashrate devices may require a substantially lower difficulty than the default of 1000.

## Understanding Accepted Shares

A share ok message indicates that a miner submitted a valid share meeting its assigned share difficulty. It does not necessarily mean a block was solved.

A block candidate must also meet the network difficulty target.

## Checking for Solved Blocks

From the Stratum Bridge folder, run:

    Select-String -Path .\logs\stratum.log -Pattern "BLOCK SOLVED","Block accepted","submitblock returned","Block submission failed"

Verify generated mining rewards in your Rebelcoin Core wallet.

## Immature Mining Rewards

Newly generated mining rewards require additional blockchain confirmations before becoming spendable. This is normal.

## Orphaned Blocks

A solved block may become orphaned if a competing chain is accepted by the network. Orphaned rewards are not spendable.

## Mining Stops Unexpectedly

- Disable automatic computer sleep while mining.
- Check Windows Update restart settings.
- Verify Rebelcoin Core remains running and synchronized.
- Check network connectivity.
- Check external drive power management if applicable.
- Review the Stratum log for errors.

## View Recent Stratum Activity

    Get-Content .\logs\stratum.log -Tail 30

## Restarting the Bridge

Start Rebelcoin Core and wait for synchronization. Open PowerShell in the Stratum Bridge folder and run:

    python .\stratum_server.py .\pool.conf

## Reporting Problems

When reporting an issue, include your Windows version, Python version, mining hardware and relevant error messages. Remove private credentials and sensitive information before sharing logs.

GitHub: https://github.com/Diyelektronics/Rebelcoin-Stratum-Bridge/issues

YouTube: https://www.youtube.com/@DIYELEKTRONICKITS

Copyright 2026 DIY EleKtronics
