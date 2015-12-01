# Istruzioni da poter generare

Questo è l'elenco minimo di istruzioni che x86-gen deve poter gestire per avere una prima integrazione con hijacker e poter testare l'approccio.

L'idea è di avere una tabella che guida la generazione dei byte, usando funzioni d'appoggio (ed eventualmente tabelle di sottolivello).


**Opcode** | **Argomento/i** | **Note** 
-----------|-----------------|---------
mov        | REG, ADDR       | -