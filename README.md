<img width="863" height="406" alt="Screenshot 2026-06-28 190255" src="https://github.com/user-attachments/assets/706cc772-c664-4edd-af2a-d6377d757249" />


# The Hacker Card

### By Dhairya Khanna


### About



So this is a project i made ik it is a very basic project but mainly the reason i decided to make this was to get some relaxing PCB design away from some of my other more complex PCB designs.

**Also a PCB NFC card is just pretty cool**

So i made this as you can see very VERY plane themed since well i love planes.... there is a crosair, a concorde and just a normale ***"generic brand"*** fighter jet on the front and back silkscreen of the PCB

It actually does not require any power supply since it actually wirelessly get power from the reading device like a phone when it is brought near it.


### So well u might be asking - well dhairya how on earth do i make my own?

Well to make your own such NFC card

- The first thing u need to do is clone or download this repo and all the files in from there you can open the EasyEDA schematic and PCB from the .epro src file in the src folder by importing it into EasyEDA pro (i used pro )

- Next what you want to do is u need to open the PCB editor from in EasyEDA and then basically change the text (well if u want my name on your Card thats fine too)

- Then you need to change the QR code (well if u want to prank your friends by redirecting the QR code to rickroll then worry not cause the current qr code already does that (shhh....)

- Then if u dont like my plane theme (who doesnt like planes???) you can well delete the images and then go to file > import > import image  and then import images of your choice (btw make sure to import them on the front or back silkscreen not the defult copper layer)

- The boom your PCB is done now all u need to do is hop onto JLCPCB or PCB Way or any other PCB manufacturer and upload your gerbers (you can get all the fabrication files from easyEDA by going to file > export > gerbers/ pick and place file/ BOM)

-   Then all you need to do is select the colour you want the card to be select PCBA if you dont want to assemble it yourself and order the PCB and boom after waiting a bit you shall have in your hands your very own PCB NFC hacker card!!!!

-   Btw if you want the side Case too for it so that you dont cut your fingers by mistake and to make the card a little ergonomic you can 3d print the .step files that are there in the `production/CAD` folder and then put the PCB card on the bottom side brackets and glue on the top brackets!!!!






## BOM (its a pretty short BOM there are only like 2 components) ---> 

| No. | Quantity | Comment | Designator | Footprint | Value | Manufacturer Part | Manufacturer | Supplier Part | Supplier |
|:---:|:--------:|---------|------------|-----------|-------|-------------------|--------------|---------------|----------|
| 1 | 1 | 100nF | C1 | C0603 | 100nF | — | — | — | — |
| 2 | 1 | 13.56MHz | U1 | TSSOP-8_L3.0-W3.0-P0.65-LS4.9-BL | 13.56MHz | NT3H2111W0FTTJ | NXP | C2654884 | LCSC |




# Images (cause what is a project without these)

<img width="492" height="308" alt="Screenshot 2026-06-24 194101" src="https://github.com/user-attachments/assets/a137688b-9baf-4553-ba66-87f173147af0" />
<img width="586" height="348" alt="Screenshot 2026-06-24 193817" src="https://github.com/user-attachments/assets/97ec2d8c-7ebc-4703-ab65-3dbf09d3a4ee" />
<img width="482" height="296" alt="Screenshot 2026-06-24 193804" src="https://github.com/user-attachments/assets/cac69841-5587-490e-bc2a-cd1174ea42b5" />
<img width="461" height="305" alt="Screenshot 2026-06-24 193750" src="https://github.com/user-attachments/assets/24ed1802-72cd-4b66-baf6-4285cb2ba390" />
<img width="440" height="281" alt="Screenshot 2026-06-24 193637" src="https://github.com/user-attachments/assets/edd1fafa-bb93-4138-8f5b-02280728f665" />
<img width="471" height="298" alt="Screenshot 2026-06-24 193621" src="https://github.com/user-attachments/assets/35a77d17-6376-4789-97f8-40ef088466d6" />
<img width="932" height="271" alt="Screenshot 2026-06-24 191123" src="https://github.com/user-attachments/assets/7dc0c996-ddac-43eb-96a0-37e1881c0868" />
<img width="463" height="351" alt="Screenshot 2026-06-24 185452" src="https://github.com/user-attachments/assets/d82e353c-b77d-4a3c-b6cd-3c3aec0753f9" />
<img width="143" height="290" alt="Screenshot 2026-06-24 183442" src="https://github.com/user-attachments/assets/3e4f1c02-c51a-4754-8da4-a97cf86a0210" />
<img width="533" height="253" alt="Screenshot 2026-06-24 183051" src="https://github.com/user-attachments/assets/d392b9e0-40db-4cbb-8b97-1e789ba3b5b2" />
<img width="592" height="229" alt="Screenshot 2026-06-24 182422" src="https://github.com/user-attachments/assets/e9bc1655-9a4d-4d12-9bbe-cd08d462d787" />
<img width="302" height="96" alt="Screenshot 2026-06-24 182251" src="https://github.com/user-attachments/assets/d4a7e227-2e4c-47e7-9f22-f7e665cca4d1" />
<img width="502" height="319" alt="Screenshot 2026-06-23 223940" src="https://github.com/user-attachments/assets/34f9374c-3738-4671-901e-04a8a933fb91" />
<img width="370" height="218" alt="Screenshot 2026-06-23 223714" src="https://github.com/user-attachments/assets/dbeeb21a-f390-49e1-a4b3-68fafdaf0e5b" />
<img width="959" height="509" alt="Screenshot 2026-06-23 223555" src="https://github.com/user-attachments/assets/4a5cc5b8-a8f2-4c0f-838b-3f3072441aef" />
