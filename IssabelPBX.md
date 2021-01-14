Para realizar la demo vamos a tener que seguir estos 6 puntos.

1. Instalar cliente NFS.
2. Configurar fstab para montar automáticamente el volumen.
3. Modificamos y creamos contexto.
4. Creamos contexto para Music on Hold.
5. Creamos una extension SIP.
6. Llamada al IVR.


## Instalamos cliente NFS
```bash
yum -y install nfs-utils
mkdir -p /audio
```

## Editamos el fstab para montar automáticamente el volumen

```bash
vim /etc/fstab
172.16.0.56:/root/webinar_irv_con_esteroides_en_asterisk/audio  /audio   nfs      auto,noatime,nolock,bg,nfsvers=4,intr,tcp,actimeo=1800 0 0
```

## Recargamos configuración nfs
```bash
mount -a
```

## Modificamos y creamos contexto.

vim  /etc/asterisk/extensions_custom.conf

```bash
[from-internal-custom]
..
...

include => ivr-escuela-demo
 
[ivr-escuela-demo]
 exten => 2324,1,NoOp(Ejemplo Final)
 same => n,Answer(2)
 same => n,AGI(agi://172.16.0.56/agi.php)
 same => n,Hangup()
```

## Recargamos configuración Asterisk
```bash
asterisk -rx "dialplan reload"
```

## Creamos contexto para Music on Hold

vim  /etc/asterisk/musiconhold_custom.conf

```bash
[classes]
[irv-escuela-demo]
mode = files
directory => /audio/hold
```

## Creamos una extension SIP

![Issabel](https://raw.githubusercontent.com/iperfex-team/webinar_irv_con_esteroides_en_asterisk/main/Add_SIP_Extension.png)

## Llamada al IVR

Por último llamamos a la extension **2324** desde el **Zoiper** o cualquier otro Softphone o Hardphone

![Zoiper](https://raw.githubusercontent.com/iperfex-team/webinar_irv_con_esteroides_en_asterisk/main/zoiper.png)