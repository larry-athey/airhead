# Frequently Asked Questions

Q: I thought it was illegal to own a still in the USA.

A: Nope, not at all. Where do you think distilled water and "essential oils" come from? Because our government is a bunch of money thieving control freaks, they say that you can't distill spirits at home, even though you can make wine or beer at home as strong as you want. You can even freeze homemade hard cider and skim the concentrated ethanol off the top. But they have a problem with home distillers making their beer or wine stronger the easy way. Solution? Simply don't invite them over to watch you and don't distribute it.

---

Q: Can you distill on the grain with this system?

A: No, there's a huge difference between suspended solids and a bucket of mash. To distill on the grain, you need a boiler with a motorized paddle or agitator. Suspended solids would refer to small particles or botanicals that you would use for making Gin.

---

Q: Why does a person have to stop a run before they can change settings?

A: Numerous reasons, but the main reason is because every Value+/Value- button press writes new values to the flash storage and that flash is only read at the time that the start button is pressed. If I were to read from and write to the flash storage every second it would affect the timing and cause lags in screen updates. If the Airhead ran in parallel with a web server and your web browser handled the screen updates like it does with the Boilermaker, things would work differently here.

---

Q: Why does a thermometer in the boiler show a higher temperature than I see on the screen?

A: An immersion thermometer is reading the liquid temperature and the Airhead thermometer is reading the vessel temperature. This is why they used a 150F snap switch to open up when the water in the boiler hits 212F. Press the home button _(the gold circle to the left of the screen)_ to enter configuration mode. You can adjust the temperature sensor correction factor -15C to +15C to dial in your sensor readings. Be sure that your temperature sensor is installed with thermal compound for the best results. For more details, see the page [Configuration.md](https://github.com/larry-athey/airhead/blob/main/Instructions/Calibration.md)

_**NOTE:** The +/- 15C (or +/- 27F) correction factor range is effective for a theoretical altitude up to 13,500 feet above sea level. If you are needing to apply an unreasonably high correction factor, then you have a thermal conductivity problem with the temperature sensor. Make sure that you are using thermal compound when installing the temperature sensor or mount it under the double-nut on the center bolt that holds the bottom cover on. You will likely need to use a negative correction factor after this._

---

Q: Why does it seem like you have something against PID controllers?

A: I don't, but they just have no place in distillation, especially in a pot still. Precision targeted temperature control is really only useful in brewing and an Air Still is entirely too small for that. I realize that George Duncan championed PID controllers, but they only work in distillation if you're running a hard boil because they'll go lazy at ethanol boiling temperature and then you'll lose all thermal velocity. Nobody bought an Air Still for a 1 gallon 80C/176F pot still distillation run to take 4 to 8 hours to complete.

_**NOTE:** A test using an 80C/176F to 86C/186F progressive run redistilling a gallon of 80 proof vodka takes 2 hours with the Airhead's default PI controller. Switching to the hidden μBoilermaker (micro Boilermaker) mode which uses PID, the run takes 4 hours to accomplish the same amount of 140 proof output._

---

Q: Is there some kind of "rule of thumb" that you follow for the Mode 3 temperatures?

A: Sort of, but it's just based on basic physics. The higher your starting ABV, the lower your starting temperature needs to be since ethanol has a lower boiling point. If you're starting with a low ABV, then you need a higher temperature to force the ethanol out **before** you start getting water vapor. In cases of distilling anything 12% ABV or less, you can actually just set the starting and ending temperatures to 86C/186F and let it run for 2 hours. If you're making gin, then you'd start around 80C/176F and end at 86C/186F.

---

Q: I always run a mode 2 at 100C to distill water for cutting, is there an easy way to clean up the leftover minerals?

A: Absolutely, add 2 teaspoons of citric acid powder to your water before you distill it. The minerals will remain in the solution rather than caking to the sides and bottom of your boiler. The citric acid won't come through with the water vapor, so you won't end up with sour distilled water. Just rinse out the boiler with clean water and you're done.

---

Q: Why does it appear that you do everything in celcius and fahrenheit is an after-thought?

A: Because that's just the way the world works. The temperature sensor used in the Airhead outputs its readings in celcius and bloating the code with bidirectional temperature translations just to satisfy one country on the planet doesn't make sense. Unlike a normal computer, an ESP32 doesn't have an endless pool of storage space and RAM. But, that's the beauty of open source, create your own fork of the code and bloat it if you want to. 45+ years of programming has taught me that wasteful coding equals crappy performance.

---

Q: Why am I getting such low-proof distillate?

A: You're likely running your temperature entirely too hot. Start with a target temperature of 80C/176F and feel the air blowing out the top of the still when ethanol starts flowing. You'll notice that the air is mostly cool. Then try a target temperature of 88C/190F and feel the air, it will feel much warmer. This is because you're getting water vapor into the condenser which carries much more heat and you will water down your distillate. Avoid going over 86C/186F unless you intentionally want to water it down.

---

Q: I dumped a 6-pack of PBR in my still and didn't get more than a few drops out of it. Why?

A: Well, that's about the best thing you can do with that beer. Your problem is two-fold, you first need to use totally flat beer and you should always fill up the boiler to its full line. The first part of your problem is that the ethanol vapor is trapped under the beer foam. The second part is that the small volume of liquid causes your temperature sensor to reach operating temp faster because there isn't enough liquid to rob heat from the boiler vessel _(thermodynamics is an interesting physics study)_.

---

Q: How do you deal with methanol with these? I'm not in a hurry to go blind.

A: The first step is to quit paying attention to old wive's tales and prohibition era propaganda. You couldn't possibly create enough methanol with one of these little stills to blind you, or even one 10 times its size. Buy a gallon of apple juice and drink it moderately fast, like within an hour. Then an hour after that, ask yourself why you have a headache. It's because there is naturally occuring methanol in apple juice, you just gave yourself a hangover without drinking any booze at all. Be careful what you worry about in life.

---

Q: What is the benefit to using a progressive temperature in mode 3?

A: If you were to run at a set target temperature of 80C/176F, it could take you 6 hours or more to get all of the ethanol out. Your output slows down as the ethanol is removed and you may only see one drop per minute after a couple hours, even though there's still a decent amount of ethanol remaining inside. Starting at 80C/176F and ending at 86C/186F over 2 hours will achieve the same result in far less time. 

---

Q: What are the popping noises that I keep hearing coming out of the still?

A: That's vapor condensing back into a liquid and blocking the air path, it's just bubbles popping. Nothing to be alarmed about, there is nothing broken. It's just because the condenser used here is mostly horizontal rather than vertical like larger stills.

---

Q: What is the highest proof that you can get out of one of these stills?

A: The highest I've ever gotten was 140 and that was from a Gin redistillation run at a constant 80C/176F over 6 hours, but I've heard of others redistilling a gallon of 80 proof vodka and get 162 proof out of it on a progressive run. Distilling normal stuff like wine to make Brandy, usually ends up being between 120 and 130 on a 2 hour progressive run.

---

Q: Can you use one of these to tame down something that was aged on too much char?

A: Absolutely! Just be sure to do a vinegar run afterwards because it will leave char on the inside of the condenser. Knock your existing hooch down to 80 proof first and then redistill it at 80C/176F to 86C/186F so water vapor doesn't carry the char flavor through. Knock the secondary distillation down to anywhere from 110 to 120 proof and age it again with less char. Any higher proof and you will end up drawing undesirable flavors out of the wood.

---
