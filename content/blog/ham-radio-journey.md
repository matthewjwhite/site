---
title: "Ham Radio Journey"
date: 2026-12-28
---

I recently earned my General license in US amateur radio
and on December 22nd I made my first (with my own radio) HF contact.

Having an amateur radio license is a useful tool for emergency situations
and just plain fun to mess around with!
This post covers my journey into ham radio with zero background in electronics
and how you can also start your own journey.

### How I Became Interested in Ham Radio

Since the pandemic, I've become very interested in hiking and camping.
Hiking gives you access to incredible views you can't access from a vehicle.
Camping is generally way cheaper than a hotel
and gives you access to amazing views that you can't get from a hotel room.

Having the knowledge and equipment to live in the elements
for a few days can also be extremely useful.
This isn't just a hypothetical, it's a reality:
in 2024, Hurricane Helene devastated my home state,
leaving thousands displaced.
Emergency equipment can save lives
and a radio in particular can be an invaluable communication tool in dire situations.

In short, my interest in radio naturally grew out of my interest for hiking and camping.

### Basics of Radio

You are of course familiar with local radio stations
and are likely familiar with walkie talkies.
Local radio stations typically broadcast music and
people typically use walkie talkies to talk to each other for personal communications.
You may even be familiar with CB radio.

When I was first researching radio as an emergency communication tool,
I really wanted to understand how I could use it for long-distance
(as in, beyond line-of-sight) communications.
After a few Google searches I quickly found that walkie talkies are not suitable for long-distance communications.
If you are in line-of-sight of your party, you will most likely be able to hear them,
but beyond that you will likely be out of luck!

I then found out about something called [GMRS](https://en.wikipedia.org/wiki/General_Mobile_Radio_Service).
This is similar to [FRS](https://en.wikipedia.org/wiki/Family_Radio_Service) (what walkie talkies use)
in that it's easy to start using
(you need a license, but there is no test involved - just pay the FCC),
but allows you to hit devices called repeaters
that enable your transmissions to go much farther than line-of-sight!
A repeater basically receives your transmission
and _repeats_ it out.
Rather than your signal reaching another person,
it reaches the repeater and the repeater simply retransmits it.
If the repeater is connected to a network of other repeaters, it can go even further!

But still, GMRS has its limits.
Through GMRS, you only have access to a small portion of what is
referred to as UHF (Ultra High Frequency spectrum, from 300MHz to 3GHz).

### Introduction to Amateur Radio

More searches led me to the wonderful world of amateur radio, commonly referred to as ham radio.
You can think of ham radio as GMRS on steroids.
Even with the most basic amateur radio license (Technician Class),
you not only get access to more of the UHF spectrum, but VHF as well (30MHz to 300MHz).
Additionally, there are _way_ more UHF/VHF amateur radio repeaters than GMRS.
Amateur radio is also a long-standing tradition with a worldwide, vibrant community of enthusiasts.
GMRS doesn't quite have the same vibe, but is still an extremely valuable tool.
In my home state, there is a repeater network that anyone with a Technician license can use
that covers most of the state.

All Amateur Radio license classes (there are 3: Technician, General, Amateur Extra) require a test.
In my experience, simply reading the [Technician License manual](https://www.arrl.org/ham-radio-license-manual) from the ARRL
(National Association for Amateur Radio) was enough to pass the exam.
The test covers basic electronics, formulas, and information on laws and regulations.
Nothing too crazy!
I spent 20 or so minutes each morning reading the manual
until I eventually finished it.
Once I finished reading the manual, I studied using [hamstudy.org](https://hamstudy.org/),
an amazing website that includes all questions/answers on the test in a flashcard format.

### Why Jump to General?

Now, why might one want to jump from Technician to the next level (General)?
This is where things really get interesting...

Similar to FRS and GMRS, UHF/VHF amateur radio is still for the most part line-of-sight.
Repeaters allow you to extend that line-of-sight range,
but they are often maintained by clubs,
meaning you are relying on infrastructure you don't own
that doesn't have any sort of guaranteed availability.

With General, you unlock the HF spectrum (3MHz to 30MHz) where signals tend to take on a totally different behavior.
Rather than staying line-of-sight, HF signals tend to bounce off the atmosphere, providing a natural means
to extend the path of your signal.
In other words, **HF signals can travel long distances without any equipment other than your own radio/antenna**.
This opens up a world of possibilities (no pun intended 😉).
HF operators commonly transmit signals that reach the other side of the planet.

### Not Straightforward!

Whereas statewide communications on UHF/VHF are possible
with a basic handheld radio hitting a repeater connected to a network,
worldwide communications over HF generally require a lot more planning and equipment!

HF radios tend to be _a lot more_ more expensive
and _a lot more_ feature-packed.
Further, lots of factors go into how well your signal is received.
These mainly include, but are definitely not limited to:
1. The length and configuration of the antenna, and how well it's tuned.
1. How much power you're transmitting with.
1. The band (frequency range you're transmitting on) and its atmospheric conditions.
   Band conditions vary throughout the day and year.

### My Experience Going to General

For a few years I actually lost interest in the hobby.
I had purchased the General license manual,
but put it down after finding it harder to follow than the Technician license manual.
Years passed until I found that my uncle had gotten his General license and was on his way to becoming an Amateur Extra.
I realized I had to step it up, or otherwise buy a new manual (the question bank resets every few years) or not become a General licensee at all.

Pedal to the metal, I ended up passing the test,
but not as cleanly as I would have hoped.
In the end, I relied way more on memorization via [hamstudy.org](https://hamstudy.org/) than I would have liked to.
The electronics concepts and math are significantly  more complicated
in the General manual than the Technician.
This left me with a much harder time after passing the test to figure out what to buy.

Though the experience was initially a little defeating, I nonetheless persisted.
I spent a few afternoons asking ChatGPT to walk through a basic HF setup with me "like I'm 5 years old",
branching off further and further into more and more granular details
until I felt I had a decent enough understanding of the main elements of an HF setup
and _why_ they were required.
I would have ChatGPT summarize our long conversations into concise sets of notes
that I could save for later when needed.
I would re-read its output and ask more questions, and on and on.
This really helped to reinforce some of the concepts from the license manual that I didn't initially understand.

Eventually I talked to ChatGPT about my specific usecase: being able to go on a hike and get on the air.
It put together different shopping lists for me with different popular radios, recommended antennas, etc.

### What I Purchased

Ultimately, I landed on the following:
* **Radio:** [Xiegu G90](https://www.radioddity.com/products/xiegu-g90-hf-transceiver)
    * This is a wonderfully compact radio at only ~3 pounds!
      It also came with a cooling fan and digital interface!
    * Though limited to 20W output, I found that
      [there ultimately isn't a huge difference between 20W and 100W](https://www.youtube.com/watch?v=-XU3tekvoEc).
    * The only similarly-sized 100W radio I could find in my price range was the Yaesu FT-891.
      This is widely considered to be a "better" radio,
      but it lacks several key features that the G90 has out the box.
      Ultimately I gave up on 100W and settled for the G90's 20W.
    * The G90 has a built-in antenna tuner [that will tune just about anything](https://www.youtube.com/watch?v=OnmNIXAi9ac).
    * The G90 has a built-in waterfall display.
      It's very small, but is still clear enough for operation!
      The FT-891 doesn't have one!
* **Antenna:** [Chameleon LEFS Feather](https://chameleonantenna.com/products/cha-lefs-feather)
    * Advertised as good without a tuner on the 40/20/15/10m bands,
      and with a tuner on 30/17/12m bands,
      I figured this was a great option for a newbie.
      Ultimately I didn't want to rely entirely on the tuner (what if it breaks?).
    * This antenna is super lightweight, making it very packable and lighter on the mast.
    * This is an end-fed half-wave (EFHW) antenna, meaning it's a single line of wire that you can slope
      from the top of the mast (where it hangs from) to where you hook it to the radio.
      This straightforward configuration appealed to me as a newbie.
* **Coaxial Cable:** [Chamelon RG-316](https://chameleonantenna.com/products/cha-rg-316) (15-foot)
    * Also super lightweight and recommended by Chameleon for the antenna.
    * RG-316 is known to have high loss, but at 15 feet it's more or less negligible (according to ChatGPT).
* **Battery:** [Bioenno BLF-1212A](https://www.bioennopower.com/products/12volt-12ah-lifepo4-battery)
    * A 12Ah battery, which according to ChatGPT would keep me on the air for at least a few hours at full power.
* **Mast:** [HRD LD6 V2](https://hamradiodude.com/product/lil-dude-6-ld6-v2-carbon-fiber-portable-mast)
    * I decided to go with a mast to keep antenna deployment simple,
      though techncially an antenna is just as effective hung from a tree.
      I had to wait quite some time for this to go back in stock.
    * This mast had the best height-to-weight ratio for what I could realistically see my self hiking around with
      in a backpack. It extends to 6m and condenses to only 16 inches.
    * My understanding is that the higher up you can get the antenna the better,
      such that 6m may be too limiting.
      However, ChatGPT and other research led me to believe that it would be suitable
      at least for national contacts, and international as well depending on band conditions.

All hooked up together, the above looks roughly as follows:
```
TOP OF MAST
   |\
   | \  ANTENNA END WITH WINDER,
   |  \ WINDER HAS HOLE FOR TYING TO MAST
   |   \
   |    \
6m |     \  SLOPING ANTENNA
   |      \
   |       \
   |        \
   |         \                  
   |          \       COAX       
   |           \----------------- RADIO --- BATTERY
```

### An Unfortunate Detour

After finally receiving all my equipment,
I was eager to get on the air!

However, my heart dropped when I found I couldn't connect my radio to the battery...
The included cable,
which had a [Powerpole connector](https://en.wikipedia.org/wiki/Anderson_Powerpole) on one end,
did not have a connector on the other end!

After much research, I found that it's _very common_ for radio manufacturers to ship cables without connectors.
There is no one connector type that is going to work for everyone's power supply
(in my case, portable battery with a Powerpole connector).
I found that I would also need a Powerpole crimper to install the connector.
  I purchased the crimper (which came with a set of connectors) on Amazon for $30.
After screwing things up a few times (again, I have no background in electronics),
I eventually got a working connection.

#### Before

![Wires](/img/cable-before.jpg)

_Pre-stripped cable lacking Powerpole connector on one end._

#### After

![Wires](/img/cable-after.jpg)

_Success! Finally a good connector after screwing it up a million times.
Notice how much shorter the wires are now 😅.
You live and you learn!_


### (Finally) Time to Setup

After installing the Powerpole connector, it was _finally_ time to get on the air!

I tied the antenna winder to the top of the mast with a simple loop with paracord
and slowly drew out the antenna as far back as I could.
Eventually I hit the end of the backyard, unable to get a solid sloping configuration.
The antenna is 60 feet,
so it requires a lot of space to get a good slope from only 6m off the ground!
I was left with the antenna awkwardly hanging midway off a tree branch,
from where it sharply dropped to the ground and was left coiled up for the remainder of its length.
Definitely not an ideal antenna setup, but lacking enough space to try something else,
I decided to just power on the radio and see what I could do.

Attempting to emulate my ideal campground setup, I grabbed a bucket from the garage
and placed the radio and its battery pack side-by-side, hooking the coax to the radio.

![Radio](/img/radio.jpg)

_My primitive bucket setup!_

### First Contact

Knowing that 10m is a popular band, I flipped around through the waterfall trying to see
if I could find anyone transmitting. Unfortunately, nothing.
It's possible this was due to bad atmospheric conditions or my poor antenna setup.
I checked the band conditions on [w5mmw.net](https://solar.w5mmw.net/)
and it reported that 40m was good.
I switched to the 40m band on my radio, hit `TUNE`, and I immediately noticed some strong signals!
Clearly I had done something right!

I came across an operator calling "CQ POTA" (roughly indicating: I am listening for contacts,
and I am currently located in a park) and decided to throw out my call sign.

Lo and behold, he repeated my call sign
and gave me a ["55" signal report](https://www.hamradioschool.com/articles/practical-signal-reports.html),
which wasn't terrible at all for my very first attempt!
The operator on the other end was in Tennessee, and unfortunately through my excitement
I forgot to capture the ID of his park, so I am not sure how far away exactly he was.
Continuing to skip around the band, I could faintly make out other operators transmitting from Florida, Kentucky, Georgia, etc.,
but could not hear anyone clear enough to attempt another transmission.
Again, likely the poor antenna deployment.

### What's Next for Me?

First things first, I need to get my antenna situation resolved.
For my next attempt, I will likely visit a local park with more available space.

Beyond this, I am very interested in trying out digital modes.
Digital modes, in contrast to analog modes (ex. voice), transmit data.
You generally do not _listen_ to digital transmissions, instead you plug your radio
into a device (ex. laptop) capable of decoding the transmission.
With digital modes you can transmit text messages (ex. JS8Call),
images (ex. SSTV), and much, much more.

I have also attended some local ham events and met some really kind people
who are willing to answer all my "stupid" questions. At one of these events,
I had the opportunity to use a satellite as a repeater (!), which is a neat way to make
long-distance contacts on VHF/UHF.

### Conclusion

With a little bit of studying, you can very easily talk to people far away with a repeater on UHF/VHF.
With a little bit of perseverance, you can talk to people all over the world on HF.

Ham radio is a wonderful hobby for nerds of all kinds,
with or without electronics experience.

Thank you for reading, I hope you found this useful.
