# OrcaSlicer U1 Mais

OrcaSlicer oficial com uma única mudança: o botão **+** de filamentos liberado na **Snapmaker U1**, para pintar peças com mais de 4 cores direto no fatiador (até 32 filamentos no projeto, o limite do firmware da U1).

## Como funciona

- Todo dia o GitHub confere se saiu uma versão oficial nova do OrcaSlicer.
- Quando sai, ele aplica a mudança de `patches/u1-plus.patch`, compila para Windows e publica o instalador em **Releases**.
- O OrcaSlicer desta versão avisa sozinho quando há uma versão nova aqui (o aviso aponta para estes Releases, não para o site oficial).
- Perfis, plugins e projetos ficam na mesma pasta do OrcaSlicer oficial, então nada se perde ao instalar por cima.

## O que muda no programa

- Na U1, aparece o botão **Adicionar filamento** (+). O botão **Remover último filamento** só aparece quando há mais filamentos do que cabeças, então só os filamentos extras podem ser removidos.
- O aviso de nova versão consulta este repositório.

Mais de 4 cores na U1 continua exigindo trocar o carretel no meio da impressão: as cores extras dividem as 4 cabeças.

## Se uma versão nova não for gerada

A mudança pode não encaixar numa versão nova do OrcaSlicer. Nesse caso a tarefa "OrcaSlicer com botão + de filamentos (U1)" falha em **Actions** e você continua na versão anterior até o `patches/u1-plus.patch` ser ajustado.

Para compilar uma versão específica na mão: **Actions** > a tarefa > **Run workflow**, e informe a versão (ex.: `v2.5.4`).

## Licença

OrcaSlicer é software livre (AGPL-3.0). O código-fonte da mudança está neste repositório e o código original em https://github.com/OrcaSlicer/OrcaSlicer.
