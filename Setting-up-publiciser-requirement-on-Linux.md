Install DotNet Core 6.0.

Open your terminal and enter the following commands:

`sudo add-apt-repository ppa:dotnet/backports`

Press Enter

`sudo apt update`

`sudo apt install dotnet-sdk-6.0`

`sudo apt install dotnet-runtime-6.0`

`sudo apt install aspnetcore-runtime-6.0`

You can check with:

`dotnet --list-runtimes`

`dotnet --list-sdks`

After validating they are installed

If you're using a flatpack version of Rider. MAKE SURE it has access to your steam folder. 

Example:

`flatpak override --user com.jetbrains.Rider --filesystem=/home/luke/.var/app/com.valvesoftware.Steam`