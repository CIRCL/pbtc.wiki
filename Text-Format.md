The text format for a record is usually a one-line entry containing all the static data of the record. We define static data items as data items that will always be part of the record in a well-defined number. They are all to be found in the first line of the record with a space character separating the various items. Indicators about the variable part of the record are given as part of the first line, i.e. length or number of sub-records that follow.

The first line of a record always starts with a string giving the type of Bitcoin command encoded by this record, as defined by the Bitcoin protocol. It is followed by a timestamp, the remote TCP address and the local TCP address, as part of the record header. Every record line starts with these four items.

Next to the static record items that follow the four items of the header, a record will contain one or more following rows to provide additional information on the record data. We call these lines sub-records. They always start with a space as the first character so that we can differentiate between top-level records and their children. There are two types of sub-records.

The first type of sub-record is a list of simple one-string values. They are encoded into a simple line with a space as the first character, followed by all items of the sub-record separated by space. Records that only have this type of sub-record will usually have a fixed amount of total lines.

The second type of sub-record is a more complexe list of sub-records that have several items of their own. They are encoded into one line per sub-record, with spaces separating the items of the sub-record on the respective line. Most of them have a static number of items per sub-record, but some more advanced ones have a variable number of strings to avoid creating sub-records of sub-records.

All record formats are described and explained in detail below.


# Record Types

## Record Header

Count | Item | Description
---|---|---
1 | Command | The record type given by the message command string as defined by the Bitcoin protocol.
1 | Timestamp | Date, time and timezone given in RFC3339 format with nano second precision ("YYYY-MM-DDTHH:MM:ss.sssssssssZ±X:XX).
1 | Remote Address | Remote TCP address in IP:port format. IPv6 addresses are in the [IPv6]:port format.
1 | Local Address | Local TCP address in IP:port format. IPv6 addresses are in the [IPv6]:port format.


## Address Record

The Address Record is a top level record for the Bitcoin addr message which transmits information about known peers over the network. Next to header information, it provides the number of included peer addresses as well as the addresses themselves. Depending on the Bitcoin protocol version, the addresses are given with their IP & port, the provided services and optionally a timestamp of last successful contact.

As the number of addresses is variable and each sub-record contains more than one data item, they are provided after the first line with one address per line. The corresponding sub-record is called the Entry Record.

**Line 1**

Count | Item | Description
---|---|---
4 | Header | Header with "addr" command string. See Record Header description.
1 | Address Count (N) | Number of addresses received, from 1-1000 (protocol maximum).

**Line 2**

Count | Item | Description
---|---|---
3 | Address Entry 1 | First address entry. See Entry Sub-Record description.

**...**

**Line N+1**

Count | Item | Description
---|---|---
3 | Address Entry N | Last address entry. See Entry Sub-Record description.

## Alert Record

The Alert Record is a top level record that encodes an alert message on the Bitcoin network. Alert messages are used to warn users of bugs & exploits, blockchain forks, necessary updates and other crucial information. It is signed with a private key held by the core developers, with the public key being hard-coded into the Bitcoin core client. Our client does not do signature verification, but we still log all alerts.

**Line 1**

Count | Item | Description
---|---|---
4 | Header | Header with "alert" command string. See Record Header description.
1 | Version | The alert format version of this message.
1 | RelayUntil | The UNIX timestamp until which this alert should be relayed to other peers.
1 | Expiration | The UNIX timestamp after which the alert expires and is no longer valid.
1 | ID | The ID of this alert message.
1 | Cancel | An optional ID for a previous alert that should be canceled.
1 | MinVer | The minimum Bitcoin protocol version for this alert to apply.
1 | MaxVer | The maximum Bitcoin protocol version for this alert to apply.
1 | Priority | The priority of this alert as opposed to others, since usually only one applies at a time.
1 | Cancel Set Count (N) | Number of IDs in the cancel set.
1 | Subversion Set Count (M) | Number of version strings in the subversion set.

**Line 2**

Count | Item | Description
---|---|---
N | Cancel Set | A space separated list of all IDs of the cancel set.

**Line 3**

Count | Item | Description
---|---|---
M | Subversion Set | A space separated list of all version strings of the subversion set.

**Line 4**

Count | Item | Description
---|---|---
? | Comment | A string comment that goes with the alert but is not displayed to the end user.

**Line 5**

Count | Item | Description
---|---|---
? | StatusBar | The alert text that should be displayed to the user of the client.

**Line 6**

Count | Item | Description
---|---|---
? | Reserved | A string field reserved for future use.


## Block Record

The Block Record encodes a block message on the Bitcoin network that contains information about a block of the Bitcoin blockchain. It contains a header for the block as well as a list of all transactions.

It is followed by all the transaction details. As each transaction itself is variable in line length, they have to be checked one by one for their respective size and we can't include the information on the first line.

**Line 1**

Count | Item | Description
---|---|---
4 | Header | Header with "block" command string. See header description.
8 | Block Header | The block header information carried by this block. See Header Sub-Record description.
1 | Transaction Count (N) | The number of transactions included in the block.

**Line 2-?**

Count | Item | Description
---|---|---
? | Details 1 | The first transaction details. See Details Sub-Record description.

**...**

**Line ?-?**

Count | Item | Description
---|---|---
? | Details N | The last transaction details. See Details Sub-Record description.


## Details Sub-Record

**Line 1**

Count | Item | Description
---|---|---
1 | Transaction Hash | The hash of the transaction. It is not transmitted but calculated.
1 | Input Count (N) | The number of inputs for this transaction.
1 | Output Count (M) | The number of outputs for this transaction.

**Line 2**

Count | Item | Description
---|---|---
3 | Input 1 | The details of the first input. See Input Sub-Record for details.

**...**

**Line N+1**

Count | Item | Description
---|---|---
3 | Input N | The details for the last input. See Input Sub-Record for details.

**Line N+2**

Count | Item | Description
---|---|---
4-19 | Output 1 | The details for the first output. See Output Sub-Record for details.

**...**

**Line N+M+1**

Count | Item | Description
---|---|---
4-19 | Output M | The details for the last output. See Output Sub-Record for details.

Description | Comment

## FilterAdd Record

**Line 1**

Description | Comments
---|---
Header | Header with "filteradd" command string. See Record Header description.


## FilterClear Record

**Line 1**

Description | Comments
---|---
Header | Header with "filterclear" command string. See Record Header description.


## FilterLoad Record

**Line 1**

Description | Comments
---|---
Header | Header with "filterload" command string. See Record Header description.


## GetAddress Record

**Line 1**

Description | Comments
---|---
Header | Header with the "getaddr" command string. See Record Header description.


## GetBlocks Record

**Line 1**

Description | Comments
---|---
Header | Header with "getblocks" command string. See Record Header description.
Stop Hash | Hash to stop search at in hexadecimal format.
Number of Hashes | Number of block locator hashes.

**Line 2**

Description | Comments
---|---
Block Locator Hash 1 | The first block locator hash of the message.
... | ...
Block Locator Hash N | The last block locator hash of the message.


## GetData Record

A get data message requests a number of inventory items from the peer. These items can be transactions, blocks or block headers. The list is the same as an inventory message advertising known items.

**Line 1**

Description | Comments
---|---
Header | Header with "getdata" command string. See header description.
Number of Items | Number of inventory items requested.

**Line 2**

Description | Comments
---|---
Item 1 | First inventory item being requested. See item sub-record for details.

**...**

**Line N+1**

Description | Comments
---|---
Item N | Last inventory item being requested. See item sub-record for details.


## GetHeaders Record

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


## Item Sub-Record

**Line 1**

Description | Comments
---|---
Item Type | The type of this inventory item. Can be error, tx, block or block_hash.
Item Hash | The hash of this inventory item.


## MemPool Record

**Line 1**

Description | Comments
---|---
Header | Header with "mempool" command string. See header description for details.


## MerkleBlock Record

**Line 1**

Description | Comments
---|---
Header | Header with "merkleblock" command string. See header description for details.


## NotFound Record

**Line 1**

Description | Comments
---|---
Header | Header with "notfound" command string. See header description for details.
Inventory Length | Number of items declared as not found.

**Line 2**

Description | Comments
---|---
Item 1 | First item declared as not found. See item sub-record for details.

**...**

**Line N+1**

Description | Comments
---|---
Item N | Last item declared not found. See item sub-record for details.


## Output Sub-Record

**Line 1**

Description | Comments
---|---
Value | Amount of satoshi transferred in this output.
Number of public keys | The number of public keys associated with the output. Note: this is zero for custom or complex scripts that could not be decoded.
Address 1 | The address associated with the first public key.
... | ...
Address N | The address associated with the last public key.


## Ping Record

**Line 1**

Description | Comments
---|---
Header | Header with the "ping" command string. See header description for details.
Nonce | Nonce associated with this host (if static) or random nonce.


## Pong Record

**Line 1**

Description | Comments
---|---
Header | Header with the "pong" command string. See header description for details.
Nonce | Nonce associated with the previous ping (if conforming) or random nonce.


## Reject Record

**Line 1**

Description | Comments
---|---
Header | Header with "reject" command string. See header description for details.
Reject Code | The code for rejection as defined by the Bitcoin protocol.
Reject Command | Command of the message that was rejected.
Item Hash | Optional hash related to the item of message that was rejected.
Reason | An optional text reason for rejection. Caution: might contain additional spaces.


## Transaction Record

**Line 1**

Description | Comments
---|---
Header | Header with "tx" command string. See header description for details.
Transaction Hash | Hash of the transaction.
Number of Inputs | Number of inputs used in the transaction.
Number of Outputs | Number of outputs used in the transaction.

**Line 2**

Description | Comments
---|---
Input 1 | The first input associated with the transaction. See Input Sub-Record description for details.

**...**

**Line N+1**

Description | Comments
---|---
Input N | The last input associated with the transaction. See Input Sub-Record description for details.

**Line N+2**

Description | Comments
---|---
Output 1 | The first output associated with the transaction. See Output Sub-Record description for details.

**...**

**Line N+M+1**

Description | Comments
---|---
Output M | The last output associated with the transaction. See Output Sub-Record description for details.


## VerAck Record

**Line 1**

Description | Comments
---|---
Header | Header with "verack" command string. See header description for details.


## Version Record

**Line 1**

Description | Comments
---|---
Header | Header with "version" command string. See header description for details.
Version | Bitcoin Protocol version used by the remote peer.
Services | Services offered by the Bitcoin peer. Note: at this point, 0 means simple payment protocol node and 1 means full node. However, BitcoinJ always sets this to 0.
Sent Timestamp | The UNIX timestamp that the remote node sent this message at. Can be used to detect offset/delay.
Remote Address | Remote TCP address that the node claims to have sent this message from. Note: BitcoinJ always leaves this blank.
Local Address | The local TCP address that the node claims to see us as. Note: BitcoinJ always leaves this blank.
User Agent | User Agent string as defined by the Bitcoin Protocol.
Block Height | The last block that this peer has seen and successfully verified.
Relay | Whether the node wants to have transactions relayed to it. Note: this is used for SPV nodes.
Nonce | The random nonce that is associated with this peer.