# Requisitos de sistema

A Alpha interna usa processamento local. A IA depende do modelo e dos recursos disponíveis na máquina. O cenário de referência usa Ollama com Qwen3:4b.

| Perfil | Configuração | Evidência |
| --- | --- | --- |
| Desenvolvimento | Windows 11, AMD Ryzen 5 5500, NVIDIA RTX 2060 e 16 GB de RAM | Máquina informada para a validação da 0.6.5 |
| Mínimo provisório | Windows com navegador moderno e armazenamento para os componentes locais | Ainda sem piso de CPU, memória ou GPU validado |
| Recomendado provisório | Configuração equivalente à de desenvolvimento | Referência para comparação, sem garantia de desempenho |

Hoje o ambiente interno também depende de Python. O modelo ocupa cerca de 2,50 GB e a instalação local medida do Ollama cerca de 4,01 GB. Esses componentes podem estar instalados para outros usos. O tamanho do instalador ainda é desconhecido.

Antes da distribuição será preciso comparar máquinas sem GPU dedicada, 8 GB de RAM, diferentes CPUs e capacidades de VRAM, Windows 10 e 11 e vários navegadores.
