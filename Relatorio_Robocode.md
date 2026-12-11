# Relatório da atividade de Robocode e controle de versão

**Projeto** — StrafeSurvivor  
**Integrantes identificados na descrição do robô** — Pedro, Rick e Leandro  
**Repositório do projeto** — [ViquettiIFSC/robocode](https://github.com/ViquettiIFSC/robocode)

## 1. Introdução

A atividade envolveu o desenvolvimento de um tanque virtual chamado StrafeSurvivor, programado em Java para o Robocode. Nesse ambiente, robôs participam de batalhas e executam automaticamente as estratégias definidas pelos programadores. A programação determina ações como movimentar o tanque, localizar adversários, direcionar o canhão e disparar.

O projeto permite aplicar conhecimentos de lógica de programação, orientação a objetos e tratamento de eventos em uma situação prática. Além da estratégia de combate, a atividade propõe o uso de Git e GitHub para organizar o desenvolvimento e facilitar a colaboração entre os integrantes.

O controle de versão registra alterações nos arquivos e permite acompanhar a evolução de um software, consultar versões anteriores e reunir contribuições de diferentes pessoas. O Git mantém esse histórico, enquanto o GitHub oferece hospedagem do repositório e recursos de colaboração e revisão de código.

Este relatório foi elaborado a partir dos arquivos presentes no pacote robocode-main.zip. As informações sobre a implementação foram verificadas no código-fonte e nos metadados do JAR. O registro das operações realizadas com Git depende do histórico do repositório, ausente no pacote recebido.

## 2. Objetivos da Atividade

Os objetivos de aprendizagem relacionados à atividade foram organizados da seguinte forma.

- Aplicar conhecimentos de Java e lógica de programação na construção de um robô de combate.
- Trabalhar com herança, métodos e eventos por meio da API do Robocode.
- Desenvolver estratégias de busca de adversários, movimentação, esquiva e disparo.
- Compreender como a energia e a distância influenciam as decisões do robô.
- Entender o uso de repositórios, branches e commits no controle de versão.
- Compreender a integração de contribuições pelo GitHub e por pull requests.
- Desenvolver a organização e a comunicação necessárias ao trabalho em equipe.

## 3. Descrição da Atividade

### 3.1. Programação do tanque

O código principal está no arquivo StrafeSurvivor.java. A classe pertence ao pacote `robozinho` e estende `AdvancedRobot`. Essa estrutura permite programar ações do tanque e responder aos eventos da batalha. O comportamento foi distribuído em métodos responsáveis pela movimentação, pelo recuo, pelas esquivas e pela mira.

No método `run()`, o corpo, o canhão e o radar são configurados para realizar giros independentes. O robô mantém um ciclo de execução e reinicia a varredura do radar quando está sem alvo ou quando passa mais de oito ticks sem avistar o adversário acompanhado.

Ao detectar outro robô, o método `onScannedRobot()` registra seu nome, energia, posição estimada, direção e velocidade. Enquanto os dados do alvo atual estão recentes, o código permite trocar para um adversário com energia inferior. O radar recebe ajustes para continuar acompanhando o alvo selecionado.

A movimentação depende da energia disponível. Com energia igual ou superior a 30, o tanque utiliza uma estratégia de movimento aproximadamente perpendicular ao adversário, com ajustes quando a distância está abaixo de 200 ou acima de 350 unidades. Com energia inferior a 30, o código aciona o recuo evasivo.

As rotinas de movimento estimam uma próxima posição e verificam a proximidade das bordas da arena. Conforme a situação, o robô inverte a direção ou direciona o recuo para o centro. Também há mudanças periódicas e aleatórias de direção. Essas decisões procuram dificultar a previsão de sua trajetória.

A esquiva é acionada quando o robô recebe um disparo ou identifica uma redução de energia do alvo entre 0,1 e 3,0. Essa redução funciona como um indício de disparo inimigo. A reação inverte o sentido do movimento e sorteia uma distância entre 120 e 240 unidades.

A mira utiliza uma previsão linear da posição do adversário. O método `mirarEAtirar()` considera a direção e a velocidade observadas, estima o tempo de viagem do projétil e refina a posição prevista em quatro iterações. O ponto calculado é limitado à área da arena. Essa previsão depende da continuidade do movimento observado.

A potência do tiro é ajustada conforme a distância e a energia do próprio tanque. O disparo é solicitado quando o canhão está sem aquecimento e o erro angular calculado fica abaixo de 0,06 radiano. O método encerra sua execução quando a energia é igual ou inferior a 1,0.

Por fim, os eventos de colisão com paredes e outros robôs invertem a direção do movimento. Quando o alvo acompanhado é destruído, seu registro é apagado para permitir uma nova busca.

### 3.2. Organização e distribuição

O pacote contém um arquivo de apresentação, o código-fonte principal e o robô exportado em JAR. O JAR inclui a classe compilada, uma cópia do código-fonte e um arquivo de propriedades. Esse arquivo registra o robô como versão 1.0 e indica Robocode 1.11.2 na exportação.

A presença desse artefato demonstra que foi preparada uma versão compilada para distribuição. A avaliação de seu funcionamento em batalha exige execução no Robocode e registro dos resultados.

### 3.3. Colaboração e uso do GitHub

A descrição presente nas propriedades do robô identifica Pedro, Rick e Leandro como criadores. O endereço informado para o projeto é um repositório no GitHub, que pode centralizar os arquivos e as contribuições do grupo.

O material disponível permite identificar a autoria declarada e a organização da entrega. A divisão das tarefas entre os integrantes, a sequência das alterações e as revisões realizadas precisam ser complementadas com os registros do grupo e do GitHub.

## 4. Estrutura do Git Utilizada

### 4.1. Repositório

O repositório informado está associado à conta ViquettiIFSC e recebe o nome `robocode`. No pacote enviado, os arquivos estão organizados diretamente na pasta principal.

| Arquivo | Função no projeto |
| --- | --- |
| `README.md` | Apresentação inicial, contendo o título do repositório. |
| `StrafeSurvivor.java` | Código-fonte com a estratégia do tanque. |
| `robozinho.StrafeSurvivor_1.0.jar` | Versão exportada com classe compilada, propriedades e código-fonte. |

A forma de criação do repositório, por exemplo pela interface do GitHub ou pelo comando `git init`, depende de confirmação do grupo. O ZIP disponibiliza uma cópia dos arquivos e seu conteúdo está sem a pasta `.git`, onde ficaria o histórico local.

### 4.2. Branches

Branches permitem desenvolver alterações em linhas de trabalho independentes. Em uma organização com `main`, `develop` e branches de funcionalidades, a `main` pode reunir as versões consolidadas, a `develop` pode concentrar a integração do desenvolvimento e as branches de funcionalidades podem receber mudanças específicas antes da integração.

Esses nomes aparecem nas orientações da atividade como exemplos de organização. No material analisado, o nome `robocode-main` do pacote sugere uma exportação da branch `main`. A confirmação das branches efetivamente utilizadas, de seus nomes e de seus propósitos depende da consulta ao GitHub ou ao histórico Git.

### 4.3. Commits

Um commit registra uma versão dos arquivos selecionados e associa essa alteração a informações como autor, data e mensagem. A prática de registrar mudanças relacionadas em cada commit facilita a compreensão da evolução do código e a localização de problemas.

Mensagens claras devem descrever a alteração realizada. Para este projeto, mensagens como “Ajusta retomada da busca pelo radar” ou “Adiciona recuo com baixa energia” seriam exemplos adequados ao conteúdo das funcionalidades. Essas mensagens são ilustrativas e precisam ser substituídas pelos registros reais caso sejam usadas como evidência da atividade.

O ZIP contém o estado dos arquivos exportados. A quantidade de commits, seus autores e as mensagens utilizadas permanecem dependentes do histórico do repositório.

### 4.4. Pull requests

Um pull request é uma proposta de integração de alterações entre branches no GitHub. Ele permite visualizar diferenças, discutir a implementação e revisar o código antes da integração.

No contexto do StrafeSurvivor, esse recurso pode apoiar a revisão de alterações na mira, no radar ou no movimento por outros integrantes. O relato de como o grupo utilizou pull requests depende dos registros dessas propostas, incluindo branch de origem, branch de destino e situação da integração.

Para completar a comprovação desta seção, faltam as evidências das branches, dos commits e dos pull requests efetivamente realizados pelo grupo.

## 5. Resultados e Aprendizados

O resultado verificável é uma implementação em Java do StrafeSurvivor, acompanhada de um JAR exportado. O código reúne busca e acompanhamento de alvos, seleção por energia, movimentação evasiva, recuo e mira com previsão linear.

A implementação aplica herança ao estender `AdvancedRobot` e utiliza sobrescrita de métodos para responder aos eventos do Robocode. Também emprega condições, repetição, variáveis de estado, funções matemáticas e divisão de responsabilidades entre métodos. Esses elementos oferecem uma aplicação prática dos conteúdos de programação.

Entre os desafios técnicos tratados pelo código estão a perda de acompanhamento do alvo, a necessidade de reagir a possíveis disparos, a aproximação das paredes e o equilíbrio entre atacar e preservar energia. As soluções implementadas incluem retomada da varredura, inversão de direção, verificação de posições futuras e mudança de comportamento conforme a energia.

Essas decisões mostram como os problemas foram abordados na versão entregue. Seu efeito sobre a taxa de acertos, a sobrevivência e o desempenho geral depende de testes. O pacote está sem capturas de batalhas, tabelas de pontuação ou registros comparativos, portanto esses resultados permanecem pendentes de documentação.

Quanto ao trabalho em equipe, a identificação de três criadores registra a autoria coletiva declarada. A reflexão individual sobre dificuldades, divisão de tarefas e aprendizados com Git deve ser complementada pelos integrantes, com apoio no histórico de contribuições. Os conceitos discutidos neste relatório permitem relacionar o desenvolvimento do robô à organização de versões e à revisão colaborativa.

## 6. Conclusão

O projeto StrafeSurvivor apresenta uma aplicação prática de programação em Java no ambiente Robocode. A estratégia implementada combina informações do radar, cálculos de posição e decisões baseadas em energia e distância para controlar o tanque durante as batalhas.

A atividade permite relacionar a construção de um programa à organização de seu desenvolvimento. O controle de versão oferece rastreabilidade das mudanças, e o GitHub disponibiliza recursos para compartilhar e revisar contribuições. Esses conhecimentos podem ser aplicados em projetos acadêmicos e em experiências futuras de desenvolvimento em equipe.

A entrega analisada documenta a implementação e sua exportação em JAR. A conclusão da documentação da atividade depende da inclusão das evidências do fluxo Git e dos resultados obtidos nas batalhas.

## 7. Anexos

### Anexo A — Arquivos examinados

- `README.md`, contendo o título `robocode`.
- `StrafeSurvivor.java`, contendo a implementação principal.
- `robozinho.StrafeSurvivor_1.0.jar`, contendo manifesto, classe compilada, propriedades e código-fonte.

As propriedades do JAR registram a classe `robozinho.StrafeSurvivor`, a versão 1.0 do robô, Robocode 1.11.2 e os nomes Pedro, Rick e Leandro na descrição dos criadores.

### Anexo B — Trecho da decisão de movimento

O trecho abaixo foi extraído do código e demonstra a escolha da estratégia conforme a energia do tanque.

```java
if (getEnergy() < LIMIAR_ENERGIA_RECUO) {
    recuarEvadindo(anguloAbsoluto);
} else {
    moverEmOrbita(anguloAbsoluto, evento.getDistance());
}
```

A constante `LIMIAR_ENERGIA_RECUO` recebe o valor `30.0`.

### Anexo C — Evidências a acrescentar

| Material | Informação que pode comprovar |
| --- | --- |
| Captura do tanque em batalha | Participação do StrafeSurvivor na arena. |
| Resultado de uma batalha, com adversários e número de rodadas | Pontuação e desempenho nas condições testadas. |
| Histórico de commits | Autores, mensagens e evolução do projeto. |
| Lista ou gráfico de branches | Estrutura de desenvolvimento adotada. |
| Registros de pull requests | Revisão e integração das contribuições. |
| Relato dos integrantes | Divisão das tarefas, dificuldades e aprendizados pessoais. |

Esses materiais permanecem pendentes de inclusão pelo grupo.