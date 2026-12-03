GOS - GuluOS

GOS é um sistema operacional(versão atual) 32 bits, sendo feito em assembly e C, contendo sua propria lingaugem .gos e .gsc , sendo uma para softwares e jogos(.gos) e outra pra configrtacoes do sistema e apps

• versão nova sempre em 1 ou 2 semanas(as vezes até menos)

sei la oque colocar a mais kk

• comandos pra executar(apenas versoes 16bits qemu):

0.4.x:
qemu-system-i386 -drive format=raw,file=guluos.img,if=flopp

antes da 0.4:
qemu-system-i386 -fda guluos.img

ATENÇÂO:
esses comandos antes da 0.4 são assim pois nessas versoes nao tinha armazenamento totalemente funcional, apenas na RAM em tempo real, então quando você executa esses comandos em versoes mais modernas como
as depois da 0.4.x ou sendo a 0.4, ele nao salvara direto no .img que foi baixado

entao nao espere as versoes antigas salvar algo, apenas as novas salvam

• comandos pra exeutar(apenas 32bits, mas acho que da 16 bits tambem, qemu):
ATENCAO, esse comando nas versoes 32 bits recentes executa apenas o instalador, entao verifique o realese certinho
qemu-system-i386 -drive format=raw,file=guluos-mp.img,if=floppy

• fotos:
<img width="727" height="461" alt="image" src="https://github.com/user-attachments/assets/883ab397-4429-4f72-b8c7-38969fe6b172" />
<img width="725" height="461" alt="image" src="https://github.com/user-attachments/assets/beb5a479-868b-4863-8264-6dbc08402afe" />
<img width="646" height="458" alt="image" src="https://github.com/user-attachments/assets/6196b039-f463-4a74-91e5-f4cd9563c2ed" />

e tambem, tem tipo um nome pra cada versao do guluos,do 16, 32, 64 bits:
16 bits = guluos MR(modo real)
32 bits = guluos MP(modo protegido)
64 bits = guluos ML(modo longo)

• Aviso!
a partir que começar a ficar dahora mesmo o guluos, vou colocar o codigo fonte pra voces ai da uma olhada
canal youtube: @guluos

------------------------------------------------------------------------ ENGLISH ------------------------------------------------------------------------
GOS - GuluOS

GOS is a 32-bit operating system (current version) written in Assembly and C. It has its own languages, .gos and .gsc—one for software and games (.gos) and the other for system and app configs (.gsc).

New version every 1 or 2 weeks (sometimes even sooner)

idk what else to put here lol

Commands to run (16-bit versions only, QEMU):

0.4.x:

Bash
qemu-system-i386 -drive format=raw,file=guluos.img,if=floppy
Before 0.4:

Bash
qemu-system-i386 -fda guluos.img
HEADS UP:
The commands before 0.4 are like that because those versions didn't have fully working storage, just real-time RAM. So when you run these commands on newer versions (like 0.4.x and up), it won't save straight to the .img file you downloaded.

So don't expect old versions to save anything, only the newer ones do.

Commands to run (32-bit only, though I think 16-bit works too, QEMU):
HEADS UP, on recent 32-bit versions this command only runs the installer, so make sure to check the release properly:

Bash
qemu-system-i386 -drive format=raw,file=guluos-mp.img,if=floppy
Screenshots:

Also, there's kinda a name for each version of GuluOS (16, 32, and 64-bit):

16-bit = GuluOS RM (Real Mode) in portuguese: MR

32-bit = GuluOS PM (Protected Mode) in portuguese: MP

64-bit = GuluOS LM (Long Mode) in portuguese: ML

Heads up!
Once GuluOS starts getting really dope, I'll drop the source code for you guys to check out.
YouTube channel: @guluos

Fotos \ Photos
<img width="727" height="461" alt="image" src="https://github.com/user-attachments/assets/883ab397-4429-4f72-b8c7-38969fe6b172" />
<img width="725" height="461" alt="image" src="https://github.com/user-attachments/assets/beb5a479-868b-4863-8264-6dbc08402afe" />
<img width="646" height="458" alt="image" src="https://github.com/user-attachments/assets/6196b039-f463-4a74-91e5-f4cd9563c2ed" />
