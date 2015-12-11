Usiamo questa wiki per appuntare idee in ordine sparso

***

Per ogni target:
* [target]-gen.c : per generare bytestream
* [target]-dis.c : per interpretare bytestream
* [target]-\* : tutti i file di supporto

***

**Strutture Essenziali**

    typedef struct _insn_info {
    	unsigned char		mnemonic[16];
    	unsigned char		instruction[32];
       	unsigned long long	flags;
    	unsigned int		length;
    } insn_info;


    typedef union _insn_info_specific {
    	_insn_info_specific_x86	x86;
    	_insn_info_specific_arm	arm;
    } insn_info_specific;

**Strutture dipendenti dall'architettura**

    typedef struct _insn_info_specific_x86 {
    	unsigned long long flags;	// Per contenere cose tipo has_sib, has_rm, has_index, ...
    	unsigned char bytecode[16];
    	unsigned char bytecode_size;
    	unsigned char opcode[3];
    	unsigned int opcode_size;	// [DC] Dimensione dell'opcode per l'istruzione
    	unsigned char mod;
    	unsigned char sib;
    	unsigned char rm;
    	unsigned long span;		// Quanto in memoria verrà riscritto/letto, o 0x00
    	unsigned char disp_offset;	// La posizione dello spiazzamento dall'inizio dell'istruzione
    	unsigned char disp_size;	// Dimensione in byte del displacement
    	unsigned char imm_offset;	// La posizione dell'immediato dall'inizio dell'istruzione
    	unsigned char imm_size;		// Dimensione in byte dell'immediato
    }

***

**API essenziali**

    #define FAMILY_X86 0x0001
    #define FAMILY_ARM 0x0001
    ...

    int disassemble(const unsigned char *buff, insn_info *insn, insn_info_specific *insn_specific, int family, int flags);
    int assemble(const unsigned char *instruction, insn_info *insn, insn_info_specific *insn_specific, int family, int flags);