Welcome to the Cryptofon Project!

This project aims to standardize and reference-implement the Cryptofon Standard, which aims to provide narrowband voice, message and data exchange.

The following planned features set it apart from competing Standards:
* 100% open-source specification, including all it's components in reference implementation.
* not a single-vendor / single-provider solution (!!!)
* narrowband-centric: Only 2400 bit/s up- and downlink are required [this includes an [FEC](https://en.wikipedia.org/wiki/Forward_error_correction) 3/4], which in theory will allow deployment on slow infrastructure such as [V.32](https://en.wikipedia.org/wiki/List_of_ITU-T_V-series_recommendations), [CSD](https://en.wikipedia.org/wiki/Circuit_Switched_Data), [X.25](https://en.wikipedia.org/wiki/X.25) and even [Iridium](https://en.wikipedia.org/wiki/Iridium_Communications#Voice_and_data_calls).
* point-to-point - system: Conferencing and direct connections work transparently on the device.
* Integrateable into practically any existing communication network or system: fully agnostic to underlying infrastructure, enabling it's use in radio, packet- [by encapsulation] and/or line-oriented networks.


Competing Standards:
* [Cryptofon](https://de.wikipedia.org/wiki/Cryptophon) - Development ceased after [sole maintainer was murdered](http://www.tronland.net/). Also it required [ISDN](https://en.wikipedia.org/wiki/Integrated_Services_Digital_Network) lines to operate on.
* [GSMK CryptoPhone](http://www.cryptophone.de/) - single vendor solution, not open-source / public specification. Requires > 4 kib/s up- and downlink for voice communications.
* [SCIP](https://en.wikipedia.org/wiki/Secure_Communications_Interoperability_Protocol) - uses [MELP / MELPe](https://en.wikipedia.org/wiki/Mixed-excitation_linear_prediction) Vocoder and is de-facto restricted to the U.S.-Government. It suceeded [STU-III](https://en.wikipedia.org/wiki/STU-III).
* [H.323](https://en.wikipedia.org/wiki/H.323) makes encryption optionally, and requires ISDN- or faster bandwiths.
* [VoIP](https://en.wikipedia.org/wiki/Voice_over_IP) solutions may be easy to implement, but are [hard to secure](https://en.wikipedia.org/wiki/Voice_over_IP#Security). While [SRTP](https://en.wikipedia.org/wiki/Secure_Real-time_Transport_Protocol) & [ZRTP](https://en.wikipedia.org/wiki/ZRTP) may offer sufficient transport security, they require a [Gateway](https://en.wikipedia.org/wiki/VoIP_gateway) per design, which makes [denying access](https://en.wikipedia.org/wiki/Deep_packet_inspection) and [spying on users](https://en.wikipedia.org/wiki/Mass_surveillance) easy to achieve. Providers of Servers and Services may be [forced](https://en.wikipedia.org/wiki/Lawful_interception) to grant bulk and automatized access to it's [core network](https://en.wikipedia.org/wiki/Backbone_network) and subscriber account data. [Here's a good legal example](https://dejure.org/gesetze/TKG/110.html). Needless to say that this has been [exploited](https://en.wikipedia.org/wiki/Operation_Eikonal) by governments.

Competing Software Solutions:
* [Signal](https://en.wikipedia.org/wiki/Signal_(software)) requires the Users to have a phone that is used to sent unencrypted verification codes to - which can be considered [obviously unsafe](https://en.wikipedia.org/wiki/GSM#GSM_security), since it's relatively cheap and easy to [attack](https://en.wikipedia.org/wiki/Man-in-the-middle_attack).
While it has open-sorced the code for server and clients, they rely on non-free code as well as do not support using own servers, making it a single-vendor & sigle-provier only software/service solution.
* [Discord](https://en.wikipedia.org/wiki/Discord_(software)) may offer anonymity, but suffers serious problems mostly caused by the fact that it is a single-vendor & single-provider solution.
* [Mumble](https://en.wikipedia.org/wiki/Mumble_(software)) may offer [perfect forward secrecy](https://en.wikipedia.org/wiki/Forward_secrecy), but it still requires UDP/IP-connectivity at reasonable speed [ >64 kbit/s up- & downlink], which can't be guaranteed on [artifically slowed mobile networks](https://en.wikipedia.org/wiki/Bandwidth_cap), which also suffer from having [no net neutrality](https://en.wikipedia.org/wiki/Net_neutrality#By_issue).
