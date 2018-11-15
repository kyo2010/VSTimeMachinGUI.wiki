# Install voice support for Ubuntu

## Install RHVoice
> sudo add-apt-repository ppa:linvinus/rhvoice  
> sudo apt-get update  
> sudo apt-get install speech-dispatcher-rhvoice rhvoice-russian  

For English:  
>sudo apt-get install rhvoice-english


More info : https://launchpad.net/~linvinus/+archive/ubuntu/rhvoice  

## Change a system "say" command.
Create file "say.sh" and copy text:  
> echo "$1" | spd-say -o rhvoice -l ru -e -t female1  

Save and close.  
Open a terminal:  
> sudo chmod +x ZZZ  
> sudo rm /usr/bin/say  
> sudo rm /usr/local/bin/say  
> sudo cp -i ZZZ /usr/bin/say  
> sudo ln ZZZ /usr/local/bin/say  


Where `ZZZ` it is a full file name "say.sh".  
For example : `\usr\local\say.sh`  

## Chek in console  
`Say "Hello"`  
Your system must say "Hello".  
  
# Create an icon to run "VS Time Machine"  
## Create file "VS Time Machine"  
## Copy to  
> #!/usr/bin/env xdg-open  
> [Desktop Entry]  
> Name=VS Time Mashine  
> Comment=VS Time Mashine  
> GenericName=  
> Keywords=VS Time Mashine; VS; Time; Mashine;  
> Exec=sh RUN  
> Terminal=false  
> Type=Application  
> Icon=PNG  
> Path=PATH  
> Categories=  
> NoDisplay=false  

Save and check.  
> Where:  
> RUN = the full file name "run.sh"  
> PNG = the full file name for vs-logo.png  
> PATH = the full path for "VS Time Mashine" folder  

## Copy program to Launcher  
> sudo cp –i XXX "/usr/share/applicatios/VS Time Mashine"  
Please find "VS Time Mashine" in the Launcher  

### Big Thank you Pavel Dekhtyar for this manual