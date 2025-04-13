# Introdução

## Propósito

Este plano de testes define a abordagem para validar a qualidade do software desenvolvido em um ambiente ágil com fluxo contínuo de Kanban. Como a equipe não possui skills específicas de teste nem ferramentas automatizadas, o foco será em testes manuais e validações simples.

## Escopo

Este plano se aplica ao desenvolvimento de um website estático composto por quatro páginas:

1. Web Boas vindas;
2. Simulação de Ameaça;
3. Atendimento Legal;
4. FAQ.

## Metodologia de Desenvolvimento

O projeto segue a metodologia Scrum, com Sprints curtas para entrega incremental do website. Os testes serão realizados ao longo das Sprints, garantindo que cada incremento seja validado antes da próxima iteração.

# Estratégia de Testes

## Tipos de Testes

Como a equipe não possui ferramentas de automação ou testadores dedicados, os testes serão feitos manualmente com foco nos seguintes aspectos:

* **Testes de Navegação**: Verificação se todos os links e botões redirecionam corretamente.
* **Testes de Interface**: Conferência visual para garantir que o design e estilos CSS estão sendo aplicados corretamente.
* **Testes de Funcionalidade**: Validação manual do funcionamento do formulário de envio.
* **Testes de Compatibilidade**: Abertura do site em diferentes navegadores (Chrome, Firefox, Edge, Safari) para garantir compatibilidade.
* **Testes de Responsividade**: Conferência em dispositivos móveis e desktops.

## Ferramentas Utilizadas

Sem ferramentas especializadas, os testes serão realizados utilizando:

* **Navegadores**: Chrome, Firefox, Edge, Safari;
* **Modo Desenvolvedor (F12) do Navegador**: Para inspecionar elementos e depurar erros simples;
* **Caderno de Teste**: Criado em um documento compartilhado (Google Docs ou Notion) para registro dos testes.

## Abordagem Ágil para Testes

* Os testes serão realizados dentro de cada **Sprint**, com revisões ao final de cada ciclo.
* Durante o **Sprint Review**, a equipe validará as funcionalidades entregues com base nos critérios de aceitação.
* A equipe será responsável por testar suas próprias entregas e validar as entregas de colegas.
* Os consultores poderão revisar visualmente e testar a navegação como usuários finais.

# Critérios de Aceitação

* **Navegação**: Todos os links devem estar funcionais e redirecionar corretamente.
* **Design Responsivo**: O site deve se adaptar a diferentes tamanhos de tela.
* **Formulário**: O envio deve funcionar corretamente e exibir mensagens de erro quando necessário.
* **Compatibilidade**: O site deve abrir corretamente nos principais navegadores.
* **Erros Visíveis**: Nenhum erro de exibição ou falha evidente na interface.

# Papel e Responsabilidades

**Equipe do projeto**:
* Desenvolvem o código;
* Realizam teste cruzado testando manualmente as implementações de outra pessoa da equipe do projeto;
* Realizam revisão cruzada testando o código de outra pessoa da equipe do projeto;
* Participam das revisões coletivas no Sprint Review.

# Gestão de Defeitos

Os problemas encontrados serão registrados em uma **planilha de defeitos**.
**Prioridades**:
* **Alta**: Erros que impedem o funcionamento do site.
* **Média**: Problemas que afetam a experiência, mas não impedem o uso.
* **Baixa**: Ajustes estéticos e melhorias não críticas.
Correções serão feitas dentro das **Sprints** subsequentes, conforme a prioridade definida no **Backlog do Produto**.

# Conclusão

Este plano adapta os testes à realidade da equipe, garantindo qualidade mínima sem depender de ferramentas ou profissionais especializados. A validação contínua dentro das Sprints, a revisão cruzada entre os consultores e a colaboração entre os envolvidos serão essenciais para assegurar um site funcional e usável.

# Anexos

## Modelos de Acompanhamento

Os seguintes diagramas, figuras ou documentos são complementares ao conteúdo apresentados até então:

* **Caderno de Testes**: em documento a parte, crie um cabeçalho com o nome do sistema, entrega, data e responsável dos testes, e adicione uma tabela com os testes realizados, conforme exemplo abaixo:

Figura 1: Exemplo de Caderno de Teste

| **Sistema** | \[Nome do Sistema\] | **Entrega** | \[Descritivo da entrega\] |
| --- | --- | --- | --- |
| **Data** | \[Data do teste\] | **Responsável** | \[Nome do Responsável\] |

| Id  | Descrição do Teste | Resultado | Evidência |
| --- | --- | --- | --- |
| 1   | \[Descreva o cenário de teste\] | Escolher um item. | \[inclua capturas de telas como evidências do teste\] |
| 2   | \[Descreva o cenário de teste\] | Escolher um item. | \[inclua capturas de telas como evidências do teste\] |
| 3   | \[Descreva o cenário de teste\] | Escolher um item. | \[inclua capturas de telas como evidências do teste\] |
| 4   | \[Descreva o cenário de teste\] | Escolher um item. | \[inclua capturas de telas como evidências do teste\] |

* **Planilha de Defeitos**: em documento a parte, crie um cabeçalho com o nome do sistema, entrega, e adicione uma tabela com os defeitos identificados, conforme exemplo abaixo:

Figura 2: Exemplo de Planilha de Defeitos

| **Sistema** | **Entrega** |
| --- | --- |
| \[Nome do Sistema\] | \[Descritivo da entrega\] |

| Id  | Descrição do Defeito | Funcionalidade | Dono |
| --- | --- | --- | --- |
| 1   | \[Descreva os passos para reproduzir o defeito\] | \[funcionalidade/ página\] | \[Nome do responsável por identificar o defeito\] |
| 2   | \[Descreva os passos para reproduzir o defeito\] | \[funcionalidade/ página\] | \[Nome do responsável por identificar o defeito\] |
| 3   | \[Descreva os passos para reproduzir o defeito\] | \[funcionalidade/ página\] | \[Nome do responsável por identificar o defeito\] |
| 4   | \[Descreva os passos para reproduzir o defeito\] | \[funcionalidade/ página\] | \[Nome do responsável por identificar o defeito\] |

## Caderno de Testes

| **Sistema** | **Data** | **Entrega** | **Responsável** |
| --- | --- | --- | --- |
| ES Advisor | 12/04/2025 | MVP | Walter Ramos da Silva Junior |
| ES Advisor | 13/04/2025 | MVP | Júlia Rocha Cavaignac |

| Id  | Descrição do Teste | Resultado | Evidência |
| --- | --- | --- | --- |
| 1   | **Teste 1 – Início da Simulação**<br><br>**Preparar**: Verifique se o botão “Iniciar Simulação” está visível na tela inicial.<br><br>**Executar**: Clique no botão.<br><br>**Verificar**: A área do simulador deve aparecer na tela com os e-mails de exemplo. | Aprovado | ![image](https://github.com/user-attachments/assets/e0000dd8-fb67-4cb1-9f97-68b2187dffce)![image](https://github.com/user-attachments/assets/00a5b435-5646-40d0-b5e5-93ab7a1ac066) |
| 2   | **Teste 2 – Lista de E-mails Aparecendo**<br><br>**Preparar**: Com o simulador já aberto após o clique no botão de iniciar.<br><br>**Executar**: Observe a lista lateral com os três botões de e-mails.<br><br>**Verificar**: Devem aparecer os botões com os nomes dos e-mails simulados: "Atualização de senha", "Promoção imperdível" e "Compra desconhecida". | Aprovado | ![image](https://github.com/user-attachments/assets/f27a39bc-a0c0-49dd-94cc-5c0269f0de4e) |
| 3   | **Teste 3 – Visualização do Conteúdo do E-mail**<br><br>**Preparar:** A simulação já deve estar aberta.<br><br>**Executar:** Clique em um dos botões de e-mail (ex: “Atualização de senha”).<br><br>**Verificar:** O conteúdo do e-mail deve ser exibido no lado direito com as informações "De", "Para", "Assunto" e o corpo da mensagem. | Aprovado | ![image](https://github.com/user-attachments/assets/2562adba-cb5a-4d23-b9bb-d55e5b275755) |
| 4   | **Teste 4 – Exibição da Pergunta**<br><br>**Preparar**: Um e-mail já foi selecionado.<br><br>**Executar**: Observe abaixo do conteúdo do e-mail.<br><br>**Verificar**: Deve aparecer a pergunta “Você acha que este e-mail é legítimo ou um golpe?” com dois botões: “É legítimo” e “É um golpe”. | Aprovado | ![image](https://github.com/user-attachments/assets/c3a7d2b8-fc29-4c3d-b57b-836d3f54ff41) |
| 5   | **Teste 5 – Feedback após Resposta**<br><br>**Preparar**: Um e-mail está sendo visualizado e a pergunta foi exibida.<br><br>**Executar**: Clique em um dos botões de resposta (por exemplo: “É um golpe”).<br><br>**Verificar**: Um toast de feedback deve aparecer com a explicação se a resposta está correta ou incorreta. | Escolher um item. | ![image](https://github.com/user-attachments/assets/d4300034-f756-43ce-b647-fd72dce4f3eb) |
| 6   | **Teste 6 – Fechar o Feedback com Clique**<br><br>**Preparar**: O feedback está visível após responder.<br><br>**Executar**: Clique em qualquer lugar da tela fora do toast.<br><br>**Verificar**: O toast de feedback deve desaparecer. | Aprovado | ![image](https://github.com/user-attachments/assets/dc85c362-18cc-4a41-8ee6-dd9bec4df79a) |
| 7   | **Teste 7 – Reinício da Simulação após Feedback**<br><br>**Preparar**: O feedback foi fechado com clique fora.<br><br>**Executar**: Observe o conteúdo principal.<br><br>**Verificar**: O conteúdo do e-mail e a pergunta devem desaparecer, voltando ao estado inicial, apenas com os botões de e-mail visíveis. | Aprovado | ![image](https://github.com/user-attachments/assets/f9a58f96-df69-48db-bda2-dca299e3f848) |
| 8   | **Teste 8 – Encerrar Simulação**<br><br>**Preparar**: A simulação está em andamento.<br><br>**Executar**: Clique no botão “Encerrar Simulação”.<br><br>**Verificar**: A simulação desaparece e o botão “Iniciar Simulação” volta a aparecer como no início. | Aprovado | ![image](https://github.com/user-attachments/assets/dc3d0777-8e6e-4477-a39b-65786eba8e1f) |

| Id  | Descrição do Teste | Resultado | Evidência |
| --- | --- | --- | --- |


| 1   | **Teste 1 – Funcionamento geral - mobile e desktop**<br><br>**Preparar**: Verifique se o site responsivo abre no link "https://juliauni33.github.io/ES-Advisor/home.html" <br><br>**Executar**: Clique na página com o link <br><br>**Verificar**: No desktop deve abrir com menu horizontal superior interativo.No mobile deve abrir com menu hamburger  | Aprovado | ![image](https://github.com/user-attachments/assets/0a62cac8-95b7-4125-a9da-31b8749b66d1) ![9edd09c9-7871-4d5d-a38d-75d1358b346e](https://github.com/user-attachments/assets/0e526f2a-480a-49dc-8e34-cfee8b3752bd) |
| 2   | **Teste 2 – Lista de E-mails Aparecendo**<br><br>**Preparar**: Com o simulador já aberto após o clique no botão de iniciar.<br><br>**Executar**: Observe a lista lateral com os três botões de e-mails.<br><br>**Verificar**: Devem aparecer os botões com os nomes dos e-mails simulados: "Atualização de senha", "Promoção imperdível" e "Compra desconhecida". | Aprovado | ![image](https://github.com/user-attachments/assets/f27a39bc-a0c0-49dd-94cc-5c0269f0de4e) |
| 3   | **Teste 3 – Visualização do Conteúdo do E-mail**<br><br>**Preparar:** A simulação já deve estar aberta.<br><br>**Executar:** Clique em um dos botões de e-mail (ex: “Atualização de senha”).<br><br>**Verificar:** O conteúdo do e-mail deve ser exibido no lado direito com as informações "De", "Para", "Assunto" e o corpo da mensagem. | Aprovado | ![image](https://github.com/user-attachments/assets/2562adba-cb5a-4d23-b9bb-d55e5b275755) |
| 4   | **Teste 4 – Exibição da Pergunta**<br><br>**Preparar**: Um e-mail já foi selecionado.<br><br>**Executar**: Observe abaixo do conteúdo do e-mail.<br><br>**Verificar**: Deve aparecer a pergunta “Você acha que este e-mail é legítimo ou um golpe?” com dois botões: “É legítimo” e “É um golpe”. | Aprovado | ![image](https://github.com/user-attachments/assets/c3a7d2b8-fc29-4c3d-b57b-836d3f54ff41) |
| 5   | **Teste 5 – Feedback após Resposta**<br><br>**Preparar**: Um e-mail está sendo visualizado e a pergunta foi exibida.<br><br>**Executar**: Clique em um dos botões de resposta (por exemplo: “É um golpe”).<br><br>**Verificar**: Um toast de feedback deve aparecer com a explicação se a resposta está correta ou incorreta. | Escolher um item. | ![image](https://github.com/user-attachments/assets/d4300034-f756-43ce-b647-fd72dce4f3eb) |
| 6   | **Teste 6 – Fechar o Feedback com Clique**<br><br>**Preparar**: O feedback está visível após responder.<br><br>**Executar**: Clique em qualquer lugar da tela fora do toast.<br><br>**Verificar**: O toast de feedback deve desaparecer. | Aprovado | ![image](https://github.com/user-attachments/assets/dc85c362-18cc-4a41-8ee6-dd9bec4df79a) |
| 7   | **Teste 7 – Reinício da Simulação após Feedback**<br><br>**Preparar**: O feedback foi fechado com clique fora.<br><br>**Executar**: Observe o conteúdo principal.<br><br>**Verificar**: O conteúdo do e-mail e a pergunta devem desaparecer, voltando ao estado inicial, apenas com os botões de e-mail visíveis. | Aprovado | ![image](https://github.com/user-attachments/assets/f9a58f96-df69-48db-bda2-dca299e3f848) |
| 8   | **Teste 8 – Encerrar Simulação**<br><br>**Preparar**: A simulação está em andamento.<br><br>**Executar**: Clique no botão “Encerrar Simulação”.<br><br>**Verificar**: A simulação desaparece e o botão “Iniciar Simulação” volta a aparecer como no início. | Aprovado | ![image](https://github.com/user-attachments/assets/dc3d0777-8e6e-4477-a39b-65786eba8e1f) |



## Planilha de Defeitos

| **Sistema** | ES Advisor | **Entrega** | MVP |
| --- | --- | --- | --- |

<table><tbody><tr><th><p>Id</p></th><th><p>Título do Defeito</p></th><th><p>Passos para Reprodução</p></th><th><p>Informações do Sistema</p></th><th><p>Etapa</p></th><th><p>Dono</p></th></tr><tr><td><p>1</p></td><td><p>Funcionamento do Toggle Menu</p></td><td><ol><li>Abra a página do Simulador em um dispositivo móvel.</li><li>Toque no Toggle Menu <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAD0AAABDCAIAAACgKJoPAAAAAXNSR0IArs4c6QAAAAlwSFlzAAAQTQAAEE0BZ4wB4AAAAbZJREFUaEPt2j1Lw2AQB3CfPE3apotFHYygaxcLEgRxEtHNQVzELyCC4LcSQYqKgwg6+REcVFQQBWehYJPmrQYCgrhc746QB65kvLvn31+P9IUq3/cnDHyoIre72Gp0XWeurhxV5WcxikbR5zC8Hyh/2W/vTDU6bpXj/s9mmRg6fxqWcdKFvWXWevymldzlvnDiLd4QAdkTiBJfjXjzWUImiTdEia9GvPksIZPEG6LEVyPefJaQSeINUeKrUVvn2+hpR0uHmwsb6PYkS3ovZ8ePJ4gJpu4JyXuvs7vqrSC0ipYkS2/eb6/erhETSLkR53G1mLonkptrA2BzxBvmxFVFup8cdPfX59fQUfL3nYvXy9PnHmICaU8cbTdrTcplaxsROm8h5Y7SOEgCyhWnMS43aU9wR7J0kbxZEuCGSG6cG7ZLvLFyuD7S/cTUz9/yPW3sZSHtydin8TXI/YTPEjJJvCFKfDXizWcJmSTeECW+GvHms4RMEm+IEl+NePNZQiaJN0SJr8ZY7/BpwKdQ3iTd7k/aM3ZtGvm7aHlJ/56kvVkvfAiyr1TVlW5ppSv/v/WP4fdd/wf/mZwlbD5XIwAAAABJRU5ErkJggg==">.</li></ol></td><td><p>Não acontece nada, o menu não abre como nas outras páginas (Boas vindas, Assistência e Informações).</p></td><td><p>Desenvolvimento/Teste</p></td><td><p>Walter Ramos da Silva Junior</p></td></tr><tr><td><p>2</p></td><td><p>Direção da lista de e-mails</p></td><td><ol><li>Abra a página do Simulador em um dispositivo móvel.</li><li>Toque botão “Iniciar Simulação”.</li></ol></td><td><p>A lista de e-mails fica na direção horizontal (linha) em larguras interiores a 720px.</p></td><td><p>Desenvolvimento/Teste</p></td><td><p>Walter Ramos da Silva Junior</p></td></tr><tr><td><p>3</p></td><td><p>Menu não estava adequado para mobiles</p></td><td><p>Abrir página no celular.</p></td><td><p>O menu ficava muito apertado e difícil de clicar/acessar em qualquer dispositivo mobile</p></td><td><p>Desenvolvimento/Teste</p></td><td><p>Júlia Rocha Cavaignac</p></td></tr><tr><td><p>4</p></td><td><p>Github não publicava a página</p></td><td><p>Clicar no link do página git.</p></td><td><p>A página publicada com o código funcional no VSCode somente mostrava o 'readme' (faltava um index) </p></td><td><p>Desenvolvimento</p></td><td><p>Júlia Rocha Cavaignac</p></td></tr></tbody></table>