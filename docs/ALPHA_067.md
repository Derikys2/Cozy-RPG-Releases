# Cozy RPG — Alpha experimental 0.6.7

[Baixar para Windows x64](https://github.com/Derikys2/Cozy-RPG-Releases/releases/download/v0.6.7/Cozy.RPG.Setup.0.6.7.exe) · [Alpha anterior](https://github.com/Derikys2/Cozy-RPG-Releases/releases/tag/v0.6.6)

Cozy RPG é um RPG de mesa digital para um jogador, em desenvolvimento. Explore o Vale do Cedro, crie personagens, role dados e converse com moradores. Combate completo e simulação global ainda estão em desenvolvimento.

## O que mudou

O assistente mostra nove etapas, explica a demora e permite continuar depois. A remoção oferece preservar seus dados. Moradores passaram a reagir de formas distintas a saudações, pedidos, provocações e desculpas. O diagnóstico ajuda a distinguir uma fala do Ollama de uma resposta temporária do motor. A interpretação ainda pode errar ou repetir frases.

## Instalar e jogar

1. Use apenas o instalador oficial do repositório de distribuição. O arquivo não tem assinatura digital. Confira o SHA-256 com Get-FileHash no PowerShell. Em caso de divergência ou alerta, pare e registre a mensagem sem desativar proteções.
2. Use Windows x64 com navegador padrão, .NET Framework 4.x do Windows e Visual C++ v14 x64 14.51.36247 ou posterior. Se solicitado, use o link da Microsoft. Python acompanha o jogo. Reserve 100 MB para a instalação básica e espaço para campanhas.
3. Escolha Básica para jogar com o mestre simulado sem IA, Completa para preparar Ollama e Qwen3:4b, ou Personalizada para selecionar componentes. Cada download precisa de consentimento. Reserve cerca de 9,5 GB adicionais durante a preparação, incluindo temporários. O modelo ocupa cerca de 2,5 GB. Tamanhos variam.
4. Abra Cozy RPG pelo menu Iniciar. Não é necessária conta paga. O primeiro carregamento pode demorar. Uma configuração equivalente a Ryzen 5 5500, 16 GB de RAM e RTX 2060 é a referência de desenvolvimento. O mínimo não foi determinado.

## Configurar o mestre

Use Cozy RPG — Configurar mestre no menu Iniciar. O assistente verifica o serviço e o modelo antes de baixar. A barra pode indicar apenas atividade quando não há total conhecido. A transferência do modelo mostra a camada atual. Se o Ollama abrir uma tela de boas-vindas, aguarde a verificação. Use Ver detalhes para identificar a etapa. Tente novamente ou continue mais tarde. O cancelamento pode esperar a operação em curso.

Após a resposta de teste, mantenha suas preferências ou escolha mestre local ou simulado e conclua. Se o navegador já possui uma preferência, confirme a mudança. Em Configurações, confira o provedor e teste a conexão. Para relatar problemas, consulte o diagnóstico da última resposta e revise antes de copiar para uma [Issue](https://github.com/Derikys2/Cozy-RPG-Releases/issues). Não envie campanhas nem informações pessoais.

## Desinstalar

Encerre o servidor pelo jogo. Em Configurações do Windows → Aplicativos instalados → Cozy RPG, escolha Desinstalar. Deixe as três caixas marcadas para preservar tudo. Campanhas, personagens e linhas temporais compartilham um banco e só podem ser apagados juntos. Desmarque apenas os grupos a excluir e confira as confirmações. Faça backup antes. O progresso final é do Windows/Inno. Sem a tela personalizada, a remoção convencional preserva o perfil. Ollama, modelos, Visual C++ e preferências do navegador permanecem.

## Validação e limites

No Windows 11 de desenvolvimento, instalação básica, navegador, campanha, mestre simulado e Ollama existente, reabertura, reinstalação e remoção com preservação passaram. Foram executados 150 testes Python. Faltam Windows limpo, Windows 10, 8 GB, GPU integrada, downloads completos em máquina nova e outras escalas de tela. O desempenho varia. Os avisos de antivírus e de reputação relatados na Alpha anterior continuam em investigação.

Cozy.RPG.Setup.0.6.7.exe · 26.551.686 bytes · 36.978.730 bytes instalados no ensaio.

SHA-256 `245e7b13d16c2d893a0b83c8334ffb7f0b515e7b6b6ac5be6b5ffb7137c786da`

## Feedback

[Abra uma Issue](https://github.com/Derikys2/Cozy-RPG-Releases/issues/new/choose) com a versão do Windows, a modalidade de instalação e os passos para reproduzir o problema. Remova dados pessoais de imagens e registros.
