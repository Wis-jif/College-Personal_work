# Monitorització servidors Linux (AA2)

## 1. Instal·lació i estat de Cockpit:
He instal·lat el gestor web Cockpit amb `sudo apt install cockpit`. Després, he habilitat el socket amb `sudo systemctl enable --now cockpit.socket`. A la captura es pot veure com el servei `cockpit.service` està `inactive (dead)` perquè s'activa a demanda, però el `cockpit.socket` està `active (listening)` al port 9090, cosa que confirma que el gestor web està funcionant correctament.

![img0](./imatges/img0.png)
![img1](./imatges/img1.png)
![img2](./imatges/img2.png)

## 2. Anàlisi d'espai de disc:
Amb `df -h` he comprovat l'espai utilitzat i disponible als sistemes de fitxers muntats. He instal·lat `ncdu` amb `sudo apt install ncdu` per analitzar l'ús del disc de manera interactiva, tal com es veu a la captura.

![img3](./imatges/img3.png)

## 3. Diagnòstic de rendiment d'I/O:
He executat `iostat -xz 1` per monitoritzar les operacions de lectura/escriptura del disc en temps real. A la captura s'observen les columnes `r/s`, `w/s`, `%util` i `await`, que indiquen el nombre d'operacions per segon i el temps d'espera.

![img4](./imatges/img4.png)

## 4. Logs del sistema (SSH):
Amb `journalctl -u ssh` he consultat els registres exclusius del servei SSH. A la captura es veu com el dimoni `sshd` està escoltant al port 22 i com s'ha iniciat el servei correctament.

![img5](./imatges/img5.png)

## 5. Automatització de tasques amb Cron:
He configurat una tasca programada amb `sudo crontab -e` perquè el sistema executi `apt update && apt upgrade -y` cada dia a les 20:00. A la captura del `sudo crontab -l` es comprova que la línia `0 20 * * * apt update && apt upgrade -y` s'ha desat correctament.

![img6](./imatges/img6.png)
![img7](./imatges/img7.png)
![img8](./imatges/img8.png)

## 6. Instal·lació de ncdu:
Captura del procés d'instal·lació del paquet `ncdu` amb `sudo apt install ncdu`.

![img9](./imatges/img9.png)
![img10](./imatges/img10.png)

## 7. Informació del maquinari:
Amb `lscpu` he obtingut informació detallada de la CPU (arquitectura, nuclis, etc.) i amb `lshw -short` he llistat els dispositius de maquinari del sistema.

![img11](./imatges/img11.png)
![img12](./imatges/img12.png)

## 8. Estat de la memòria:
Amb `free -h` he comprovat la memòria RAM total, usada i lliure en format llegible. Amb `vmstat` he analitzat l'estat de la memòria virtual, els processos i l'activitat de la CPU.

![img13](./imatges/img13.png)

## 9. Monitoratge en temps real amb btop:
He instal·lat `btop` amb `sudo apt install btop` i l'he executat per veure l'ús de CPU, memòria, disc i xarxa en temps real. És una eina molt més visual i intuïtiva que `top`.

![img14](./imatges/img14.png)
![img15](./imatges/img15.png)

## 10. Gestió web amb Cockpit:
A la primera imatge es veu l'accés a Cockpit (avís de seguretat del certificat) i el tauler de control amb l'estat del sistema. A la segona, la secció de Logs filtrada per `priority:err`, que permet consultar els errors del sistema des de la interfície gràfica.

![img16](./imatges/img16.png)
![img17](./imatges/img17.png)
![img18](./imatges/img18.png)
