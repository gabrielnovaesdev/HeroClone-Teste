<div align="center">

<img src=".github/readme/banner.svg" alt="Hero Clone: estudo de movimento em WebGL" width="100%">

<br>

<p><b>Estudo de movimento em WebGL.</b> A primeira seção de um site de estúdio 3D refeita do zero, medindo o original quadro a quadro até o movimento bater.</p>

<a href="https://gabrielnovaesdev.github.io/HeroClone-Teste/"><img src="https://img.shields.io/badge/ver_ao_vivo-gabrielnovaesdev.github.io/HeroClone--Teste-2b3cff?style=for-the-badge&labelColor=0b0b0c" alt="Ver o site ao vivo"></a>

<img src="https://img.shields.io/badge/three.js-r158-1a1a1c?style=for-the-badge&labelColor=0b0b0c&logo=threedotjs&logoColor=2b3cff" alt="three.js r158">
<img src="https://img.shields.io/badge/WebGL-1a1a1c?style=for-the-badge&logo=webgl&logoColor=2b3cff" alt="WebGL">
<img src="https://img.shields.io/badge/JavaScript-1a1a1c?style=for-the-badge&logo=javascript&logoColor=2b3cff" alt="JavaScript">
<img src="https://img.shields.io/badge/Física-própria-1a1a1c?style=for-the-badge&labelColor=0b0b0c" alt="Física própria">

<br>

<sub>

**[Sobre](#-sobre)** &nbsp;·&nbsp; **[Destaques](#-destaques)** &nbsp;·&nbsp; **[Resultado](#-resultado)** &nbsp;·&nbsp; **[Estrutura](#-estrutura)** &nbsp;·&nbsp; **[Rodando localmente](#-rodando-localmente)**

</sub>

</div>

<br>

<a href="https://gabrielnovaesdev.github.io/HeroClone-Teste/"><img src=".github/readme/preview.webp" alt="Quatro quadros do clone: peças 3D em branco, preto e azul em queda e girando" width="100%"></a>

<br>

## ◆ Sobre

Um teste de reconstrução: refazer, do zero, a primeira seção (hero) de um site de estúdio 3D, **medindo o original e iterando até o movimento bater**. A abertura, a interface, as peças 3D em queda e a reação ao mouse foram comparadas quadro a quadro com gravações da referência.

> **Projeto de estudo, sem fins comerciais e sem vínculo com o estúdio original.** Nada foi copiado: modelos 3D, shaders, fonte e logo são diferentes. A geometria é gerada por código, a fonte é a Inter Tight e o logo é texto. Todo o código é novo.

## ◆ Destaques

- **Peças geradas por código:** cada peça vem de um campo de distância (SDF) transformado em malha com *surface nets*, sem nenhum arquivo 3D
- **Física própria:** corpos rígidos que colidem entre si, giram em repouso e fogem do cursor, que funciona como um raio na cena
- **Rastro do mouse:** um campo de velocidade em ¼ da resolução pinta o movimento do cursor sobre a cena
- **Abertura fiel:** carregamento, contador e janelas em "L" com a mesma duração do original
- **Medido, não estimado:** os números da física foram calibrados reproduzindo a trajetória de mouse gravada na referência

## ◆ Resultado

| Medida | Clone | Referência |
| --- | --- | --- |
| Diferença por quadro na abertura e na interface | 0,2 a 2 % | — |
| Atraso de tempo na abertura | 0 s | — |
| Tamanho das peças em repouso | 2,56 | 2,55 |
| Retorno após uma varredura do mouse | 1,94 s | 1,90 s |
| Deslocamento com o mouse lento | 0,84 | 0,81 |

Detalhes e limites em [`docs/report.md`](docs/report.md) e [`docs/spec.md`](docs/spec.md).

<img src="docs/motion-final.png" alt="Comparação quadro a quadro: referência à esquerda e clone à direita" width="100%">

<sub>Referência à esquerda, clone à direita, nos mesmos instantes.</sub>

## ◆ Estrutura

| Arquivo | Função |
| --- | --- |
| `index.html`, `main.js` | Layout, abertura (carregamento, contador e janelas em "L") e revelação da página |
| `world.js` | Cena 3D, materiais, oclusão entre peças e composição final |
| `jack.js` | Peça gerada por campo de distância (SDF) e *surface nets* |
| `physics.js` | Corpos rígidos (esferas), cursor como raio e giro em repouso |
| `paint.js` | Rastro do mouse (campo de velocidade em ¼ da resolução) |

## ◆ Rodando localmente

```bash
node serve.mjs   # http://127.0.0.1:5173/
```

Precisa de internet, porque o three.js r158 e a fonte Inter Tight vêm de CDN. O layout é fixo em 1440×900. Use `?t=3300` na URL para congelar a abertura em um milissegundo.

<br>

---

<div align="center">

<sub>Feito por <a href="https://github.com/gabrielnovaesdev"><b>Gabriel Novaes</b></a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/gabrielnovaesdev">LinkedIn</a> &nbsp;·&nbsp; <a href="https://www.instagram.com/gb__novaes/">Instagram</a> &nbsp;·&nbsp; <a href="https://gabrielnovaesdev.github.io/portfolio/">Portfólio</a></sub>

</div>
