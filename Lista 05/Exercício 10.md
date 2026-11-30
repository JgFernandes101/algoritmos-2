função juntar2seq(arq, arq2, arqF: string): lógico
var
    s1, s2, s3: sequência de real
    n1, n2: real
    tem1, tem2: lógico
início
    se não abre(s1, arq) então
        retorne FALSO
    fim se
    se não abre(s2, arq2) então
        fecha(s1)
        retorne FALSO
    fim se
    se não abre(s3, arqF) então
        fecha(s1)
        fecha(s2)
        retorne FALSO
    fim se
    tem1 <- não fds(s1)
    tem2 <- não fds(s2)
    se tem1 então
        leia(s1, n1)
    fim se
    se tem2 então
        leia(s2, n2)
    fim se
    enquanto tem1 ou tem2 faça
        se tem1 e (não tem2 ou n1 < n2) então
            escreva(s3, n1)
            tem1 <- não fds(s1)
            se tem1 então
                leia(s1, n1)
            fim se
        senão
            escreva(s3, n2)
            tem2 <- não fds(s2)
            se tem2 então
                leia(s2, n2)
            fim se
        fim se
    fim enquanto
    fecha(s3)
    fecha(s2)
    fecha(s1)
    retorne VERDADEIRO
fim função
