# Remote access

Use Timetap from outside the office: at home, on mobile data, or on a computer at work that is on another network than
the server. Nothing on your network is opened to the internet: the server calls out to Timetap's relay
(relay.timetap.no) and keeps that connection open, and the relay passes connections on to it still encrypted - it
can't read them. It is off until IT switches it on.

**Needs:** a [Timetap address](https.md) (`name.timetap.no`), and that the server can reach the internet (port 443 out,
like any web page).

## Switching it on (IT)

1. **IT > Remote access:** tick **Phones from outside**, **The web page from outside**, or both.
2. **IT > Secure address > Get the certificate.** The certificate then also covers `name.relay.timetap.no`, the address
   from outside. (The server does it by itself within 5 minutes too.)
3. **IT > Remote access** says *Relay: connected as name.relay.timetap.no*.

The address from outside is **https://name.relay.timetap.no** - your Timetap name with `.relay` added. It is the
same for everyone at the workplace.

## The iPhone app

**App 1.3 or newer** finds the way by itself: while *Phones from outside* is on, it uses the relay - from anywhere,
inside the office too - and the secure address on the work network when the relay can't be reached (an internet outage
at the office). Phones connected before move by themselves; a new phone can be connected with either address and a
code from **Account > Connect a phone**.

**App 1.2:** connect it with the address `name.relay.timetap.no` to use it from outside.

## The web page from outside: two-step login

From outside, everyone logs in with their password **and** a 6-digit code from an app on their phone - the iPhone's
own Passwords app, Microsoft or Google Authenticator, or 1Password. Inside the office nothing changes.

**Setting it up (once, at work, about a minute):**

1. **Account > Two-step login > Turn on.**
2. Scan the QR code with the phone's camera or the authenticator app.
3. Type the 6-digit code it shows.
4. Save the ten **recovery codes** - in a password manager, or printed. Each one gets you in once if the phone is lost.

**Logging in from outside:** the password, then the code. Tick *Remember this browser for 30 days* on your own
computer, and it asks for the code once a month.

**Lost the phone?** Use a recovery code. Lost those too: an admin turns your two-step login off (**Admin > People >
Two-step off…**) and you set it up again at work. The only admin: on the server, `reset-password` turns it off too
(see the guide for your server: *Forgot the password*).

Admin works from outside. The **IT page** doesn't, unless IT ticks *The IT page from outside too* - which can only be
done from inside the office.

## What IT sees

IT > Remote access lists the phones used from outside (with the address they came from), and what happened from outside
for the last 30 days: logins, new phones, addresses turned away after too many wrong tries. **Turn all remote access
off** stops everything from outside at once.

## Security, in short

* Nothing on your network is opened: the server only calls out.
* Encrypted all the way to your server; the relay can't read anything, and a server can only use its own name there.
* From outside: phones only with their own key; the web page only with password and code; a login made inside doesn't
  count outside.
* Wrong passwords, codes and keys are limited, per name and per address.
* What the relay sees: which name, when, from which address, and how much - never the content.
