# Connections

There are two kinds of player connections, both of which can be accessed from `SburbConnections`.

## Active Connection

When a player connects their computer to another computer, an active connection is created. This active connection will cease to exist as soon as either computer disconnects.

A player can have at most one active connection where they are the client of the connection, but a player can have any number of active connections where they are the server of the connection.

An active connection is specifically used to activate editmode.

## Primary Connection / Primary Partner

When a player is getting their alchemy machines and entry gear, a primary connection will be formed out of their active connection.
Unlike the active connection, a primary connection is not tied to any computer blocks, and only serves to tie two people together. A primary connection is also meant to be more permanent than an active connection.

A player can be a client in at most one primary connection, and be a server in at most one primary connection.

Primary connections determine the shape of the land chain in the session, affecting the lands shown in the skybox and determines which gates connect to which. The primary connection also determines which player you're trying to connect to when resuming a connection.

The `/sburbconnection` command can be used in-game to forcefully create a primary connection between two players, disconnecting any connections that might be in the way.

## Sessions

A session is a group of players. A player may only belong in at most one session at a time. If two players are connected by either an active connection or a primary connection, then they must both be in the same session.

Sessions are accessed from the Session Handler, which has two different implementations depending on the `globalSession` config option.
The Global Session Handler will maintain a single session, which all players are automatically part of.
The Multi Session Handler will create new sessions, merge sessions or split a session into several as connections are made or undone.

When a title or pair of land aspects are generated for a player, it tries to avoid those of other players in the same session.

The grist gutter is stored with a session and works with the players of that session. The grist gutter will merge or split its content alongside the session itself.