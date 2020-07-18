Código baseado no Hello Drum oficial para ser usado no projeto M-TECH.

O M-TECH é um projeto de um módulo controlador de bateria eletrônica baseado no Arduino Mega e Nano, que possui 16 entradas analógicas 4 Digitiais com Choke.

O projeto Microdrum é baseado no Arduino UNO, que possui 6 entradas analógicas, e utiliza circuitos multiplexadores para aumentar para até 48 entradas analógicas.

O objetivo foi modificar o Microdum MEGA para uso plug in play diretamente na Interface de Audio Adicionado protocolo I2C, MySerial ports, Correção MenuString e nomenclaturas facilitando o uso.

O objetivo 2 foi criar o NANODRUM para uso plug in play diretamente na Interface de Audio Adicionado 

/ *****************MTECH DRUMS TRIGGER INTERFACE I.O /// NANOTECH 2.0 STANDALONE  ****************
//BASED FROM HELLO DRUM 
/*
   by Ryo Kosaka

*/////////////////////////////////////////////// M-TECH PARAMETERS //////////////////////////////////////
//////////////////////////////////// M-Tech Drums www.mtechdrums.com.br  ////////////////////////////////
// "Mauricio Rosa review  Jun 22, 2020
// Ver 1.2   ( 1 )adding More pads to drum kit
//           ( 2 )adding choke and (MIDI TX ) 
//           ( 3 )adding Multiplexer source CD4051BE
//           ( 4 )adding RIDE Trizone Cymbal
//           ( 5 )adding LED HIT sensor
//           ( 6 )adding I2C protocol 
//////////////////////////////////////////   INITIAL VALUE   ////////////////////////////////////////////

![](http://www.mtechdrums.com.br/wp-content/uploads/2020/02/WhatsApp-Video-2020-02-12-at-4.37.17-PM.mp4)