# Requisitos de sistema

A Alpha experimental usa processamento local. A IA depende do modelo e dos recursos disponíveis na máquina. O cenário de referência usa Ollama com Qwen3:4b.

| Perfil | Configuração | Evidência |
| --- | --- | --- |
| Desenvolvimento | Windows 11, AMD Ryzen 5 5500, NVIDIA RTX 2060 e 16 GB de RAM | Windows 11 de desenvolvimento usado para o ensaio básico da 0.6.7 |
| Mínimo provisório | Windows com navegador moderno e armazenamento para os componentes locais | Ainda sem piso de CPU, memória ou GPU validado |
| Recomendado provisório | Configuração equivalente à de desenvolvimento | Referência para comparação, sem garantia de desempenho |

A 0.6.7 inclui Python. A interface dos assistentes utiliza o .NET Framework 4.x do Windows. No ensaio, a instalação ocupou 36.978.730 bytes. O modelo Qwen3:4b ocupa cerca de 2,5 GB. É necessário o [Microsoft Visual C++ v14 x64](https://learn.microsoft.com/pt-br/cpp/windows/latest-supported-vc-redist?view=msvc-170) 14.51.36247 ou posterior. O assistente verifica o runtime. Se faltar, abra a página oficial oferecida, instale o pacote X64 da Microsoft e tente novamente. Não baixe DLLs individuais. O alvo é Windows 10 ou 11 x64, com navegador padrão. Reserve 100 MB para o jogo e, se escolher IA, cerca de 9,5 GB livres para preparação. GPU dedicada é opcional. Esses valores são provisórios.

Windows 10 ainda não foi comprovado. Será preciso comparar máquinas sem GPU dedicada, 8 GB de RAM, diferentes CPUs e capacidades de VRAM, Windows 10 e 11 e vários navegadores.
