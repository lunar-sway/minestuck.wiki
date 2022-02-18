## Sburb Connection
A sburb connection connects two players and can come in a variety of types and states:

Primarily, sburb connections differs by the `connection.main` flag, for which several things are meant to hold:
1. Each player is the client player for at most one main connection.
2. Each player is the server player for at most one main connection.
3. A connection disappears when closed if it is not a main connection. A main connection does not disappear when closed.
4. A non-main connection comes in two flavors: Candidate connection (name made up just now) and secondary connection.
5. An active non-main connection is a candidate connection if the client player does not already have a main connection as client. Otherwise, it is considered a secondary connection. (This is only represented by the presence/absence of a main connection)
6. If an editmode player deploys something (from the menu, not with pick block) in a candidate connection, the connection will be made into a main connection and the players can now be considered linked together.
7. A config value determines if secondary connections can be created or not.
8. To enforce the combination of 2, 5 and 6, a candidate connection cannot be created with a server player that s already a server player in a different connection.

A connection can be either active or inactive. Only main connections can be inactive (see 3 above). A player may only be a client player in one active connection at a time, but may be a server player in any number of connections (thanks to secondary connections).

## Sessions
A group of connections form a session. Each connection belongs to one session, and each player may only be part of connections in one session.

When a title or pair of land aspects are generated, it tries to avoid those that already exist within a session.
Predefined data from the `/sburbpredefine` command is stored in a session.

To support this, sessions may be merged when players from different sessions try to connect. This merge may fail, and if that happens, the players will fail to connect.

Sessions are obtained from the Session Handler, which has two different implementation depending on the `globalSession` config option.
The Default Session Handler will create a new session for two connecting players if neither belong to a session already. If a connection disappears from a session, the default handler will attempt to split the session into multiple sessions if applicable (or removed if the session is empty).

When a title or pair of land aspects are generated, it tries to avoid those that already exist within a session.
Predefined data from the `/sburbpredefine` command is stored in a session.