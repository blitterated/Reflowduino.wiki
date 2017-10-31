## Header Options
The Reflowduino comes with complimentary standard female headers (the ones you see on the Arduino) but you have the choice to solder wires directly to the pins without using any headers at all or use different headers. The different options are described in this section.

### Male Headers
These are the most common types of headers and they allow you to easily connect [dupont wires](https://www.google.com/search?q=dupont+wires&source=lnms&tbm=isch&sa=X&ved=0ahUKEwid3pv9z4LXAhXC7SYKHeScA-sQ_AUICygC&biw=1920&bih=949) your board to breadboards, other boards, etc. If you go with this option, please note that most shields won't attach if you put male headers on your Reflowduino, because shield headers typically have pins that snap into the target board (Reflowduino in this case).

[[https://github.com/botletics/Reflowdiuno/blob/master/Media/Male%20Header.jpg]]

### Standard Female Headers
These are the standard female headers that you see on Arduino boards and many other boards that accommodate the male headers described above. These are useful if you want to quickly connect dupont wires to the Reflowduino or for allowing shields to be placed on top of the Reflowduino. You can buy [this female header kit](https://www.botletics.com/products/female-header-kit) that is recommended for the Reflowduino.

[[https://github.com/botletics/Reflowdiuno/blob/master/Media/Female%20Header.jpg]]

### Stackable Female Headers
Stackable female headers are the same as the standard female headers above except with much longer pins. This enables them to stick out below the board so that another board with standard female headers can attach to the Reflowduino from below.

[[https://github.com/botletics/Reflowdiuno/blob/master/Media/Stacking%20Female%20Header.jpg]]

## Soldering
If you're a complete newbie to soldering I would suggest going through [Adafruit's Guide to Excellent Soldering](https://learn.adafruit.com/adafruit-guide-excellent-soldering?view=all).

Some people like to use tape or sticky tack to temporarily hold the headers in place, but personally I like to use this method, and it works for male and female headers of all sorts:
- Insert the header into a set of holes on the board and rest the header in the holes. By no means does it have to be exactly where it should be in the end and it will inevitably be at an angle

[[https://github.com/botletics/Reflowdiuno/blob/master/Media/Header%20Instructions%201.jpg]]

- Put just enough solder on one pin of the header so that it doesn't move or fall out on its own
- Hold the board in your hand and gently squeeze the body of the header against the board
- While gently pressing on the header, use your other hand to melt the solder on the pin. The header should now move to where it's supposed to be!
- After ensuring the alignment is correct, fully solder a second pin (doesn't really matter which one)
- Revisit the first pin and add more solder to it if needed
- Note: if you try to add solder to the first pin before doing the second pin, the header will fall out! Don't be that guy to make that mistake!