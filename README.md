📓 Hoje estudando Payton🎯Analise de Desenvolvimento de Sistemas😊 Ela/Dela

# Varia-odaCestaB-sica


Algoritmo "Algoritimo"
//  
//  


Var nome: vetor[1..3] de caractere
   preco_anterior: vetor [1..3] de real
   preco_atual: vetor [1..2] de real
   variacao:  vetor [1..3] de real
   situacao: vetor [1..3] de caractere
   i: inteiro

Inicio
   Para i de 1 ate 3 faca
      Escreva("digite o nome do produto: ")
      Leia(nome[i])
      Escreva("preco do m�s anterior: ")
      Leia(preco_anterior[i])
      Escreva("preco atual: ")
      Leia(preco_atual[i])

      Variacao[i] <-(( preco_atual[i] - preco_anterior[i])/preco_anterior[i])*100

      Se  variacao[i] > 0  entao
         situacao[i] <- "aumento"
         se variacao[i] > 10 entao
            situacao[i] <- "aumento abusivo"
            Fimse
         Senao
            se variacao[i] < 0 entao
               situacao[i] <- "Queda"
            senao
               situacao[i] <- "Est�vel"
               Fimse
               Fimse
            Fimpara

Fimalgoritmo
