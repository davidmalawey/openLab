This page will introduce the key electronics that drive our electronics range of this multidisciplinary lab.


## Key Devices
The devices listed here are among the world's most popular devices for studying and implementing hands-on electronics projects.
Having past examples tested and wired together in projects, these devices will each be found in a functional example project between 2026 and 2027.


<details>
  <summary> Click for Table of Key Devices :arrow_lower_right: </summary>

| Device                | Type              | subcategory | Model            | Diagram            |
| --------------------- | ----------------- | ----------- | ---------------- | ------------------ |
| ESP8266               | microcontrollers  | digital     | ESP8266          | :white_check_mark: |
| ESP32                 | microcontrollers  | digital     | ESP32            | :white_check_mark: |
| ESPWROOM              | microcontrollers  | digital     | ESPWROOM         | :white_check_mark: |
| soil moisture         | sensor, analog    | analog      | LM393            | :white_check_mark: |
| buzzer, 4kHz          | sensor, analog    | analog      | T1438-TWT-R      | :white_check_mark: |
| IR motion             | sensor, analog    | analog      | AM312            | :white_check_mark: |
| micro limit switch    | sensor, analog    | analog      | KW12-3           | :white_check_mark: |
| float switch          | sensor, analog    | analog      | ZP4510           | :white_check_mark: |
| temp-humidity SHT31   | sensor, digital   | digital     | SHT31            | :white_check_mark: |
| ambient light         | sensor, digital   | digital     | TLS2591          | :white_check_mark: |
| thermistor            | sensor, digital   | digital     | DS18B20          | :white_check_mark: |
| thermistor breakout   | sensor, digital   | digital     | DS18B20 BREAKOUT | :white_check_mark: |
| sd card reader        | sensor, digital   | digital     | adafruit'        | :white_check_mark: |
| stepper driver        | actuator, digital | digital     | DRV8825          | :white_check_mark: |
| step drv expansion    | actuator, digital | digital     | A4988 Stable 42  | :white_check_mark: |
| addressable LED strip | actuator, digital | digital     | WS2811           | :white_check_mark: |
| flow sensor           | sensor            | digital     | digiten FL-608   | :white_check_mark: |
| infrared temperature  | sensor            | digital     | MLX90614         | :x:                |
| ToF Laser Ranging     | sensor            | digital     | VL53L0X          | :x:                |
| ultrasonic distance   | sensor            | digital     | HC-SR04          | :x:                |
| accelerometer         | sensor            | digital     | MPU-6050         | :x:                |
| load cell module      | sensor            | digital     | HX711            | :x:                |

</details>

In order to maintain focus on content about the lab itself, we won't dive into details about the circuits and learning modules in this repository.  Details will be built into individual documented projects, each being open-source and having the same quality level of explanations, images, diagrams, and open documentation as presented here in the OpenLab Project.

## Supplies

_The electronics projects & prototypes are built up from these main supplies, each with a category and a bin label. Let's start with the key points for the photos below._

Jump to: [Batteries](#battery), [actuators](#actuators), [connectors](#connectors), [DIN rail](#din_rail), [dupont](#dupont), [LED Lights](#led_lights), [microcontrollers](#mcu), [pigtail](#pigtail), [sensors](#sensors), [servos](#servos), [solder](#solder), [switches](#switches), [terminals](#terminals)

>
> 1) 🔋💡**Why take photos?** I want to show each part in the context of a complete collection.  The components below demonstrate the full range of parts that make up 90% of electronics machines around us.  These specific photos result from 5-10 years of my learning circuits, building devices, and redesigning with improvements.  All the most useful parts were retained and undesirable parts were removed.  
> 2) 🎛️**How is it organized?** The bins each represent an action-based category.  Choosing an MCU for the project? Open the MCU box.  Restocking the soldering workstation? Open the Soldering box.  Finding the right sensor module for a project? Open the sensors bin.
> 3) **How does this grouping help?**
> - ⏰ TIME SAVING each action in the lab is supported by just one box like “gather dupont pins to build my cables” so we don’t need 6 drawers of parts for one action.
> - 📋 INVENTORY effort: when we need to order a part, just one box can inform if the inventory ran out, or a related part will fulfill the need.
> - 📦 OVERFLOW avoidance: this categorizations contains 1,000 small decisions that create space for inbound inventory without adding bins.  All these bins have survived 3~8 years without a label change.  We order more parts but we don’t outgrow the space because the category is defined by a limited set of needs. So far only the sensor box overflowed, and I’m proud of that!
> 4) 📺**What’s coming next?** The electronics boxes showe wider scope of OpenLab which I did not yet cover with videos. (as of 2026). What project will David feature on youtube next year?  What projects could I build with the knowledge in OpenLab?  These components should tell what is on the way. I’ve used almost every component in past projects and I’ll gradually rebuild more refined versions that are template projects to be stored on OpenLab with documentation, BOM, and all.
> 5)🔌**What device should I order?**  If you’re building electronics on your own, I encourage you to choose parts among these selections because they are **highly popular, from strong suppliers, and central to engineering** of multidisciplinary systems.  Don't forget you can access the photos by hyperlink for **very high resolution views!** 😉
>   

## Actuators

For this context, **actuators are devices that tie into an MCU and respond to signals with action.** Outside this bin, larger actuators like fans, motors, lights, reside in bigger spaces. This category contains relays, motor drivers, MOSFETs, PWM generators, and similar.  It also carries audio amplifier boards, that amplify digital signals for delivery to speakers. I've added large resistors here which one might consider actuators if it is used as a heater, like I've described in a video in 2026.05.  This is the sister category to sensors and together with MCU's they make up the family of electronics that operate together in an electronics project.

![actuators bin](img/bin_actuators.jpg)


## Battery
**The battery bin** or battery category is a byproduct of projects including a lithium-ion battery.  For a standard we focus on 18650 cells for their high performance and ubiquitous availability but some projects will occasionally include a foil-wrapped flat cell type of battery and then a connector becomes involved.  Battery integration includes types of contacts for the terminals, sometimes a tray component that includes those terminals.  For multi-cell projects, a PCB with battery management is required, and this bin also includes custom wraps and a couple of components relating to welding battery tabs.  These thin nickel strips are included inside most OTS battery packs but we can also perform battery welding in the lab.   This approach compared with soldering builds up less heat on the battery and preserves it from heat-related damage. 

![battery bin](img/bin_battery.jpg)

## Connectors

This bin began with the Schurter brand devices which are power input sockets for AC power on one side and spade-terminal connectors on the other side.  They fit into the wall of an enclosure or in a panel for a device.  After establishing some standards for the most relevant types, they were ordered in quantity and included here.  This type of "connector" should exclude the small connections like Dupont that are setup for every MCU circuit, and only include the connectors that are major elements in a design. 


**Highly Recommended Connectors**
_Added links in 2026.06 by DM.  Lever nuts are used for quick connections and spade terminals are used for long-term connections._
* [Wago 221 Series](https://amzn.to/4bmEX58) lever nut assortment for wires up to 12 AWG, $21
* [Lever Nuts, generic](https://amzn.to/44310tP) connectors (2x2) for wires up to 12 AWG, $13 for 25pc
* [Lever Nuts, Generic](https://amzn.to/4eHzCYw) connectors (assorted) for wires up to 12AWG, $21 for 115pc
* [Spade Terminals, Pink](https://amzn.to/3QRrZFu) female terminals for up to 16 AWG, $7 per 100pc
  
![connectors bin](img/bin_connector.jpg)

## DIN Rail
DIN rail is the most important circuit-supporting category of parts I wish to bring into more classrooms and younger audiences.  By 2020, the parts are highly available and low cost, but they seem unfamiliar because they come from heavy industrial projects.  The DIN rail components are the best method for terminating and routing cables that carry power, as opposed to signals.  In SCUTTLE Robot's chassis as well as any project above 50 watts of power, you'll find us implementing DIN rail as the mechanical structure where modular terminals will be assembled.  More discussion to be added over time (DM 2026).
  
![din rail parts](img/bin_dinrail.jpg)

## Dupont 
**Dupont style connectors,** or dupont terminal housings, are the most popular type of removable cable ends for all DIY electronics projects.  They are one of the simplest options, with low cost parts, modular cable setup, and just overall easy and cheap.  For any project where you find signal wires with a different type of connector than this, it is for reasons like water resistance, shock and vibration, heat, or some other specialty condition where the use-case demands a particular strength in the connector design.  But for generic functional cables, this is the one to use.  Find here the various housings with one or two rows for terminals, and crimp-ready terminal parts for male or female.  For male connections, always consider just using a plain 1-strand copper wire instead of the male.  Most of the actions involving these cables are for the female wire end type.  Males on the other hand, get soldered to the board so we stock male through-hole pins in the bin to outfit any board.  These are the exact same components found in the Raspberry Pi or Arduino devices from the factory.
  
![dupont parts](img/bin_dupont.jpg)

## LED Lights

The LED lights parts category fits about 90% of parts in this bin by variety, and 20% by volume.  Larger LED units and full spools of LEDs have other storage space.  This bin communicates the range of preferred parts for integration of lighting.  Just like motors and fans and other DC actuators, the LEDs can be driven with popular simple MOSFET drivers such as those in the 'actuators' bin.  Recent projects implementing these parts:  localized nozzle-mounted LED lighting for the 3d printer, custom low-profile lights mounted in the trailer as a workspace, and LED bars embedded in the chassis of SCUTTLLE Robot for turn-signaling and camera view enhancement.  For small LED devices from 1 to 5 watts, explore automotive lights such as the G4 standard [Amazon LED product](https://amzn.to/4f5i2OG) together with G4 sockets [Only $8 for 10-pack here](https://amzn.to/42RNclm).  By commonizing with auto standards we get a cost-competitive market and wide range of options available to install tools-free.   The links below feature products in the photos that I've tested and verified.
* Buy [10-pack G4 Sockets](https://amzn.to/42RNclm) with pigtail
* Buy [10-pack G4 Lamps](https://amzn.to/4f5i2OG)
* Buy [Fuse-type LED](https://amzn.to/4fEdYoE) cylinders of 6x28mm
* Buy [popular T10 sockets](https://amzn.to/4a8tm9c) 10-pack for $10
* Buy [T10 PCB Lamps](https://amzn.to/3Rr8BiI) to fit the above socket

![led lights bin](img/bin_led.jpg)

## MCU

Microcontrollers (MCUs) for openLab actually refer to "microcontroller boards" or a whole printed circuit board populated with one microcontroller and all the minor circuity required to give a user access to the main i/o pins of the controller, resulting in a device that looks like an arduino or the popular "ESP" devices.  These are produced in a wide range of generic brands but are highly reliable because the sophisticated components are manufactured by extremely high-tech chip fabricators and manufacturers.  When a student talks about "using an arduino to control plant watering" the Arduino is just one leading brand who built these boards and formed a dedicated UI that helps a novice programmer connect this device to their PC, write simple scripts in c++ language, and reprogram the MCU to cycle through a sequence of functions.  Among the most popular boards are the ones in the photograph.  The boards include the simplest arduino, then ESP8266, a device with a WiFi transciever included, and ESP8266, a device with a bit more computing power and the same type of WiFi module.  These devices are the starting point for a low-cost DIY circuit project, and they mostly come with male "header pins" which are just plain conductor pins exposed in a row.  For programming, users usually use the Arduino IDE, find the free library that includes their board's functions, and compile a code inside this IDE to build a binary file that is then transmitted to the board.  This transmission happens by USB cable so each of these MCU boards will include a USB port.  The cost is so low now that we can build a device with these computing modules, plus buy the cables, and the sensors, and 3D print an enclosure for less than the cost of the engineering time to write the software.  This brings us to an incredible new era, if we take advantage of it.

![mcu bins](img/bin_mcu.jpg)


## Pigtail
Pigtails – These are connectors that ship as one manufactured part containing the connector and the cable.  They are not usually desired except for special cases involving waterproofing or a complex connector like the “airplane terminals” included below with metal housings. This bin is also a destination for recovered cable connectors from dismantled devices, to retain valuable cables instead of discarding them.  For your own lab, I recommend setting up a pigtail box because it keeps your other sorted parts more orderly while these bulkier pieces don't take space.  Sometimes this box captures an hour of technical effort from a past project, where valuable time went into soldering a neat cable but the device is no longer needed.  You can recover that soldering time if your project recycling process can retain some assets like a well-made pigtail connector assembly.
  
![pigtail cords bin](img/bin_pigtail.jpg)

## Sensors

**Sensors 1**


Sensors-1 is the most exciting bin.  Each sensor comes from a different field of engineering development but collectively they make up a complete pallete for a thermodynamics perspective. Measurement of energy is covered with a current meter.  Heat is measured by thermistors and thermocouples. Humidity is measured with an extremely refined and low cost chip, along with barometric pressure and ambient temperature.  As we move along from broader thermodynamic concepts to specific user-related measurements, we eventually find the same sensor system reused but calibrated in a specific system.  For example, we measure light intensity with one device in this bin but another device is also measuring light intensity while enclosed in a translucent capsule.  This device is called a “turbidity sensor” because it has the light measurement integrated in a form that sends water in between an emitter and receiver.  So, ultimately we are just measuring a change in light intensity but the wonderful world of consumer goods produced a highly popular and low cost variety of light sensor that is precalibrated for that specific need.  

One criteria for the sensor bin was to cover a full range of physical phenomena to be measured, and the other criteria is to outfit the lab with each device which is a global popular device.  Encoders are somewhat specialized in terms of physics but are a standard need for automotive applications so these are found in many published arduino-style tutorials.  With a handful of added devices from these tutorials, we get a wide scope of options for education and self-training in circuits altogether.

![sensors bin 1](img/bin_sensors1.jpg)

**Sensors_2**


The sensors-2 bin was allocated after about 3 years of expanding the parts collection.  The sensors were divided between two bins and the most favorable devices went into bin 1 while the older or less standard items went into bin 2.  This bin features a GPS which is a popular sensing topic but more costly and complex than most sensors.  The bin includes SD card-reading devices, which add a hard drive storage space to an MCU project but they have a tradeoff of effort and additional wiring to integrate.  It also includes a strain-gauge amplifier unit and separately, a multi-strain gauge load cell device which computes load from the strain measurement on a pre-calibrated aluminum bar. This module still requires finishing steps in the calibration of the system to be performed by the user, and the integration requires a healthy knowledge on mechanics of materials.  As a general guideline, if you are planning to use a given sensor from the bin number 2, know that it will take many more steps than the sensors from bin number 1. Those steps maybe finding a software library to fit the device specs, arranging mechanical sensors based on calculations, or in any case something that places it in a higher-effort tier.  In my role as an advisor to students, I recommend they avoid the bin2 sensors in favor of bin1 if they are constrained to only 1 semester for a project.  Also note: when a sensor requires extra effort as mentioned, it also has fewer online resources to perform a self-study.  The integrations of others’ projects carry more variables so the repeatable steps for a first-timer is reduced. The best tutorial you find maybe in another language or written for a setup that’s only a partial match for yours.

![sensors bin 2](img/bin_sensors2.jpg)
  
## Servos

Servos of this type include few form factors because these devices became standard through a few decades of popularity in remote-controlled cars and planes. Engineering teams like Futaba poured strong technology development into this field in such a way that expanded the embedded technology tenfold compared with a bare DC motor.  Servos are broadly defined as a motor with a feedback control loop, but this bin includes just one type of servo motor and a few variations thereof: high torque, high speed, continuous vs 180 vs 360 degrees. The cost is far lower than other servo designs and sophistication per dollar is amazing.  Expect to pay below $10 each, including metal geartrain, an analog sensor system, and sets of “servo horns” which couple to the output shaft for various lever arms or linkages. These devices operate at 5v or 6v and consume low current suitable for the ~24 gauge copper leads.  The engineering goes all the way to the failure modes, with the gear teeth on the servo horns having weaker plastic than the output gear, so the expendable portion is damaged in a crash condition while the main portion is safe.

You can learn all the fundamentals to operate a servo with a [fantastic tutorial from HowToMechatronics](https://howtomechatronics.com/how-it-works/how-servo-motors-work-how-to-control-servos-using-arduino/). Despite their origins in the hobby market where they are driven by dedicated single-purpose controllers, the servos respond to a standard pulse input at 50 hz: one pulse every 20 milliseconds, and the width of the pulse sets the angle, from about 0.5 to 2.5 milliseconds with 1.5 in the middle.  This is easily achievable with the popular low-cost MCUs and a custom-written program because the MCU pins match in their sizing and the output pins can easily fine-tune a pulse in this range.  So, one could say this is the most sophisticated complete control system having a mechanical actuator under $20, or the most powerful torque-generating item that could be mated to a MCU board without supplemental power.  For any larger actuation efforts, we move out of a small bin and into individual orders and selections of actuators.

**How strong are they?** The torque number means weight times distance: 10 kg-cm lifts 1 kg on a 10 cm arm, or 0.5 kg on a 20 cm arm.  Count the arm too, its weight acts at the middle.  The number is given at stall, where the servo stops and draws its highest current, so plan to use half of it or less.  Copies are common and many deliver less than the listing, so test one before ordering twelve: clamp it, screw on a stick, and hang a water bottle from it at 10 cm.

| Servo | Weight | Listing | Published tests | Current when blocked |
|---|---|---|---|---|
| SG90, plastic gears | 9 g | 1.8 kg-cm | 0.8 and 1.7 kg-cm at 5V | 0.4 to 0.6 A |
| MG90S, metal gears | 13 g | 1.8 kg-cm | 0.5, 1.2 and 1.7 kg-cm at 5V | 0.7 A |
| MG996R and MG995 | 55 g | 11 kg-cm | 8.3, 9.8 and 10.1 kg-cm at 6V (MG995) | 2 A |

The sources of these numbers, and more servos, are in [this table](https://abdumutalipabay0.github.io/itwalks/servos.html).

![servos bin](img/bin_servos.jpg)

## Solder

**See the soldering bin** here. From the wide range of soldering materials I encountered in the Electronics program at texas A&M, I selected recurring supplies that are necessary year after year.  I've omitted a whole category of parts relating to "surface mount components" for projects involving the placement and soldering of tiny surface-mount (SMD) chips onto electronics boards.  My efforts are truncated at projects below the size of through-hole components because the scope of soldering expands vastly once you pass that threshold.  That also expands the necessary expertise and engineering to decide on the fabrication methods and components.  Sticking with items above 1.25mm in size, the collection of solder supplies remains very manageable and most are shown here.  A number of supplies are kept directly at the soldering station and this is the bin I access to resupply or grab a special unit of a solder-related item.   Please note we do not lose any functional project opportunities by avoiding SMD soldering.  Instead, we can easily shop for turnkey boards that have been produced to operate each relevant device from a wifi chip to sensor units.  All those boards exist on the market, often with extra features we can gain for no additional cost - actually a lower total cost than building our own boards with tiny components.

![solder bin](img/bin_solder.jpg)

## Switches
A bin for current-carrying switches, ranging from micro limit switches to the large enclosed roller-lever switches.  Sourced over seven-plus years, this simplified range of switch options was found to be sufficient for nearly all circuit needs.  Momentary buttons are included, as well as AC and DC variations.  Observe that this category excludes small signal-level switches such as tiny breadboard modules.  These are power switches only.

The standard swithes integrated in OpenLab projects have these in common, or nearly: Has male spade tab for female spade terminal.  Handles 10 Amps of AC or DC current.  Fits a common panel with 20mm cicle hole, or rectangles 13x20 or 22x30 mm. Has equivalent form factor by a strong professional brand, and distributed in high volumes with many competitors.  DC switches must tolerate 12v or preferrably up to 24v.  Enclosed switches have water resistance, seals, NO + NC contacts, and are integration-ready.  View the [amazon list for switches here](https://amzn.to/459dFM4).

**Standard Switches (AC)**
* [Rocker switch, round](https://amzn.to/4f7Tios), toggle, green with light
* [Rocker switch, round](https://amzn.to/4aVZLR1), toggle, red with light
* [Rocker switch, rectangle](https://amzn.to/456jTwa), toggle, green with light
* [Lever switch](https://amzn.to/4w2bWEc), roller lever, momentary and no light

**Standard Switches (DC)**
* [rocker switch, LG rectangle](https://amzn.to/4bsdmQ6) for DC 24v 20A, green lit switch, 
* [rocker switch, SM rectangle](https://amzn.to/4wNOBWR) for DC 24v 20A, green lit switch
* [rocker switch, round](https://amzn.to/4f1ULwA) for DC 12v 20A, with small LED

**Enclosed Switches**
* [limit switch ME8104](https://amzn.to/4ppvsYF) with roller 
* [limit switch ME8108](https://amzn.to/4picVgL) with roller lever
* [limit switch ME9101](https://amzn.to/3QYXxJX) with flexible spring

![switches bin](img/bin_switch.jpg)


## Terminals-10A

The title of this bin should be "Terminals for 10 amps and greater" which tends to suit a different range of projects than the smaller terminal types in other bins.  Anderson terminals include housings as well as crimped pieces, which have 3 sizes for gauges and have specs of 15, 30, 45A.  Most of the common appliance terminals shown here (such as blue or pink spade terminals) are rated for 10A or less.  This is a good practice, keeping the amperage below 10 amps for your designs because it makes it easy to choose a common terminal and to implement wire sizes that cooperate nicely with these.  18 Gauge is the standard wire gauge for SCUTTLE Robotics power items and 16 gauge is sometimes used in the Lab for our large battery-driven projects ie actuators tied into the 18v lithium power tool batteries.

---

_Quick Links for Terminals & Connectors_
Some selected products shown in the above bins that I purchased directly and would order again
| Item | Name                   | Link                              | price | keywords                                                 |
| ---- | ---------------------- | --------------------------------- | ----- | -------------------------------------------------------- |
| 1    | Wago 221 series        | [amazon](https://amzn.to/4wJYKVl) | 20.95 | 28pc kit, genuine Wago, compact lever wire connectors    |
| 2    | Spade term 22-16 awg   | [amazon](https://amzn.to/4tTFWjU) | 6.99  | 100 pcs, Airic brand, UL Listed Spade Terminals 16-gauge |
| 3    | Spade term 14 awg      | [amazon](https://amzn.to/4e1Rmwb) | 6.99  | 100pcs, Airic Brand, UL-Listed Spade Terminals 14-gauge  |
| 4    | Banana plug 4mm        | [amazon](https://amzn.to/49PR9L1) | 11.99 | lever-action banana plug adapters                        |
| 5    | Lever Wire Nut         | [amazon](https://amzn.to/4fAvpqa) | 12.99 | 25pcs lever wire nut, 4-port                             |
| 6    | Barrel Plugs, paired   | [amazon](https://amzn.to/3RBq7kg) | 7.99  | 10 pair, 5.5 x 2.1mm barrel plug                         |
| 8    | Lever wire nut, splice | [amazon](https://amzn.to/4urlE24) | 14.99 | 60pcs 2,3,5-conductor, splice connectors                 |

---

![terminals bin](img/bin_terminal.jpg)

## Details

Here's where I will write hilighted data about specific parts.  Each part in each box has a knowledgebase behind its decision.  I expect folks will NOT sit and read this section, but it's for posting knowledge that appears in the search bar for the site.

**Battery Tray** The battery holders secure an 18650 li-ion battery into your assembly and make electrical contact for delivery of power.
* Watch [My Video on Battery Holders](https://youtu.be/K2Umi2D659I) on youtube.
* I made the video to learn about the poor quality and good quality options. I call this a battery tray so the CAD model assemblies have differentiating verbiage.  (several items effectively hold a battery). My suggested model for a single 18650 cell is the [Keystone Electronics Model 491](https://www.mouser.com/ProductDetail/Keystone-Electronics/1043) listed on Mouser for about $3 each.  It has a totally different style than the cheap options on Amazon such as [These Daiertek Trays](https://www.amazon.com/DAIERTEK-18650-Battery-Holder-Total/dp/B0BG3YLCFD)  I also described [A low-cost keystone alternative](https://amzn.to/4ocv3IE) (with two cells) and [this choice](https://amzn.to/4foW75b) with one cell. that recently appeared in amazon but matches the Keystone design. In my video I'm pointing out key features to look for:
* Composition of fiberglass-reinforced plastic
* Gold-plated terminals for minimized resistance at contacts
* Simple contacts you can adjust for varying cell lengths
* Eliminated wires: only conductive terminals so the user can choose wire gauge
* 18AWG wire is recommended for safely passing 10A of peak current
* Rigid chassis with screw mounts strategically built-in for secure fastening

