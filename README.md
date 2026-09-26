# Agente de impressão AEX (Windows)

Programa que roda em segundo plano no Windows e imprime o cupom no instante em
que o pedido é fechado no [AEX](https://aexwhats.app), sem ninguém precisar
deixar o navegador aberto.

## Baixar

**[Baixar o instalador (.zip)](https://github.com/atoslins/aex-impressor/releases/latest/download/AgenteImpressaoAEX.zip)**

Versões anteriores ficam em [Releases](https://github.com/atoslins/aex-impressor/releases).

## Instalar

1. Extraia o `.zip` e rode o instalador. Não precisa de administrador.
2. Entre com o e-mail e a senha do painel AEX.
3. Pronto: o agente detecta a impressora e passa a abrir sozinho quando o Windows liga.

Se a impressora estiver desligada, os cupons ficam na fila e saem quando ela voltar.
Se a internet cair, o agente reconecta e o servidor reenvia o que faltou.

## Atualizações

O agente procura versão nova ao abrir e a cada 6 horas e se atualiza sozinho.

## Sobre este repositório

Aqui ficam só os instaladores publicados. O código-fonte do agente fica no
repositório privado do AEX.
