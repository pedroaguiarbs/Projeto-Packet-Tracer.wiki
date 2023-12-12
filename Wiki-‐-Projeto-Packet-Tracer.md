<img src="https://escolaeducacao.com.br/wp-content/uploads/2018/08/intituto-federal-maranhao-ifma-cursos.png" height="140">

#### Academico: [Pedro Henrique Aguiar Brito dos Santos](https://github.com/pedroaguiarbs)

#### Professor: [Paulo Henrique S. Barbosa](https://github.com/agenteph)

#### Disciplina: Redes de Computadores I

#### Curso: Bacharelado em Ciência da Computação - 6º Período
<br>

# <div align="center">Projeto Packet Tracer - Simulação de Rede</div>

<div align="justify">

## Introdução

Seja bem vindo(a) a documentação oficial do meu projeto Packet Tracer. Nessa documentação, todos os detalhes relacionados a parte 1 e parte 2 serão mostrados e descritos. Então, serão contemplados: o problema proposto, os requisitos de máquinas da rede, principais configurações de cada equipamento e prints mostrando cada uma dessas etapas. Vamos começar? 


## Parte 1

Na Empresa EHNOS, o proprietário quer que todos os computadores da empresa estejam conectados em rede com internet. Diante de problema, contratou você que é o responsável por tecnologia para organizar e montar toda a rede!

O proprietário disse em uma conversa com você que são 25 computadores. E ele pergunta a você o que é preciso para que ele possa montar toda a rede e também confirmou que quer todo o desenho (layout) de como vai ficar toda a estrutura e ele também quer uma rede rápida para transferir muitos arquivos. Tome nota:

* A rede deverá ter endereços LAN das três classes:
* Rede 1: 10 computadores com IP de classe A;
* Rede 2: 10 computadores com IP de classe B;
* Rede 3: 5 computadores com IP de classe C.
* Interligar a rede com 2 Hubs e 3 Switches.

### 1. Arquitetando a Rede

O primeiro passo, foi analisar os requisitos da questão e assim escolher os equipamentos a serem utilizados nessa atividade. Para melhor entendimento, vou deixar uma lista dos tipos de equipamentos que foram utilizados na parte 1 detalhando a nomenclatura referente a cada um. Segue a lista:

* 25 computadores: PC-PT
* 3 Switches: 2960-24TT
* 2 Hubs: Hub-PT
* 2 Roteadores: Router-PT
* 1 Servidor: Server-PT

Escolhidos os equipamentos, chegou a hora da montagem da rede. A imagem abaixo apresenta o resultado final da rede montada. Adiante irei explicar cada etapa de configuração que foi importante para o funcionamento completo da rede. 

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/0b181aa2-0818-43b0-8459-63ec77f63352" height="400">
</p>

Como o enunciado da atividade pediu, dividir os 25 computadores em 3 redes. Sendo 10 destinados a Rede A, 10 destinados a rede B e 5 destinados a Rede C. A questão pede o uso de equipamentos como o Hub e o Switch, porém, fica a critério de cada aluno escolher a melhor forma de organizar a disposição desses equipamentos. Montei 3 cenários que acredito serem possíveis de organização.

### 2. Configurações da Rede
Cada rede possui uma configuração própria necessária para que a conexão ocorra com sucesso. Vou descrever as configurações mais importantes para isso.

### 2.1 Rede A
Primeiro eu defini os endereços de IP e Gateway da Rede A, sendo eles os seguintes:
* Endereço de IP: 192.168.10.1/10 (Só detalhando que foram enumerados de 1 até 10, mas a faixa de IP permite mais conexões);
* Gateway: 192.168.10.254 .

Exemplo de configuração PC1

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/105c2a00-c344-4722-a606-ac2bd4e2538b" height="150">
</p>

Com esse valores definidos, conectei os computadores ao switch utilizando os cabos  cabos straight-through, conectando-se através das portas FastEthernet de cada equipamento. Os Switches funcionam como pontes de conexão para as máquinas, por isso apenas conectá-los via cabo de rede já é suficiente, sem a necessidade de nenhuma configuração adicional no equipamento. 

### 2.2 Rede B

* Endereço de IP: 192.168.20.1/10;
* Gateway: 192.168.20.254 .

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/8138f502-720d-4ec4-9955-a92daa7db5aa" height="150">
</p>

Na rede B, além da presença do Switch, houve o uso de um Hub. Por isso, dividi 5 máquinas para conexão direta em cada equipamento, mas usando um deles como fonte central de dados, que no caso foi o Switch. Dessa forma 5 computadores estavam conectados diretamente ao Switch, enquanto os demais conectam-se primeiro ao Hub, este por sua vez era conectado ao Switch (Todos conectados com cabos straight-through via Fast Ethernet).


### 2.3 Rede C
* Endereço de IP: 192.168.30.1/10;
* Gateway: 192.168.30.254.

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/7a83de42-1275-41b4-8a7f-4feb4b11bed7" height="150">
</p>

Na rede C, as 5 máquinas foram conectadas ao Hub que por sua vez conecta-se ao Switch. Todas as conexões feitas com cabos straight-through via portas FastEthernet.

### 2.4 Roteadores e Servidor
Chegamos a parte que começa a diversão. Para o Roteador, primeiramente cada uma das redes foi conectada a ao roteador. Mas é importante ressaltar que módulos de GigabitEthernet e Fibra Óptica foram adicionados ao roteadores do projeto em prol de maior velocidades de transmissão de dados, sendo as portas Gigabit às conectadas às redes A, B e C. os módulos de FIbra óptica conectam os roteadores e os servidores. Vamos às configurações.

### Roteador 1
Nas portas que conectam o roteador às redes, foram configurados os endereços de IP e Máscara de rede (não comentei a máscara de rede anteriormente pois o packet tracer tem preenchimento automático desse campo conforme a faixa de IP escolhida.)

Rede A
O IP da rede A é o Gateway das máquinas de A. Esses valores precisam ser compatíveis para que haja uma conectividade entre os equipamentos.

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/dab73052-bf11-4107-ac9d-961c1349116c" height="250">
</p>

Rede B

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/3279afd6-98e8-4b43-8229-25463a80e125" height="250">
</p>

Rede C

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/9903d475-8ab4-4ba2-ac96-7df839d32d23" height="250">
</p>

Para  que haja conectividade entre o roteador 1 e 2, as portas destinadas a se conectarem um ao outro precisam de um endereço de IP próprio e que estejam na mesma faixa de máscara de rede. Eu defini da seguinte forma:

Roteador 1: 192.168.0.1

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/6cfd9191-a63c-49e5-b131-0b3f96236ef3" height="250">
</p>

Roteador 2: 192.168.0.2

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/d31a2709-61aa-4bac-9720-ef0c018d8db6" height="250">
</p>

No roteador 2 também foi configurada a conexão entre o mesmo e o servidor da empresa, que ocorreu da seguinte forma:

Endereço de IP: 10.0.0.254 (Apontando para o Gateway do Servidor)

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/0b2ea2f8-4791-449d-8c83-c4bc1de0198b" height="250">
</p>

### Servidor
Mesmo que a atividade não tenha exigido o uso desse equipamento, o servidor foi colocado para simular o teste de um serviço web, onde quando colocado o endereço em alguma máquina qualquer da rede, ele vai conseguir abrir a página hospedada nele. O servidor é configurado semelhante a um computador normal, então precisamos definir seu endereço de IP e Gateway. Sendo eles os seguintes: 

* Endereço de IP: 10.0.0.2
* Gateway: 10.0.0.254

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/80a7c015-83c0-4689-913c-0d163803b197" height="150">
</p>

### 2.5 Definindo as Rotas
Para o funcionamento completo, precisamos configurar as rotas de conectividade dos roteadores. Essas rotas funcionam como o mapa que cada roteador precisa seguir pra conseguir se conectar com todas as máquinas da rede. sendo eles colocados da seguinte forma:

Roteador 1
Só uma rota foi configurada pois ele precisa apenas do caminho para se conectar ao servidor.

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/992c08be-f9cf-44f6-89e8-d3c71cc5a44a" height="80">
</p>

Roteador 2
3 rotas foram configuradas pois ele precisa saber os caminhos da rede A, B e C.

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/a38504b8-71ea-48ae-a157-7e9cab51cf7c" height="150">
</p>

### 3. Teste da Rede
Para esse teste vamos usar o PC1 da Rede A. Utilizando o comando Ping, vamos verificar a conectividade dele com computadores da mesma rede e das demais.

No teste 1, foi testado a conexão dele com o PC 8 da rede A. Conectividade Aprovada

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/5c096c53-e2c0-405f-b415-6915335311b4" height="250">
</p>

No teste 2, testamos a conexão com o PC 14 da Rede B. Conectividade Aprovada

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/5c096c53-e2c0-405f-b415-6915335311b4" height="250">
</p>

No Teste 3, conexão feita com o PC 22 da rede C. Conectividade Aprovada

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/4d3ed3e7-8fc4-4223-9e92-7fad32a54ddb" height="250">
</p>

No teste 4, teste a conectividade com o servidor. Conectividade aprovada

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/4d3ed3e7-8fc4-4223-9e92-7fad32a54ddb" height="250">
</p>

Demonstrando na prática a função didática do servidor, ao colocar o endereço de IP dele no Web browser, ele gera uma pequena página html que eu criei pra exemplificar.

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/9cbd394d-c391-417e-b912-378dbb7e9c1c" height="350">
</p>

Esses testes demonstra como todas as conectividades ocorrem com sucesso, mostrando que as configurações de rotas ocorram conforme o planejado


***


## Parte 2

Na Empresa EHNOS, o proprietário “É o cara” gostou muito do seu trabalho e toda a rede está funcionando perfeitamente! A empresa cresceu tanto que agora tem filiais! E novamente o proprietário quer contar com você para ampliar a rede!!!

A empresa agora conta com um novo prédio que agora é uma filial! E ele pediu para você que quer uma nova rede no segundo prédio com novamente 25 computadores.

Ele confia no seu trabalho, e quer comunicação total entre os dois prédios! Ou seja, você deve colocar todas as duas redes comunicando uma com a outra. Ele é ambicioso e quer os dois prédios com internet! Compartilhando arquivos! E dois ambientes para reuniões com roteadores sem fio. Tome nota:

* Mais 20 computadores, sendo 1 com serviço de endereços automáticos para esta nova rede, e mais 2 roteadores Wi-Fi.
* Dos 20 computadores, 15 são computadores e 5 são por Wi-Fi (notebooks).
* Dos 20 computadores, 15 com IP classe A e 5 com WiFi de IP classe B.

### 1. Arquitetando a Rede
* Lista de equipamentos:
* 15 Computadores: PC-PT
* 5 notebooks: Laptop-PT
* 2 Access Points: Access Point-PT
* 1 Multiplayer Switch: 3560-24PS
* 1 roteador: Router-PT
* 1 Servidor: Server-PT

Escolhidos os equipamentos, rede montada da seguinte forma:

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/c5929176-bc5f-49cc-9435-2c57db35a73f" height="500">
</p>

Muitos tópicos serão brevemente abordados a partir daqui devido a grandes semelhanças com aquilo que já foi abordado anteriormente. Vamos prosseguir

### 2. Configurações da Rede

### 2.1 Rede A
* Endereço de IP: 192.168.40.1/10;
* Gateway: 192.168.40.254 .

Exemplo de configuração do PC 1 da Rede A (Prédio 2)

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/4eb18be5-42f0-46fb-8936-72f07ae609b3" height="150">
</p>

### 2.2 Rede B
* Endereço de IP: 192.168.50.1/10;
* Gateway: 192.168.50.254 .

### 2.3 Rede C
* Endereço de IP: 192.168.60.1/10;
* Gateway: 192.168.60.254 .

### 2.3 Access Point
A etapa de configuração deste equipamento é bem simples, basta a conexão de um cabo de rede à sua porta FastEthernet e configurar a sua outra porta Wireless. Nessa parte, só é preciso algumas informações importantes, como SSID, que é o nome visível do equipamento para outros na rede e sua senha, definida como: user 12345 (fraquinha mas é só pra testar)

Exemplo de configuração do Access Point 1

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/c4e9e0b9-0bc5-43b4-8e5e-5d4b9110a115" height="250">
</p>

Depois dessa configuração, quando vamos na ferramenta de configuração wireless dos notebooks, basta procurar a rede, e colocar a senha que a conexão ocorre automaticamente. Segue o exemplo de como funciona esse interface abaixo

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/167c7256-09c9-4f43-b0ce-d96d60a61e07" height="400">
</p>

### 2.4 Roteador e Servidor
No roteador, o mesmo processo anterior. Definimos os IPs de conexão de cada porta com as suas redes, respectivamente. 

Rede A

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/fb363325-4801-4071-9072-b4e6d5cda312" height="400">
</p>

Rede B

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/38458f9f-567a-41c2-a5e9-7e5e71d08518" height="400">
</p>


Rede C

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/00ac8e90-7066-4946-9ed4-47f50f78a419" height="400">
</p>

Conexão Servidor

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/18901321-61f9-4391-b53b-1d89196bfc64" height="400">
</p>

Para conectarmos os 2 prédios, eu decidi conectar ambos os prédios com uma conexão Gigabit Ethernet via fibra óptica. A porta de conexão entre os prédios ficou da seguinte forma:

Roteador 3 (Prédio 2)

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/eed8bfad-5989-4a9b-b93b-04d86b1f190d" height="400">
</p>

Rotas do roteador 3

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/ad1df9d9-db31-4c0e-a119-851da4cfce2d" height="350">
</p>

Configuração do Roteador 2 (Prédio 1)

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/987b007e-d16f-40ab-89d0-e9a5b2fbc9c7" height="400">
</p>

Rotas configuradas no roteador 2

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/cbb2bd8d-78cc-4856-b99c-9ce7a90098d4" height="250">
</p>
<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/c4b8d17c-bdce-4185-953d-2c042b83c96b" height="34">
</p>

Rotas configuradas no Roteador 1

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/7b75ef14-456a-4047-8288-aee7f57b4687" height="250">
</p>

### 3. Testes da Rede
Usando o PC 1 do Prédio 2, vamos ao testes.
No teste 1, verficamos a conexão dele com o PC 12 do Prédio 2. Conectividade aprovada

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/a17e4b1c-1702-47ef-817d-cca24ac291a9" height="250">
</p>

No teste 2, verificamos a conexão com um notebook da rede B. Conectividade aprovada

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/5979b749-c809-4e37-b4ce-4c5e7d9e039b" height="250">
</p>

No teste 3, veriicamos a conexão com um notebook de rede C. conectividade aprovada

<p align="center">
<img src="https://github.com/pedroaguiarbs/Projeto-Packet-Tracer/assets/68868816/9006a374-dc6d-41fd-84cf-1e8e19d65bf4" height="250">
</p>

Para o teste final, vamos verificar a conectividade do PC 5 do prédio 1, com o PC 3 do prédio 2. Conectividade aprovada. Todos os prédios estão devidamente conectados.

## Conclusão
Por mais que esse trabalho pareça um simples teste de conexões bem simples, obtivemos na sua conclusão todas as necessidades do projeto. Eu aprendi muito com esse trabalho por prática de uma forma bem real aquilo que nós estudantes de cursos em Computação vamos nos deparar no futuro, o que acrescenta bastante ao nosso conhecimento e currículo. 


</div>