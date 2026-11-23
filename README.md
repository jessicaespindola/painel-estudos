# Parede de Post-it · CTAL-TM

Uma parede para olhar de relance e lembrar as contas da prova. O conteúdo é o do ISTQB CTAL-TM 3.0 (syllabus em português do BSTQB), nos trechos de ROI da ferramenta e de custo da qualidade: economia média por defeito e custo total da qualidade.

A página imita uma parede de papel de verdade: post-its coloridos, letras de mão, tamanhos diferentes, e três pedaços de folha com a regra escrita por extenso. A frente de cada nota é a frase curta, a que vai para a parede de papel. O verso, ao clicar, completa o detalhe.

![Parede de Post-it do CTAL-TM](parede-fundo.png)

Serve para três usos ao mesmo tempo:

- estudar no notebook, com a página aberta;
- copiar na parede real, imprimindo as frentes;
- deixar a mesma imagem como plano de fundo da área de trabalho (`parede-fundo.png`).

## Como abrir

Abra o `index.html` no navegador, ou sirva a pasta para o notebook:

```bash
python -m http.server 8765
```

A parede é larga e alta de propósito. Em zoom de 100% no notebook, role para baixo e para a direita. O que cabe numa tela só está na imagem de fundo.

## Como usar

- Clique numa nota para virar.
- Arraste uma nota para cima de outra para trocar de lugar. A troca fica salva neste navegador.
- **Sortear um post-it** destaca uma nota ao acaso, sempre pela frente.
- **Virar todas** abre ou fecha os versos de uma vez.
- **Voltar à parede** desfaz as trocas e volta ao arranjo original.
- **Imprimir para a parede real** imprime só as frentes.

O que fica perto se relaciona. Há três grupos.

### Economia, à esquerda

A folha da economia e as armadilhas da conta.

- **fora menos dentro.** EMD = média de CFex − (média de CAv + média de CFin). São médias por defeito, não totais do projeto.
- O **180** de prevenção do exemplo fica de fora. 4.000 − (500 + 200) = **3.300**.
- Achar ou corrigir mais caro: a economia cai. Falha externa menor: a economia cai. Prevenção muda: a economia fica.
- **Somar** os custos é a conta errada.

A média de prevenção, avaliação e falha interna usa os defeitos achados antes do lançamento. A média externa usa os defeitos achados depois. Isso não coloca a prevenção dentro da subtração.

### Custo da qualidade, no meio

A folha do custo total e a família PAFE, no mesmo tamanho: previne, acha, fica, escapou.

- **P inteiro, dois antes, um depois.** CTQ = CPD + (CAv × NDalb) + (CFin × NDaln) + (CFex × NDpln).
- **CPD** soma uma vez, sem multiplicar. Não entra na EMD.
- **NDalb** antes da liberação × avaliação. **NDaln** antes do lançamento × falha interna. **NDpln** após o lançamento × falha externa.
- No syllabus em inglês, os dois “antes” são o mesmo grupo: defeitos achados antes do release. Sem essas quantidades, não feche o custo total.

| Letra | Frase | Sigla | Onde entra |
| --- | --- | --- | --- |
| P | previne | CPD | uma vez no CTQ; fora da EMD |
| A | acha | CAv | subtrai na EMD; × antes da liberação |
| F | fica dentro | CFin | subtrai na EMD; × antes do lançamento |
| E | escapou | CFex | a EMD parte daqui; × após o lançamento |

Prevenir cobre treino, revisão cedo da base, comunicação e análise de risco de produto. Achar cobre teste estático, dinâmico, revisão de produto e teste de aceite. Ficar dentro é corrigir no teste, workaround e atraso até resolver um defeito achado no teste. Escapar é só depois da entrega: receita, ativo, saúde, vida, ambiente, custo legal, defeito de campo.

Avaliação e falha interna costumam ser bem menores que a falha externa. Boehm, neste ponto, é outra frase: a falha interna, o custo de corrigir, sobe quanto mais tarde no ciclo. Falha externa é só após a entrega. Teste demais custa mais que o risco reduzido. Teste de menos sai mais caro que o teste omitido.

### ROI da ferramenta, embaixo

A folha dos cinco olhares e o que gira em volta dela.

- **Paga:** a gerência exige ROI positivo.
- **Sustenta:** poucas ferramentas.
- **Lidera:** valor medido.
- **Clica:** tarefa, aprender, operar.
- **Conserta:** manter.

Quem calcula é o gerente de teste. No ágil, pode ser a equipe. O custo-benefício vem antes de comprar ou construir. O ROI total é a mistura de todas as ferramentas, e elas precisam compartilhar informação.

Uma vez, os sete do começo: requisitos, escolher ferramenta e fornecedor com prova de conceito, comprar ou adaptar ou desenvolver, diretrizes, treino inicial, integrar, hardware e software.

Todo período, **LMTP:** licença e suporte, manutenção, treino contínuo, portar. O treino inicial acontece uma vez só.

A vida da ferramenta: nasce, sustenta, muda, aposenta. Na aquisição, nomear o dono; decisão cedo muda o ROI. No suporte, backup e troca de dados. Na evolução, ambiente complexo quebra fácil. Na aposentadoria, arquivar o dado.

Riscos, o time verde: imaturidade, o fornecedor muda a política, a conta sobe, o ganho encolhe. Seis benefícios, menos mão: menos trabalho repetitivo, ciclo mais curto, execução mais barata, mais cobertura só dos tipos que a ferramenta alcança, menos erro humano, informação mais rápida. A hora na ferramenta não é teste: o tempo de avaliar, administrar, treinar e usar podia ter sido teste.

## O que a prova costuma trocar

- A prevenção entra na média dos defeitos de antes e, mesmo assim, não entra na subtração da EMD. Se o CPD triplica, a economia do exemplo continua 3.300.
- Subtrair totais do projeto, em vez de médias por defeito, erra a EMD.
- Somar avaliação, falha interna e falha externa erra a EMD.
- Fechar o custo total sem a quantidade de defeitos de cada grupo não fecha a conta.
- “Tarde é externo” está errado. O que encarece mais tarde no ciclo é a falha interna. A externa só existe depois da entrega.
- Cobertura a mais, na ferramenta, é só dos tipos que ela alcança.
- Licença e taxa de suporte são custo recorrente. Treino inicial é custo único.

Um gabarito antigo de exemplo chegou a incluir a prevenção na economia. O syllabus e os gabaritos seguintes não fazem isso. A parede segue o syllabus.

## Arquivos

- `index.html` é a parede. Não há build.
- `parede-fundo.png` é a mesma parede, sem a barra de botões, para o plano de fundo do notebook.

`?fundo=1` esconde a barra, a dica e as canetas. Serve para fotografar de novo o fundo quando a parede mudar.
