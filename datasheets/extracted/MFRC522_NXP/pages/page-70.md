## **10.  MFRC522 command set** 

### **10.1 General description** 

The MFRC522 operation is determined by a state machine capable of performing a set of commands. A command is executed by writing a command code (see <u>Table 149) to the</u> CommandReg register. 

Arguments and/or data necessary to process a command are exchanged via the FIFO buffer. 

### **10.2 General behavior** 

- Each command that needs a data bit stream (or data byte stream) as an input immediately processes any data in the FIFO buffer. An exception to this rule is the Transceive command. Using this command, transmission is started with the BitFramingReg register’s StartSend bit. 

- Each command that needs a certain number of arguments, starts processing only when it has received the correct number of arguments from the FIFO buffer. 

- The FIFO buffer is not automatically cleared when commands start. This makes it possible to write command arguments and/or the data bytes to the FIFO buffer and then start the command. 

- Each command can be interrupted by the host writing a new command code to the CommandReg register, for example, the Idle command. 

### **10.3 MFRC522 command overview** 

**Table 149. Command overview**

## Structured tables

- [MFRC522 command overview Table 149. Command overview](../tables/page-70-mfrc522-command-overview-table-149-command-overview.yaml)
