I just spent a good bunch of the free time I had on the weekend setting up Azahar to run Mario Maker 3DS with the ability to connect to pretendo so that 100 Mario Challenge works. This allows you to get the levels people release on the Pretendo servers.

This is a guide where I attempt to explain all that I had to do in order to make it work. I am sorry it is a bit of a bare-bones guide. I didn't expect the process to be so difficult and also so dependent on guides that were well-hidden. If you try it and you get stuck in some parts, try the Issues tab on this github repository. Maybe I or someone might help you and on the best case scenario, this will allow us to improve the guide.

This guide is intended for people who own the 3DS and have the game.

Also part of what I wanted to do was make sure the game can be launched from ES-DE. This is the reason I didn't try installing the game with a .cia (more details about this later)
## Requirements

- You need a 3DS and it should be modded.
- Some sort of Android device. Azahar runs on many platforms so some of the steps might be similar.
- You won't be able to play online with that 3DS while you play on your android device.
- A PC with filezilla or some FTP client on it.

## Prepare your 3DS

### Pretendo
If you haven't already Setup Pretendo on your 3DS: https://pretendo.network/docs/welcome

### Luma
You should get Luma updated to the latest version. https://github.com/LumaTeam/Luma3DS

### Godmode9

Install godmode9 if you haven't already or update it https://github.com/d0k3/GodMode9 

It says it's not recommended with Luma. Well, my modded 3DS already had Luma and Godmode9 installed and at least in my case this combination didn't cause problems. Worse still you'll need Luma for the Azahar setup, so give it a try.

### FTPD

You should get ftpd https://github.com/mtheall/ftpd , if you haven't already. You will be needing to get files out and into the 3DS and FTP is a lot more convenient than constantly opening up the device to extract the SD Card.

### Test run Mario Maker 3DS

Hey could you just make sure you can actually run Mario Maker 3DS on your 3DS and that 100 Mario Challenge works? Because if it isn't even working on your 3DS, you'll have little chance of it working on an emulator.

* Besides of Pretendo, Mario Maker 3DS also needs to be updated in order to run 100 Mario Challenge. Since the eshop is dead, you'll have to use hshop to install the update. Sorry, I can't give you details of how to get hshop.

## Azahar with System files

If you haven't already, install Azahar on your android device.

When setting up Azahar, have its folder somewhere easy to access. I recommend `/roms/n3ds` for the "applications" folder. Specially if you plan to use ES-DE.
### Arctic Setup tool

Since we are going to do some things with Azahar that are not your normal 3DS emulation things. It needs to have your 3DS system files. The good news is that copying them is very easy thanks to this tool called Arctic. Use https://github.com/azahar-emu/ArticSetupTool to download it and info on how to set it up.

You need to run Arctic on your 3DS. Make sure Luma is updated before running Arctic.

### Run Home Menu

Then you need to go to Azahar and go to settings \ system files \ Run arctic . Make them connect. First you need to install the 3DS system. If your 3DS is a New 3DS, you should then set up the New 3DS system too.

Using Azahar > Settings > System Tools . Run the Home menu. I think the first time it tries to do things like making you test the 3D screen. If it doesn't let you move forward you can use Azahar settings to enable 3D during this test.

If it asks you to setup internet, don't do it. It will not really find any ssids anyway.

### Setup a mii

You will need a mii for Mario Maker 3DS. This is why I made you do the system setup so early. The home menu has the tool to set up a mii. 

## Mario Maker 3DS on Alzahar, but just the offline stuff

Now that you got a mii, let's test if Mario Maker 3DS runs correctly on your android device. Because there are many more steps to do, so let's make sure it will be worth it.

### Dump the cxi

You have to boot into Godmode9 then press Home to enter the title manager. Browse the SD and look for Mario Maker 3DS. It should be around 380 MB, if you find a Mario Maker 3DS entry of less than 100 MB, that's the update, we don't want this one yet.

Use the title manager to dump the .cxi file from this game.

If you had Mario Maker 3DS on a cartridge you can do something similar but dumping the cartridge instead of the entry in the SD Card.

godmode9 should tell you where it saved the .cxi file. Copy the dumped cxi file to your computer using FTPD. Then You have to copy the file to your Android device's Azahar "applications folder" which I suggested to be `/roms/n3ds/`

### Test Mario Maker

In Azahar, the Mario Maker 3DS application should appear in the applications button. You might need to slide up to force a refresh. There doesn't seem to be a hotkey for that.

Play Mario Maker 3DS. If things are working correctly, it will take a while to "setup the SD card" . The first time you run Mario Maker, this takes a while. Then it will start the tutorial. If you are not interested to learn about Course Making, you should probably skip all of this. And just go to the play option. But don't go to the Course World (it won't work). Give Mario Challenge a try. Those are offline levels.

## Pretendo on Azahar

Now let's get Pretendo to work. First of all in Azahar systems settings you need to enable `Use Lle Applets` and `Enable required LLE modules`

Get to https://github.com/PretendoNetwork/nimbus , and download the latest cia zip.

The contents of the zip will have 3 folders. The `3ds` and `luma` folders should go to the Azahar sdmc folder in the android device. The `cia` folder will have your `.cia` file, you should place the `.cia` file in some other folder, like `Downloads`.

Open azahar settings, this time you need to install the numbus `.cia` file. If it installs correctly. You should be ready to open the Home menu in Azahar system file settings.

When you open the home video, nimbus will appear as a new icon. Get in there. Just like when doing it in the 3DS, nimbus will give you the option to switch to the Pretendo network. After doing it, it might get a blank screen for some time, then the home menu will reload.

You should open the friends list (It's a happy face at the top of the home menu). If everything worked correctly, you should be able to set up a friend id with the mii you've set up earlier. It will show that you are online.

## Mario Maker Update 1.5.0

Even if pretendo is working, your mario maker won't be able to run course world , 100 Mario challenge until you update the game on Azahar.

This is the part that got really tricky. I tried many combinations. But the one that worked best was to use the `.cxi` for the main game. But you need a `.cia` for the update.

Boot 3DS into godmode9 once again and browse the titles. This time you want the Mario Maker that is less than 100Mb. Dump the .cia file. Use (standard) instead of (legit).

Use FTPD to get that `.cia` into your computer. Then copy the `.cia` to your Android Device.

In Azahar, use the Install `.cia` option. 

Then you go to apps. Once again use the slide up gesture to force it to refresh. If things worked correctly, the version number `1.5.0` will appear in the Mario Maker icon. Open Mario maker and hopefully this time you can enter to 100 Mario Challenge.

## Some possible issues and how to fix them

### 1. Mario Maker 1.5.0 just boots into a blank screen and nothing happens.

This was happening to me when I mistakenly dumped a .cxi for the update instead of the whole game and was trying to run the update's .cxi.

### 2. Mario Maker Allows me to play 100 Mario Challenge, but most levels have "corrupted data"

This seems to be something about running Mario Maker without the correct method to get the update. In my case I was running the Mario Maker .cxi but there was also a .cxi for the update on the same folder. This would get fixed by deleting the .cxi of the update.

This corrupted data error can sometimes appear even when playting pretendo on 3DS. So if it is only happening like once in a while and the next level works, then it's probably fine.

### 3. Booting Mario Maker on Azahar gets into an infinite loop, saying it is launching it. Azahar gets stuck

This happened to me when I had both the `.cia` for the update and the `.cxi` for the update at the same time. I fixed this by deleting the update's .cxi

### 4. 100 Mario Challenge doesn't run because I need an update.

This can happen either because Pretendo is not working or the update wasn't really correct.

Make sure Pretendo works by checking out the Friend List in the home menu, it should give you a friend code and say you are online.

If the update for Mario Maker is properly setup, the 1.5.0 version should appear in the icon for the game's `.cxi`

### 5. I install the .cia but no matter what I do the .cxi doesn't get the 1.5.0 version

This happens if the .cxi and the .cia are not really compatible versions (US, EU, global?) for some reason these bad combinations can work just fine on your 3DS, but on Azahar it doesn't really work that well.

The only way to fix it I could find was to uninstall Mario Maker from my 3DS (made sure to take a backup with godmode9 first) and use the hShop version for both the game and the update. This ensures they will be compatible when dumped as a .cxi and update .cia.


