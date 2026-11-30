função AboveAverage(nome: string): inteiro
var
    s1: sequência de string
    s2: sequência de real
    nomeArq: string
    num, soma, media: real
    qntd: inteiro

    função quantos(media: real; nome: string): inteiro
    var
        n: inteiro
    início
        se não abre(s1, nome) então
            retorne -99999
        fim se
        n <- 0
        enquanto não fds(s1) faça
            leia(s1, nomeArq)
            se não abre(s2, nomeArq) então
                fecha(s1)
                retorne -99999
            fim se
            enquanto não fds(s2) faça
                leia(s2, num)
                se num > media então
                    n <- n + 1
                fim se
            fim enquanto
            fecha(s2)
        fim enquanto
        fecha(s1)
        retorne n
    fim função
            
início
    se não abre(s1, nome) então
        retorne -99999
    fim se
    soma <- 0
    qntd <- 0
    enquanto não fds(s1) faça
        leia(s1, nomeArq)
        se não abre(s2, nomeArq) então
            fecha(s1)
            retorne -99999
        fim se
        enquanto não fds(s2) faça
            leia(s2, num)
            qntd <- qntd + 1
            soma <- soma + num
        fim enquanto
        fecha(s2)
    fim enquanto
    fecha(s1)
    se qntd = 0 então
        retorne 0
    senão
        media <- soma/qntd
        retorne quantos(media, nome)
    fim se
fim função
