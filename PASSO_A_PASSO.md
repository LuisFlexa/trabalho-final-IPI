# Passo a passo da replicação

Este documento é o roteiro para replicar "A non-local algorithm for image denoising" (Buades, Coll e Morel, CVPR 2005). A ordem é a que costuma dar menos retrabalho: ambiente e imagens, funções básicas, os quatro filtros locais, o NL-means validado contra uma biblioteca e só depois as Figuras 2 a 5 e a Tabela 1. Os trechos de código foram testados com Python 3.12, NumPy 2.5, SciPy 1.18 e scikit-image 0.26.

O artigo tem seis páginas e deixa muita coisa sem dizer. A seção "Pontos em aberto e decisões" lista esses buracos e a escolha feita em cada um. Leve essa lista para o relatório, porque é ela que separa o que veio do artigo do que foi decisão nossa.

## O que o artigo mostra

A parte teórica define o method noise, que é a diferença $u - D_h u$ entre uma imagem e a versão filtrada dela, e calcula essa diferença para três filtros locais (Teoremas 1 a 3). Depois define o NL-means, prova que ele converge para a esperança condicional do pixel dada a vizinhança (Teorema 4) e mostra que essa esperança é o estimador de menor erro quadrático (Teorema 5). Esses dois últimos são resultados teóricos e não têm o que replicar em código. Os Teoremas 1 a 3 aparecem de forma visual na Figura 4, e o Teorema 1 ainda dá para checar numericamente (Passo 12).

A parte experimental (Seção 5) compara cinco métodos:

| Sigla | Método | Seção do artigo |
|---|---|---|
| GF | Filtro gaussiano | 2.1 |
| AF | Filtro anisotrópico (média gaussiana na direção ortogonal ao gradiente) | 2.2 |
| TVF | Minimização da variação total (Rudin, Osher e Fatemi) | 2.3 |
| YNF | Filtro de vizinhança de Yaroslavsky | 2.4 |
| NL | NL-means | 3 |

E apresenta estes resultados:

| Item | Conteúdo | Imagem | Ruído |
|---|---|---|---|
| Figura 2 | Pesos do NL-means para o pixel central de seis imagens | Recortes pequenos | Não informado |
| Figura 3 | Imagem ruidosa e resultado dos cinco métodos | Textura natural | σ = 35 |
| Figura 4 | Method noise dos cinco métodos | Lena sem ruído adicionado | Parâmetros "para remover ruído de σ = 2,5" |
| Figura 5 | Imagem ruidosa e resultado dos cinco métodos | Lena, recorte do rosto | σ = 20 |
| Tabela 1 | MSE dos cinco métodos | Lena e Baboon | Não informado |

Os únicos parâmetros informados são os do NL-means: patch de 7×7, janela de busca de 21×21 e $h = 10\sigma$. O artigo também estima o custo em cerca de 49 × 441 × N² operações para uma imagem com N² pixels.

## Pontos em aberto e decisões

| Ponto em aberto | Decisão | Passo |
|---|---|---|
| A distância entre patches é soma ou média ponderada? Isso muda a escala de h | Implementar as duas; a versão principal usa a média, com h perto de σ | 5 |
| Valor de a, desvio padrão do kernel do patch | a = 1,5, o mesmo do scikit-image | 5 |
| Peso do próprio pixel na média, que pela fórmula é o maior possível | Seguir a fórmula; a variante com "peso do centro = maior peso dos vizinhos" fica como extra | 5 e 12 |
| Parâmetros dos filtros locais | Busca em grade pelo menor MSE, para cada imagem e cada σ | 6 |
| σ de cada linha da Tabela 1 | Lena com σ = 20 e Baboon com σ = 35 | 11 |
| MSE na imagem inteira ou só no recorte das figuras | Imagem inteira; o recorte fica como informação extra | 11 |
| Conversão das imagens coloridas para cinza | Luma BT.601, pelo Pillow | 2 |
| Corte em [0, 255] e arredondamento da imagem ruidosa | Nenhum dos dois; tudo em float64 | 3 |
| Bordas da imagem | Espelhamento (reflect) | 4 e 5 |
| Como o AF estima a direção do gradiente | Gradiente da imagem suavizada com desvio 1 | 4 |
| O que quer dizer ajustar os filtros "para σ = 2,5" na Figura 4 | Calibrar cada filtro para que o desvio padrão de u - D(u) seja 2,5 | 9 |
| Escala de exibição do method noise | 128 + 10·(u - D(u)), a mesma para todos os métodos | 9 |
| Qual é a "textura natural" da Figura 3 | Recorte de pelo do Baboon | 8 |

## Passo 1. Ambiente e estrutura do repositório

Qualquer Python a partir do 3.10 serve. Na raiz do repositório, crie um ambiente virtual e instale as dependências:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

No Linux ou no macOS a ativação é `source .venv/bin/activate`. Se o PowerShell recusar o script de ativação, rode antes `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

Conteúdo do `requirements.txt`:

```text
numpy>=1.26
scipy>=1.11
scikit-image>=0.22
matplotlib>=3.8
pillow>=10.0
opencv-python>=4.8
```

O OpenCV só aparece numa comparação opcional do Passo 12.

Estrutura sugerida:

```text
trabalho-final-IPI/
├── README.md
├── PASSO_A_PASSO.md
├── requirements.txt
├── .gitignore
├── imagens/              (fora do git)
├── src/
│   ├── __init__.py       (vazio)
│   ├── utils.py          leitura, ruído, MSE, PSNR e montagem de figuras
│   ├── filtros_locais.py GF, AF, TVF e YNF
│   ├── nl_means.py       NL-means e mapa de pesos
│   └── parametros.py     busca em grade e calibração do method noise
├── experimentos/
│   ├── __init__.py       (vazio)
│   ├── fig2_pesos.py
│   ├── fig3_textura.py
│   ├── fig4_method_noise.py
│   ├── fig5_lena.py
│   └── tabela1_mse.py
└── resultados/           figuras e tabelas geradas
```

Os scripts de `experimentos/` importam o código de `src/` (por exemplo, `from src.nl_means import nl_means`) e rodam a partir da raiz com `python -m experimentos.fig2_pesos`. Assim não é preciso mexer em `sys.path`. Os dois `__init__.py` vazios garantem que o Python encontre essas pastas como pacotes do projeto, mesmo que exista alguma outra biblioteca chamada `src` instalada.

O `.gitignore` deixa de fora o ambiente virtual, o cache do Python, as imagens de teste e o PDF do artigo. Imagens e PDF têm direitos autorais de terceiros e não devem ir para um repositório público.

```text
.venv/
__pycache__/
imagens/
*.pdf
```

## Passo 2. Imagens de teste

O artigo usa a Lena e o Baboon, ambas com 512×512 pixels, em tons de cinza.

O Baboon está no banco de imagens da USC-SIPI (<https://sipi.usc.edu/database/>), volume Miscellaneous, imagem 4.2.03 (Mandrill), colorida. A página do volume oferece o volume inteiro para download (`misc.zip`, uns 12 MB). Extraia e copie `4.2.03.tiff` para `imagens/baboon.tiff`.

A Lena (4.2.04) saiu desse banco: a página do volume avisa que a USC-SIPI não distribui mais a imagem. A versão 512×512 em PNG está na página do arquivo na Wikipédia, [File:Lenna (test image).png](https://en.wikipedia.org/wiki/File:Lenna_%28test_image%29.png). Salve como `imagens/lena.png`. Evite cópias em JPEG, porque os artefatos de compressão mudam o MSE.

Sobre a Lena há também uma questão de contexto. A IEEE Computer Society deixou de aceitar artigos com essa imagem a partir de 1º de abril de 2024, e a SPIE já exigia justificativa científica para usá-la desde 2019. Numa replicação o uso se justifica, porque é o único jeito de comparar com a Tabela 1. Mesmo assim, repita os experimentos numa imagem livre. A `camera` do scikit-image (`skimage.data.camera()`, 512×512 em cinza) serve, e os valores de referência do Passo 6 foram calculados nela.

O artigo não diz como as imagens coloridas viraram cinza. A função `carregar_cinza` do Passo 3 usa o `convert("L")` do Pillow, que aplica a luma da recomendação ITU-R BT.601 (0,299 R + 0,587 G + 0,114 B). Registre essa escolha no relatório.

Para a textura da Figura 3, recorte um quadrado de 128×128 do Baboon numa região que tenha só pelo, sem pedaço do focinho nem dos olhos, e anote as coordenadas.

## Passo 3. Funções básicas

```python
# src/utils.py
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
from PIL import Image


def carregar_cinza(caminho):
    """Lê a imagem, converte para cinza (luma BT.601) e devolve float64 em [0, 255]."""
    return np.asarray(Image.open(caminho).convert("L"), dtype=np.float64)


def adicionar_ruido(u, sigma, semente=0):
    """v = u + n, com n gaussiano de média zero e desvio sigma. Sem corte em [0, 255]."""
    rng = np.random.default_rng(semente)
    return u + sigma * rng.standard_normal(u.shape)


def mse(a, b):
    return float(np.mean((a - b) ** 2))


def psnr(a, b):
    return 10 * np.log10(255.0**2 / mse(a, b))


def salvar(img, caminho):
    """Só para visualização: corta em [0, 255] e grava em 8 bits."""
    Path(caminho).parent.mkdir(parents=True, exist_ok=True)
    Image.fromarray(np.clip(np.round(img), 0, 255).astype(np.uint8)).save(caminho)


def painel(imagens, titulos, linhas, colunas, caminho):
    """Monta uma figura com várias imagens, todas na escala de 0 a 255."""
    Path(caminho).parent.mkdir(parents=True, exist_ok=True)
    fig, eixos = plt.subplots(linhas, colunas, figsize=(3 * colunas, 3 * linhas))
    for ax, img, titulo in zip(np.ravel(eixos), imagens, titulos):
        ax.imshow(img, cmap="gray", vmin=0, vmax=255)
        ax.set_title(titulo)
        ax.axis("off")
    fig.tight_layout()
    fig.savefig(caminho, dpi=150)
    plt.close(fig)
```

Trabalhe sempre em float64 na faixa [0, 255]. Assim σ, h e o MSE ficam na mesma unidade do artigo, que é o nível de cinza de 8 bits. A imagem ruidosa não deve ser cortada em [0, 255] nem arredondada: o modelo do artigo é $v = u + n$, e o corte muda a distribuição do ruído perto do preto e do branco. Corte só na hora de salvar, como faz `salvar`.

Fixe sempre a semente. Sem ela, cada execução sorteia um ruído diferente e o MSE varia um pouco de uma rodada para outra.

O MSE sai em níveis de cinza ao quadrado, igual à Tabela 1. O PSNR, $10 \log_{10}(255^2/\mathrm{MSE})$, não aparece no artigo, mas facilita comparar com outros trabalhos. O MSE de 68 do NL-means na Lena equivale a 29,8 dB.

## Passo 4. Filtros locais

Todos os filtros recebem a imagem ruidosa e um parâmetro, o que simplifica a busca em grade do Passo 6.

### Filtro gaussiano (GF)

O artigo define o kernel como $G_h(x) = \frac{1}{4\pi h^2} e^{-|x|^2/(4h^2)}$ e diz que o desvio padrão dele é h. Pela fórmula, porém, a variância em cada eixo é $2h^2$. No SciPy o parâmetro é o desvio padrão s, e a relação com a notação do artigo é $s = \sqrt{2}\,h$. Como s vai ser ajustado pela busca em grade, isso só importa se você for citar o h do artigo.

```python
# src/filtros_locais.py
import numpy as np
from scipy import ndimage as ndi
from skimage.restoration import denoise_tv_chambolle


def gaussiano(v, s):
    return ndi.gaussian_filter(v, s)
```

Pelo Teorema 1, o method noise do gaussiano é proporcional ao laplaciano, $u - G_h \ast u = -h^2 \Delta u + o(h^2)$. Ele é zero nas regiões planas e grande nas bordas e texturas.

### Filtro anisotrópico (AF)

A definição do artigo é uma média gaussiana unidimensional ao longo da direção ortogonal ao gradiente, ou seja, ao longo da curva de nível que passa pelo pixel:

$$
AF_h u(x) = \int G_h(t)\, u\left(x + t\, \frac{Du(x)^{\perp}}{|Du(x)|}\right) dt
$$

com $G_h$ gaussiana 1D de variância $h^2$ e $(x, y)^{\perp} = (-y, x)$. O artigo cita Perona e Malik como origem da ideia, mas a fórmula acima é uma média direcional de um passo só, sem difusão iterativa. Implemente a fórmula.

No código, a integral vira uma soma de 25 amostras em $[-3h, 3h]$, lidas com interpolação bilinear. A direção sai do gradiente da imagem suavizada com desvio 1 (`sigma_grad`), porque o gradiente da imagem ruidosa aponta para direções aleatórias. Essa suavização não está no artigo; anote como decisão.

```python
# src/filtros_locais.py (continuação)
def anisotropico(v, h, sigma_grad=1.0, n_amostras=25):
    """Média gaussiana 1D (desvio h) ao longo da direção ortogonal ao gradiente."""
    vs = ndi.gaussian_filter(v, sigma_grad) if sigma_grad > 0 else v
    gy, gx = np.gradient(vs)                   # derivadas ao longo das linhas (y) e colunas (x)
    norma = np.hypot(gx, gy) + 1e-12
    tx, ty = -gy / norma, gx / norma           # Du⊥/|Du|, com Du = (u_x, u_y)
    H, W = v.shape
    yy, xx = np.mgrid[0:H, 0:W].astype(float)
    ts = np.linspace(-3 * h, 3 * h, n_amostras)
    g = np.exp(-ts**2 / (2 * h**2))
    g /= g.sum()
    saida = np.zeros_like(v)
    for t, gt in zip(ts, g):
        saida += gt * ndi.map_coordinates(v, [yy + t * ty, xx + t * tx],
                                          order=1, mode="reflect")
    return saida
```

Pelo Teorema 2, o method noise do AF é $-\frac{1}{2} h^2 |Du|\, \mathrm{curv}(u)$: zero nas bordas retas e grande nas bordas curvas e nas texturas.

### Variação total (TVF)

O artigo escreve o problema de Rudin, Osher e Fatemi como

$$
TVF_\lambda(v) = \arg\min_u \; TV(u) + \lambda \int |v(x) - u(x)|^2 \, dx .
$$

A função `denoise_tv_chambolle` do scikit-image resolve o mesmo problema com o algoritmo de Chambolle, mas escreve o termo de fidelidade como $\frac{\lambda'}{2}(f - u)^2$ e usa `weight` $= 1/\lambda'$. Comparando as duas formas, `weight` $= 1/(2\lambda)$ na notação do artigo. Quanto maior o `weight`, mais o filtro suaviza. Com a imagem em [0, 255], os bons valores ficam na ordem de grandeza de σ.

```python
# src/filtros_locais.py (continuação)
def variacao_total(v, peso):
    """ROF pelo algoritmo de Chambolle. peso = 1/(2*lambda) na notação do artigo."""
    return denoise_tv_chambolle(v, weight=peso)
```

### Filtro de Yaroslavsky (YNF)

Equação (2) do artigo: a média dos pixels dentro do disco $B_\rho(x)$, cada um pesado pela semelhança do nível de cinza com o do pixel central.

$$
YNF_{h,\rho}\, u(x) = \frac{1}{C(x)} \int_{B_\rho(x)} u(y)\, e^{-|u(y) - u(x)|^2/h^2} \, dy
$$

```python
# src/filtros_locais.py (continuação)
def yaroslavsky(v, h, rho):
    """Média no disco de raio rho com peso exp(-|v(y) - v(x)|^2 / h^2)."""
    H, W = v.shape
    vp = np.pad(v, rho, mode="reflect")
    soma = np.zeros_like(v)
    soma_pesos = np.zeros_like(v)
    for dy in range(-rho, rho + 1):
        for dx in range(-rho, rho + 1):
            if dy * dy + dx * dx > rho * rho:
                continue
            viz = vp[rho + dy:rho + dy + H, rho + dx:rho + dx + W]
            w = np.exp(-((viz - v) ** 2) / h**2)
            soma += w * viz
            soma_pesos += w
    return soma / soma_pesos
```

O artigo comenta que os filtros SUSAN e bilateral trocam o disco por um peso gaussiano na distância espacial e que, na prática, não há diferença. Por isso só o de Yaroslavsky entra nos experimentos. Faça o mesmo.

## Passo 5. NL-means

Na forma discreta da Seção 3, o valor filtrado do pixel i é

$$
NL[v](i) = \sum_{j} w(i,j)\, v(j), \qquad
w(i,j) = \frac{1}{Z(i)} \exp\left(-\frac{\lVert v(N_i) - v(N_j) \rVert_{2,a}^2}{h^2}\right),
$$

em que $Z(i)$ é a soma dos exponenciais (para os pesos somarem 1), $N_i$ é o patch 7×7 centrado em i e a distância é a diferença quadrática ponderada por um kernel gaussiano $G_a$ de desvio a:

$$
\lVert v(N_i) - v(N_j) \rVert_{2,a}^2 = \sum_{k} G_a(k)\, \big(v(i + k) - v(j + k)\big)^2 ,
$$

com k percorrendo os 49 deslocamentos do patch. Na prática, j percorre só a janela de busca de 21×21 centrada em i.

Implementar isso pixel a pixel, com laços aninhados em Python puro (linha, coluna, janela de busca e patch), leva de dezenas de minutos a horas numa imagem de 512×512. O jeito rápido é inverter a ordem dos laços: percorrer os 440 deslocamentos (dy, dx) da janela e, para cada um, calcular a distância de todos os pixels de uma vez. Com o deslocamento fixo, a distância de patch de todos os pixels é a imagem $(v - v_{\text{deslocada}})^2$ convoluída com o kernel gaussiano, e como a gaussiana é separável, isso vira duas convoluções 1D. O resultado é idêntico ao da versão pixel a pixel. No computador em que os testes foram feitos, uma imagem 512×512 levou cerca de 6 segundos.

```python
# src/nl_means.py
import numpy as np
from scipy import ndimage as ndi


def kernel_1d(f, a, normalizar=True):
    x = np.arange(-f, f + 1)
    g = np.exp(-x**2 / (2 * a**2))
    return g / g.sum() if normalizar else g


def nl_means(v, h, f=3, t=10, a=1.5, normalizar=True, peso_centro="artigo"):
    """NL-means com patch (2f+1)x(2f+1) e janela de busca (2t+1)x(2t+1).

    normalizar=True: distância = média ponderada (kernel 2D com soma 1).
    normalizar=False: distância = soma ponderada (kernel com pico 1).
    peso_centro="artigo" dá peso exp(0) = 1 ao próprio pixel;
    peso_centro="max" usa o maior peso entre os vizinhos.
    """
    g = kernel_1d(f, a, normalizar)            # o kernel 2D é o produto externo de g com g
    H, W = v.shape
    vp = np.pad(v, t + f, mode="reflect")
    centro = vp[t:t + H + 2 * f, t:t + W + 2 * f]
    soma = np.zeros_like(v)
    soma_pesos = np.zeros_like(v)
    w_max = np.zeros_like(v)
    for dy in range(-t, t + 1):
        for dx in range(-t, t + 1):
            if dy == 0 and dx == 0:
                continue
            viz = vp[t + dy:t + dy + H + 2 * f, t + dx:t + dx + W + 2 * f]
            d2 = ndi.correlate1d((centro - viz) ** 2, g, axis=0)
            d2 = ndi.correlate1d(d2, g, axis=1)[f:f + H, f:f + W]
            w = np.exp(-d2 / h**2)
            soma += w * viz[f:f + H, f:f + W]
            soma_pesos += w
            np.maximum(w_max, w, out=w_max)
    w_c = 1.0 if peso_centro == "artigo" else w_max
    return (soma + w_c * v) / (soma_pesos + w_c)
```

### 5.1. A escala de h

O artigo manda usar $h = 10\sigma$, mas não diz se a distância entre patches é uma soma (kernel com pico 1) ou uma média ponderada (kernel com soma 1). Isso muda tudo. Com kernel uniforme 7×7, por exemplo, a soma é 49 vezes a média, e o mesmo h produz filtros completamente diferentes.

A equação da Seção 3, $E\lVert v(N_i) - v(N_j)\rVert_{2,a}^2 = \lVert u(N_i) - u(N_j)\rVert_{2,a}^2 + 2\sigma^2$, só vale com kernel de soma 1. Já o valor $h = 10\sigma$ só dá resultado razoável com a soma. As duas coisas não fecham juntas. O teste abaixo foi feito na `camera` com σ = 20 e semente 0:

| Distância | h | MSE |
|---|---|---|
| Nenhum filtro (imagem ruidosa) | - | 400,9 |
| Média ponderada, a = 1,5 | 0,5σ | 323,5 |
| Média ponderada, a = 1,5 | 0,75σ | 102,6 |
| Média ponderada, a = 1,5 | σ | 68,4 |
| Média ponderada, a = 1,5 | 1,25σ | 70,9 |
| Média ponderada, a = 1,5 | 1,5σ | 80,1 |
| Média ponderada, a = 1,5 | 2σ | 102,5 |
| Média ponderada, a = 1,5 | 10σ | 378,4 |
| Soma simples nos 49 pixels | 10σ | 95,6 |
| Soma com kernel gaussiano de pico 1, a = 1,5 | 10σ | 136,3 |

Com a média ponderada e h = 10σ, o filtro praticamente vira uma média de todos os pixels da janela, e o MSE quase volta ao da imagem ruidosa. Com σ = 35 o padrão se repete: com a média, o melhor h fica entre σ e 1,2σ (MSE de 115), e a soma com h = 10σ dá 159,8.

A versão principal deste trabalho usa a média ponderada, que é a forma coerente com a equação do próprio artigo e a mesma escala do scikit-image e do OpenCV, onde h fica perto de σ. O h sai da busca em grade do Passo 6. A versão literal, com soma simples nos 49 pixels e h = 10σ, entra como uma coluna a mais na Tabela 1. Com a função acima ela é `nl_means(v, 10 * sigma, a=1e6, normalizar=False)`: com a muito grande, o kernel vira uniforme.

### 5.2. Validação contra o scikit-image

Antes de gerar qualquer figura, compare a sua implementação com a do scikit-image no modo clássico (`fast_mode=False`), que usa kernel gaussiano normalizado com desvio (7 - 1)/4 = 1,5. É daí que vem o a = 1,5.

```python
# validação do NL-means (rodar da raiz do repositório)
import numpy as np
from skimage import data
from skimage.restoration import denoise_nl_means
from src.nl_means import nl_means
from src.utils import adicionar_ruido

u = data.camera().astype(np.float64)
v = adicionar_ruido(u, 20, semente=0)
meu = nl_means(v, h=20)
ref = denoise_nl_means(v, patch_size=7, patch_distance=10, h=20, sigma=0,
                       fast_mode=False, preserve_range=True)
miolo = (slice(32, -32), slice(32, -32))
print(np.abs(meu - ref)[miolo].mean())
```

A diferença média esperada fica em torno de 0,13 nível de cinza. Ela não é zero por dois motivos. O scikit-image zera os pesos cuja distância passa de 5h² (peso menor que $e^{-5}$), e trata a janela de busca perto das bordas de outro jeito. Por isso a comparação ignora 32 pixels de cada borda. Se a diferença média passar de 1, tem erro na implementação.

### 5.3. Peso do próprio pixel

Pela fórmula, o pixel i entra na própria média com distância zero e peso $e^0 = 1$, o maior possível. Com h pequeno, isso faz o filtro manter o ruído. A implementação em MATLAB de Manjón-Herrera e Buades (2006) dá ao pixel central o maior peso entre os vizinhos, e é isso que `peso_centro="max"` faz. Na replicação principal, siga o artigo. Na `camera` com σ = 20 e h = σ, a variante baixa o MSE de 68,4 para 66,5.

## Passo 6. Escolha dos parâmetros

O artigo não conta como escolheu os parâmetros dos filtros locais. A comparação mais justa é dar a cada método o melhor parâmetro possível, aquele de menor MSE contra a imagem limpa. Isso só é possível em experimento controlado, em que a imagem sem ruído é conhecida, e costuma ser chamado de ajuste por oráculo. Faça a busca para cada imagem e cada σ com a semente 0 e reaproveite os parâmetros nas outras sementes.

```python
# src/parametros.py
import numpy as np
from src.utils import mse


def melhor_parametro(filtro, v, u, grade):
    """Testa cada valor da grade e devolve (menor MSE, parâmetro)."""
    return min((mse(filtro(v, p), u), p) for p in grade)
```

```python
# trecho de experimentos/tabela1_mse.py
import numpy as np
from skimage import data
from src.utils import adicionar_ruido
from src.filtros_locais import gaussiano, anisotropico, variacao_total, yaroslavsky
from src.nl_means import nl_means
from src.parametros import melhor_parametro


def grades(sigma):
    return {
        "GF": (gaussiano, [0.5, 0.75, 1.0, 1.25, 1.5, 2.0, 2.5, 3.0]),
        "AF": (anisotropico, [0.5, 1.0, 1.5, 2.0, 2.5, 3.0]),
        "TVF": (variacao_total, [k * sigma for k in [0.25, 0.5, 0.75, 1.0, 1.5, 2.0]]),
        "YNF": (lambda v, p: yaroslavsky(v, p[1], p[0]),
                [(rho, k * sigma) for rho in [2, 3, 4, 5] for k in [1, 2, 3, 4, 5]]),
        "NL": (nl_means, [k * sigma for k in [0.6, 0.8, 1.0, 1.2, 1.5]]),
    }


u = data.camera().astype(np.float64)       # troque pela Lena ou pelo Baboon
sigma = 20
v = adicionar_ruido(u, sigma, semente=0)
for nome, (filtro, grade) in grades(sigma).items():
    erro, p = melhor_parametro(filtro, v, u, grade)
    print(f"{nome}: parâmetro {p}, MSE {erro:.1f}")
```

Se o melhor valor cair na ponta da grade, estenda a grade naquela direção. Para uma imagem 512×512 e um valor de σ, a busca inteira levou menos de um minuto, quase tudo no NL-means.

Valores de referência para conferir a implementação (`camera`, σ = 20, semente 0, código acima):

| Método | Melhor parâmetro | MSE |
|---|---|---|
| Imagem ruidosa | - | 400,9 |
| GF | s = 0,75 | 101,4 |
| AF | h = 1,5 | 102,6 |
| TVF | weight = 15 | 69,5 |
| YNF | ρ = 3, h = 60 | 81,0 |
| NL (média ponderada, a = 1,5) | h = 20 | 68,4 |
| NL literal (soma nos 49 pixels) | h = 200 | 95,6 |

Se os seus números ficarem longe desses, revise o código antes de seguir. Note que na `camera` o TVF quase empata com o NL-means. É uma imagem com muitas regiões planas, que é onde a variação total vai bem. No artigo, a vantagem do NL-means é grande na Lena e menor no Baboon; veja se isso se repete.

## Passo 7. Figura 2: mapa de pesos

A Figura 2 mostra, para um pixel de cada imagem, o peso que o NL-means dá a todos os outros pixels (branco = 1, preto = 0). A função abaixo calcula esses pesos contra a imagem inteira, sem limitar à janela de busca, como na figura. O próprio pixel fica com zero, para não dominar a escala, e o resto é dividido pelo maior peso.

```python
# src/nl_means.py (continuação)
def mapa_de_pesos(v, i, j, h, f=3, a=1.5, normalizar=True):
    """Peso entre o pixel (i, j) e cada pixel da imagem, dividido pelo maior peso."""
    g = kernel_1d(f, a, normalizar)
    K = np.outer(g, g)
    H, W = v.shape
    vp = np.pad(v, f, mode="reflect")
    P = vp[i:i + 2 * f + 1, j:j + 2 * f + 1]  # patch centrado em (i, j)
    d2 = np.zeros_like(v)
    for p in range(2 * f + 1):
        for q in range(2 * f + 1):
            d2 += K[p, q] * (vp[p:p + H, q:q + W] - P[p, q]) ** 2
    w = np.exp(-d2 / h**2)
    w[i, j] = 0
    return w / w.max()
```

Monte seis imagens pequenas (algo entre 64×64 e 96×96) que cubram os casos da figura:

1. Região plana, recortada de uma foto (céu, parede).
2. Borda reta: metade escura, metade clara.
3. Borda curva: um disco claro sobre fundo escuro.
4. Textura irregular, recortada de uma foto.
5. Padrão periódico, como os tijolos da figura (código abaixo).
6. Várias linhas diagonais paralelas, para mostrar pesos altos em pixels distantes.

```python
# trecho de experimentos/fig2_pesos.py
import numpy as np
from src.utils import adicionar_ruido, painel
from src.nl_means import mapa_de_pesos


def tijolos(n=64, altura=8, largura=16, claro=200.0, escuro=60.0):
    img = np.full((n, n), claro)
    img[::altura, :] = escuro                          # juntas horizontais
    for fiada, i0 in enumerate(range(0, n, altura)):
        inicio = 0 if fiada % 2 == 0 else largura // 2
        img[i0:i0 + altura, inicio::largura] = escuro  # juntas verticais alternadas
    return img


v = adicionar_ruido(tijolos(96), 10, semente=0)
w = mapa_de_pesos(v, 52, 56, h=10)            # pixel no meio de um tijolo
centro = (slice(16, 80), slice(16, 80))
painel([v[centro], 255 * w[centro]], ["imagem", "pesos"], 1, 2,
       "resultados/fig2_tijolos.png")
```

A imagem é gerada com 96×96 e só o centro de 64×64 é exibido porque, perto da borda, o espelhamento cria tijolos "mais altos" que não existem, e qualquer patch claro ali ganha peso alto. Faça o mesmo nas outras imagens sintéticas.

O artigo não informa o ruído nem o h dessa figura. Com σ = 10 e h = σ (distância por média) os mapas ficam legíveis. O esperado: na região plana, os pesos se espalham pela região toda; nas bordas, ficam ao longo da própria borda; no padrão periódico, aparecem pontos na mesma posição de cada tijolo; nas linhas diagonais, os pesos aparecem em várias linhas, inclusive longe do pixel. Marque o pixel escolhido na imagem da esquerda, como no artigo.

## Passo 8. Figura 3: textura com σ = 35

1. Use o recorte de pelo do Baboon (Passo 2).
2. Gere `v = adicionar_ruido(textura, 35, semente=0)`.
3. Escolha o parâmetro de cada método com `melhor_parametro` nesse recorte.
4. Monte uma linha com seis painéis, na ordem do artigo: ruidosa, GF, AF, TVF, YNF e NL, todos com a mesma escala de cinza (a função `painel` já faz isso).

Textura com padrão que se repete é o caso mais favorável ao NL-means, porque cada patch tem muitos parecidos na janela de busca. No artigo, os filtros locais apagam boa parte do pelo e o NL-means mantém mais detalhe. Compare.

## Passo 9. Figura 4: method noise

Aqui não se adiciona ruído. Cada filtro é aplicado à Lena original, e a figura mostra $u - D_h(u)$. O artigo diz que os parâmetros foram fixados "para remover um ruído de desvio 2,5", sem explicar como. A leitura adotada: calibrar cada filtro para que o desvio padrão de $u - D(u)$ seja 2,5. Assim todos tiram a mesma quantidade de energia da imagem, e a figura compara só o que cada um tira.

A alternativa seria pegar o parâmetro de menor MSE para a Lena com ruído de σ = 2,5 e aplicá-lo à Lena limpa. Isso não funciona bem: com ruído tão fraco, o melhor GF é quase a identidade, e o method noise dele sai quase vazio. Na `camera`, o melhor desvio do GF para σ = 2,5 ficou em 0,3 ou menos, com MSE praticamente igual ao da imagem ruidosa (6,1 contra 6,3).

A calibração é uma bissecção em escala logarítmica, que só exige que o filtro suavize mais conforme o parâmetro cresce (vale para os cinco):

```python
# src/parametros.py (continuação)
def calibrar_method_noise(filtro, u, lo, hi, alvo=2.5, iteracoes=14):
    """Bissecção até o desvio padrão de u - D(u) ficar igual a alvo."""
    for _ in range(iteracoes):
        meio = np.sqrt(lo * hi)
        if np.std(u - filtro(u, meio)) < alvo:
            lo = meio
        else:
            hi = meio
    return np.sqrt(lo * hi)
```

```python
# trecho de experimentos/fig4_method_noise.py
from src.utils import carregar_cinza, salvar
from src.filtros_locais import gaussiano, anisotropico, variacao_total, yaroslavsky
from src.nl_means import nl_means
from src.parametros import calibrar_method_noise

u = carregar_cinza("imagens/lena.png")         # sem ruído adicionado
faixas = {
    "GF": (gaussiano, 0.05, 5),
    "AF": (anisotropico, 0.05, 5),
    "TVF": (variacao_total, 0.01, 100),
    "YNF": (lambda x, h: yaroslavsky(x, h, 3), 0.1, 200),
    "NL": (nl_means, 0.1, 100),
}
for nome, (filtro, lo, hi) in faixas.items():
    p = calibrar_method_noise(filtro, u, lo, hi)
    mn = u - filtro(u, p)
    print(f"{nome}: parâmetro {p:.3f}, desvio de u - D(u) = {mn.std():.2f}")
    salvar(128 + 10 * mn, f"resultados/fig4_{nome}.png")
```

Na imagem inteira, a calibração do NL-means leva cerca de um minuto e meio (14 execuções); os outros filtros terminam em segundos. Calibre na imagem inteira e recorte só para exibir, pegando o olho e a aba do chapéu como no artigo.

Para exibir, use a mesma escala em todos os métodos: 128 + 10·(u - D(u)), cortado em [0, 255]. Normalizar cada imagem pelo próprio mínimo e máximo esconderia a diferença de intensidade entre eles.

O esperado, e foi o que apareceu no teste com a `camera`: GF e AF com as bordas bem marcadas, TVF e YNF com bordas e texturas, e o NL com algo bem mais parecido com ruído, com poucas bordas visíveis. Isso confere com os Teoremas 1 a 3.

## Passo 10. Figura 5: Lena com σ = 20

1. Gere `v = adicionar_ruido(lena, 20, semente=0)`.
2. Filtre a imagem inteira, 512×512, com os parâmetros escolhidos no Passo 6 para a Lena com σ = 20. Filtrar só o recorte criaria efeito de borda.
3. Recorte para exibir a mesma região da Figura 4 (olho e aba do chapéu) e anote as coordenadas.
4. Monte a grade 2×3 do artigo: ruidosa, GF e AF na primeira linha; TVF, YNF e NL na segunda.

Compare com a Figura 4. O que cada método apaga aqui deve coincidir com as estruturas que aparecem no method noise dele, e o artigo chama atenção justamente para isso.

## Passo 11. Tabela 1

O artigo diz só que a tabela traz o MSE "dos experimentos de remoção de ruído dados no artigo". Para a Lena, o experimento é o da Figura 5, com σ = 20. Para o Baboon não há figura, mas dá para deduzir. O MSE do GF no Baboon é 507, maior que 400, que é o MSE da própria imagem ruidosa com σ = 20. Um GF com parâmetro bem ajustado nunca fica pior que a imagem ruidosa (com desvio perto de zero ele vira a identidade), então o σ do Baboon tem que ser maior que 22,5. A textura da Figura 3, com σ = 35, parece um recorte do pelo do Baboon. Daí a escolha de σ = 35. Explique esse raciocínio no relatório.

Protocolo:

1. Imagens inteiras, 512×512.
2. Cinco sementes (0 a 4), com os parâmetros escolhidos na semente 0.
3. Para cada método, média e desvio padrão do MSE nas cinco sementes, mais o PSNR.
4. Uma coluna a mais para o NL-means literal (soma nos 49 pixels, h = 10σ).
5. Opcional: o MSE também no recorte usado nas figuras.

Modelo da tabela:

| Imagem | Fonte | GF | AF | TVF | YNF | NL | NL literal |
|---|---|---|---|---|---|---|---|
| Lena (σ = 20) | Artigo | 120 | 114 | 110 | 129 | 68 | - |
| Lena (σ = 20) | Replicação | | | | | | |
| Baboon (σ = 35) | Artigo | 507 | 418 | 365 | 381 | 292 | - |
| Baboon (σ = 35) | Replicação | | | | | | |
| Camera (σ = 20) | Replicação | | | | | | |

Compare mais a ordem dos métodos e a distância entre eles do que os valores exatos. No artigo, o NL-means vence nas duas imagens, com folga maior na Lena (68 contra 110 do segundo colocado) do que no Baboon (292 contra 365). Diferença nos valores absolutos é esperada, porque a versão da imagem, a conversão para cinza, o sorteio do ruído e os parâmetros dos filtros locais não são os mesmos do artigo.

## Passo 12. Experimentos extras

Se sobrar tempo, estes acrescentam bastante ao relatório. O primeiro é o que mais ajuda a explicar as diferenças em relação ao artigo.

1. Curva de MSE em função de h/σ, para as duas formas de distância, marcando o ponto h = 10σ. Ela mostra de forma direta o problema de escala do Passo 5.1.
2. Tamanho do patch e da janela de busca: patches de 3×3, 5×5, 7×7 e 9×9, janelas de 11×11, 21×21 e 35×35, com MSE e tempo de execução. O artigo justifica o 7×7 dizendo que ele é grande o bastante para resistir ao ruído e pequeno o bastante para preservar detalhes finos.
3. Peso do pixel central com `peso_centro="max"` (Passo 5.3).
4. Subtrair a variância do ruído da distância, $w = \exp(-\max(d^2 - 2\sigma^2, 0)/h^2)$. Isso não está no artigo de 2005; aparece na descrição do NL-means que os mesmos autores publicaram no IPOL em 2011.
5. Comparação com bibliotecas: `skimage.restoration.denoise_nl_means` (modos rápido e clássico) e `cv2.fastNlMeansDenoising(v8, None, h, 7, 21)`. O OpenCV exige imagem uint8, então a imagem ruidosa precisa ser cortada e arredondada antes. Na `camera` com σ = 20, o OpenCV com h = 20 deu MSE de 76,4.
6. Checagem da equação da Seção 3: sorteie pares de patches e compare a média de (distância na imagem ruidosa - distância na imagem limpa) com 2σ². Na `camera` com σ = 20, deu 802,8 contra 800.
7. Checagem do Teorema 1: a correlação entre $u - G \ast u$ e $-\Delta u$ (laplaciano com `ndi.laplace` sobre a imagem levemente suavizada) passou de 0,98 na `camera`.

## Passo 13. Relatório e apresentação

Uma estrutura que funciona para replicação:

1. Introdução: o problema de remoção de ruído e o que o artigo propõe.
2. Método: method noise, os filtros locais e o NL-means, com as fórmulas.
3. Implementação: a tabela de pontos em aberto, a validação contra o scikit-image e os tempos de execução.
4. Resultados: as suas figuras ao lado das do artigo, na mesma ordem de painéis, e a Tabela 1 com as duas fontes.
5. Discussão: o que bateu, o que não bateu e a causa provável de cada diferença.
6. Conclusão.

Colocar as figuras lado a lado, com os mesmos recortes, facilita muito a vida de quem corrige.

## Referências

1. A. Buades, B. Coll e J.-M. Morel. A non-local algorithm for image denoising. CVPR 2005, vol. 2, p. 60-65. <https://doi.org/10.1109/CVPR.2005.38>
2. A. Buades, B. Coll e J.-M. Morel. A review of image denoising algorithms, with a new one. Multiscale Modeling & Simulation, 4(2):490-530, 2005. <https://doi.org/10.1137/040616024> (versão longa do artigo, útil para tirar dúvidas)
3. A. Buades, B. Coll e J.-M. Morel. Non-Local Means Denoising. Image Processing On Line, 1:208-212, 2011. <https://doi.org/10.5201/ipol.2011.bcm_nlm>
4. L. Rudin, S. Osher e E. Fatemi. Nonlinear total variation based noise removal algorithms. Physica D, 60:259-268, 1992.
5. A. Chambolle. An algorithm for total variation minimization and applications. Journal of Mathematical Imaging and Vision, 20:89-97, 2004.
6. L. Yaroslavsky. Digital Picture Processing: An Introduction. Springer, 1985.
7. Documentação do scikit-image, módulo `skimage.restoration`. <https://scikit-image.org/docs/stable/api/skimage.restoration.html>
8. USC-SIPI Image Database. <https://sipi.usc.edu/database/>
9. 404 Media, reportagem sobre a decisão da IEEE a respeito da imagem da Lena (2024). <https://www.404media.co/lena-test-image-ieee-policy/>
