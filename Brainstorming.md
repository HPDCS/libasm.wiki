Usiamo questa wiki per appuntare idee in ordine sparso

***

**Per ogni target:**
* [target]-gen.c : per generare bytestream
* [target]-dis.c : per interpretare bytestream
* [target]-\* : tutti i file di supporto

***

**Strutture Essenziali**

```C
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
```

**Strutture dipendenti dall'architettura**

```C
    #define X86_MOD	0x0001
    #define X86_RM	0x0002
    #define X86_SIB	0x0004
    #define X86_BASE	0x0008
    #define X86_INDEX	0x0010
    #define X86_DISPL	0x0020
    #define X86_IMM	0x0040
    #define X86_RIP	0x0080

    typedef struct _insn_info_specific_x86 {
    	unsigned long long flags;	// Per contenere cose tipo has_sib, has_rm, has_index, ...
    	unsigned char bytecode[16];
    	unsigned char bytecode_size;
    	unsigned char opcode[3];
    	unsigned char opcode_size;	// [DC] Dimensione dell'opcode per l'istruzione
    	unsigned char mod;
    	unsigned char sib;
    	unsigned char rm;
    	unsigned char disp_offset;	// La posizione dello spiazzamento dall'inizio dell'istruzione
    	unsigned char disp_size;	// Dimensione in byte del displacement
    	unsigned char imm_offset;	// La posizione dell'immediato dall'inizio dell'istruzione
    	unsigned char imm_size;		// Dimensione in byte dell'immediato
    	unsigned long span;		// Quanto in memoria verrà riscritto/letto, o 0x00
    }
```

***

**API essenziali**

```C
    #define FAMILY_X86 0x0001
    #define FAMILY_ARM 0x0002
    ...
    #define X86_CODE_16 0x0001
    #define X86_CODE_32 0x0002
    #define X86_CODE_64 0x0004

    int disassemble(const unsigned char *buff, insn_info *insn, insn_info_specific *insn_specific, int family, int flags);
    int assemble(const unsigned char *instruction, insn_info *insn, insn_info_specific *insn_specific, int family, int flags);
```