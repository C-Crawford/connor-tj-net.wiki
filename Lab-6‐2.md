Summary: Set up small network in packet tracer, communicated with routers and serial ports.

Things of note:
* To communicate router-to-router, set up serial ports by installing NIM-2T in the physical menu.
* Also necessary to set up RIP. Input the NETWORK PORTION of the IP, followed by all 0s for the host portion. Ex: in this network (/27), [192.25.10].0

Troubleshooting:
* I typed in the wrong numbers a bunch of times. Took a while to find them all, but was able to thanks to simulation mode. Tracked down where things were getting lost, fixed the numbers, good to go.

---

Not sure I did deliverables right? It wanted a "PDU list" which I'm hoping is just the normal screenshot of a ping. If not, this will be edited later as a reminder / explanation.