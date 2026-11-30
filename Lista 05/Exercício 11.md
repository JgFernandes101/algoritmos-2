função somatório(nome: string): inteiro
var
    s1: sequência de string
    s2: sequência de inteiro
    soma, num: inteiro
    nomeArq: string
início
    se não abre(s1, nome) então
        retorne -9999999
    fim se
    soma <- 0
    enquanto não fds(s1) faça
        leia(s1, nomeArq)
        se não abre(s2, nomeArq) então
            fecha(s1)
            retorne -9999999
        fim se
        enquanto não fds(s2) faça
            leia(s2, num)
            soma <- soma + num
        fim enquanto
        fecha(s2)
    fim enquanto
    fecha(s1)
    retorne soma
fim função
