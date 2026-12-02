// ================================================================
//  SISTEMA DE CONTROLE DA SORVETERIA DJR
//
//  1 - Iniciar vendas do dia
//  2 - Verificar estoque
//  3 - Repor estoque
//  4 - Histórico dos dias
//  5 - Consultar cardápio e preço/kg
//  6 - Fechar mês
//  7 - Gerenciar cardápio
//  0 - Encerrar programa
//
//  CONVENÇÕES:
//  - Os arrays sabores, categorias, valordoKg e estoqueGramas
//    usam a mesma posição para representar o mesmo sabor.
//  - O estoque e as vendas são guardados em GRAMAS.
//  - O preço é por KG.
// ================================================================


// ================= FUNÇÕES =================

// O prompt entrega texto. Converto para número antes de fazer contas.
function converterEntradaNumerica(texto) {
  if (texto === null || texto === "") {
    return NaN;
  }

  return Number(texto);
}


// O valor % 1 verifica se o número tem parte decimal.
// A comparação valor == valor ajuda a identificar NaN,
// porque NaN não é igual a ele mesmo.
function numeroInteiroNoIntervalo(valor, minimo, maximo) {
  return valor == valor && valor % 1 == 0 && valor >= minimo && valor <= maximo;
}


// Confere se a quantidade é um número válido e maior que zero.
function numeroPositivo(valor) {
  return valor == valor && valor > 0;
}


// Além de ser positiva, a quantidade não pode passar do estoque.
function quantidadeValidaParaVenda(quantidade, estoqueDisponivel) {
  return quantidade == quantidade && quantidade > 0 && quantidade <= estoqueDisponivel;
}


// O preço está por quilo, então primeiro transformo gramas em quilos.
function calcularValorVenda(gramas, precoPorKg) {
  return (gramas / 1000) * precoPorKg;
}


// Esta função pode ser usada para somar diferentes arrays do sistema.
function somarValores(valores) {
  let total = 0;

  for (let i = 0; i < valores.length; i++) {
    total += valores[i];
  }

  return total;
}


// Evita divisão por zero quando ainda não existe venda.
function calcularMedia(total, quantidade) {
  if (quantidade <= 0) {
    return 0;
  }

  return total / quantidade;
}


// Retorna a posição do maior valor, para depois mostrar
// também a informação ligada a ele.
function encontrarIndiceMaior(valores) {
  if (valores.length === 0) {
    return -1;
  }

  let indiceMaior = 0;

  for (let i = 1; i < valores.length; i++) {
    if (valores[i] > valores[indiceMaior]) {
      indiceMaior = i;
    }
  }

  return indiceMaior;
}


// Faz a mesma comparação, mas procurando o menor valor.
function encontrarIndiceMenor(valores) {
  if (valores.length === 0) {
    return -1;
  }

  let indiceMenor = 0;

  for (let i = 1; i < valores.length; i++) {
    if (valores[i] < valores[indiceMenor]) {
      indiceMenor = i;
    }
  }

  return indiceMenor;
}


// Uso esta função para começar os acumuladores com zero.
function criarVetorNumerico(tamanho) {
  let novoVetor = [];

  for (let i = 0; i < tamanho; i++) {
    novoVetor[i] = 0;
  }

  return novoVetor;
}


// Este vetor marca se um sabor já foi escolhido no atendimento ou reposição.
function criarVetorBooleano(tamanho) {
  let novoVetor = [];

  for (let i = 0; i < tamanho; i++) {
    novoVetor[i] = false;
  }

  return novoVetor;
}


// Soma apenas os valores que pertencem à categoria informada.
function somarPorCategoria(categoriasDosItens, valores, categoriaProcurada) {
  let total = 0;

  for (let i = 0; i < categoriasDosItens.length; i++) {
    if (categoriasDosItens[i] === categoriaProcurada) {
      total += valores[i];
    }
  }

  return total;
}


// Conta quantos sabores estão cadastrados em uma categoria.
function contarPorCategoria(categoriasDosItens, categoriaProcurada) {
  let quantidade = 0;

  for (let i = 0; i < categoriasDosItens.length; i++) {
    if (categoriasDosItens[i] === categoriaProcurada) {
      quantidade++;
    }
  }

  return quantidade;
}


// Deixa as perguntas mais claras: primeiro sabor, segundo sabor...
function obterOrdinal(indice, total) {
  let nomes = [
    "primeiro",
    "segundo",
    "terceiro",
    "quarto",
    "quinto",
    "sexto",
    "sétimo"
  ];

  if (indice === total - 1 && total > 1) {
    return "último";
  }

  if (total === 1) {
    return "único";
  }

  if (indice < nomes.length) {
    return nomes[indice];
  }

  return (indice + 1) + "º";
}


// Como não usamos splice, monto outro array copiando
// tudo menos a posição escolhida.
function removerPosicao(arrayOriginal, indiceRemover) {
  let novoArray = [];

  for (let i = 0; i < arrayOriginal.length; i++) {
    if (i !== indiceRemover) {
      novoArray[novoArray.length] = arrayOriginal[i];
    }
  }

  return novoArray;
}


// ================= CONTROLE DO PROGRAMA =================

// Esta variável mantém o menu principal funcionando até a opção 0.
let juiz = true;

let diaAtual = 0;

// Quando o estoque fica nesse valor ou abaixo, aparece um aviso.
const limite_estoque_baixo = 1000;


// ================= TUDO SOBRE OS SABORES =================

// Estes quatro arrays são paralelos.
// O índice 0 representa Flocos em todos eles.

let sabores = [
  "Flocos",
  "Morango",
  "Chocolate",
  "Creme",
  "Ninho com Nutella",
  "Pistache",
  "Cookies"
];

let categorias = [
  "Padrão",
  "Padrão",
  "Padrão",
  "Padrão",
  "Premium",
  "Premium",
  "Premium"
];

// Preço de cada sabor por quilo e estoque atual em gramas.
let valordoKg = [60, 60, 65, 65, 95, 110, 90];

let estoqueGramas = [4000, 4000, 6000, 6000, 3000, 3000, 3000];


// ================= HISTÓRICO DOS DIAS =================

// Cada posição destes arrays guarda os resultados de um dia fechado.

let historicoVendas = [];

let historicoFaturamento = [];

let historicoVolume = [];


// ================= ACUMULADO POR SABOR =================

let totalGramasSabor = criarVetorNumerico(sabores.length);

let totalFaturamentoSabor = criarVetorNumerico(sabores.length);


// Posição 0 = Padrão e posição 1 = Premium.

let totalItensCategoria = [0, 0];

let totalGramasCategoria = [0, 0];

let totalFaturamentoCategoria = [0, 0];


// ================= MENSAL =================

let faturamentoMensal = [];

let diaInicioMes = 0;


// ================= DO DIA ATUAL =================

let valoresAtendimentos = [];

// Estes dois arrays são zerados quando começa um novo dia.

let gramasDiaSabor = criarVetorNumerico(sabores.length);

let faturamentoDiaSabor = criarVetorNumerico(sabores.length);


// ================= MENU PRINCIPAL =================

// O menu volta a aparecer depois de cada operação.

while (juiz) {

  console.log(`SORVETERIA DJR :
1 - Iniciar vendas do dia
2 - Verificar estoque
3 - Repor estoque
4 - Histórico dos dias
5 - Consultar cardápio e preço/kg
6 - Fechar mês (faturamento mensal)
7 - Gerenciar cardápio (cadastro/alteração/remoção)
0 - Encerrar programa`);

  let perguntainicial = converterEntradaNumerica(
    prompt("Escolha uma operação:")
  );

  console.log(" ");

  // O switch separa as opções do menu.
  // Cada case executa uma parte do sistema.

  switch (perguntainicial) {


    // ============================================================
    // OPÇÃO 1 - INICIAR AS VENDAS DO DIA
    // ============================================================

    case 1: {
// Primeiro confiro se ainda existe algum sorvete para vender.
      let estoqueDisponivel = somarValores(estoqueGramas);

      if (estoqueDisponivel == 0) {

        console.log(
          "Todos os sabores estão esgotados!\nReponha o estoque (opção 3) antes de iniciar as vendas."
        );

        console.log(" ");

      } else {

        // Começou um novo dia.
        // Os dados diários voltam para zero, mas o histórico fica guardado.

        diaAtual++;

        valoresAtendimentos = [];

        gramasDiaSabor = criarVetorNumerico(sabores.length);

        faturamentoDiaSabor = criarVetorNumerico(sabores.length);

        let itensDiaCategoria = [0, 0];

        let gramasDiaCategoria = [0, 0];

        let faturamentoDiaCategoria = [0, 0];

        console.log(`============= DIA ${diaAtual} =============`);

        console.log("Vendas iniciadas!");

        console.log(" ");

        let numeroAtendimento = 0;

        let juizdodia = true;


        // Cada repetição deste while representa um atendimento.

        while (juizdodia) {

          numeroAtendimento++;

          console.log(
            `============= ATENDIMENTO ${numeroAtendimento} DO DIA ${diaAtual} =============`
          );


          // Mostra o cardápio e o estoque atual de cada sabor.

          for (let i = 0; i < sabores.length; i++) {

            if (estoqueGramas[i] == 0) {

              console.log(
                `${i + 1}- ${sabores[i]} (${categorias[i]}) - R$ ${valordoKg[i]}/kg - ESGOTADO`
              );

            } else {

              console.log(
                `${i + 1}- ${sabores[i]} (${categorias[i]}) - R$ ${valordoKg[i]}/kg - Estoque: ${estoqueGramas[i]}g`
              );

            }

          }

          console.log(" ");


          // O cliente informa quantos sabores deseja.

          let juizqtdsabores = true;

          let qtdSabores;

          while (juizqtdsabores) {

            qtdSabores = converterEntradaNumerica(
              prompt(`Quantos sabores o cliente deseja? (1 a ${sabores.length}):`)
            );

            if (!numeroInteiroNoIntervalo(qtdSabores, 1, sabores.length)) {

              console.log(
                `Escreva um número inteiro válido (1 a ${sabores.length}).`
              );

              console.log(" ");

            } else if (
              numeroInteiroNoIntervalo(qtdSabores, 1, sabores.length)
            ) {

              juizqtdsabores = false;

            } else {

              console.log(
                `Apenas números inteiros são aceitos.\nDigite um número de 1 a ${sabores.length}.`
              );

              console.log(" ");

            }

          }


          // Marca os sabores escolhidos neste atendimento
          // para avisar sobre repetição.

          let saborJaEscolhido = criarVetorBooleano(sabores.length);

          let valorAtendimento = 0;


          // Para cada sabor escolhido, o sistema pergunta
          // a quantidade em gramas.

          for (
            let j = 0;
            j < qtdSabores && estoqueDisponivel > 0;
            j++
          ) {

            let posicao = obterOrdinal(j, qtdSabores);

            let juizdosabor = true;

            let saborEscolhido;


            // ESCOLHA DO SABOR.

            while (juizdosabor) {

              saborEscolhido = converterEntradaNumerica(
                prompt(`Selecione o número do ${posicao} sabor:`)
              );

              if (
                saborEscolhido > sabores.length ||
                saborEscolhido < 1 ||
                saborEscolhido % 1 != 0
              ) {

                console.log(
                  `Escreva um número inteiro válido (1 a ${sabores.length}).`
                );

                console.log(" ");

              } else if (
                saborEscolhido >= 1 &&
                saborEscolhido <= sabores.length &&
                saborEscolhido % 1 == 0
              ) {

                if (estoqueGramas[saborEscolhido - 1] == 0) {

                  console.log(
                    `O sabor ${sabores[saborEscolhido - 1]} está esgotado. Escolha outro sabor.`
                  );

                  console.log(" ");

                } else if (
                  saborJaEscolhido[saborEscolhido - 1] == false
                ) {

                  saborJaEscolhido[saborEscolhido - 1] = true;

                  juizdosabor = false;

                } else {

                  // Se o cliente escolher novamente um sabor,
                  // o sistema pergunta se deseja repetir.

                  let juizconfirmar = true;

                  let confirmar;

                  while (juizconfirmar) {

                    confirmar = converterEntradaNumerica(
                      prompt(
                        `O cliente já pediu ${sabores[saborEscolhido - 1]}.\n1 - Sim\n0 - Não\nDeseja adicionar novamente?`
                      )
                    );

                    if (confirmar == 1 || confirmar == 0) {

                      juizconfirmar = false;

                    } else if (
                      confirmar > 1 ||
                      confirmar < 0
                    ) {

                      console.log(
                        "Digite 1 para Sim ou 0 para Não."
                      );

                      console.log(" ");

                    } else {

                      console.log(
                        "Apenas números são aceitos.\nDigite 1 para Sim ou 0 para Não."
                      );

                      console.log(" ");

                    }

                  }

                  if (confirmar == 1) {

                    juizdosabor = false;

                  }

                }

              } else {

                console.log(
                  `Apenas números inteiros são aceitos.\nDigite um número de 1 a ${sabores.length}.`
                );

                console.log(" ");

              }

            }


            // Posição do sabor nos arrays.

            let indice = saborEscolhido - 1;

            console.log(
              `Sabor selecionado: ${sabores[indice]}\nEstoque atual: ${estoqueGramas[indice]} gramas.`
            );


            // QUANTIDADE EM GRAMAS.

            let juizdasgramas = true;

            let gramas;

            while (juizdasgramas) {

              gramas = converterEntradaNumerica(
                prompt(`Quantas gramas de ${sabores[indice]} o cliente deseja?`)
              );

              if (!numeroPositivo(gramas)) {

                console.log(
                  `Valor inválido!\nO número deve ser maior do que 0.`
                );

                console.log(" ");

              } else if (gramas > estoqueGramas[indice]) {

                console.log(
                  `Estoque insuficiente!\nDisponível de ${sabores[indice]}: ${estoqueGramas[indice]} gramas.`
                );

                console.log(" ");

              } else if (
                quantidadeValidaParaVenda(gramas, estoqueGramas[indice])
              ) {

                juizdasgramas = false;

              } else {

                console.log("Apenas números são aceitos.");

                console.log(" ");

              }

            }


            // REGISTRO DA VENDA.

            // Guardo o estoque anterior só para mostrar a conta depois da venda.

            let estoqueAntes = estoqueGramas[indice];

            let valorItem = calcularValorVenda(
              gramas,
              valordoKg[indice]
            );


            // Dá baixa no estoque.

            estoqueGramas[indice] -= gramas;

            estoqueDisponivel -= gramas;


            // Atualiza os valores do dia.

            gramasDiaSabor[indice] += gramas;

            faturamentoDiaSabor[indice] += valorItem;


            // Atualiza os valores gerais por sabor.

            totalGramasSabor[indice] += gramas;

            totalFaturamentoSabor[indice] += valorItem;


            // Se for Padrão usa a posição 0.
            // Se for Premium usa a posição 1.

            let indiceCategoria;

            if (categorias[indice] === "Padrão") {

              indiceCategoria = 0;

            } else {

              indiceCategoria = 1;

            }

            itensDiaCategoria[indiceCategoria]++;

            gramasDiaCategoria[indiceCategoria] += gramas;

            faturamentoDiaCategoria[indiceCategoria] += valorItem;


            // Acumulados de todos os dias por categoria.

            totalItensCategoria[indiceCategoria]++;

            totalGramasCategoria[indiceCategoria] += gramas;

            totalFaturamentoCategoria[indiceCategoria] += valorItem;


            // Soma o valor deste item ao total do atendimento.

            valorAtendimento += valorItem;


            console.log("Venda realizada!");

            console.log(
              `${sabores[indice]}:\n${estoqueAntes}g - ${gramas}g = ${estoqueGramas[indice]}g`
            );

            console.log(
              `Estoque restante: ${estoqueGramas[indice]} gramas.`
            );

            console.log(
              `Valor do item: R$ ${valorItem}`
            );


            // Avisa se o sabor esgotou ou ficou com pouco estoque.

            if (estoqueGramas[indice] == 0) {

              console.log(
                `Atenção: ${sabores[indice]} ESGOTOU!`
              );

            } else if (
              estoqueGramas[indice] <= limite_estoque_baixo
            ) {

              console.log(
                `Alerta de estoque baixo: ${sabores[indice]}.`
              );

            }

            console.log(" ");

          }


          // FINALIZA O ATENDIMENTO.

          valoresAtendimentos[numeroAtendimento - 1] =
            valorAtendimento;

          console.log(
            `Atendimento ${numeroAtendimento} finalizado.\nTotal do atendimento: R$ ${valorAtendimento}`
          );

          console.log(" ");


          // PERGUNTA SE EXISTE OUTRO ATENDIMENTO.

          if (estoqueDisponivel == 0) {

            console.log(
              "Todos os sabores esgotaram. O dia será fechado automaticamente."
            );

            console.log(" ");

            juizdodia = false;

          } else {

            let juizoutro = true;

            let outroAtendimento;

            while (juizoutro) {

              outroAtendimento = converterEntradaNumerica(
                prompt(
                  `Possui outro atendimento?\n1 - Sim\n0 - Não (fechar o dia)`
                )
              );

              if (
                outroAtendimento == 1 ||
                outroAtendimento == 0
              ) {

                juizoutro = false;

              } else if (
                outroAtendimento > 1 ||
                outroAtendimento < 0
              ) {

                console.log(
                  "Digite 1 para Sim ou 0 para Não."
                );

                console.log(" ");

              } else {

                console.log(
                  "Apenas números são aceitos.\nDigite 1 para Sim ou 0 para Não."
                );

                console.log(" ");

              }

            }

            if (outroAtendimento == 0) {

              juizdodia = false;

            }

          }

        }


        // RESUMO DO DIA.

        // Com o dia fechado, calculo os totais e as médias.

        let qtdVendas = valoresAtendimentos.length;

        let faturamentoDia = somarValores(valoresAtendimentos);

        // A função devolve o índice da venda.
        // Assim consigo mostrar o número do atendimento.

        let indiceMaiorVenda =
          encontrarIndiceMaior(valoresAtendimentos);

        let indiceMenorVenda =
          encontrarIndiceMenor(valoresAtendimentos);


        let maiorVenda = 0;

        let menorVenda = 0;

        if (indiceMaiorVenda >= 0) {
          maiorVenda = valoresAtendimentos[indiceMaiorVenda];
        }

        if (indiceMenorVenda >= 0) {
          menorVenda = valoresAtendimentos[indiceMenorVenda];
        }


        let volumeDia = 0;

        let indiceMaisVendido = 0;

        for (let i = 0; i < sabores.length; i++) {

          volumeDia += gramasDiaSabor[i];

          if (
            gramasDiaSabor[i] >
            gramasDiaSabor[indiceMaisVendido]
          ) {

            indiceMaisVendido = i;

          }

        }


        let mediaVenda = calcularMedia(
          faturamentoDia,
          qtdVendas
        );


        console.log(
          `============= RESUMO DO DIA ${diaAtual} =============`
        );

        console.log(`Vendas realizadas: ${qtdVendas}`);

        console.log(
          `Faturamento total: R$ ${faturamentoDia}`
        );

        console.log(
          `Média por venda: R$ ${mediaVenda}`
        );

        console.log(
          `Maior venda: R$ ${maiorVenda} (Atendimento ${indiceMaiorVenda + 1})`
        );

        console.log(
          `Menor venda: R$ ${menorVenda} (Atendimento ${indiceMenorVenda + 1})`
        );

        console.log(
          `Volume total vendido: ${volumeDia}g (${volumeDia / 1000} Kg)`
        );

        console.log(
          `Sabor mais vendido: ${sabores[indiceMaisVendido]} (${gramasDiaSabor[indiceMaisVendido]}g)`
        );


        // VENDAS POR SABOR.

        console.log(
          "============= VENDAS POR SABOR ============="
        );

        for (let i = 0; i < sabores.length; i++) {

          if (gramasDiaSabor[i] > 0) {

            console.log(
              `${sabores[i]}: ${gramasDiaSabor[i]}g - R$ ${faturamentoDiaSabor[i]}`
            );

          }

        }


        // RELATÓRIO POR CATEGORIA.

        // Também separo o resultado dos produtos Padrão e Premium.

        console.log(
          "============= RELATÓRIO POR CATEGORIA (DIA) ============="
        );

        let nomesCategorias = ["Padrão", "Premium"];

        for (let c = 0; c < nomesCategorias.length; c++) {

          let mediaCategoria = calcularMedia(
            faturamentoDiaCategoria[c],
            itensDiaCategoria[c]
          );

          console.log(
            `${nomesCategorias[c]}: ${itensDiaCategoria[c]} item(ns) vendido(s) | ${gramasDiaCategoria[c]}g | Total: R$ ${faturamentoDiaCategoria[c]} | Média por item: R$ ${mediaCategoria}`
          );

        }


        // ESTOQUE RESTANTE.

        console.log(
          "============= ESTOQUE RESTANTE ============="
        );

        for (let i = 0; i < sabores.length; i++) {

          if (estoqueGramas[i] == 0) {

            console.log(
              `${sabores[i]}: 0g (ESGOTADO)`
            );

          } else if (
            estoqueGramas[i] <= limite_estoque_baixo
          ) {

            console.log(
              `${sabores[i]}: ${estoqueGramas[i]}g (estoque baixo)`
            );

          } else {

            console.log(
              `${sabores[i]}: ${estoqueGramas[i]}g`
            );

          }

        }


        console.log(
          "============================================"
        );

        console.log(" ");


        // Guarda os resultados na posição correspondente ao dia.

        historicoVendas[diaAtual - 1] = qtdVendas;

        historicoFaturamento[diaAtual - 1] = faturamentoDia;

        historicoVolume[diaAtual - 1] = volumeDia;

      }
      

      break;

    }


    // ============================================================
    // OPÇÃO 2 - VERIFICAR O ESTOQUE
    // ============================================================

    case 2: {

        console.log(
        "============= ESTOQUE ============="
      );

      let pesoTotalAllSabores = somarValores(estoqueGramas);


      for (let i = 0; i < sabores.length; i++) {

        console.log(
          `${sabores[i]}(${categorias[i]}): ${estoqueGramas[i] / 1000} Kg(${estoqueGramas[i]} gramas)`
        );

        if (estoqueGramas[i] <= limite_estoque_baixo) {

          console.log(" ");

          console.log(
            `Alerta de estoque baixo !\nRepor ${sabores[i]} com urgência.`
          );

          console.log(" ");

        }

      }


      console.log(" ");

      console.log(
        `Estoque total:${pesoTotalAllSabores / 1000}Kg (${pesoTotalAllSabores} gramas)`
      );


      // Mostra também quanto existe em cada categoria.

      console.log("Estoque por categoria:");

      let estoquePadrao = somarPorCategoria(
        categorias,
        estoqueGramas,
        "Padrão"
      );

      let estoquePremium = somarPorCategoria(
        categorias,
        estoqueGramas,
        "Premium"
      );

      console.log(
        `Padrão: ${contarPorCategoria(categorias, "Padrão")} sabor(es) cadastrado(s) | ${estoquePadrao}g`
      );

      console.log(
        `Premium: ${contarPorCategoria(categorias, "Premium")} sabor(es) cadastrado(s) | ${estoquePremium}g`
      );

      console.log(" ");

      

      break;

    }


    // ============================================================
    // OPÇÃO 3 - REPOR O ESTOQUE
    // ============================================================

    case 3: {

      

      break;

    }


    // ============================================================
    // OPÇÃO 4 - HISTÓRICO E TOTAIS GERAIS
    // ============================================================

    case 4: {

      

      break;

    }


    // ============================================================
    // OPÇÃO 5 - CONSULTAR O CARDÁPIO
    // ============================================================

    case 5: {

      console.log(
        "============= CARDÁPIO ============="
      );

      for (let i = 0; i < sabores.length; i++) {

        console.log(
          `${i + 1}- ${sabores[i]} (${categorias[i]}): R$ ${valordoKg[i]}/kg`
        );

        if (estoqueGramas[i] == 0) {

          console.log("   ESGOTADO");

        }

      }

      console.log(" ");

      

      break;

    }


    // ============================================================
    // OPÇÃO 6 - FECHAR O MÊS
    // ============================================================

    case 6: {

      console.log(
        "============= FECHAMENTO DO MÊS ============="
      );

      if (diaAtual == diaInicioMes) {

        console.log(
          "Não há dias novos para fechar.\nRealize vendas (opção 1) desde o último fechamento."
        );

        console.log(" ");

      } else {

        let faturamentosDoMes = [];

        let vendasDoMesArray = [];


        // Soma somente os dias que ainda não entraram em um fechamento mensal.

        for (
          let d = diaInicioMes;
          d < diaAtual;
          d++
        ) {

          faturamentosDoMes[faturamentosDoMes.length] =
            historicoFaturamento[d];

          vendasDoMesArray[vendasDoMesArray.length] =
            historicoVendas[d];

        }


        let faturamentoDoMes = somarValores(
          faturamentosDoMes
        );

        let vendasDoMes = somarValores(
          vendasDoMesArray
        );


        faturamentoMensal[faturamentoMensal.length] =
          faturamentoDoMes;


        console.log(
          `Mês ${faturamentoMensal.length} fechado!`
        );

        console.log(
          `Dias: ${diaInicioMes + 1} a ${diaAtual}`
        );

        console.log(
          `Vendas no mês: ${vendasDoMes}`
        );

        console.log(
          `Faturamento do mês: R$ ${faturamentoDoMes}`
        );


        // O próximo mês começa depois do último dia fechado.

        diaInicioMes = diaAtual;


        console.log(
          "============= MESES FECHADOS ============="
        );

        for (
          let m = 0;
          m < faturamentoMensal.length;
          m++
        ) {

          console.log(
            `Mês ${m + 1}: R$ ${faturamentoMensal[m]}`
          );

        }

        console.log(" ");

      }

     

      break;

    }


    // ============================================================
    // OPÇÃO 7 - GERENCIAR O CARDÁPIO
    // ============================================================

    case 7: {


      break;

    }


    // ============================================================
    // OPÇÃO 0 - ENCERRAR O PROGRAMA
    // ============================================================

    case 0: {

      console.log("Programa encerrado.");

      juiz = false;

      break;

    }


    // ============================================================
    // OPÇÃO INVÁLIDA
    // ============================================================

    default: {

      console.log(
        "Operação inválida!\nEscolha um número do menu."
      );

      console.log(" ");

      break;

    }

  }

}
