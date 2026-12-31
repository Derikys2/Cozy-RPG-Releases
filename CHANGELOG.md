# Histórico de mudanças

As edições anteriores à 0.6.5 foram reconstruídas a partir de registros do projeto. Não há datas de lançamento confirmadas.

## [0.6.7 — Estabilidade e experiência do jogador](docs/versions/v0.6.7.md)

- O assistente verifica o serviço, o carregamento do modelo e a primeira resposta separadamente. Reaproveita componentes existentes e permite tentar novamente.
- O jogador pode manter as preferências ou escolher o mestre local ou simulado.
- Os moradores reagem a mais intenções sociais. Quando uma fala é rejeitada, o diagnóstico registra tentativas, motivo e origem da resposta.
- A remoção permite preservar campanhas, configurações e backups. O banco mantém o formato da 0.6.6.

## [0.6.6 — Distribuição independente](docs/versions/v0.6.6.md)

A Alpha experimental ganhou um instalador de teste, assistente de IA opcional e armazenamento separado para campanhas. A compilação R2 está disponível para testes externos. Usa o runtime Microsoft do sistema, dispensa a arte legada e inclui os avisos de terceiros revisados.

## [0.6.5 — Launcher, identidade visual e estabilidade](docs/versions/v0.6.5.md)

**Alterado** — O launcher abre o navegador após verificar o servidor. A marca aparece no ícone e na aba. A busca por pessoas prioriza moradores e a lista volta a abrir mesmo após uma exclusão repetida.

**Corrigido** — A confirmação para uma campanha já removida volta à lista.

**Limitações conhecidas** — O executável depende da pasta de desenvolvimento. Linguagem ambígua ainda pode exigir esclarecimento.

## [0.6.4 — Compreensão de intenções e ações sequenciais](docs/versions/v0.6.4.md)

**Alterado** — Viajar e investigar passaram a formar etapas retomáveis. A conversa usa o morador do destino. Pausas narrativas respeitam a duração pedida. O menu permite renomear e excluir campanhas.

**Corrigido** — A viagem preserva a investigação e a conversa no destino.

**Limitações conhecidas** — Frases informais ainda podiam perder a observação seguinte. Repetir uma exclusão podia abrir uma página de erro.

## [0.6.3 — Coerência narrativa e consistência do mundo](docs/versions/v0.6.3.md)

**Alterado** — A validação passou a distinguir o item pedido de outros materiais. Uma oferta precisa ser aceita e a investigação considera o alvo escolhido.

**Corrigido** — Um item indisponível não deve ser substituído por outro.

**Limitações conhecidas** — Pedidos com mais de uma intenção podiam perder etapas. Meia hora podia virar um descanso de uma hora.

## [0.6.2 — Estabilidade e naturalidade do mestre](docs/versions/v0.6.2.md)

**Alterado** — Ações simples passaram a dispensar testes desnecessários. A escuta considera dificuldade e a retomada preserva a jogada pendente.

**Limitações conhecidas** — Ainda havia confusão entre objetos citados e disponíveis e entre opiniões e experiências.

## [0.6.1 — Refinamento do mestre e inteligência contextual](docs/versions/v0.6.1.md)

**Alterado** — Procurar um material e recolhê-lo se tornaram ações distintas. A conversa passou a considerar o interlocutor e o assunto recente.

**Limitações conhecidas** — As fontes de materiais eram limitadas. A linguagem livre ainda podia gerar propostas imprecisas.

## [0.6 — Mestre com inteligência artificial](docs/versions/v0.6.md)

**Adicionado** — O jogador passou a descrever intenções, recusar propostas e conversar com moradores usando um mestre local opcional ou uma demonstração simulada.

**Limitações conhecidas** — O mestre interpreta apenas parte das ações possíveis e pode perder o contexto.

## [0.5 — Motor de regras e dados 3D](docs/versions/v0.5.md)

**Adicionado** — Testes de habilidade, dados tridimensionais e recuperação de recursos passaram a fazer parte da mesa. O jogador confirma a rolagem e acompanha o resultado.

**Limitações conhecidas** — Os dados usam animação. O arremesso físico com o mouse e o combate completo ficaram para depois.

## [0.4 — Criação de personagens](docs/versions/v0.4.md)

**Adicionado** — Criação rápida ou avançada, sorteios parciais e revisão da ficha. Minha Trajetória passou a reunir a história pessoal, memórias e anotações.

**Limitações conhecidas** — Profissões e obtenção de especializações durante a aventura ainda eram planos.

## [0.3 — Fundação de Edeon](docs/versions/v0.3.md)

**Adicionado** — Campanhas independentes ganharam linhas do tempo, calendário por ações e crônicas. Viajar passou a ter custo de tempo e a deixar registros.

**Limitações conhecidas** — A passagem de décadas e a ramificação de uma campanha existente continuaram em estudo.

## [0.2 — Identidade visual](docs/versions/v0.2.md)

**Adicionado** — A pixel art passou a representar o Vale do Cedro. Retrato, ícones de itens, histórico expansível e controles de animação aproximaram a interface de uma mesa de jogo.

**Limitações conhecidas** — Horário, clima e moradores eram ilustrativos. O diário mostrava visitas.

## [0.1 — Fundação do projeto](docs/versions/v0.1.md)

**Adicionado** — Menu, mapa clicável, narrativa, atributos, inventário e equipamentos formaram a primeira jornada.

**Limitações conhecidas** — A ficha e os recursos eram demonstrativos. A aventura ainda tinha um único salvamento.
