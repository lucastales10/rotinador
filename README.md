<p align="center">
  <img src="docs/images/logo.png" alt="Logo do Rotinador" width="160">
</p>

# Rotinador

Planejador de rotina semanal em uma única página, feito com HTML, CSS e JavaScript puros. Você escolhe uma categoria para cada horário da semana, vê quantas horas dedica a cada atividade e exporta tudo em PDF.

<p align="center">
  <img src="docs/images/tela.png" alt="Tela do Rotinador">
</p>

## Funcionalidades

- **Grade semanal:** de segunda a domingo, das 06:00 às 23:00, com uma lista de categorias em cada horário.
- **6 categorias coloridas:** Trabalho, Treino, Estudo, Refeição, Lazer e Locomoção.
- **Seleção de vários horários:** arraste sobre a grade, clique em horários soltos ou clique em um dia ou horário para marcar a coluna ou a linha inteira. Depois aplique uma categoria de uma vez pela barra que aparece embaixo.
- **Resumo automático:** barras com as horas de cada categoria e o total de horas ainda sem categoria.
- **Exportar em PDF:** gera um arquivo A4 em paisagem com a grade colorida e a legenda de horas.
- **Salvamento automático:** a rotina fica guardada no navegador (`localStorage`), sem conta e sem servidor.
- **Tema claro e escuro:** acompanha a preferência do sistema.
- **Responsivo:** a grade rola na horizontal em telas pequenas e respeita as áreas seguras de celulares.

## Como usar

### Direto no navegador

1. Baixe o arquivo `index.html` (ou clone o repositório).
2. Abra o arquivo com dois cliques no seu navegador.

Não há dependências para instalar nem etapa de build.

```bash
git clone https://github.com/SEU-USUARIO/rotinador.git
cd rotinador
# abra o index.html no navegador
```

> A exportação em PDF carrega a biblioteca jsPDF por CDN, então precisa de conexão com a internet. O restante funciona offline.

## Guia rápido

| Ação | Como fazer |
| --- | --- |
| Definir um horário | Clique na célula e escolha a categoria |
| Selecionar vários | Clique em **Selecionar vários** e arraste sobre a grade |
| Marcar horários soltos | No modo de seleção, clique em cada célula |
| Marcar um dia ou horário inteiro | No modo de seleção, clique no nome do dia ou no horário |
| Aplicar a categoria | Escolha a categoria na barra que aparece embaixo |
| Limpar os horários marcados | **Limpar horários** na barra de seleção (apaga a categoria deles) |
| Desfazer a marcação | **Desmarcar** na barra de seleção (não altera a rotina) |
| Sair do modo de seleção | **Sair da seleção**, tecla `Esc` ou clique fora da tabela |
| Apagar tudo | **Limpar tudo** (pede uma segunda confirmação) |
| Exportar | **Exportar em PDF** |

## Personalização

Tudo fica no próprio arquivo, na seção `<script>`:

```js
// Categorias e cores (nome, cor em hexadecimal de 6 dígitos)
const CATS = [["Trabalho", "#d8d6ea"], ["Treino", "#eeb59a"], /* ... */];

// Intervalo de horários exibidos
const H0 = 6, H1 = 23;

// Chave usada para salvar no navegador
const KEY = "rotina-semanal-v1";
```

- Para **adicionar uma categoria**, inclua um novo par `["Nome", "#cor"]` em `CATS`. Ela aparece na lista de horários, no resumo, na barra de seleção e no PDF. Use cores com 6 dígitos (`#rrggbb`), pois o código acrescenta transparência a elas.
- Para **mudar o intervalo de horas**, altere `H0` (primeira hora) e `H1` (última hora).
- Para **trocar as cores do tema**, edite as variáveis CSS no `<style>`, como `--accent`, `--bg1` a `--bg4` e `--glass`. Há um bloco para o tema claro e outro para o escuro.

> Se você mudar o intervalo de horas, o PDF pode precisar de ajuste de altura. Ele foi dimensionado para 18 linhas em uma página A4 em paisagem.

## Tecnologias

- HTML, CSS e JavaScript, sem frameworks
- [jsPDF](https://github.com/parallax/jsPDF) para gerar o PDF
- `localStorage` para guardar a rotina no navegador

## Limitações

- Os dados ficam só no navegador em que você usou. Eles não sincronizam entre aparelhos, e limpar os dados do navegador apaga a rotina.
- Cada linha da grade vale 1 hora.
- A rotina é única e semanal: não há várias rotinas salvas nem datas específicas.
- A seleção por arraste em telas de toque ainda não foi testada de forma extensiva.

## Estrutura do projeto

```
rotinador/
├── docs/
├── index.html         # página completa: estrutura, estilos e lógica
├── LICENSE            # GNU GPL v3.0
└── README.md
```

## Licença

Este projeto é distribuído sob a licença [GNU GPL v3.0](LICENSE). Você pode usar, estudar, modificar e redistribuir o código, desde que as versões modificadas continuem sob a mesma licença.