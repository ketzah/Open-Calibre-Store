# Open Calibre Store Plugin

A Calibre "Get Books" plugin that lets you search one or more Open
Calibre servers from inside Calibre.

## Features

- Search multiple Open Calibre servers, each with one or more libraries
- Works with LAN libraries, IP addresses, and hostnames
- HTTP and HTTPS support
- Login support for password-protected servers (Basic and Digest)
- OPDS feed parsing
- Duplicate result filtering
- Free book downloads through Calibre

---

## Installation

1. Open Calibre.
2. Go to Preferences -> Plugins -> Load plugin from file.
3. Select OpenCalibreStore.zip.
4. Restart Calibre.

---

## Configuration

After installing, go to Preferences -> Plugins -> Open Calibre
Servers -> Customize Plugin, and add your server(s).

For a single server, fill in the host (e.g. 192.168.1.100), the
port (e.g. 8080), and, optionally, one or more library IDs. Each
server can expose one or more libraries under any name you've
given them - not just the default "calibre-library". Leave the
Library ID(s) field blank to use Calibre's default library, or
enter a comma-separated list (e.g. "Fiction, Nonfiction") to search
several libraries on that server.

### Password-protected servers

If a server asks for a login, type the Username and Password into
the two boxes under the host/port row before clicking Test Server
or Add Server. The plugin works with both login types servers use:
Basic (Calibre-Web and most reverse proxies) and Digest (Calibre's
built-in content server).

- Test Server tells you whether the login was accepted. "401
  Unauthorized" means the server needs a login (or rejected the one
  you gave).
- To add or change the login for servers already in the list, select
  them, fill in the Username and Password boxes, and click "Set Login
  for Selected". Leave the Username blank to clear a saved login.
- Servers with a saved login show "(login: name)" in the list.
  Retest Selected / Retest All use the saved login.

Note: logins are saved in Calibre's plugin settings file in plain
text, so only save credentials you are comfortable storing that way.

### Adding several servers at once

Bulk Add takes one server per line:

    192.168.1.100:8080
    10.0.0.50:8080
    books.example.com:443

Add library IDs after a pipe (|), and a login before the host as
user:password@host:

    192.168.1.100:8080|Fiction,Nonfiction
    admin:secret@192.168.1.101:8083
    admin:secret@192.168.1.102:8083|MyLibrary

Avoid "|" in a bulk-add password; use the single-server form
instead.

---

## Search syntax

By default, a plain search (with no field prefix) only matches
Title, Author, and Tags. It will not match against comments or
other full-text fields, which keeps false positives down. Each word
may match any of those three fields, so "bridge to terabithia
katherine paterson" finds the book.

To search a specific field, use one of these prefixes:

    title:Foundation
    author:Asimov
    keywords:scifi     (matches Tags)
    tags:scifi

You can combine prefixes in a single search, for example:

    title:Foundation author:Asimov

---

## Troubleshooting

### Test Server says "401 Unauthorized"

The server needs a login. Enter the username and password and test
again. If you already did, the server rejected them - check for
typos.

### Server does not appear

Check that:

- The IP address is reachable
- The port is correct
- Your firewall allows access
- The OPDS endpoint is enabled on the server

You can sanity-check this by opening http://server-ip:port/opds in
a browser - if that loads a feed (or asks for a login), Calibre
should be able to reach it too.

### Search returns nothing

Calibre reports a search with no matching books as an error (HTTP
404), which the plugin treats as "no results" for that library. Try
a simpler search, and confirm the Library ID is spelled the way the
server names it. Turn on debug logging in Calibre (start it with
calibre-debug -g) to see each request and any errors.

### "Show in Store" does nothing

The plugin accepts all the argument layouts Calibre has used for
this call, including the one affected by Calibre bug #2164586. If
it still does nothing, start Calibre with calibre-debug -g and look
for an "Opening store URL" line.

---

## Files

- store.py - Calibre "Get Books" integration
- network.py - HTTP communication, login handling, search queries
- opds.py - OPDS feed parsing
- config.py - server configuration UI and storage
- metadata.py - book metadata helpers

---

## License

MIT License
