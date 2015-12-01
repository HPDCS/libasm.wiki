# Istruzioni da poter generare

Questo è l'elenco minimo di istruzioni che x86-gen deve poter gestire per avere una prima integrazione con hijacker e poter testare l'approccio.

L'idea è di avere una tabella che guida la generazione dei byte, usando funzioni d'appoggio (ed eventualmente tabelle di sottolivello).


**Opcode** | **Dimensione** |**Argomento/i** | **Note** 
-----------|----------------|----------------|---------
add        | quadword       | IMM, REG       | per lo stack
mov        | byte           | IMM, ADDR      | -
mov        | byte           | IMM, REG       | -
mov        | word           | IMM, ADDR      | -
mov        | word           | IMM, REG       | -
mov        | longword       | IMM, ADDR      | -
mov        | longword       | IMM, REG       | -
mov        | quadword       | REG, ADDR      | -
movabs     | quadword       | IMM, REG       | -
movs       | byte           | -              | -
movs       | word           | -              | -
movs       | longword       | -              | -
movs       | quadword       | -              | -
popf       | quadword       | -              | -
pushf      | quadword       | -              | -
sub        | quadword       | IMM, REG       | per lo stack