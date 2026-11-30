# Replicação do NL-means (Buades, Coll e Morel, 2005)

Trabalho final da disciplina Introdução ao Processamento de Imagens (IPI), Universidade de Brasília, 2º semestre de 2026.

- Aluno: (preencher nome e matrícula)
- Professor(a): (preencher)

Este repositório replica o artigo "A non-local algorithm for image denoising", de Antoni Buades, Bartomeu Coll e Jean-Michel Morel, apresentado no CVPR 2005. O artigo propõe o NL-means (non-local means), um filtro de remoção de ruído que compara vizinhanças inteiras em vez de pixels isolados, e uma forma de avaliar filtros chamada method noise. A replicação reimplementa o NL-means e os quatro filtros locais usados como comparação, refaz as Figuras 2 a 5 e a Tabela 1 e discute onde os resultados batem com os do artigo e onde não batem.

O roteiro completo, com as decisões de implementação e valores de referência para conferir cada etapa, está em [PASSO_A_PASSO.md](PASSO_A_PASSO.md).

## O artigo

A. Buades, B. Coll e J.-M. Morel. A non-local algorithm for image denoising. IEEE Computer Society Conference on Computer Vision and Pattern Recognition (CVPR 2005), San Diego, vol. 2, p. 60-65. DOI: [10.1109/CVPR.2005.38](https://doi.org/10.1109/CVPR.2005.38).

Boa parte dos filtros clássicos de ruído tira algum tipo de média. O gaussiano faz a média dos vizinhos espaciais. O de Yaroslavsky só considera vizinhos com nível de cinza parecido. A variação total e o filtro anisotrópico evitam fazer média através das bordas. O artigo chama todos eles de filtros locais e mostra que cada um apaga algum tipo de estrutura da imagem.

Para mostrar isso, os autores definem o method noise. Dado um filtro $D_h$ e uma imagem $u$, ele é a diferença $u - D_h u$, ou seja, aquilo que o filtro tirou da imagem. Num filtro ideal, essa diferença calculada numa imagem quase sem ruído seria só ruído, sem forma nenhuma. Quando bordas e texturas aparecem no method noise, o filtro removeu coisa que não era ruído.

O NL-means troca proximidade espacial por semelhança de patches. O valor filtrado do pixel $i$ é uma média ponderada dos pixels $j$ de uma janela de busca em volta dele, e o peso depende de quão parecidos são os patches $N_i$ e $N_j$ centrados nos dois pixels:

$$
NL[v](i) = \sum_{j} w(i,j)\, v(j), \qquad
w(i,j) = \frac{1}{Z(i)} \exp\left(-\frac{\lVert v(N_i) - v(N_j) \rVert_{2,a}^2}{h^2}\right)
$$

$Z(i)$ faz os pesos somarem 1, $\lVert \cdot \rVert_{2,a}$ é a distância euclidiana ponderada por um kernel gaussiano de desvio $a$, e $h$ controla quanto o filtro suaviza. Nos experimentos do artigo, os patches têm 7×7 pixels, a janela de busca tem 21×21 e $h = 10\sigma$, em que $\sigma$ é o desvio padrão do ruído gaussiano adicionado à imagem.

## O que é replicado

| Item do artigo | Experimento | Imagem | Ruído |
|---|---|---|---|
| Figura 2 | Pesos do NL-means para um pixel em seis situações (região plana, bordas, textura, padrão periódico) | Recortes pequenos | Não informado |
| Figura 3 | Remoção de ruído numa textura natural | Recorte de pelo do Baboon | σ = 35 |
| Figura 4 | Method noise dos cinco métodos | Lena sem ruído adicionado | Parâmetros ajustados para σ = 2,5 |
| Figura 5 | Remoção de ruído numa imagem natural | Lena, recorte do rosto | σ = 20 |
| Tabela 1 | Erro quadrático médio (MSE) dos cinco métodos | Lena e Baboon | σ = 20 e σ = 35 (inferidos) |

Os cinco métodos são o filtro gaussiano (GF), o filtro anisotrópico (AF), a minimização da variação total (TVF), o filtro de vizinhança de Yaroslavsky (YNF) e o NL-means (NL). O NL-means, o AF e o YNF são implementados do zero com NumPy e SciPy; o GF usa o filtro gaussiano do SciPy e o TVF usa o algoritmo de Chambolle do scikit-image.

Valores da Tabela 1 do artigo (MSE, quanto menor melhor):

| Imagem | GF | AF | TVF | YNF | NL |
|---|---|---|---|---|---|
| Lena | 120 | 114 | 110 | 129 | 68 |
| Baboon | 507 | 418 | 365 | 381 | 292 |

## Pontos que o artigo deixa em aberto

O artigo não informa o desvio $a$ do kernel, como foram escolhidos os parâmetros dos filtros locais nem qual σ foi usado em cada linha da Tabela 1. Cada decisão tomada está justificada no [PASSO_A_PASSO.md](PASSO_A_PASSO.md).

A mais importante é a escala de $h$. O artigo fixa $h = 10\sigma$, mas não diz se a distância entre patches é uma soma ou uma média ponderada sobre os pixels do patch. A equação da Seção 3, $E\lVert v(N_i) - v(N_j)\rVert_{2,a}^2 = \lVert u(N_i) - u(N_j)\rVert_{2,a}^2 + 2\sigma^2$, só vale com a média. Só que, com a média, $h = 10\sigma$ borra a imagem quase como uma média simples da janela: num teste com a imagem `camera` do scikit-image e σ = 20, o MSE ficou em 378,4, perto dos 400,9 da imagem ruidosa. Com a soma simples nos 49 pixels, o mesmo $h = 10\sigma$ dá MSE de 95,6, e com a média o melhor valor fica perto de $h = \sigma$, com MSE de 68,4. A replicação usa a média como versão principal e reporta a versão com soma e $h = 10\sigma$ ao lado.

## Estrutura do repositório

O código ainda está sendo escrito. A estrutura prevista é esta:

```text
trabalho-final-IPI/
├── README.md
├── PASSO_A_PASSO.md      roteiro da replicação e decisões tomadas
├── requirements.txt
├── imagens/              imagens de teste (fora do git)
├── src/
│   ├── utils.py          leitura, ruído, MSE, PSNR e montagem de figuras
│   ├── filtros_locais.py GF, AF, TVF e YNF
│   ├── nl_means.py       NL-means e mapa de pesos
│   └── parametros.py     busca em grade e calibração do method noise
├── experimentos/         um script por figura ou tabela do artigo
└── resultados/           figuras e tabelas geradas
```

As imagens de teste e o PDF do artigo não ficam no repositório por causa de direitos autorais. O Passo 2 do [PASSO_A_PASSO.md](PASSO_A_PASSO.md) explica onde baixar cada imagem.

## Como executar

Requer Python 3.10 ou mais novo.

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

No Linux ou no macOS, ative o ambiente com `source .venv/bin/activate`.

Com as imagens em `imagens/`, cada experimento roda a partir da raiz do repositório e grava as saídas em `resultados/`:

```powershell
python -m experimentos.fig2_pesos
python -m experimentos.fig3_textura
python -m experimentos.fig4_method_noise
python -m experimentos.fig5_lena
python -m experimentos.tabela1_mse
```

## Resultados

Em andamento. A tabela abaixo vai receber o MSE médio de cinco sorteios de ruído para cada método.

| Imagem | Fonte | GF | AF | TVF | YNF | NL | NL com soma e h = 10σ |
|---|---|---|---|---|---|---|---|
| Lena (σ = 20) | Artigo | 120 | 114 | 110 | 129 | 68 | - |
| Lena (σ = 20) | Replicação | | | | | | |
| Baboon (σ = 35) | Artigo | 507 | 418 | 365 | 381 | 292 | - |
| Baboon (σ = 35) | Replicação | | | | | | |

## Andamento

- [ ] Ambiente e imagens de teste
- [ ] Funções básicas (ruído, MSE, PSNR)
- [ ] Filtros locais (GF, AF, TVF, YNF)
- [ ] NL-means implementado e validado contra o scikit-image
- [ ] Figura 2 (mapa de pesos)
- [ ] Figura 3 (textura, σ = 35)
- [ ] Figura 4 (method noise)
- [ ] Figura 5 (Lena, σ = 20)
- [ ] Tabela 1
- [ ] Experimentos extras
- [ ] Relatório e apresentação

## Referências

1. A. Buades, B. Coll e J.-M. Morel. A non-local algorithm for image denoising. CVPR 2005, vol. 2, p. 60-65. <https://doi.org/10.1109/CVPR.2005.38>
2. A. Buades, B. Coll e J.-M. Morel. A review of image denoising algorithms, with a new one. Multiscale Modeling & Simulation, 4(2):490-530, 2005. <https://doi.org/10.1137/040616024>
3. A. Buades, B. Coll e J.-M. Morel. Non-Local Means Denoising. Image Processing On Line, 1:208-212, 2011. <https://doi.org/10.5201/ipol.2011.bcm_nlm>
4. L. Rudin, S. Osher e E. Fatemi. Nonlinear total variation based noise removal algorithms. Physica D, 60:259-268, 1992.
5. A. Chambolle. An algorithm for total variation minimization and applications. Journal of Mathematical Imaging and Vision, 20:89-97, 2004.
6. L. Yaroslavsky. Digital Picture Processing: An Introduction. Springer, 1985.
