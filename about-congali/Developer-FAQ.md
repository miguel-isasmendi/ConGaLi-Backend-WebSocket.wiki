[**HOME**](Home) > [**PROJECT & COMMUNITY**](ConGaLi-project-and-community) > [**ABOUT**](ConGaLi-overview) > [**FREQUENTLY ASKED QUESTIONS**](.)

* [Is ConGaLi real-time?](#rt)
* [Does ConGaLi have a graphical user interface?](#gui)
* [Does ConGaLi use first- or third-party cookies?](#cookies)
* [Does ConGaLi scale?](#scalability)
* [What's next on the roadmap?](#roadmap)
* [How can I contribute to ConGaLi?](#contribute)
* [Any other question?](#otherq)

### Is ConGaLi real-time?
<a name="rt" />

It's as realtime compliant as it can be using WebSockets.

### Does ConGaLi have a graphical user interface?
<a name="gui" />

Yes, but is not restricted to that interface to work. Currently there's only one GUI that's the project [ConGaLi Web Project][Web Project].

### Does ConGaLi use first- or third-party cookies?
<a name="cookies" />

This implementation doesn't enforce the client to use neither cookies or other kind of client storage. It will support JWT on the future though, but we still will leave the desition of storage facilities to the GUI system.

### Does ConGaLi scale?
<a name="scalability" />

That's the idea! In fact we designed ConGaLi primarily with scalability in mind. In particular:

* All ConGaLi components are designed to be horizontally scalable
* ConGaLi is architected as a loosely coupled system, to minimize the chance of performance bottlenecks
* ConGaLi is a protocol-first solution - meaning that an under-performing implementation of any component can be replaced by a more-performant version, as long as it respects ConGaLi's input/output protocols

### What's next on the roadmap?
<a name="roadmap" />

Plenty! Checkout our [[Product roadmap]] for details.

### How can I contribute to ConGaLi?
<a name="contribute" />

The ConGaLi team welcomes contributions! The core team (ConGaLi Ltd) is small so we would love more people to join in and help realise our objectives of building the world's most cool and flexible Conway's Game Simulation. Stay tuned for a more detailed update on how best you can contribute to ConGaLi.

### Question not on this list?
<a name="otherq" />

Get in touch with us and ask it! See our [[Talk to us]] page for contact details.

[Web Project]: https://github.com/miguel-isasmendi/ConGaLi-Web-Fronted
