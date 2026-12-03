const
    K = 7
tipos
    vet = vetor [1..K] de real

função sétimoMaior(nome: string): real
var
    s1: sequência de real
    v: vet
    num: real
    i: inteiro
    
    procedimento ordenar()
    var
        i, j: inteiro
        aux: real
    início
        para i de 1 até K-1 faça
            para j de 1 até K-i faça
                se v[j] < v[j+1] então
                    aux <- v[j]
                    v[j] <- v[j+1]
                    v[j+1] <- aux
                fim se
            fim para
        fim para
    fim procedimento
                   
início
    se não abre(s1, nome) então
        pare
    fim se
    para i de 1 até K faça
        se fds(s1) então
            fecha(s1)
            pare
        fim se
        leia(s1, v[i])
    fim para
    ordenar()
    enquanto não fds(s1) faça
        leia(s1, num)
        se num > v[K] então
            v[K] <- num
            ordenar()
        fim se
    fim enquanto
    fecha(s1)
    retorne v[K]
fim função
