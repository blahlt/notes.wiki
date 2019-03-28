Raspberry Pi 2, .NET Core MVC
---------
1. Sukeliam i kortele Raspbian Jessie Lite (2017-04-10-raspbian-jessie-lite.img)
0. Prijungiam ethernet kabeli (turi sviesti lemputes prie jungties kai uzsikrauna)
0. Per `#sudo raspi-config` ijungiam SSH ir `#reboot`
> jei nesijungia prie ssh (paciam raspberry galima isbandyti su `#ssh ip_adresas`) tai gali buti kad blogi ssh raktai. reikia pasalinti ir sugeneruoti `#sudo rm /etc/ssh/ssh_host_* && dpkg-reconfigure openssh-server` (https://www.raspberrypi.org/forums/viewtopic.php?f=27&t=15814)  

Ant PC su Windows ir .NET Core kompiliuojam ir keliam į RPi2
---
1. `dotnet new mvc`
0. Į **.csproj** įrašom **<RuntimeIdentifiers>linux-arm</RuntimeIdentifiers>**
0. **.csproj** nustatom **<MvcRazorCompileOnPublish>false</MvcRazorCompileOnPublish>**, kad nekopiliuotu view'ų, nes gausim klaidos pranešimą dėl **hostpolicy.dll** (bug'as kurį žada išspresti)
0. `dotnet restore`
0. **.UseUrls("http://*:5000")** įrašom į **Program.cs** 
0. `dotnet publish -r linux-arm`
0. Ant RPi2 paleidžiam `pi@raspberrypi:~ $ docker run -it -p 80:5000 19e3c7363d67 /bin/bash`
0. Kopijuojam **publish** folderį į docker (jei su'tar'inom ir įkėlėm į internetą, tai pasiimam su curl `root@abb89919149b:~# curl https://a.uguu.se/DmkWA13puFSa_helloworldmvc.tar --output helloworldmvc.tar`)
0. Išpakuojam (`tar -xf helloworldmvc.tar`)
0. `root@abb89919149b:~# cd publish/`
0. `root@abb89919149b:~/publish# /usr/share/dotnet/dotnet helloworldweb.dll`
0. Spaudziam **Ctrl+p, q**, kad išeitume iš docker'io ir nenu'kill'intume konteinerio
0. Naršyklėje atidarinejam **http://192.168.0.104** (pirmą kartą ilgokai krauna) arba galim prisijungti prie konteinerio nauju bash'u `#docker exec -it <containerid> /bin/bash` ir tada padaryti `#curl -I localhost:5000`