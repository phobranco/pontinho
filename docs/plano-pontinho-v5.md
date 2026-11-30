# Pontinho V5 — plano de integração (branch de testes)

## Proteções
- Trabalhar exclusivamente na branch `teste-base-original`.
- Não alterar `main`, GitHub Pages publicado ou regras do jogo nesta etapa.
- Preservar as funções já existentes; validar regressões antes de qualquer publicação.
- Os protótipos HTML visuais V4/V5 não substituem diretamente o `index.html` funcional.

## Escopo aprovado
1. Identidade Pontinho: logo B1, versão principal, compacta centralizada e ícone.
2. Temas: Imbituba/SC, Porto Alegre/RS, Laguna/SC, Viamão/RS e Las Vegas/EUA.
3. Cada tema modifica apenas a toalha, as cores e o verso das cartas fechadas; não altera faces, regras ou disposição de jogadores.
4. A cidade é escolhida pelo criador da mesa antes do início da partida e é compartilhada com os demais participantes.
5. O tema permanece fixo durante a partida e suas rodadas; convidados não o alteram.
6. Ajustes pessoais de tamanho das cartas devem ter pré-visualização imediata e persistência local.
7. Menus: regras, configurações, pontuação e opções de partida/rodada, respeitando a lógica real.
8. Priorizar layout vertical V4 aprovado; melhorar a horizontal sem prejudicar o vertical.

## Ordem de trabalho
- Auditar fluxos reais de criação, entrada, estado da mesa, rodadas e renderização.
- Integrar primeiro os estilos e assets de maneira isolada.
- Vincular a seleção do tema ao estado da mesa existente, sem criar comportamento fictício.
- Adaptar menus e ajustes de escala à lógica existente.
- Testar criação/entrada, compras, descarte, baixar jogos, pontuação, saída, próxima rodada, persistência e ambas orientações.
- Publicação na `main` somente após testes e aprovação explícita.

## Situação
Planejamento inicial registrado. A implementação e os testes ainda não foram concluídos.
