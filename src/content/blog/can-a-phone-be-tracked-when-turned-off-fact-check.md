---
title: "Can a Phone Be Tracked When Turned Off? What Find My Really Does After Shutdown"
description: "Can a phone be tracked when turned off? On modern iPhones and a few Android phones, yes — for hours after shutdown, a Bluetooth beacon keeps reporting through nearby devices. Here is where the claim holds, and where it stops."
pubDate: 2026-12-12
category: 'Technology'
verdict: 'Mostly True'
---

It is one of the oldest pieces of advice in the privacy playbook: if you do not want to be tracked, turn the phone off. No power, no signal, no location. For most of the mobile era that was simply true. A switched-off phone could not talk to a cell tower, could not fix its position by GPS, and could not report anything to anyone.

Then the manufacturers quietly changed what "off" means. Since 2021, a supported iPhone that you deliberately shut down can still be located for up to 24 hours. Since 2024, a handful of Android phones can do something similar for several hours after the battery dies. The feature was built to help owners recover lost and stolen phones — but it also means the viral claim that "your phone can be tracked even when it is turned off" is no longer a conspiracy theory. It is a documented, advertised feature, with limits that the viral version of the claim almost never mentions.

So the honest answer is: yes, sometimes, briefly, and only in a specific way. This fact-check walks through what actually keeps running after shutdown, which phones can do it, how long it lasts, who can see the location, and where the claim breaks down — because a phone that has been off for a week, or one without the right hardware, really is just a dark slab of glass.

<picture>
<source srcset="/img/1550751827-4bd374c3f58b-1000.avif" type="image/avif">
<source srcset="/img/1550751827-4bd374c3f58b-700.webp" type="image/webp">
<img src="/img/1550751827-4bd374c3f58b-700.webp" alt="Digital security concept representing a phone that keeps broadcasting a location beacon after shutdown" width="1000" height="563" fetchpriority="high" decoding="async">
</picture>
*On modern phones, shutdown no longer cuts power to every wireless chip at once.*

## The Claim

The claim circulates in a few forms. The mild version says a lost phone can still be found after it is switched off. The stronger version says phones secretly track their owners around the clock, powered or not, and that switching a phone off does nothing to stop it. The strongest version — the one that shows up in thriller plots and social media threads alike — holds that governments or carriers can pinpoint any phone at any time, even one that has been off for days with a dead battery.

These are three different claims, and the evidence treats them very differently. The first is true by design. The second is a distortion of a real feature. The third is not supported by how the technology works. The interesting part is that the truth moved: a statement that was false in 2019 became partly true in 2021, and more true in 2024, without most people noticing the change.

## What "Off" Used to Mean

To see why this matters, it helps to recall how phone location normally works. A powered-on phone is in near-constant conversation with the network. It registers with nearby cell towers so calls and messages can reach it, and that registration creates records: which tower, which sector, at what time. Apps and the operating system can add far more precise data from GPS satellites and Wi-Fi networks. That is the raw material behind everything from maps to carrier location records.

All of that depends on power. The cellular radio, the GPS receiver, and the main processor all need the battery, and a traditional shutdown disconnects them. A phone that is truly off cannot register with a tower, cannot receive a "ping" from the carrier, and cannot compute or transmit its position. Police and carriers can retrieve records of where the phone was while it was on — the last tower it used before shutdown, for example — but they cannot extract a fresh location from a device that is not transmitting. That physical fact has not changed.

What has changed is that some phones no longer fully disconnect. A small part of the hardware — the Bluetooth chip, and on iPhones also the NFC and ultra-wideband chips — can keep running on a trickle of reserve power after the operating system has shut down. That one design decision is the entire story.

## The iPhone: Findable for up to 24 Hours After Shutdown

Apple introduced powered-off finding with iOS 15 in 2021, and it is not hidden. When you hold the buttons to shut down a supported iPhone, the power-off screen itself carries a notice that the iPhone remains findable after power off. Apple's own support documentation states the numbers plainly: with the Find My network turned on, a supported iPhone can be located for up to 24 hours after it is turned off, or up to 5 hours when it is in power reserve mode — the state it enters when the battery runs down to the point where iOS can no longer run.

The mechanism is not GPS and it is not the cellular network. The shut-down iPhone periodically broadcasts a short, encrypted Bluetooth signal, much like an AirTag. Any nearby Apple device — a stranger's iPhone in a pocket, an iPad in a café — that hears the broadcast can relay an encrypted report of where it heard it. The owner sees an approximate location in the Find My app. Apple describes the Find My network as a crowdsourced system of over a billion devices, and the reports are end-to-end encrypted: the relaying device does not learn whose phone it found, and Apple says it cannot read the location either. Only the owner's devices hold the keys.

Several conditions have to line up. The phone must be a supported model — the feature relies on the ultra-wideband chip that arrived with the iPhone 11 generation — and Find My plus the Find My network must have been switched on before the phone went missing. Bluetooth and Location Services need to have been enabled, and the phone needs to have reported its location recently. Someone nearby with an Apple device has to actually pass within Bluetooth range; a phone shut down in an empty field may broadcast to nobody. And the clock is always running: after roughly a day, or about five hours in power reserve, the reserve energy is spent and the broadcasts stop. What remains is the last known location, which Find My can display for up to seven days.

In other words, Apple turned the powered-off iPhone into a temporary Bluetooth beacon — deliberately, visibly, and with an off switch. On the power-off screen, tapping the "iPhone Findable After Power Off" notice lets you disable the network for that one shutdown, and the Find My network toggle in Settings disables it permanently, at the cost of also giving up the best chance of recovering a lost or stolen phone.

<picture>
<source srcset="/img/1526374965328-7f61d4dc18c5-1000.avif" type="image/avif">
<source srcset="/img/1526374965328-7f61d4dc18c5-700.webp" type="image/webp">
<img src="/img/1526374965328-7f61d4dc18c5-700.webp" alt="Code on a screen, representing the encrypted Bluetooth broadcasts a shut-down phone still sends" width="1000" height="563" loading="lazy" decoding="async">
</picture>
*The beacon a shut-down phone sends is an encrypted Bluetooth broadcast, not a GPS fix or a cell-tower connection.*

## The Researchers Who Took "Off" Apart

The feature attracted scrutiny from security researchers almost immediately. In May 2022, a team from the Secure Mobile Networking Lab at TU Darmstadt published a paper with a title that captures the unease: "Evil Never Sleeps: When Wireless Malware Stays On After Turning Off iPhones." Presented at the ACM WiSec conference, the study reverse-engineered Apple's low-power mode — the hardware state that keeps wireless chips alive while iOS is not running.

Their findings confirmed the basic picture and added detail Apple had not spelled out. On recent iPhones, Bluetooth, NFC, and ultra-wideband all keep running after power off, and all three chips have direct access to the secure element that stores payment cards and digital keys. That is what allows express transit cards and car keys to keep working on a dead battery — and what allows Find My broadcasts from a shut-down phone. The researchers also demonstrated a theoretical attack: because the Bluetooth firmware in that low-power state was neither signed nor encrypted, an attacker who already had deep access to the phone could load modified firmware that runs while the phone appears off, for example to report the phone's Find My broadcasts to someone else.

The caveats matter. That attack required a jailbroken research phone and privileged access first; it was not something a stranger could do to your phone remotely. The researchers responsibly disclosed their findings to Apple. But their broader point stands and is now the consensus description of modern phones: because low-power support is implemented in hardware, it cannot be removed by a software update, and "wireless chips can no longer be trusted to be turned off after shutdown." Shutdown, on a modern iPhone, is closer to a deep standby for a few specific jobs than a hard cut of power.

It is worth pausing on how this differs from the other great phone-surveillance claim — that phones secretly listen to conversations to target ads. We examined that one separately, and the evidence there points the other way: <a href="/blog/is-your-phone-listening-to-you/">Is Your Phone Secretly Listening to You for Ads? What the Evidence Actually Shows</a>. Powered-off finding is different precisely because it is documented by the manufacturer, measurable by researchers, and announced on the phone's own shutdown screen.

## Android: Mostly No, With a Pixel-Shaped Exception

On the Android side, the answer depends heavily on which phone you own. Google launched its crowdsourced Find My Device network — now called Find Hub — on April 8, 2024, starting in the United States and Canada. Like Apple's system, it uses nearby Android devices to relay Bluetooth detections of lost hardware, and Google describes the network as spanning more than a billion Android devices. For a phone that is on but offline, that works broadly. For a phone that is off, it mostly does not.

The exception is hardware. Google confirmed at launch that the Pixel 8 and Pixel 8 Pro could be located for several hours after being powered off or running out of battery, because they contain specialized hardware that can keep the Bluetooth chip supplied with power after the rest of the phone has shut down. Google has since extended the same capability to later Pixel models, and said it is working with chipmakers and other manufacturers to bring powered-off finding to more Android phones. But it remains a short list. On the vast majority of Android phones, switching the device off ends live location reporting; Find Hub can show the last location the phone stored while it was still on, and that is all.

Samsung's Galaxy phones sit in between. Samsung's own finding service, SmartThings Find, supports offline finding through nearby Galaxy devices while the phone is on, and can save the phone's last location before shutdown. But Samsung states that if a Galaxy phone is powered off, the service shows only that last known location — there is no hours-long beacon from a shut-down Galaxy in the way there is from an iPhone or a recent Pixel.

The pattern is worth stating clearly, because viral posts usually flatten it: powered-off tracking is real on iPhones with the right settings, real on a small set of Google Pixels, and not a thing on most Android phones. Anyone claiming it works on every phone is overstating; anyone claiming it works on no phone is several years out of date.

<picture>
<source srcset="/img/1677442136019-21780ecad995-1000.avif" type="image/avif">
<source srcset="/img/1677442136019-21780ecad995-700.webp" type="image/webp">
<img src="/img/1677442136019-21780ecad995-700.webp" alt="Abstract artificial intelligence artwork, representing the crowdsourced networks that relay a lost phone's beacon" width="1000" height="563" loading="lazy" decoding="async">
</picture>
*Apple's and Google's finding networks each claim more than a billion participating devices relaying Bluetooth detections.*

## How Long, and on What: The Numbers Side by Side

The table below collects the documented windows. Note what is being measured: not continuous tracking, but how long a shut-down or dead phone can still be detected by nearby devices and reported to its owner.

| Device and state | Findable after shutdown? | Documented window | What makes it work |
|---|---|---|---|
| Supported iPhone, turned off by owner, Find My network on | Yes | Up to 24 hours | Bluetooth beacon relayed by nearby Apple devices |
| Supported iPhone, battery ran out (power reserve) | Yes | Up to 5 hours | Reserve power keeps Bluetooth, NFC, and UWB alive |
| Google Pixel 8 series and later Pixels, off or dead battery | Yes | Several hours (Google gives no exact figure) | Specialized hardware powers the Bluetooth chip after shutdown |
| Samsung Galaxy, powered off | No live finding | Last known location only | Location saved before shutdown, shown in SmartThings Find |
| Most other Android phones, powered off | No | Last known location only | Find Hub shows the location stored while the phone was on |
| Any phone, off for days with a fully drained battery | No | — | No reserve power remains to broadcast anything |

Two things jump out of that table. First, every "yes" is measured in hours, not days. Second, every "yes" depends on settings chosen before the phone disappeared and on strangers' devices passing nearby. This is a recovery feature with a countdown timer, not a permanent tracking implant.

## Who Can See the Location — and Who Cannot

The strongest version of the claim imagines this capability in the hands of carriers, police, or intelligence agencies, tracking anyone at will. The architecture does not work that way. The Bluetooth broadcasts from a shut-down iPhone carry rotating encrypted identifiers; nearby devices encrypt their location reports to keys only the owner's devices can decrypt. Apple states it cannot read those locations. A carrier sees nothing at all, because the phone never connects to the cellular network while off. There is no tower record being created, no ping to answer.

That does not mean a switched-off phone is beyond all investigation — it means the investigation looks backward, not at the present. Carriers retain records of the towers a phone used while it was on, and law enforcement can obtain those records through legal process; in the United States, the Supreme Court's 2018 Carpenter decision held that accessing historical cell-site location records is a search requiring a warrant. What investigators get from that route is where the phone was before it went dark, which can be hours or days stale. The Find My location, meanwhile, is visible to the owner and to anyone the owner shares location with through Family Sharing — which is its own privacy consideration, and the reason Apple's personal-safety guidance explains how to temporarily disable findability at shutdown if you are worried about someone with access to your account locating you.

The same crowdsourced Bluetooth idea powers the little trackers that follow keys and luggage, and the privacy questions around them — including unwanted tracking of people — are ones we have covered in <a href="/blog/can-airtags-track-you-without-you-knowing/">Can AirTags Track You Without You Knowing? The 40,000 Reports Behind the Answer</a>. The phone version is, if anything, more constrained: shorter-lived, tied to the owner's account, and announced on the shutdown screen.

<picture>
<source srcset="/img/1511707171634-5f897ff02aa9-1000.avif" type="image/avif">
<source srcset="/img/1511707171634-5f897ff02aa9-700.webp" type="image/webp">
<img src="/img/1511707171634-5f897ff02aa9-700.webp" alt="A smartphone in hand, the kind of nearby device that can relay a shut-down phone's Bluetooth beacon" width="1000" height="563" loading="lazy" decoding="async">
</picture>
*A shut-down phone is found only when another participating device passes within Bluetooth range.*

## Where the Claim Breaks Down

Strip away the documented feature and the remaining viral claims fall apart quickly.

A phone cannot be tracked indefinitely while off. Every powered-off finding system runs on reserve energy, and the longest documented window is about a day. A phone that has sat in a drawer, switched off, for a week is not reporting anything; its battery reserve is long spent, and in many cases the main battery will have drained too. Likewise, a phone with a truly exhausted battery — left dead for days — has nothing left to power a Bluetooth chip, specialized hardware or not.

A phone also cannot be found this way if the feature was never armed. Find My network off, offline finding off, Bluetooth off at shutdown, an unsupported model, a factory reset: any of these ends the story before it starts. And physical shielding works exactly as physics says it should. A Faraday bag that blocks radio signals blocks Bluetooth beacons too; the broadcasts may continue inside the bag, but nothing outside hears them. Removing the battery — possible on a shrinking number of phones — ends the matter entirely, which is why the TU Darmstadt researchers suggested a hardware switch to disconnect the battery as the only way to guarantee a phone is fully off.

Finally, "tracked" overstates what the owner actually gets. There is no live dot gliding across a map, no GPS coordinates computed by the phone itself. There are intermittent, approximate reports — "a device heard this beacon near here, this long ago" — whose freshness depends on foot traffic. In a busy city that can be genuinely useful for recovering a stolen phone. In a rural area it may produce nothing at all. It is also worth remembering that this entire debate concerns phones; the televisions and other connected devices in the home raise separate questions, which we examined in <a href="/blog/smart-tv-spying-on-you/">Is Your Smart TV Really Spying on You?</a>.

<picture>
<source srcset="/img/1451187580459-43490279c0fa-1000.avif" type="image/avif">
<source srcset="/img/1451187580459-43490279c0fa-700.webp" type="image/webp">
<img src="/img/1451187580459-43490279c0fa-700.webp" alt="Earth seen from space with network connections, representing the global crowdsourced device-finding networks" width="1000" height="563" loading="lazy" decoding="async">
</picture>
*The finding networks are global, but a shut-down phone's beacon only travels as far as Bluetooth range.*

## The Verdict

**Mostly True.** Can a phone be tracked when turned off? On a supported iPhone with the Find My network enabled, yes — Apple documents location for up to 24 hours after shutdown and up to 5 hours in power reserve, via encrypted Bluetooth broadcasts relayed by nearby Apple devices. On Google's Pixel 8 series and later Pixels, a similar hardware-backed feature works for several hours. Independent researchers have verified that the wireless chips behind this stay alive after shutdown by design.

But the claim earns "mostly" rather than a clean "true" because of everything the viral version leaves out. Most Android phones cannot do it at all. The window is hours, not days. The location goes to the owner, encrypted, not to carriers or governments, and it is approximate and intermittent rather than a live GPS track. A phone that is off with a dead battery, shielded, reset, or simply never set up for finding is not trackable by anyone. "Off" no longer means what it used to — but it still means a great deal more than the scariest version of the claim suggests.

## Sources

- [Apple Support: How to turn on Find My on your iPhone, iPad, or Mac](https://support.apple.com/en-us/102648)
- [Classen et al., TU Darmstadt: Evil Never Sleeps — When Wireless Malware Stays On After Turning Off iPhones (arXiv)](https://arxiv.org/pdf/2205.06114)
- [Notebookcheck: Find My Device locating smartphones with empty batteries will no longer be exclusive to the Google Pixel 8](https://www.notebookcheck.net/Find-My-Device-Locating-smartphones-with-empty-batteries-will-no-longer-be-exclusive-to-the-Google-Pixel-8.825628.0.html)
- [MakeUseOf: How to Find a Lost Android Phone That Is Turned Off](https://www.makeuseof.com/find-android-phone-turned-off)
