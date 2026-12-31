# Como instalar uma cópia de avaliação

[Baixar o instalador 0.6.7](https://github.com/Derikys2/Cozy-RPG-Releases/releases/download/v0.6.7/Cozy.RPG.Setup.0.6.7.exe) · [Conferir a pré-release](https://github.com/Derikys2/Cozy-RPG-Releases/releases/tag/v0.6.7)

O instalador não possui assinatura digital. Se o Windows alertar sobre o arquivo, mantenha as proteções ligadas e consulte a equipe.

É necessário o [Microsoft Visual C++ v14 x64](https://learn.microsoft.com/pt-br/cpp/windows/latest-supported-vc-redist?view=msvc-170) 14.51.36247 ou posterior. O assistente verifica o runtime. Se faltar, abra a página oficial oferecida, instale o pacote X64 da Microsoft e tente novamente. Não baixe DLLs individuais.

Tamanho de 26.551.686 bytes. SHA-256

~~~text
245e7b13d16c2d893a0b83c8334ffb7f0b515e7b6b6ac5be6b5ffb7137c786da
~~~

1. Feche o jogo pelo menu Sair e faça uma cópia de seus dados.
2. Compare o SHA-256 com o da versão liberada. Em caso de divergência, não execute. Abra o instalador. Leia os termos e escolha uma pasta exclusiva.
3. Selecione Básica para jogar offline com narrativa simulada, Completa para o mestre local ou Personalizada para escolher os componentes. Confirme o espaço e revise o resumo.
4. Autorize apenas os downloads que desejar. Em caso de falha, use o modo simulado e tente depois em Configurações → Mestre de RPG.
5. Importe um salvamento compatível se estiver começando em um perfil vazio. Abra o jogo pelo menu Iniciar. O navegador é a janela do jogo.

Para atualizar, feche o servidor, guarde uma cópia de %LOCALAPPDATA%\Cozy RPG e use a mesma pasta de instalação. Para remover, consulte o [guia de desinstalação](desinstalacao.md).

## Configurar o mestre

Use Cozy RPG — Configurar mestre no menu Iniciar. O assistente verifica o serviço e o modelo antes de baixar. A barra pode indicar apenas atividade quando não há total conhecido. A transferência do modelo mostra a camada atual. Se o Ollama abrir uma tela de boas-vindas, aguarde a verificação. Use Ver detalhes para identificar a etapa. Tente novamente ou continue mais tarde. O cancelamento pode esperar a operação em curso.

Após a resposta de teste, mantenha suas preferências ou escolha mestre local ou simulado e conclua. Se o navegador já possui uma preferência, confirme a mudança. Em Configurações, confira o provedor e teste a conexão. Para relatar problemas, consulte o diagnóstico da última resposta e revise antes de copiar para uma [Issue](https://github.com/Derikys2/Cozy-RPG-Releases/issues). Não envie campanhas nem informações pessoais.
