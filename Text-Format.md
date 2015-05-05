The text format for a record is usually a one-line entry using spaces as separator between items. It is optionally followed by a number of lines for relevant sub-records. If their number is variable, the count is indicated in the main record.

Main records represent a received message and describe the message meta-data before the actual message content. They always start with a timestamp of the record, followed by the remote TCP address, the local TCP address and the message type. The subsequent items provide information about the message content.

A sub-record is a record which only represents part of a received message. Examples are inventory items, transaction inputs & outputs or block headers. They are located directly below their respective main record, one per line. They don't present the common main record header.


# Record Types

## Record Header

Description | Comments
---|---
Date | Date in YYYY-MM-DD format.
Time | Time in hh:mm:ss.sssssssss format.
Offset | Offset from the given timezone in ±hhmm format.
Timezone | ISO designation of the timezone.
Remote Address | Remote TCP address in IP:port format. IPv6 addresses are in the [IPv6]:port format.
Local Address | Local TCP address in IP:port format. IPv6 are in the [IPv6]:port format.
Command | The record type given by the message command as defined in the Bitcoin protocol.


## Address Record

An address message provides the peer with a number of TCP addresses for other Bitcoin peers. It can contain anywhere between 1 and 1000 adresses. The corresponding command string is "addr".

**Line 1**

Description | Comments
---|---
Header | Header with "addr" command string. See header description.
Number of Addresses | Number of addresses received, from 1-1000 (protocol maximum).
Address 1 | First address in IP:port format. IPv6 addresses are in the [IPv6]:port format. 
... | ...
Address N | Last address in IP:port format. IPv6 addresses are in the [IPv6]:port format.


## Alert Record

An alert message carries an alert signed by a core Bitcoin developer to the relevant nodes. As our client does not contain the key for signature verification, this is not done. The corresponding command string is "alert".

**Line 1**

Description | Comments
---|---
Header | Header with "alert" command string. See header description.
ID | Alert ID for later cancellation.
Cancel | If the alert cancels a previous alert, this gives the ID.
Expire | UNIX timestamp of the alert expiration.
Minimum Version | Lowest Bitcoin Protocol Version affected by the alert.
Maximum Version | Highest Bitcoin Protocol Version affected by the alert.
Text | The text of the comment from the alert. Caution: it might contain additional spaces.


## Block Record

A block record contains a block header sub-message containing the block details, as well as a list of all transactions confirmed by this block. With transaction numbers sometimes reaching several thousand, it can grow rather large in size. The corresponding command string is "block".

**Line 1**

Description | Comments
---|---
Header | Header with "block" command string. See header description.
Number of Transactions | The number of transactions following the block header.

**Line 2**

Description | Comments
---|---
Block Header | Block header containing hash and other details. See block header sub-record description.

**Line 3**

Description | Comments
---|---
Transaction 1 | First transaction confirmed in the block. See transaction record description.

**...**

**Line N+2**

Description | Comments
---|---
Transaction N | Last transaction confirmed in the block. See transaction record description.


## Filter Add Record

**Line 1**

Description | Comments
---|---
Header | Header with "filteradd" command string. See header description.


## Filter Clear Record

**Line 1**

Description | Comments
---|---
Header | Header with "filterclear" command string. See header description.


## Filter Load Record

**Line 1**

Description | Comments
---|---
Header | Header with "filterload" command string. See header description.


## Get Address Record

**Line 1**

Description | Comments
---|---
Header | Header with the "getaddr" command string. See header description.


## Get Blocks Record

**Line 1**

Description | Comments
---|---
Header | Header with "getblocks" command string. See header description.
Stop Hash | Hash to stop search at in hexadecimal format.
Number of Hashes | Number of block locator hashes.
Block Locator Hash 1 | First block locator hash.
... | ...
Block Locator Hash N | Last block locator hash.


## Get Data Record

A get data message requests a number of inventory items from the peer. These items can be transactions, blocks or block headers. The list is the same as an inventory message advertising known items.

**Line 1**

Description | Comments
---|---
Header | Header with "getdata" command string. See header description.
Number of Items | Number of inventory items requested.

**Line 2**

Description | Comments
---|---
Inventory 1 Type | The type of the first inventory item being requested. Can be error, tx, block or filtered_block.
Inventory 1 Hash | The hash of the first inventory item being requested.

**...**

**Line N+1**

Description | Comments
---|---
Inventory N Type | The type of the last inventory type being requested. Can be error, tx, block or filtered_block.
Inventory N Hash | The hash of the last inventory item being requested.


## Get Headers Record

**Line 1**

Description | Comments
---|---
Header | Header with the "getheaders" command string. See header description.
Stop Hash | Hash to stop at in hexadecimal format.
Number of Hashes | The number of block locator hashes to search for.
Block Locator Hash 1 | The first block locator hash to look for.
... | ...
Block Locator Hash N | The last block locator hash to look for.


## Header Sub-Record

**Line 1**

Description | Comments
---|---
Version | The version of the protocol used for this block construction.
Block Hash | The SHA hash of the block in hexadecimal format.
Previous Hash | The hash of the block that this block is chained to.
Merkle Root | The merkle root for this block.
Mined Timestamp | The UNIX timestamp of when this block was mined.
Difficulty | The calculated difficulty target of this block.
Nonce | The nonce used to create the hash with necessary difficulty.


## Headers Record

**Line 1**

Description | Comments
---|---
Header | Header with "headers" command string.
Number of Headers | Number of block headers contained in the message.

**Line 2**

Description | Comments
---|---
Header 1 | First header of the message. See header sub-record description.

**...**

**Line N+1**

Description | Comments
---|---
Header N | Last header of the message. See header sub-record description.


## Input Sub-Record

An input is, as per Bitcoin protocol, always the output of a previous transaction. The first outputs in a chain are always outputs from a freshly mined block. They have no inputs and as such, the chain always starts with outputs. In a transaction, an input is simply a reference to the output of a preceding transaction.

**Line 1**

Description | Comments
---|---
Transaction Hash | The hash of the preceding transaction containing the output.
Output Index | The index of the output in the preceding transaction.
Input Sequence | The sequence of the input. This is not used as of now, but could be used to replace inputs/transactions before they are mined in the future.


## Inventory Record

**Line 1**

Description | Comments
---|---
Header | Header with the "inv" command string. See header description for details.
Inventory Length | The number of items in this inventory message.

**Line 2**

Description | Comments
---|---
Item 1 | The first inventory item of the collection. See item sub-record for details.

**...**

**Line N+1**

Description | Comments
---|---
Item N | The last inventory item of the collection. See item sub-record for details.