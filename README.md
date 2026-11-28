# SenacRun

Jogo 3D feito na Unity 6 (URP): um aluno sai da Estação Jurubatuba e precisa atravessar a avenida, a Marginal, passar pelo mercado e chegar ao Senac sem ser atropelado.

![Gameplay](docs/gameplay.png)

## Trajeto
Estação Jurubatuba → Av. Octalles Marcondes Ferreira (ponto de táxi, obra) → esquina com lanchonete e posto → avenida de mão dupla → **Marginal** (6 pistas, caminhões) → ciclovia → mercado com estacionamento → rua do Senac → chegada no Senac.

## Download do jogo (Windows)
Build pronta para jogar: [pasta no Google Drive](https://drive.google.com/drive/folders/1wJwlbRRKZ-GzrRyMyR_F6DcXYtXWNmKm)
Baixe a pasta inteira (o `.exe` precisa da pasta `_Data` e das DLLs ao lado) e execute o `.exe`.

## Controles
- **WASD / setas**: andar
- **R**: reiniciar
- **Enter / Espaço**: jogar de novo na tela de fim

## Como montar o projeto
1. Crie um projeto Unity 6 (template 3D URP) ou abra um existente.
2. Copie a pasta `Assets/` deste repositório para dentro do projeto.
3. Em *Edit > Project Settings > Player > Active Input Handling*, selecione **Both**.
4. Menu **Tools > Senac Game > Gerar tudo (prefabs + fase 1)**.
5. Salve a cena (Ctrl+S) e dê Play.

## Estrutura
- `Assets/Scripts/` — scripts do jogo (aluno, veículos, spawner, câmera, GameManager com HUD e telas de fim)
- `Assets/Editor/SenacLevelBuilder.cs` — gera materiais, prefabs (aluno, carros, táxi, ônibus, caminhões, ciclista) e a fase inteira. O layout das faixas fica em `Fase1()`.
