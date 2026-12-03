tipos
    vet = vetor [0..3000] de inteiro

função moda(nome: string): inteiro
var
    s1: sequência de inteiro
    v: vet
    i, num, m: inteiro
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
    m <- 0
    para i de 1 até 3000 faça
        se v[m] <= v[i] então
            m <- i
        fim se
    fim para
    retorne m
fim função
