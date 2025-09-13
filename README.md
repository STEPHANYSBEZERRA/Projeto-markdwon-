

📍 O QUE É TASKLIST ?


O comando **tasklist** no windwons, serve para mostrar todos os programas que estão rodando no computador no momento em que se usa.🔍

_Funciona como abrir o gerenciador de tarefas, mas pelo **prompt** de comando (CMD)_


##
Ele mostra : 


Nome do processador ex. (chrome.exe,explorer.exe)

PID -um número que identifica o processo 

Quanto de memoria está sendo usada 

##
Aqui estão alguns comandos são possiveis 🖥 _


# ver todos os processos ✔✔✔
`tasklist`

#  filtrar por nome do programa 

`tasklist / fi "imagename eq chrome.exe" `

# Exibir processos de um usuário específico 
`tasklist / fi username eq NOME_DO_USUARIO`

# Exibir em formato de tabela 
`tasklist / fo table`

# Exibir em lista detalhada 
`tasklist /fo list`

# Exibir em formato CSV ou seja, bom para formatar 
`tasklist /fo csv`

👉 Em um resumo sintatico desta nobre pesquisa, o tasklist é como uma lupa 🔎 para ver o que está de fato rodando no 💻(pc) sem precisar usar um gerenciador de tarefas 

# DIAGOSTICO DE HARDWARE 
`systeminfo` ----------- _exibe formatações completas do sistema ( processador, memória, BIOS)_

`wmic cpu get name`-----------_exibe o modelo do processador_ 

`wmic memorychip get capacity,speed`---------_mostra a capacidade e velocidade dos pentes de RAM_

`wmic diskdrive get status`-------------_verifica a intgridade dos discos_ (smart)

`chkdsk c:`------------_verifica e corrige os erros do disco C:_

`chkdsk c:/f/r`------------_corrige setores defeituosos e tenta recuperar os dados_

`sfc / scannow`----------- _verifica e repara arquivos corrompidos do sistema_




