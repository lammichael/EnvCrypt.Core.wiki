EnvCrypt Demo using RSA
===
Generate your 2 RSA keys.

    EnvCrypt.exe generatekey -a Rsa -d C:\envcryptdemo\prod -n prodkey
    EnvCrypt.exe generatekey -a Rsa -d C:\envcryptdemo\dev -n devkey

Move the public keys to `C:\envcryptdemo\InGit` (these can be made available to your developers).

Add encrypted and plaintext entries to a global DAT file. To add encrypted entries you can use either the private or public key.

    EnvCrypt.exe AddEntry -a plaintext -d C:\envcryptdemo\InGit\global.dat -c prod -e username -s "read write user"
    EnvCrypt.exe AddEntry -a Rsa -k C:\envcryptdemo\InGit\prodkey.public.eckey -d C:\envcryptdemo\InGit\global.dat -c prod -e password -s "prod password"
    EnvCrypt.exe AddEntry -a plaintext -d C:\envcryptdemo\InGit\global.dat -c dev -e username -s "read write user"
    EnvCrypt.exe AddEntry -a Rsa -k C:\envcryptdemo\InGit\devkey.public.eckey -d C:\envcryptdemo\InGit\global.dat -c dev -e password -s "dev password"

Using the demo program, you can see that you can decrypt production credentials only using the production private key and dev credentials only using the dev private key.

    EnvCrypt.InteractiveDecrypt.exe C:\envcryptdemo\InGit\global.dat C:\envcryptdemo\dev\devkey.private.eckey
    EnvCrypt.InteractiveDecrypt.exe C:\envcryptdemo\InGit\global.dat C:\envcryptdemo\prod\prodkey.private.eckey

Navigate to `C:\envcryptdemo\AuditLogs` and look at the logs EnvCrypt can produce.