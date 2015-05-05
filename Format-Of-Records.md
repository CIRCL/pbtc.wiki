#Text Format

The text format for a record is usually a one-line entry using spaces as separator between items. It is optionally followed by a number of lines for the connected sub-records. If this number is variable, it will be indicated in the main record.

Main records are directly related to a received message and describe the message meta-data before the actual message content. They always start with a timestamp of the record, followed by the remote TCP address, the local TCP address and the message type. They are then followed by the remaining information items.

A sub-record is a record that does not represent the entirety of a received message, but only a part of it. Examples are inventory items, transaction inputs and outputs or block headers. They are located directly below their respective main records, usually one per line.

## Main Records

### Generic Header

Description | Comments
-------------|-----------
Date           | Date in YYYY-MM-DD format.
Time           | Time in hh:mm:ss.sssssssss format.
Offset         | Offset from the given timezone in ±hhmm format.
Timezone       | ISO designation of the timezone.
Remote Address | Remote TCP address in IP:port format. IPv6 addresses are in the [IPv6]:port format.
Local Address  | Local TCP address in IP:port format. IPv6 are in the [IPv6]:port format.
Command        | The record type given by the message command as defined in the Bitcoin protocol.

### Version Record

A version record has the "version" command string.

Description | Comments
-------------|--------------
Header | See header description.
Number of Addresses | Number of addresses received, from 1-1000 (protocol maximum).
Address 1 | First address in IP:port format. IPv6 addresses are in the [IPv6]:port format. 
... | ...
Address n | Last address in IP:port format. IPv6 addresses are in the [IPv6]:port format.