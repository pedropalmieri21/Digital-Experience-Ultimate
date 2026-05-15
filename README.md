<h1 align="center">
  Relatório do projeto de Digital Experience Ultimate
</h1>
<br>
<br>
<br>



<h2 align="center">Tema:
<h2 align="center">Reprodutor de músicas
<br>
<br>
<br>
<br>





<img align="center" width="277" height="182" alt="Logo FEI" src="https://github.com/user-attachments/assets/fee03479-f63a-45fb-90e5-fb56dd89b292" />


<br>
<br>




<h2 align="center">Pedro Palmieri Louro<br>
<br>
<br>

<h2 align="center">RA:52.225.012-5<br>
<br>
<br>
<h1 align="center">
  Introdução
</h1>
<h3>Neste projeto, eu desenvolvi um reprodutor de músicas utilizando o Arduino UNO, com o objetivo de simular um pequeno player de áudio capaz de tocar melodias armazenadas na memória do microcontrolador. A ideia principal foi criar um sistema interativo em que o usuário pudesse navegar entre diferentes músicas, selecionar uma faixa e controlar a reprodução utilizando botões. Para isso, utilizei um display LCD 16x2 para exibir o menu e o nome das músicas selecionadas.<br><br>
O problema que eu precisava resolver era criar um sistema funcional que reproduzisse músicas de forma organizada, permitindo também controle de play, pause e stop, além de indicar o estado do sistema por meio de LEDs.
Os principais objetivos do projeto foram: Criar um menu de seleção de músicas em um LCD 16x2, permitir navegação entre músicas com botões, reproduzir melodias armazenadas na memória do Arduino, implementar controle de reprodução (play, pause e stop), utilizar LEDs para indicar o estado do sistema e desenvolver um projeto funcional utilizando Arduino UNO.<br><br>

<h1 align="center">
  Metodologia
</h1>
<h2>Materiais utilizados<br>
<h3>Os materiais que eu utilizei no projeto foram:<br>
1 Arduino UNO<br>
1 Display LCD 16x2<br>
2 LEDs <br>
4 botões push-button <br>
1 buzzer<br>
3 Resistores<br>
2 Protoboards<br>

<h2>Métodos de desenvolvimento<br>
<h3>Eu comecei o projeto montando o circuito no Tinkercad, conectando todos os componentes ao Arduino UNO. Primeiro, fiz a ligação do LCD para garantir que o menu pudesse ser exibido corretamente.
Depois disso, fui implementando os botões de navegação e testando cada um separadamente para garantir que estavam funcionando corretamente. Em seguida, adicionei o buzzer para a reprodução das músicas.<br><br>

<img width="595" height="342" alt="Foto 1" src="https://github.com/user-attachments/assets/b515979a-702f-4e78-8db9-44751b02ed93" />

<h1 align="center">
  Experimentos
</h1>
<h3>Durante o desenvolvimento, eu realizei vários testes para garantir que o projeto estava funcionando corretamente.


<h2>Teste do menu<br><br>
Primeiro, eu testei o funcionamento do LCD junto com os botões UP e DOWN, para verificar se a navegação entre as músicas estava funcionando.<br><br>

<img width="439" height="196" alt="foto 2" src="https://github.com/user-attachments/assets/ae198827-dbb4-49bd-bf2f-7c7ec2b93805" />

<img width="440" height="196" alt="foto 3" src="https://github.com/user-attachments/assets/fc4ea8a4-fef5-441d-8ed8-ef9804091ed6" />

<h2>Teste de reprodução<br>
<h3>Depois, eu testei a reprodução das músicas utilizando o buzzer, verificando se as melodias estavam sendo executadas corretamente.<br><br>

<img width="287" height="156" alt="Foto 4" src="https://github.com/user-attachments/assets/2d215c02-d08a-4564-98f1-b76d9d2c6677" />

<img width="444" height="201" alt="foto 5" src="https://github.com/user-attachments/assets/63659ff0-c0b3-4f35-b46f-6b9b010f3ad1" />


<h2>Teste de stop<br>
<h3>Também testei o botão de stop, que deveria interromper a música e voltar para o menu principal.<br><br>

<img width="439" height="196" alt="foto 6" src="https://github.com/user-attachments/assets/34069ea9-dde5-44e6-97e9-b7ae75fbe3d9" />


<h2>Observações durante os testes<br>
<h3>Durante os testes, eu encontrei alguns problemas principalmente relacionados ao LCD e à leitura dos botões. No caso do LCD, o problema estava na ligação dos pinos de alimentação e contraste, o que fez com que a tela não exibisse corretamente os caracteres no início.<br>



<h1 align="center">
  Tecnologias Utilizadas
</h1>
<h3>As tecnologias que eu utilizei no projeto foram:<br>
Linguagem C++ <br>
Arduino UNO<br>
Tinkercad<br>
Biblioteca LiquidCrystal para controle do LCD<br>
Função tone() para geração de som no buzzer<br>

<h1 align="center">
  Conclusão
</h1>
<h3>Com este projeto, eu consegui desenvolver um reprodutor de músicas funcional utilizando Arduino, atendendo a todos os requisitos propostos.
Durante o desenvolvimento, eu consegui entender melhor como funcionam entradas e saídas digitais, controle de tempo e organização de sistemas embarcados.
A principal dificuldade que eu encontrei foi fazer com que a reprodução da música não bloqueasse o funcionamento dos botões. No começo, o sistema ficava travado durante a execução da música, mas isso foi resolvido quando eu reorganizei o código utilizando uma estrutura baseada em estados.<br><br>
Outra dificuldade importante foi a ligação do LCD, principalmente na parte de alimentação e contraste, que inicialmente impediu a exibição correta dos textos. Após corrigir as conexões, o sistema passou a funcionar normalmente.<br><br>
No geral, o projeto foi muito útil para colocar em prática conceitos de programação e eletrônica, além de me ajudar a entender melhor como funciona um sistema embarcado simples.


