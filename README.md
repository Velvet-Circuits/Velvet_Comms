# Velvet Comms

This repository publishes the Velvet Comms installers.
The source stays private.
The update catalog is signed.

Install a new server with [INSTALL.md](INSTALL.md).

The terms are [LICENSE](LICENSE). Third-party notices are [THIRD-PARTY.txt](THIRD-PARTY.txt). The NDI notices shipped with 4-wire and point-to-point are [libndi_licenses.txt](libndi_licenses.txt).

# Using Velvet Comms

Velvet Comms has three places to work.

The **administrator** opens `/admin.html` on the server and sets up people, channels, guest links, phone lines, and the studio endpoints. An **operator** opens `/` in a browser and talks on the channels assigned to that account. A studio computer runs **4-wire** or **point-to-point**. Those programs open a page on that computer and join the server with their own account.

The pictures below are a sample workspace. Names, folders, and routes are examples.

Audio is 48 kHz. A party channel is one mono stream. A point-to-point group carries 16 channels in each direction in one packet, so the channels stay aligned. The server mixes and routes. Levels for a sound card stay on the computer that owns the card.

## Administrator

On a local server the page is `http://127.0.0.1:8080/admin.html`. On a public server it is `https://` plus the server name, then `/admin.html`.

A new installation signs in with `velvet`. The next screen asks for a new password of at least 8 characters. After that change, `velvet` and the password in the environment file are no longer accepted. The new password is stored with the server data. An authenticator is recommended and can be turned on later, under Security. The server then runs for 5 days without a license. Administration stays open after those days. Operators, guests, endpoint audio, and phone calls stay closed until a license for this machine is saved.

![Administration sign-in](images/admin-login.png)

The sidebar is the whole administration page: Users, Channels, Guests, 4-Wire, Phone, Point-to-point, Status, Security, and SIP.

### Users

A user is an account for the operator page. The role is operator or director. Each user is given the channels that person may use, and for each channel whether talk and listen start available. Folders only organise the list. They do not grant rights. A folder can sit inside another folder, up to 4 levels.

Room is where the person works, for example Control room. People in the same room already hear each other in the air, so the intercom leaves them out of each other's mix on every channel. A director on a speaker then does not hear the coordinator beside him a second time, late, from the speaker. The talk lights still show who is speaking. Leave Room empty for anyone who works alone or somewhere else. Room names that differ only in capitals are the same room.

Unlock closes that person's sign-in. Clone makes copies with the same channels, role, room, and folder, each with a new password. Password shows the current password. Edit changes the name, the role, the room, the folder, and the channels.

![Users, with a studio folder open](images/admin-users.png)

### Channels

A channel is a party line. It has an id, a display name, a folder, and a colour. The colour is the bar on the operator card. Operators only see the channels assigned to them.

![Channel list and the settings for Production](images/admin-channels.png)

### Guests

A guest does not get an account. Add guest makes a link. The guest hears the channels you select and can speak only where you allow it. Copy link sends the address. The link can be switched off, and New link replaces it so the old address stops working. Operators see the guest name on the channel.

![A guest link for one reporter](images/admin-guests.png)

### 4-wire accounts

A 4-wire account is only for the 4-wire program. It does not open the operator page. Add endpoint sets the account name and password. The studio computer signs in with those, not with the administrator password. Password shows the account password again. The card shows offline until that computer is connected.

![Two 4-wire accounts, both offline](images/admin-4wire.png)

### Phone lines

A phone line is a telephone hybrid. The server registers a SIP user with the provider. It does not accept phones of its own, and it does not place calls outward. An inbound call is answered and placed on the channel assigned to that line. The caller hears the channel and talks on it. A second call, while the line is busy, is refused. A line does not take a license seat. When server audio is closed, the call is refused. Registration continues, so the provider still delivers the invite.

Add phone line asks for the name, the registrar, the SIP user, the password, and the channel. A saved line shows the user, the registrar, and whether it is registered. The channel can be changed later. Password on a saved line is a new password. Leave it empty and Save keeps the one already stored.

Four lines fit on one row. A single line uses the full width.

![Phone lines, with one registered line on its channel](images/admin-phone.png)

### Point-to-point

A point-to-point account is only for the point-to-point program. New endpoint creates one. A routing group then names two of those computers and the crosspoint between them.

One output has one source. One input can feed several outputs. An output with no route is silence. A crosspoint changes as soon as you click it. It does not create the return path: the way back is a second route, from the other computer. Apply on this page saves the two endpoints, the bitrate, and the fixed playout delay. Quality is 12–256 kbps per channel, and 24 is the usual value. The delay is 20–500 ms, and 40 is the usual value. The crosspoint itself appears after both computers have published a sound card.

![A routing group with the crosspoint between the two endpoints](images/admin-p2p.png)

### Status

Status is live. Nothing on this page is stored. It shows CPU, traffic, who is connected, and each endpoint: up, waiting, or down, the round-trip time, lost and missed frames per second, and sound-card glitches. Card means a glitch on the sound card, not on the network. Server network chooses Internet or Local network for the media path.

![Status with two point-to-point endpoints down](images/admin-status.png)

### Security

Security changes the administrator password and turns the authenticator on or off. With the authenticator on, both of those actions need a current six-digit code, or a recovery code.

### SIP

SIP stores the signaling port and the audio port range for the phone lines. Saving does not reopen the sockets. The new values are used the next time the service starts. Until a range is saved, the service uses the ports from the installation: UDP 5060 for signaling and UDP 40100–40199 for audio.

Every line shares the signaling port. Each live call takes one audio port. Two lines that can be in a call at the same time need three UDP ports: 5060, plus one audio port per line. The picture is that case, 40100–40101. Open those ports in the cloud firewall and, when ufw is active, on the server. Signaling port 0 turns phone lines off.

The page shows the public address and does not change it. That address is the one the provider is told to use for signaling and audio. On a cloud server it has to be the public address of the machine.

![SIP configuration, with the audio range narrowed to two calls](images/admin-sip.png)

## Operator

The operator page is `/` on the same server. The person signs in with the name and password from Users. A 4-wire account, a point-to-point account, and the administrator password do not open this page.

![Operator sign-in](images/user-login.png)

After sign-in the desk is one card for each assigned channel. The colour bar matches the channel colour.

![An operator desk, with the party channels and two private cards](images/user-panel.png)

Talk latches with a tap and stays on only while held if the button is held down. Listen turns what you hear on and off. The two faders run from 0 to 200. 100 is normal, 0 is silence, and 200 is double. Listen and its level come back at the next sign-in. Talk starts off, and the talk level starts at 100.

Hold Call to flash the other lamps on that channel and to play a tone to the people who are listening. The caller does not hear the tone, and the microphone stays closed.

The lamp beside a name is off when that person is connected with talk and listen off, yellow for listen, green for talk and listen, and blue for talk only.

Private lists the people on the selected channel, including those who are offline. Save places a private card beside that channel. A director holds IFB on a private card to speak to one person. Audio chooses the microphone and the speakers, the mic gain, Normalize my level, and Dim listen while I talk. Both of those switches stay off until they are saved. Edit arranges the cards on a grid. Disconnect leaves the desk.

## 4-wire

The 4-wire program runs on the studio computer and opens `http://127.0.0.1:8090/`. It signs in with a 4-wire account from the server's 4-Wire tab. Server is the address of the intercom server.

![4-wire sign-in on the studio computer](images/wire-login.png)

Choose the sound card, then add a row for each party channel. Each row picks the channel, the input jack, and the output jack. Talk and listen on that row run from 0 to 200, the same scale as the operator page. Save publishes the card. Until then the corner stays Down and the account stays offline on the server. On Linux the card is ALSA. On Windows it is an ASIO driver. The same computer can also list NDI.

![A 4-wire card mapped to Production, before Save](images/wire-desk.png)

The program joins the party channels as if it were a user. Levels and meters stay on this computer.

## Point-to-point

The point-to-point program runs on the studio computer and opens `http://127.0.0.1:8091/`. It signs in with a point-to-point account. It cannot use a 4-wire account.

![Point-to-point sign-in on the studio computer](images/p2p-login.png)

The page shows the routing group this account belongs to, with the quality and the delay set on the server. Apply takes the sound card. Release gives it back so another program can use it. The server always sends 16 channels in each direction. A smaller card uses the first channels it has, and the rest are silence. Channel N on this card is channel N at the other end. The faders are the same 0 to 200 scale. The return path is a second route on the server, not something this page creates.

![Point-to-point waiting to take the sound card](images/p2p-desk.png)

One computer can run both programs only when it has two sound cards. Each program opens one card exclusively.
