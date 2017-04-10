**WinDbg** – многоцелевой отладчик для операционной системы Microsoft Windows, распространяемый компанией Microsoft. Он входит в состав «Debugging Tools for Windows».
***

Чтобы начать отладку QEMU используя WinDbg необходимо:
* Запустить QEMU с опцией:   
`-windbg pipe:<name>`        
QEMU запустится и приостановится в ожидании подключения WinDbg
* Запустить WinDbg с параметрами:        
`-b -k com:pipe,baud=115200,port=\\.\pipe\<name>,resets=0`
* Ожидать подключения отладчика к ядру.   
