# Phishing para captura de senhas do Facebook

### Ferramentas utilizadas

- VM rodando Kali Linux
- setoolkit
- VM rodando Windows 11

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
- Abrir a URL em um navegador da VM Windows: http://www.facebook.com

### Resutados

- Página inicial do Facebook idêntica a original.

- Log de capturas



