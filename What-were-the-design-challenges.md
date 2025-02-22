### Engineering Challenges

-   Physical Layout and Fitting. With space at a premium, coupled with the semi-weighted keyboard hovering over the motherboard, mounting space is tight.
-   Reduce weight. The original Tubokit board is quite weighty due to the large 32 pin EPROMs and SRAM, together with interfacing components.
-   Move from old PTH DIL to SMT
-   Buss IC Connectors. Lots of data and control lines.
-   Control Header.
-   Battery.
-   Main Motherboard updates to both sides.

![GEM S Series Motherboard with the start of a leaky battery!](https://hackster.imgix.net/uploads/attachments/1521203/2021-01-22_17_50_38_dChFrmPX3Z.jpg?auto=compress%2Cformat&w=740&h=555&fit=max)

GEM S Series Motherboard with the start of a leaky battery!

![Poorly battery removed, fortunately with little board damage.](https://hackster.imgix.net/uploads/attachments/1521204/2021-01-22_17_50_38_cD4EURZyH4.jpg?auto=compress%2Cformat&w=740&h=555&fit=max)

Poorly battery removed, fortunately with little board damage.

### 

Challenges Mechanical

-   Metalwork. As the new deign was to be surface mount (SMT), the board itself was much lighter in weight, so the inclusion of a metal bracket was not ideally a requirement.
-   Ribbon Cable. A way to connect the 9 way went through many thoughts and testing.
-   The connection to the two old EPROM sockets were the main the data bus interface. This proved very problematic for a variety of reasons.
-   Battery. Least said the better!
-   Difficult Installation. Some changes was made to the original Turbikit schematic design, in order to remove some of the motherboard modifications
-   Keyboard Rear Bar. This presented space issues between the bar and the motherboard component heights. Some time was spent on potential solutions and this lead to the early prototype and final design.

### 

Challenges Electronic

-   Old PTH Components. From the start I wanted to remove ALL PTH components on the Turbokit. Some are still required on the motherboard.
-   Ribbon Cable with IDC and DIL Header. The concept of the design was to completely remove the need for this ribbon cable. It has always been an issue and an alternative direct PCB header was the preferred route.
-   Data Bus Timing and Noise. The motherboard is very busy in data signals and components. This coupled into the Turbokit led to work in ensuring timing signals were not displaced and noise kept to a minimum.
-   An element of reverse engineering was made in order maintain data bus integrity and signal quality v unwanted crosswalk of the switching lines.
-   Ni-MH Charger. As I wanted to completely get away from the leaking battery situation, it was decided to 'remote' the battery away from the motherboard and Turbokit. As such, a Ni-MH (_Nickel Metal Hydride),_ battery was preferred, with a connector on the Turbokit and a way to charge this battery was then included on the new Turbokit design.