#Text Format

The text format for a record is usually a one-line entry with spaces as separator between the items, optionally followed by a number of lines for related sub-records.

Main records are directly related to a received message and describe the message meta-data before the actual message content. They always start with a timestamp of the record, followed by the remote TCP address, the local TCP address and the message type.

A space character is inserted as separator between the items. The timestamp is usually followed by the remote IP/port, the local IP/port and the message type.

## Main Record Header

:Length: | Description | Comments
---------|-------------|-----------
10           |  Date           | Date in YYYY-MM-DD format.
18           |  Time           | Time in hh:mm:ss.sssssssss format.
5            |  Offset         | Offset from UTC time in ±hhmm format.
3-4          |  Timezone       | ISO designation of timezone.
9-21         |  Remote Address | Remote TCP address in IP:port format. IPv6 addresses are in the [IPv6]:port format.
9-21         |  Local Address  | Local TCP address in IP:port format. IPv6 are in the [IPv6]:port format.
3-12         |  Command        | The record type given by the message command as defined in the Bitcoin protocol.
