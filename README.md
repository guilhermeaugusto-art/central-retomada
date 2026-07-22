# Central da Retomada

Ferramenta de inteligência comercial da ClubPetro para a retomada de leads
perdidos: o vendedor escolhe a família da perda, a etapa da cadência e a
versão da mensagem, preenche os campos uma vez e copia a mensagem pronta
pro WhatsApp. Par operacional da
[Máquina Anti-Perda](https://github.com/guilhermeaugusto-art/maquina-anti-perda)
(repo privado).

**Link público (GitHub Pages):**
https://guilhermeaugusto-art.github.io/central-retomada/

## Deep links (pra usar nas tarefas do Kommo)

A página aceita parâmetros na URL e já abre o montador na família certa:

| Link | Abre em |
|---|---|
| `?fam=valor` | Segmentação Valor |
| `?fam=dinheiro` | Segmentação Dinheiro |
| `?fam=mudanca` | Segmentação Mudança |
| `?fam=espera` | Segmentação Espera |
| `?fam=indicacao` | Pedido de indicação |

Opcionalmente, `&etapa=` seleciona a etapa da cadência:
`d2` (reabertura) · `d7` (convite Raio-X) · `lig` (ligação de contexto) ·
`d25` (proposta final) · `lib` (envio de conteúdo) · `tri` (novidades do
trimestre, só Espera) · `gat` (gatilho, só Espera) · `ped` (indicação).

Exemplo: `.../central-retomada/?fam=dinheiro&etapa=d25` abre direto na
proposta final da família Dinheiro.

## Como funciona

- Página única, sem backend: `index.html` com HTML + CSS + JS puro.
- Os campos preenchidos ([nome], [posto], [dia]...) ficam salvos no
  `localStorage` do navegador de quem usa — valem pro documento inteiro.
- `noindex` ligado: quem tem o link acessa, mas a página não entra no Google.

## Como atualizar

Edite o `index.html` (as mensagens vivem no objeto `MSGS` no fim do
arquivo), commit e push na `main`. O GitHub Pages republica sozinho em
~1 minuto, no mesmo link.
