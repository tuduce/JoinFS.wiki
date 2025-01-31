Since JoinFS version 3.2.24, the list of MSFS2020 Marketplace add-ons are not pre-baked into the code any longer, but configured from an external file. This file is downloaded from the source repository every time JoinFS starts.

To add a new add-on to the list, please follow the instructions below to collect the necessary data:

1. Launch MSFS-2020

2. Enable Dev mode:
![Enable Dev Mode](https://docs.flightsimulator.com/html/assets/images/Introduction/enable_dev_mode.png)

3. Start a Free Flight

4. Open The Aircraft Selector:

<img width="382" alt="open_acsel" src="https://github.com/user-attachments/assets/6236b904-bb2e-47e8-b445-cc59487b6f3a" />

5. Filter for your Add-On (example here is the FN-333 riviera):
<img width="335" alt="Aircraft Selector" src="https://github.com/user-attachments/assets/8d760d13-82c3-4369-bdd3-83c8cff36119" />

6. Take a screenshot (just as above). Make Sure the text is clearly readable and unambiguous.

7. Send Us The data:

a. Either just the screenshot of the aircraft Selector, and we can take care of the rest. 

OR

b. Fill in a table with the following data:

`Add-On Name` [+] `Title from aircraft Selector` [+] `Add-On Publisher` [+] `Aircraft Type` [+] `Livery / Variation` [+] `0` [+] `TypeRole`

Notes on each column:
1. `Add-On Name` must be the same for all entries in the same Add-On
2. `Title` from Aircraft Selector must be EXACT. Otherwise the Add-On will not load
3. `Add-On publisher` You can find it the in the aircraft selector as well, in Blue characters.
4. `Aircraft type`, e.g. A340, C-160 Transall, etc.
5. `Livery / Variation` e.g. Lufthansa, Skis, or "default" if none applies.
6. just `0`.
7. `TypeRole`. One of the following:
`SingleProp`
`TwinProp`
`Airliner`
`Rotorcraft`
`Glider`
`Fighter`
`Bomber`
`FourProp`

Note that only `Title` and `TypeRole` require to be exact matches to the Aircraft Selector window and the TypeRole list above. The rest can be done for best cosmetics.

`[+]` is what we use as separator. If you send us a CSV or excel file we can also work with it.

The FN-333 riviera in the example image above will for instance result in this text:

`MND FN-333 Riviera[+]Nardi FN-333 Riviera I-SIAU[+]Nardi[+]FN-333 Riviera[+]Red, Black and Grey[+]0[+]SingleProp`

`MND FN-333 Riviera[+]Nardi FN-333 Riviera N914NS[+]Nardi[+]FN-333 Riviera[+]Red and Yellow[+]0[+]SingleProp` 

`MND FN-333 Riviera[+]Nardi FN-333 Riviera N918NS[+]Nardi[+]FN-333 Riviera[+]Blue and Yellow[+]0[+]SingleProp` 

`MND FN-333 Riviera[+]Nardi FN-333 Riviera N95DR[+]Nardi[+]FN-333 Riviera[+]Purple and Orange[+]0[+]SingleProp` 

`MND FN-333 Riviera[+]Nardi FN-333 Riviera OO-HAR[+]Nardi[+]FN-333 Riviera[+]Blue, Black and Grey[+]0[+]SingleProp`







