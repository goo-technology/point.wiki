## 1. Crea una dirección Point para recibir los pagos.

* Crea una cuenta en la Web wallet de [Points R Cool](https://pointsr.cool/index.php?registro=1)
* Copia la dirección COOL (código que aparece en la pantalla principal después de haber ingresado) e ingresarla al momento de registro en el Pool

## 2. Crea una cuenta en el Pool.
* Regístrate [aquí](http://pool.pointsr.cool/index.php?page=register), o ingresa si ya tienes una cuenta.
* Crea un [trabajador](http://pool.pointsr.cool/index.php?page=account&action=workers), este será utilizado por el software minero.

## 3. Descarga un minero.
* Intel/ATI/AMD CGMiner (3.7.2) Windows: [Descargar](https://mega.co.nz/#!iQhlGIxa!mzKOfLY6TpOfvPvWE6JFlWdRgHEoshzm99f1hd3ZdRw)
* Intel/ATI/AMD CGMiner (3.7.2) Linux: [Descargar](http://ck.kolivas.org/apps/cgminer/3.7/cgminer-3.7.0.tar.bz2)
* NVIDIA Cudaminer: [Descargar](https://bitcointalk.org/index.php?topic=167229.0)
* Intel/ATI/AMD BFGMiner Linux/Windows: [Descargar](http://bfgminer.org/)
* Fabulous Panda Miner Mac OS X: [Descargar](http://fabulouspanda.co.uk/macminer/)
* Minerd CPU Miner Mac/Linux/Windows: [Descargar](https://bitcointalk.org/index.php?topic=55038.msg654850#msg654850).

## 4. Configura tu minero
Si utilizas Linux, escribe lo siguiente en la consola:
*CGMiner

`./cgminer --scrypt -o stratum+tcp://pool.pointsr.cool:3333 -u Weblogin.WorkerName -p WorkerPassword
`

*BFGMiner

`./bfgminer --scrypt -o stratum+tcp://pool.pointsr.cool:3333 -u Weblogin.WorkerName -p WorkerPassword
`

Si vas a minar con sistema operativo Windows, entonces necesitas crear un archivo .bat para iniciar tu minero.

Simplemente abre el blok de notas despues copia y pega lo siguiente:

*CGMiner

`cgminer --scrypt -o stratum+tcp://pool.pointsr.cool:3333 -u Weblogin.WorkerName -p WorkerPassword
`

*BFGMiner

`bfgminer --scrypt -o stratum+tcp://pool.pointsr.cool:3333 -u Weblogin.WorkerName -p WorkerPassword
`

*MinerD

`minerd -a scrypt -t 6 -s 4 -o stratum+tcp://pool.pointsr.cool:3333 -u Weblogin.WorkerName -p WorkerPassword
`

*Cudaminer For NVIDIA Cards


`cudaminer -o stratum+tcp://pool.pointsr.cool:3333 -u Weblogin.WorkerName -p WorkerPassword
`

Debes cambiar "-u Weblogin.Worker -p Worker password" para que refleje tu cuenta Ej. "-u pedro.trabajador1 -p x", después has clic en "Archivo -> Guardar como" y guarda el archivo como "minero.bat" en la misma carpeta que contiene los archivos de aplicación de tu minero. Ahora estas listo para minar, has doble clic en el archivo "minero.bat" para iniciar el minero. Si lo deseas, puedes crear trabajadores adicionales con los nombres de usuario y contraseñas que desees [aquí](http://pool.pointsr.cool/index.php?page=account&action=workers).


