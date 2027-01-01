# OSPF design

## First boundary

Start with OSPFv2 Hellos on point-to-point links in one area. Accept the IP payload and interface context. Validate the common header, packet length and checksum in a defined null-authentication test profile. Check the area and timers separately before admitting a neighbor event.

## Host interface

The host supplies IP protocol 89 packets and interface metadata. SPF may propose routes to the RIB only after topology validation.

Represent each input explicitly and return a result or a classified error. Keep clocks, sockets and writes to the operating system outside the Qedran core. A malformed input must leave the caller's last accepted state intact.

## Integration

Model the neighbor state machine, LSA freshness, database synchronization and SPF in separate stages. Give OSPFv3 its own header, checksum context and link-local tests.

The current Qedran NOS static router has no dependency on this proposal. Record replay results and live interoperability separately before considering integration. See the [standards matrix](docs/RFC.md).
