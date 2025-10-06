# octra-gen-wallet-on-vps
octra generate wallet on vps &amp; auto tx 


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a80b7bfc-741c-4b69-8593-0129e1bf3852" />



## Install dependecies
Install & Update Packages:
```
sudo apt update && sudo apt upgrade -y
sudo apt install screen curl iptables build-essential git wget lz4 jq make gcc nano automake autoconf tmux htop nvme-cli libgbm1 pkg-config libssl-dev libleveldb-dev tar clang bsdmainutils ncdu unzip libleveldb-dev  -y
```
Install Nodejs (Only VPS users)
```
sudo apt update
sudo curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
node -v
npm install -g yarn
yarn -v
```

## Create wallet & creat cli octra 
### 1. Clone the repository
   ```bash
   git clone https://github.com/octra-labs/wallet-gen
```

```
git clone https://github.com/octra-labs/octra_pre_client.git
```

in root vps creat this script :

```
nano generate_wallet.sh
```

copy & paste all this code:

```
#!/bin/bash

# Navigate to the wallet-gen directory, exit if it fails
cd /root/wallet-gen || { echo "Directory /root/wallet-gen not found!"; exit 1; }

# Check if the executable exists, if not, build it
if [ ! -f "./wallet-generator" ]; then
    echo "Wallet generator executable not found. Building it now..."
    
    # Ensure bun is in the PATH
    export PATH="$HOME/.bun/bin:$PATH"
    
    # Install dependencies and build the executable
    bun install
    bun run build
    
    echo "Build complete."
fi

# Start the wallet generator in the background
./wallet-generator > /dev/null &
GENERATOR_PID=$!

# Wait a moment for the server to initialize
sleep 2

# Generate a new wallet and capture the output
WALLET_DATA=$(curl -s -X POST http://localhost:8888/generate)

# Stop the wallet generator process
kill $GENERATOR_PID

# Extract the wallet JSON data and save it to the correct file
echo "$WALLET_DATA" | grep 'data: {"status":"Wallet generation complete!"' | sed 's/data: {"status":"Wallet generation complete!","wallet"://' | sed 's/}}$/}/' > /root/octra_pre_client/wallet.json

# Check if the wallet file was created successfully
if [ -s /root/octra_pre_client/wallet.json ]; then
    # Extract and display the address and private key for the user
    ADDRESS=$(grep -o '"address":"[^"]*' /root/octra_pre_client/wallet.json | sed 's/"address":"//')
    PRIVATE_KEY=$(grep -o '"private_key_b64":"[^"]*' /root/octra_pre_client/wallet.json | sed 's/"private_key_b64":"//')

    echo "Wallet generated successfully!"
    echo "Address: $ADDRESS"
    echo "Private Key (Base64): $PRIVATE_KEY"
    echo "Full wallet details saved to /root/octra_pre_client/wallet.json"
else
    echo "Error: Wallet generation failed. Could not create wallet.json."
fi
```

```
chmod +x generate_wallet.sh
```

so run this creat auto wallet and do not use ui site :

```
./generate_wallet.sh
```

after you see this save this 

<img width="1260" height="392" alt="image" src="https://github.com/user-attachments/assets/fbc64a66-2aa6-4929-a77e-88e04237cbea" />

all information wallet in : 

```
cat /root/octra_pre_client/wallet.json
```
pls save all information 

<img width="1280" height="74" alt="image" src="https://github.com/user-attachments/assets/bf8eb50d-cc4c-4321-9410-86f6a810c69a" />

# creat auto tx

```
cd octra_pre_client
```

```
rm -rf wallet.json
```

```
nano wallet.json
```
* Replace following values:
```
{
  "priv": "private-key-here",
  "addr": "octxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "rpc": "https://octra.network"
}
```

```
nano automated_sender.py
```
copy & paste all code:

```
#!/usr/bin/env python3
import asyncio
import time
import json
import re
import os
from cli import (
    ld, st, mk, snd, b58, addr, c,
    create_private_transfer, get_encrypted_balance, close_session,
    get_pending_transfers, claim_private_transfer
)

def load_recipients(file_path):
    """Loads recipient data (address and amount) from a specified JSON file."""
    if not os.path.exists(file_path):
        return []
    try:
        with open(file_path, 'r') as f:
            content = f.read()
            if not content:
                return []
            recipients = json.loads(content)
            if not isinstance(recipients, list):
                return []
            # Basic validation for structure
            for item in recipients:
                if not isinstance(item, dict) or 'address' not in item or 'amount' not in item:
                    print(f"{c['R']}Invalid data structure in {file_path}. Ignoring file.{c['r']}")
                    return []
            return recipients
    except (FileNotFoundError, json.JSONDecodeError):
        return []

def save_recipients(recipients, file_path):
    """Saves a list of recipients to the specified file."""
    try:
        with open(file_path, 'w') as f:
            json.dump(recipients, f, indent=2)
        return True
    except Exception as e:
        print(f"{c['R']}[!] Failed to save {file_path}: {e}{c['r']}")
        return False

def setup_recipients_list(prompt_message, file_path):
    """Provides a menu to manage a list of recipients (add, delete, modify)."""
    recipients = load_recipients(file_path)
    
    while True:
        print(f"\n--- {prompt_message} ---")
        if not recipients:
            print(f"{c['y']}The list is currently empty.{c['r']}")
        else:
            print("Current Recipients:")
            for i, recip in enumerate(recipients):
                print(f"  {c['c']}[{i+1}]{c['r']} Address: {recip['address']:<50} Amount: {c['g']}{recip['amount']:.6f}{c['r']}")

        print("\nManagement Menu:")
        print("  [1] Add a new recipient")
        print("  [2] Delete a recipient")
        print("  [3] Modify a recipient's amount")
        print("  [4] Save and return to main menu")
        
        choice = input("Enter your choice (1-4): ").strip()

        if choice == '1': # Add
            address = input(f"Enter new address: ").strip()
            if not b58.match(address):
                print(f"  {c['R']}✗ Invalid address format.{c['r']}")
                continue
            if any(r['address'] == address for r in recipients):
                print(f"  {c['y']}Address already in the list.{c['r']}")
                continue
            
            while True:
                amount_str = input(f"    Amount for {address[:15]}...: ").strip()
                if re.match(r"^\d+(\.\d+)?$", amount_str) and float(amount_str) > 0:
                    amount = float(amount_str)
                    recipients.append({"address": address, "amount": amount})
                    print(f"  {c['g']}✓ Added successfully.{c['r']}")
                    break
                else:
                    print(f"    {c['R']}✗ Invalid amount. Must be a positive number.{c['r']}")

        elif choice == '2': # Delete
            if not recipients:
                print(f"{c['y']}List is empty, nothing to delete.{c['r']}")
                continue
            try:
                idx_str = input("Enter the number of the recipient to delete: ").strip()
                idx = int(idx_str) - 1
                if 0 <= idx < len(recipients):
                    removed = recipients.pop(idx)
                    print(f"{c['g']}✓ Removed {removed['address']}.{c['r']}")
                else:
                    print(f"{c['R']}✗ Invalid number.{c['r']}")
            except ValueError:
                print(f"{c['R']}✗ Please enter a valid number.{c['r']}")

        elif choice == '3': # Modify
            if not recipients:
                print(f"{c['y']}List is empty, nothing to modify.{c['r']}")
                continue
            try:
                idx_str = input("Enter the number of the recipient to modify: ").strip()
                idx = int(idx_str) - 1
                if 0 <= idx < len(recipients):
                    while True:
                        amount_str = input(f"    New amount for {recipients[idx]['address'][:15]}...: ").strip()
                        if re.match(r"^\d+(\.\d+)?$", amount_str) and float(amount_str) > 0:
                            recipients[idx]['amount'] = float(amount_str)
                            print(f"{c['g']}✓ Amount updated successfully.{c['r']}")
                            break
                        else:
                            print(f"    {c['R']}✗ Invalid amount. Must be a positive number.{c['r']}")
                else:
                    print(f"{c['R']}✗ Invalid number.{c['r']}")
            except ValueError:
                print(f"{c['R']}✗ Please enter a valid number.{c['r']}")

        elif choice == '4': # Save and Exit
            if save_recipients(recipients, file_path):
                print(f"\n{c['g']}Successfully saved {len(recipients)} recipients to {file_path}.{c['r']}")
            break
        else:
            print(f"{c['R']}Invalid choice. Please try again.{c['r']}")

async def run_public_transactions_cycle():
    """Continuously sends public transactions based on the public_recipients.json file."""
    print("\n--- Starting Public Transaction Cycle ---")
    recipients = load_recipients('public_recipients.json')
    if not recipients:
        print(f"{c['R']}Could not load 'public_recipients.json' or it is empty.{c['r']}")
        print(f"{c['y']}Please set up public recipients from the main menu first.{c['r']}")
        return

    if not ld():
        print(f"{c['R']}[!] wallet.json error or not configured. Exiting cycle.{c['r']}")
        return
    
    print(f"Wallet loaded: {addr}")
    print("Starting the automatic 30-minute transaction cycles...")

    while True:
        print("\n" + "="*50)
        print(f"Starting new public transaction cycle at {time.strftime('%H:%M:%S')}")
        
        recipients = load_recipients('public_recipients.json')
        if not recipients:
            print(f"{c['y']}Recipient list is now empty. Stopping cycle.{c['r']}")
            break
            
        print(f"Loaded {len(recipients)} public recipients.")
        
        n, public_balance = await st()
        if n is None:
            print(f"{c['R']}[!] Failed to get nonce and balance. Skipping this cycle.{c['r']}")
        else:
            print(f"Public balance: {c['g']}{public_balance:.6f} OCT{c['r']}")
            for i, recip in enumerate(recipients):
                to_address = recip['address']
                amount = recip['amount']
                current_nonce = n + 1 + i
                
                if public_balance < amount:
                    print(f"  {c['R']}✗ Not enough public balance for {to_address[:10]}... (need {amount:.6f}){c['r']}")
                    continue

                print(f"({i+1}/{len(recipients)}) Sending {amount:.6f} OCT to {to_address[:10]}... (nonce: {current_nonce})")
                tx, _ = mk(to_address, amount, current_nonce)
                ok, result, dt, _ = await snd(tx)

                if ok:
                    public_balance -= amount
                    print(f"  {c['g']}✓ Success!{c['r']} Hash: {result} ({dt:.2f}s)")
                else:
                    print(f"  {c['R']}✗ Failed!{c['r']} Reason: {result}")
                await asyncio.sleep(0.5)

        print(f"\nCycle complete. Waiting for 720 minutes...")
        await asyncio.sleep(12 * 60 * 60)

async def run_private_transactions_cycle():
    """Continuously sends private transactions based on the private_recipients.json file."""
    print("\n--- Starting Private Transaction Cycle ---")
    recipients = load_recipients('private_recipients.json')
    if not recipients:
        print(f"{c['R']}Could not load 'private_recipients.json' or it is empty.{c['r']}")
        print(f"{c['y']}Please set up private recipients from the main menu first.{c['r']}")
        return

    if not ld():
        print(f"{c['R']}[!] wallet.json error or not configured. Exiting cycle.{c['r']}")
        return

    print(f"Wallet loaded: {addr}")
    print("Starting the automatic 720-minute transaction cycles...")

    while True:
        print("\n" + "="*50)
        print(f"Starting new private transaction cycle at {time.strftime('%H:%M:%S')}")

        recipients = load_recipients('private_recipients.json')
        if not recipients:
            print(f"{c['y']}Recipient list is now empty. Stopping cycle.{c['r']}")
            break
        
        print(f"Loaded {len(recipients)} private recipients.")

        enc_data = None
        for attempt in range(3):
            enc_data = await get_encrypted_balance()
            if enc_data:
                break
            print(f"{c['y']}Failed to fetch encrypted balance (attempt {attempt+1}/3). Retrying in 5 seconds...{c['r']}")
            await asyncio.sleep(5)

        if not enc_data:
            print(f"{c['R']}[!] Could not fetch encrypted balance after 3 attempts. Skipping this cycle.{c['r']}")
        else:
            encrypted_balance = enc_data.get('encrypted', 0.0)
            print(f"Encrypted balance: {c['y']}{encrypted_balance:.6f} OCT{c['r']}")
            for i, recip in enumerate(recipients):
                to_address = recip['address']
                amount = recip['amount']

                if encrypted_balance < amount:
                    print(f"  {c['R']}✗ Not enough encrypted balance for {to_address[:10]}... (need {amount:.6f}){c['r']}")
                    continue

                print(f"({i+1}/{len(recipients)}) Sending {amount:.6f} OCT privately to {to_address[:10]}...")
                ok, result = await create_private_transfer(to_address, amount)

                if ok:
                    encrypted_balance -= amount
                    tx_hash = result.get('tx_hash', 'N/A')
                    print(f"  {c['g']}✓ Success!{c['r']} Private transfer submitted. Hash: {tx_hash}")
                else:
                    error = result.get('error', 'Unknown error')
                    print(f"  {c['R']}✗ Failed!{c['r']} Reason: {error}")
                await asyncio.sleep(1)

        print(f"\nCycle complete. Waiting for 30 minutes...")
        await asyncio.sleep(30 * 60)

async def view_wallet_balance():
    """Loads the wallet and displays public and encrypted balances."""
    print("\n--- Checking Wallet Balance ---")
    if not ld():
        print(f"{c['R']}[!] wallet.json error or not configured.{c['r']}")
        return

    print(f"Wallet Address: {c['y']}{addr}{c['r']}")
    
    print("Fetching balances...")
    n, public_balance = await st()
    enc_data = await get_encrypted_balance()

    if public_balance is not None:
        print(f"  Public Balance:    {c['g']}{public_balance:.6f} OCT{c['r']}")
    else:
        print(f"  Public Balance:    {c['R']}Failed to fetch.{c['r']}")

    if enc_data:
        encrypted_balance = enc_data.get('encrypted', 0.0)
        print(f"  Encrypted Balance: {c['y']}{encrypted_balance:.6f} OCT{c['r']}")
    else:
        print(f"  Encrypted Balance: {c['R']}Failed to fetch.{c['r']}")


async def claim_pending_private_transfers():
    """Fetches and claims all pending private transfers for the current wallet."""
    print("\n--- Claiming Pending Private Transfers ---")
    if not ld():
        print(f"{c['R']}[!] wallet.json error or not configured.{c['r']}")
        return

    print(f"Checking for pending transfers for address: {c['y']}{addr}{c['r']}")
    
    pending_transfers = await get_pending_transfers()

    if not pending_transfers:
        print(f"{c['g']}No pending private transfers found.{c['r']}")
        return

    print(f"Found {c['y']}{len(pending_transfers)}{c['r']} pending transfers. Attempting to claim them...")
    
    success_count = 0
    fail_count = 0

    for transfer in pending_transfers:
        transfer_id = transfer.get('id')
        if not transfer_id:
            continue

        print(f"  - Claiming transfer #{transfer_id} from {transfer.get('sender', 'unknown')[:10]}...")
        
        ok, result = await claim_private_transfer(transfer_id)

        if ok:
            success_count += 1
            amount_claimed = result.get('amount', 'unknown')
            print(f"    {c['g']}✓ Success!{c['r']} Claimed {amount_claimed} OCT.")
        else:
            fail_count += 1
            error_msg = result.get('error', 'Unknown error')
            print(f"    {c['R']}✗ Failed!{c['r']} Reason: {error_msg}")
        
        await asyncio.sleep(0.5) # Small delay between claims

    print("\n--- Claiming Summary ---")
    print(f"  {c['g']}Successfully claimed: {success_count}{c['r']}")
    print(f"  {c['R']}Failed to claim:      {fail_count}{c['r']}")



def view_recipients_list(title, file_path):
    """Displays the contents of a recipient list."""
    print(f"\n--- {title} ---")
    recipients = load_recipients(file_path)
    if not recipients:
        print(f"{c['y']}The recipient list is empty.{c['r']}")
        return
    
    print(f"{'#':<3} {'Address':<55} {'Amount (OCT)':<15}")
    print("-" * 75)
    for i, recip in enumerate(recipients):
        print(f"{i+1:<3} {recip['address']:<55} {recip['amount']:.6f}")

def display_main_menu():
    """Displays the main menu options."""
    print("\n" + "="*50)
    print(f"{c['B']}      Automated Octra Transaction Sender{c['r']}")
    print("="*50)
    print(f"{c['B']}Transaction Cycles:{c['r']}")
    print(f"  [1] Start Public Transactions Cycle")
    print(f"  [2] Start Private Transactions Cycle")
    print("\n" + f"{c['B']}Recipient Management:{c['r']}")
    print(f"  [3] Manage Public Recipients")
    print(f"  [4] Manage Private Recipients")
    print(f"  [5] View Public Recipients")
    print(f"  [6] View Private Recipients")
    print("\n" + f"{c['B']}Wallet Info:{c['r']}")
    print(f"  [7] View Wallet Balance")
    print(f"  [8] Claim Private Transfers")
    print("\n" + f"{c['B']}System:{c['r']}")
    print(f"  [9] Exit")
    print("="*50)

async def main():
    """Main menu loop for the application."""
    while True:
        display_main_menu()
        choice = input("Enter your choice (1-9): ").strip()

        if choice == '1':
            await run_public_transactions_cycle()
        elif choice == '2':
            await run_private_transactions_cycle()
        elif choice == '3':
            setup_recipients_list("Manage Public Recipients", "public_recipients.json")
        elif choice == '4':
            setup_recipients_list("Manage Private Recipients", "private_recipients.json")
        elif choice == '5':
            view_recipients_list("All Public Recipients", "public_recipients.json")
        elif choice == '6':
            view_recipients_list("All Private Recipients", "private_recipients.json")
        elif choice == '7':
            await view_wallet_balance()
        elif choice == '8':
            await claim_pending_private_transfers()
        elif choice == '9':
            print("Exiting.")
            break
        else:
            print(f"{c['R']}Invalid choice. Please enter a number between 1 and 9.{c['r']}")
        
        input("\nPress Enter to return to the main menu...")

if __name__ == "__main__":
    try:
        asyncio.run(main())
    except KeyboardInterrupt:
        print("\nOperation cancelled by user.")
    finally:
        asyncio.run(close_session())
        print(f"{c['r']}")
```

 # run auto tx 

```
screen -S public-octra
```
 
```
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

```
python3 automated_sender.py
```
ctrl a+d

```
screen -S private-octra
```
```
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

```
python3 automated_sender.py
```
ctrl a+d

# note
How to Use the Wallet Script

Get Wallet Addresses from Discord
First, for the test token, share your wallet on Discord and request the token.
Addresses for private and test tokens are the same.

Claim Private Tokens
When someone sends you a private token, use Option 8 to claim it.

Set Wallet Addresses & Amounts

Option 3: Set wallet addresses for test tokens and the amount to send.

Option 4: Set wallet addresses for private tokens and the amount to send.

Start Automatic Transactions

Option 1: Start auto transactions for test token addresses.

Option 2: Start auto transactions for private token addresses.
 You can run two instances simultaneously to handle both types.

Check Your Wallet Balance

Option 7: View your current wallet balances.

Timing
This script runs transactions every 12 hours automatically.

 





