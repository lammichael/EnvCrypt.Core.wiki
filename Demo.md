EnvCrypt Demo using RSA
===

All binaries for this demo can be found in the [NuGet package](https://www.nuget.org/packages/EnvCrypt.Core/).

Generate your 2 RSA keys.

    EnvCrypt.exe generatekey -a Rsa -d C:\envcryptdemo\prod -n prodkey
    EnvCrypt.exe generatekey -a Rsa -d C:\envcryptdemo\dev -n devkey

The prod directory represents the prod environment, and likewise for dev.  The public keys can be made available to your developers so add them to the directory `C:\envcryptdemo\InGit`, which represents your code repository.

Add encrypted and plaintext entries to a global DAT file. To add encrypted entries you can use either the private or public key.

    EnvCrypt.exe AddEntry -a plaintext -d C:\envcryptdemo\InGit\global.dat -c prod -e username -s "read write user"
    EnvCrypt.exe AddEntry -a Rsa -k C:\envcryptdemo\InGit\prodkey.public.eckey -d C:\envcryptdemo\InGit\global.dat -c prod -e password -s "prod password"
    EnvCrypt.exe AddEntry -a plaintext -d C:\envcryptdemo\InGit\global.dat -c dev -e username -s "read write user"
    EnvCrypt.exe AddEntry -a Rsa -k C:\envcryptdemo\InGit\devkey.public.eckey -d C:\envcryptdemo\InGit\global.dat -c dev -e password -s "dev password"

Using the demo program (tools\demo\InteractiveDecrypt), you can see that you can decrypt production credentials only using the production private key and dev credentials only using the dev private key.

    EnvCrypt.InteractiveDecrypt.exe C:\envcryptdemo\InGit\global.dat C:\envcryptdemo\dev\devkey.private.eckey
    EnvCrypt.InteractiveDecrypt.exe C:\envcryptdemo\InGit\global.dat C:\envcryptdemo\prod\prodkey.private.eckey

The program uses EnvCrypt's `ToFileAuditLogger` to create log files on a decrypt request. This is generated at `C:\envcryptdemo\AuditLogs` (one level above the directory containing the .dat file).