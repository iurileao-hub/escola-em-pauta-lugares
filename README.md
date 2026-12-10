# Escola em Pauta: nomes de lugar

Dados de apoio do modo Secretaria do [Escola em Pauta](https://iurileao-hub.github.io/global-solution-citizentech/),
que mede a distância entre a casa das crianças e a escola antes de uma decisão de fechar escola do campo.

Quando a planilha da Secretaria traz o endereço em texto e não a coordenada, a página procura os nomes de lugar do
endereço (localidade, sítio, córrego, rua) neste índice e propõe um ponto no mapa, que a Secretaria confere.
A busca acontece no navegador: a lista dos alunos nunca é enviada para cá nem para lugar nenhum.

## O que há aqui

- `indice.json`: para cada UF, o nome do município normalizado e o código IBGE.
- `<código IBGE>.json.gz`: os nomes de lugar do município e onde ficam as casas que os usam, agrupadas em núcleos
  de 1,5 km (a posição é a média das casas do núcleo, com quatro casas decimais). Não há endereço de casa nenhuma.

## Fonte

IBGE, Cadastro Nacional de Endereços para Fins Estatísticos (CNEFE), Censo Demográfico 2022: só os domicílios
particulares. O código que gera os arquivos está em
[global-solution-citizentech](https://github.com/iurileao-hub/global-solution-citizentech)
(`src/escola_em_pauta/lugares.py` e `scripts/exportar_lugares.py`).

Ficou num site à parte porque, junto com o mapa das estradas, o site principal passava do limite de tamanho do
GitHub Pages.
