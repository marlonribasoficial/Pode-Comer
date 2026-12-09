<p align="center">
  <img src=".github/assets/banner.svg" width="100%" alt="O título Pode Comer? em branco sobre um fundo azul-céu, com a frase: aponte a câmera para o rótulo e saiba se o seu filho pode comer. À esquerda, o desenho do ícone do app, um pacote de salgadinho e uma caixinha de suco dentro de uma moldura de scan, com uma linha de leitura passando. À direita, os três vereditos do app: Pode!, em verde; Evitável, em laranja; e Não pode!, em vermelho.">
</p>

<p align="center">
  <b>Um app que lê a tabela nutricional de um alimento e diz, para cada criança da casa, se ela pode comer.</b><br>
  <sub>App iOS e iPadOS · SwiftUI · Vision · SwiftData · OpenAI · Apple Developer Academy, 2026</sub>
</p>

<p align="center">
  <a href="https://apps.apple.com/br/app/pode-comer/id6763330395?l=en-GB"><img src=".github/assets/badge-app-store-ptbr.svg" width="162" alt="Baixar na App Store"></a>
</p>

<p align="center">
  <a href="#sobre">o app</a> ·
  <a href="#telas">as telas</a> ·
  <a href="#o-que-eu-fiz">o que eu fiz</a> ·
  <a href="#arquitetura">a arquitetura</a> ·
  <a href="#equipe">a equipe</a> ·
  <a href="#contato">contato</a>
</p>

<a id="sobre"></a>
<img src=".github/assets/div-01.svg" width="100%" alt="Divisor da seção 01">

## Sobre

No supermercado, pais e responsáveis olham o rótulo e continuam sem saber se aquele alimento serve para um bebê de 7 meses ou para uma criança de 5 anos.

O **Pode Comer?** resolve isso com uma foto. O app lê a tabela nutricional, cruza os ingredientes com a idade de cada criança cadastrada e dá um veredito para cada uma: **Pode!**, **Evitável** ou **Não pode!**, com as justificativas e alternativas. As recomendações seguem o **Guia Alimentar para a População Brasileira**, do Ministério da Saúde.

O app também traz um guia da introdução alimentar, com o que oferecer em cada fase até os 2 anos. Está disponível na **App Store**, para iPhone e iPad.

<a id="telas"></a>
<img src=".github/assets/div-02.svg" width="100%" alt="Divisor da seção 02">

## As telas

<p align="center">
  <img src=".github/assets/tela-scan.svg" width="32%" alt="Tela Scan: o convite para fotografar a tabela nutricional, dicas para um resultado melhor e o botão Escanear tabela">
  <img src=".github/assets/tela-criancas.svg" width="32%" alt="Tela Crianças: três perfis, Ana com 1 ano e 6 meses, Marlon com 7 meses e Beatriz com 5 anos">
  <img src=".github/assets/tela-guia.svg" width="32%" alt="Tela Guia: a linha do tempo da alimentação complementar, com a fase de 7 a 8 meses marcada como agora">
</p>
<p align="center">
  <img src=".github/assets/tela-analise.svg" width="32%" alt="Tela Análise de uma barra de chocolate: nota 0, não saudável, alertas de açúcar e gordura e o resumo de calorias">
  <img src=".github/assets/tela-nao-pode.svg" width="32%" alt="Análise para Marlon, de 7 meses: Não pode!, com as justificativas e leite materno como alternativa">
  <img src=".github/assets/tela-evitavel.svg" width="32%" alt="Análise para Beatriz, de 5 anos: Evitável, consumo ocasional, com justificativas e alternativas como banana, maçã e mamão">
</p>

**Scan:** você fotografa a tabela nutricional e escreve em poucas palavras o que é o alimento.

**Crianças:** cada criança tem um perfil com nome e data de nascimento. A idade em meses entra em toda análise.

**Guia:** uma linha do tempo da alimentação complementar, fase por fase, que destaca a fase atual da criança.

**Análise:** o alimento recebe uma nota de 0 a 100 e um resumo. Embaixo, cada criança recebe o próprio veredito. A mesma barra de chocolate é **Não pode!** para um bebê de 7 meses e **Evitável** para uma criança de 5 anos.

<a id="o-que-eu-fiz"></a>
<img src=".github/assets/div-03.svg" width="100%" alt="Divisor da seção 03">

## O que eu fiz

No Pode Comer?, fiquei com estas partes:

<p align="center">
  <img src=".github/assets/papel.svg" width="100%" alt="Quatro cartões. Câmera e leitura: a câmera e a leitura da tabela nutricional pelo Vision. Crianças: os perfis em SwiftData, com cadastro, edição e exclusão. Análise: o prompt e a ligação do scan até o resultado na tela. Interface: a UI das telas, com ajustes no guia e no onboarding. Embaixo, um botão azul: e a estrutura do projeto em MVVM.">
</p>

<a id="arquitetura"></a>
<img src=".github/assets/div-04.svg" width="100%" alt="Divisor da seção 04">

## Arquitetura

O caminho de uma foto até o veredito, e o que fica no aparelho:

<p align="center">
  <img src=".github/assets/arquitetura.svg" width="100%" alt="Do rótulo ao veredito, cinco cartões ligados por setas: câmera, com a foto da tabela nutricional e uma descrição curta; Vision, que acha a tabela no rótulo e lê linha por linha; prompt, com a tabela, a descrição e a idade de cada criança; GPT, em que o gpt-5.4-mini responde em JSON; e análise, com nota, destaques e um veredito por criança. No aparelho: SwiftData, com os perfis das crianças; o guia, com o cronograma da alimentação complementar; e a estrutura em MVVM. Embaixo: só texto vai para a IA, a tabela lida, a descrição e o nome e a idade de cada criança.">
</p>

Quatro decisões técnicas:

1. **Tabela antes da IA:** o `RecognizeDocumentsRequest` do Vision acha a tabela na foto e lê as linhas no próprio aparelho. Se não houver tabela, o app avisa antes de chamar a IA.
2. **Só texto sai do aparelho:** a foto não é enviada. A IA recebe a tabela já lida, a descrição e o nome e a idade de cada criança.
3. **Resposta com formato fixo:** o prompt pede um JSON com campos definidos, que o app decodifica direto em modelos `Codable`.
4. **Uma etapa por vez:** o `ScanPipelineViewModel` valida a imagem, extrai a tabela, monta o prompt, chama a IA e decodifica a resposta. Cada etapa tem um erro próprio, com mensagem clara na tela.

<img src=".github/assets/div-05.svg" width="100%" alt="Divisor da seção 05">

## Em números

| 3 vereditos | 5 fases no guia | 4 semanas |
|:---:|:---:|:---:|
| <sub>Pode!, Evitável e Não pode!</sub> | <sub>da amamentação exclusiva até os 2 anos</sub> | <sub>da ideia à versão publicada</sub> |

<a id="equipe"></a>
<img src=".github/assets/div-06.svg" width="100%" alt="Divisor da seção 06">

## Equipe

- [**Gabriel Gardini**](https://github.com/GabrielGardini)
- [**Marlon Ribas**](https://github.com/marlonribasoficial)

Criado no desafio de inovação socioambiental da **Apple Developer Academy**, em abril de 2026, e disponível na App Store desde maio de 2026.

<!-- TODO: confirmar se mais alguém participou do projeto (design, pesquisa, mentoria) para creditar aqui. -->

Perguntas frequentes e política de privacidade estão no repositório [Pode-Comer-Info](https://github.com/marlonribasoficial/Pode-Comer-Info/blob/main/README.md).

<details>
<summary><b>Stack completa</b></summary>
<br>

| Camada | Tecnologia |
|---|---|
| Interface | Swift · SwiftUI |
| Leitura do rótulo | Vision (`RecognizeDocumentsRequest`) |
| Câmera | AVFoundation |
| Dados | SwiftData |
| Análise | OpenAI Responses API · `gpt-5.4-mini` |
| Arquitetura | MVVM |
| Plataforma | iOS 26 · iPadOS 26 |

</details>

<a id="contato"></a>
<img src=".github/assets/div-07.svg" width="100%" alt="Divisor da seção 07">

## Contato

Quer conversar sobre o Pode Comer?, sobre Vision ou sobre um projeto seu? Me encontre aqui:

<p>
  <a href="https://github.com/marlonribasoficial"><b>GitHub</b></a> ·
  <a href="https://www.linkedin.com/in/marlon-ribas/"><b>LinkedIn</b></a>
</p>

<sub>Apple e o logo da Apple são marcas comerciais da Apple Inc., registradas nos EUA e em outros países. App Store é uma marca de serviço da Apple Inc.</sub>
