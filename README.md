# Runelands (Roblox)

RPG de ação co-op em dupla, no estilo Final Fantasy XVI, feito no Roblox.
O jogador cria o próprio personagem, escolhe uma classe (definida pela arma)
e uma runa (definida pelo elemento) e enfrenta Vaszgor, o Devorador de Reinos.

## Estado atual

- **Fase 0 — Preparação:** concluída
- **Fase 1 — Movimento, câmera e combate:** concluída (animações ficam para a fase de arte)
- **Cidade-hub:** versão em blocos, com santuário das runas, portais, feira e NPCs
- **Próximo:** Fase 2 — runas (Fogo e Gelo) e inimigos

## Como o projeto é versionado

O código é escrito direto no Roblox Studio (pelo MCP do Studio), então o
Studio é a fonte oficial. Este repositório guarda o histórico:

- `Runelands.rbxlx` — o place inteiro (código + mapa) em formato de texto (XML)
- `default.project.json` — configuração do Rojo, para o dia em que o projeto
  passar a ser editado por arquivos (`rojo syncback` gera a pasta `src/`)

Para atualizar o backup: no Studio, **Arquivo > Salvar no arquivo como...**,
escolha **.rbxlx**, salve por cima de `Runelands.rbxlx` e faça um commit.

## Estrutura no Studio

```
ReplicatedStorage
├── Shared/Modules        GameConfig, CombatConfig
├── Remotes               CombatRequest, CombatFeedback
└── Inputs/PlayContext    ações de input (Attack, HeavyAttack, Dodge, LockOn, câmera)

ServerScriptService/Server
├── Main                  ponto de entrada do servidor
└── Services              CombatService, DummyService

StarterPlayerScripts/Client
├── Main                  ponto de entrada do cliente
└── Controllers           CameraController, CombatController, SoundController, MobileController

StarterGui/MobileControls botões de toque (só aparecem no celular)
Workspace/Hub             cidade-hub em blocos
```

## Controles

| Ação | Teclado e mouse | Controle | Celular |
|---|---|---|---|
| Combo de 3 golpes | Clique esquerdo | X | Atacar |
| Golpe carregado (segure e solte) | Clique direito | Y | Forte |
| Esquiva | Q | B | Esquiva |
| Travar no alvo | T / botão do meio | R3 | Travar |
| Câmera | Mouse | Analógico direito | Arrastar na tela |
