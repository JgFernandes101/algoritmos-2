função remover(nome: string; x: inteiro): lógico
var
    f1, f2: sequência de inteiro
    num: inteiro
início
    se não abre(f1, nome) então
        retorne FALSO
    fim se
    se não cria("temp") então
        fecha(f1)
        retorne FALSO
    fim se
    se não abre(f2, "temp") então
        fecha(f1)
        retorne FALSO
    fim se
    enquanto não fds(f1) faça
        leia(f1, num)
        se num != x então
            escreva(f2, num)
        fim se
    fim enquanto
    fecha(f1)
    fecha(f2)
    apaga(nome)
    renomeia("temp", nome)
    retorne VERDADEIRO
fim função
