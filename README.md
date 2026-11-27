# matematica-delegua

Operações matemáticas em português, escrito em Delégua e distribuído como pacote da [Pacoteca](https://github.com/DesignLiquido/pacoteca-api) (`matematica`).

Por ser escrito só em Delégua, o mesmo código serve ao `deldel` (o interpretador de Delégua escrito em Delégua, do [delegua-delegua](https://github.com/DesignLiquido/delegua-delegua)) e às demais realizações. A interface segue a do pacote npm [`@designliquido/delegua-matematica`](https://github.com/DesignLiquido/delegua-matematica), que o delegua-node usa para `importar ... de "matematica"`.

## Uso

```delegua
importar tudo como matematica de "matematica"

escreva(matematica.raizQuadrada(2))                 // 1.4142135623730951
escreva(matematica.seno(matematica.pi() / 6))       // 0.5 (aproximadamente)
escreva(matematica.aprox(matematica.pi(), 3))       // 3.142
```

## Funções

| Grupo | Funções |
|---|---|
| Algébricas | `exp(x)`, `logaritmo(x)` (natural), `potencia(base, expoente)`, `raizQuadrada(x)`, `aleatorio()` |
| Trigonometria | `pi()`, `graus(radianos)`, `radiano(graus)`, `seno`, `cosseno`, `tangente`, `arcoSeno`, `arcoCosseno`, `arcoTangente` |
| Miscelânea | `arredondarParaBaixo(x)`, `aprox(valor, casasDecimais = 2)` (número → texto com as casas; vetor ou matriz → números arredondados, no próprio vetor), `pontosAleatorios(n)` |
| Cálculo | `limite(valor, minimo, maximo)` (restringe ao intervalo) |
| Financeira | `jurosSimples(capital, taxa, tempo)`, `jurosCompostos(capital, taxa, tempo)` (taxa em porcentagem; devolvem os juros) |
| Funções de 2º grau | `xVertice(a, b, c)`, `yVertice(a, b, c)`, `linspace(inicio, fim, quantidade)` |
| Álgebra linear | `somaElementosMatriz(matriz)`, `gerarPontosAbscissa(distancia, centro, quantidade = 7)` |
| Geometria plana | `areaCirculo`, `areaQuadrado`, `areaRetangulo`, `areaLosango`, `areaTrapezio`, `areaTriangulo`, `distanciaDoisPontos(x1, x2, y1, y2)`, `pontoMedio(x1, x2, y1, y2)` |
| Vetores | `comprimentoVetor(vetor)`, `numeroOcorrencias(vetor, valor)` |

`logaritmo`, as funções trigonométricas e `exp` são calculadas em Delégua (redução de argumento e séries; a redução de ângulos segue o fdlibm, para manter a precisão em ângulos grandes). Os testes comparam 70 valores com o `Math` do JavaScript, com erro relativo de até 1e-12. Domínios inválidos dão `NaN` (`raizQuadrada(-1)`, `arcoSeno(2)`); `logaritmo(0)` dá `-Infinity`; argumentos que não são números lançam erro, como no delegua-matematica.

## Diferenças em relação ao delegua-matematica

- `yVertice` devolve `-Δ / (4a)`; o delegua-matematica calcula `(-Δ / 4) · a`, o que só coincide quando `a` é 1 ou -1.
- `pontosAleatorios` devolve os pontos arredondados a 2 casas; no delegua-matematica, a chamada interna a `aprox` passa os argumentos deslocados.
- Números fracionários são mostrados com a precisão do `texto(número)` da realização (no `deldel`, 6 algarismos significativos); o valor calculado tem a precisão completa.

## Testes

```sh
deldel testar testes        # ou: delegua testar
```

Os testes usam o pacote [`testes`](https://github.com/DesignLiquido/testes-delegua); para o `deldel`, instale-o (ou ligue-o) em `pacotes/llvm/testes`.
