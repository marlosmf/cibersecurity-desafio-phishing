# Phishing para captura de senhas do GMail

Bootcamp Santander - DIO. Cybersecurity

É possível que sejam encontradas dificuldades para clonar algumas páginas. Neste caso, o projeto engloba a criação de um pishing do GMail.

### Ferramentas utilizadas

- VM rodando Kali Linux
- setoolkit
- VM rodando Windows 10

### Configurando o Phishing no Kali Linux

- Alterar o adaptador de rede da VM Kali Linux para o modo "Bridge"
- Logar com permissões de root: ``` sudo su ```
- Obter o endereço da máquina e guardá-lo: ``` ifconfig ```
- Executar a ferramenta setoolkit: ``` setoolkit ```
- Concordar com os termos de serviço: ``` y ```
- Selecionar o tipo de ataque: ``` Social-Engineering Attacks ```
- Escolher o vetor de ataque: ``` Web Site Attack Vectors ```
- Selecionar o método de ataque: ```Credential Harvester Attack Method ```
- Escolher o método de ataque: ``` Site Cloner ```
- Digitar o endereço completo: http://www.gmail.com

### Resutados

- Página inicial do GMail idêntica a original.

- Log de capturas



