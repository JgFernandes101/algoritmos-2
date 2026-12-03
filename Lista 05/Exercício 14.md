tipos
    vet = vetor [0..3000] de inteiro

função mediana(nome: string): real
var
    s1: sequência de inteiro
    v: vet
    i, num, tam: inteiro
    median: real

    função buscaPos(p: inteiro): inteiro
    var
        acumulado, i: inteiro
    início
        i <- 0
        acumulado <- 0
        enquanto acumulado < p faça
            acumulado <- acumulado + v[i]
            se acumulado < p então
                i <- i + 1
            fim se
        fim enquanto
        retorne i
    fim função

início
    para i de 0 até 3000 faça
        v[i] <- 0
    fim para
    se não abre(s1, nome) então
        retorne -9999
    fim se
    se fds(s1) então
        fecha(s1)
        retorne -9999
    fim se
    enquanto não fds(s1) faça
        leia(s1, num)
        v[num] <- v[num] + 1
    fim enquanto
    fecha(s1)
    tam <- 0
    para i de 0 até 3000 faça
        tam <- tam + v[i]
    fim para
    se tam mod 2 = 1 então
        median <- buscaPos(tam div 2 + 1)
    senão
        median <- (buscaPos(tam div 2) + buscaPos(tam div 2 + 1))/2
    fim se
    retorne median
fim função
